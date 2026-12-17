---
title: "Introducing a high-performance JS runtime for flutter"
date: 2026-12-17T22:34:47+08:00
draft: false
toc: false
images:
tags:
  - toss_this_and_that
  - flutter_qjs_next
  - dart
  - flutter
  - js
  - module
description: "A high-performance runtime with unified ES2023 across all 5 platforms, zero-copy TypedArray bridging, multi-tenant soft resets"
---


# `flutter_qjs_next`: A High-Performance, Production-Ready QuickJS Runtime for Flutter

*Unified ES2023 across all 5 platforms, zero-copy TypedArray bridging, multi-tenant soft resets, and native heap observability—built to move past abandoned bindings and FFI bottlenecks.*

---

If you have ever tried embedding a JavaScript runtime inside a Flutter app, you have probably run into the same frustrating set of trade-offs:

* **Spin up a headless WebView?** You immediately pay a heavy memory tax (often tens to hundreds of MBs), slow cold starts, and the constant risk of the OS killing the background web process.
* **Use the veteran `flutter_js`?** You get a split-engine architecture: a dated 2021 QuickJS build on Android/desktop paired with Apple’s JavaScriptCore (JSC) on iOS/macOS. That means subtle cross-platform divergence, no native ES Modules, and clunky string concatenation or JSON channels just to pass arguments back and forth.
* **Stick with the original `flutter_qjs`?** The FFI architecture was ahead of its time, but the pub.dev package has been stagnant for years—leaving you stuck on older JS semantics, fragile Apple toolchain builds, and severe FFI overhead when moving large payloads.

**`flutter_qjs_next`** was built to bridge this gap. Evolving from the `flutter_qjs_es2023` lineage, it is not just a maintenance fork—it is a production-focused rework of Flutter’s QuickJS bindings centered on **zero-copy data transfer, multi-tenant engine reuse, native memory visibility, and rock-solid cross-platform builds**.

---

## Core Philosophy: Thin, Predictable, and Unified

`flutter_qjs_next` takes a deliberately minimal, engine-first approach:

* **One Engine Across All 5 Platforms:** Ships QuickJS uniformly across **Android, iOS, macOS, Windows, and Linux**. No more debugging scripts that pass on iOS JSC but crash on an outdated Android QuickJS build, with modern ES2023 syntax supported consistently everywhere.
* **First-Class Dart ↔ JS Interop:** Built directly on `dart:ffi` to bridge primitives, collections, invokable functions, and Promises/Futures seamlessly. It supports ES Modules via `JsModuleBundle` and ships with `IsolateQjs` out of the box so script execution never blocks the Flutter UI thread.
* **Engineered for Production, Not Just Demos:** Alongside the runtime itself, the repository includes a **production readiness checklist, benchmark suite, long-haul stress-testing harnesses, and deep-dive documentation on Promise/event-loop scheduling** and troubleshooting.

---

## Where It Shines

`flutter_qjs_next` is tailored for apps that treat JavaScript as an embedded execution layer rather than a quick script hack:

1. **Client-Side Plugin Ecosystems:** Audio source plugins, comic/reader scrapers, or dynamic feed adapters authored by the community. For instance, the open-source cross-platform Flutter music player **SoranoHako** uses `flutter_qjs_next` directly as its JavaScript audio source plugin runtime.
2. **Multi-Tenant Sandboxed Runtimes:** Apps that execute untrusted or third-party adapters in sequence while strictly controlling host capabilities—injecting scoped Dart bridges (such as credential-isolated HTTP proxies) instead of exposing raw network access, backed by strict memory limits and execution timeouts.
3. **Shared Cross-Platform Business Logic:** Dynamic form validation, pricing engines, protocol parsers, and cryptographic/signing scripts that must produce identical results on mobile and desktop.
4. **Offline Data Processing:** Parsing large JSON payloads or manipulating binary buffers on-device where cold-start latency and binary size matter.

---

## What’s New Over Legacy `flutter_qjs`?

While preserving the clean mental model of the original `flutter_qjs`, `flutter_qjs_next` addresses the exact bottlenecks that surface under real production load:

### 1. Bulk Buffer Paths & Zero-Copy TypedArray Bridging (Up to 2000x Faster)
Legacy `flutter_qjs` marshalled arrays and binary buffers via fine-grained FFI calls and repeated copies—turning large payload transfers into a major bottleneck. `flutter_qjs_next` introduces **bulk buffer paths and zero-copy TypedArray fast paths**, achieving **up to a 2000x speedup** on specific JS-to-Dart data transfers. Binary protocol handling, media metadata parsing, and on-device codecs are finally practical over FFI.

### 2. Fast-Path `evaluateJson` for High-Throughput Payloads
Plugin architectures spend most of their time shuffling structured JSON between JS and Dart. `flutter_qjs_next` adds a dedicated `evaluateJson` batch path that cuts down intermediate object allocations and FFI boundary crossings, noticeably reducing cross-language latency.

### 3. Multi-Tenant `softReset()` — No More Engine Churn or RSS Spikes
When running multiple plugins or tasks that cannot share global state, older wrappers forced you to tear down the entire engine and Isolate and recreate them from scratch—causing slow cold restarts and creeping native RSS fragmentation.
`flutter_qjs_next` introduces **`softReset()` (paired with `EngineResetMode`)**, allowing you to cleanly swap out the underlying `JSContext` while keeping the runtime and Isolate alive. Engine reuse becomes near-instant, and long-running native RSS stays flat.

### 4. Native Heap Observability & Apple Toolchain Stability
* **Memory Governance:** Exposes `readNativeHeapUsage()` and `trimNativeHeap()` so your Dart layer can track actual QuickJS native heap consumption and proactively reclaim memory during idle windows.
* **Leak-Hardened Lifecycle:** Tightened FFI reference tracking and fixed edge-case reference leaks verified under long-haul stress tests.
* **Clean macOS & iOS Builds:** Resolved Objective-C/C++ interop and header collision issues on modern Apple toolchains so five-platform CI builds work cleanly out of the box.

---

## How It Compares: `flutter_qjs_next` vs. `flutter_js` vs. `dart_qjs`

Each runtime in the Flutter ecosystem makes a distinct architectural bet. Here is how they stack up:

| Feature | `flutter_qjs_next` | `flutter_js` | `dart_qjs` |
| :--- | :--- | :--- | :--- |
| **Underlying Engine** | Unified QuickJS (ES2023 lineage) across all 5 platforms | 2021 QuickJS (Android/Desktop) + JSC (iOS/macOS) | Unified `quickjs-ng` |
| **Build & Integration** | Standard Flutter FFI plugin with hardened 5-platform builds | Traditional platform plugin (prebuilt binaries / system JSC) | Dart Native Assets + `native_toolchain_cmake` on-demand builds |
| **Bulk Data & JSON** | Zero-copy TypedArray fast paths + `evaluateJson` | String interpolation eval + `sendMessage` JSON channel | Standard FFI marshalling |
| **Multi-Tenant Reuse** | Built-in `softReset()` (`JSContext` replacement) | Full `dispose()` and re-init | Full `close()` and re-init |
| **Native Memory Control** | `readNativeHeapUsage()`, `trimNativeHeap()`, leak fixes | Mostly black-box | Basic `memoryLimit` + Dart Finalizers |
| **ES Modules** | Native ES Modules + `JsModuleBundle` | Unsupported (sequential global `evaluate` only) | Basic `moduleHandler` |
| **Security Footprint** | Minimal core; host explicitly injects capabilities | Bundles `xhr`/`fetch` polyfills tied to network packages | Bundles a `dart:io`-backed `fetch` implementation |

### Why choose it over `flutter_js`?
* **Zero engine divergence:** You write and test against one modern ES2023 engine across iOS, Android, and desktop—not a 2021 QuickJS build on one platform and Apple JSC on another.
* **Real FFI interop instead of string hacking:** Call JS functions directly, pass binary buffers without base64/JSON serialization overhead, load ES Modules cleanly, and run everything off the main thread via `IsolateQjs`.
* **Cleaner sandbox boundaries:** Because it does not bundle default `fetch`/`XHR` polyfills, untrusted scripts cannot make arbitrary network calls unless your Dart host explicitly bridges a controlled handler.

### Why choose it over `dart_qjs`?
* **Deterministic builds in real-world CI:** `dart_qjs` relies on newer Dart build hooks (`native_toolchain_cmake`), which fetch and compile `quickjs-ng` via CMake during builds—a workflow that can be brittle in air-gapped environments, strict corporate CI pipelines, or complex mobile cross-compilation setups. `flutter_qjs_next` uses the battle-tested Flutter FFI plugin pipeline with Apple build edge cases already ironed out.
* **Runtime depth for heavy workloads:** While `dart_qjs` focuses on bringing classic `flutter_qjs` ergonomics to Dart Native Assets, `flutter_qjs_next` pushes further into production runtime engineering—specifically zero-copy TypedArrays, `evaluateJson`, `softReset()`, and active native heap management.

---

## Quick Start

Add `flutter_qjs_next` to your `pubspec.yaml`:

```yaml
dependencies:
  flutter_qjs_next: ^1.5.1
```

Spin up an isolated engine with strict resource bounds, exchange structured data via `evaluateJson`, reset the context cleanly between tasks, and keep native memory in check:

```dart
import 'package:flutter_qjs_next/flutter_qjs_next.dart';

Future<void> runPluginTask() async {
  // 1. Start a background Isolate engine with strict memory and timeout bounds
  final engine = IsolateQjs(
    memoryLimit: 32 * 1024 * 1024, // 32 MB heap limit
    stackSize: 1024 * 1024,        // 1 MB stack limit
    timeout: 3000,                 // 3s execution timeout
  );

  try {
    // 2. Evaluate and exchange structured payloads via the fast JSON path
    final data = await engine.evaluateJson('''
      const items = [1, 2, 3, 4].map(x => x * 10);
      JSON.stringify({ ok: true, items });
    ''');
    print(data);

    // 3. Swap JSContext between plugins/tasks without recreating the Isolate
    await engine.softReset(mode: EngineResetMode.context);

    // 4. Inspect and trim native heap usage when idle
    final heapStats = await engine.readNativeHeapUsage();
    await engine.trimNativeHeap();
  } finally {
    await engine.close();
  }
}
```

*(Note: Check the repository’s API docs for exact enum signatures and optional parameters in the latest release.)*

---

If you are building a plugin architecture, rule engine, or cross-platform JS sandbox in Flutter and want **consistent ES2023 execution, zero-copy FFI throughput, multi-tenant soft resets, and transparent native memory controls**, give **`flutter_qjs_next`** a try.

You can check out the source code, production checklist, and benchmark harnesses on GitHub at **`NanCunChild/flutter_qjs_next`**—stars, benchmark feedback, and issues from real-world workloads are always welcome.