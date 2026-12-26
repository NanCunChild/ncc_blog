---
title: "Building and Evaluating flutter_qjs_next (v2.2.1): Benchmarks, Soak Tests, and Trade-offs"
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
description: "Field notes from building and using flutter_qjs_next (v2.2.1): 32-seed benchmarks, long-haul soak findings, limitations, and how it compares to flutter_js, flutter_qjs, and dart_qjs."
---

A while ago, I needed a lightweight embedded JavaScript runtime inside a Flutter app to run dynamic scripts and extension logic. Looking through the existing options in the ecosystem, each one came with an awkward catch:

- Embedding a hidden WebView costs far too much memory and cold-start time, and mobile OSes are quick to kill background web processes.
- `flutter_js` runs an older QuickJS build on Android and desktop, then switches to Apple's system JavaScriptCore (JSC) on iOS and macOS—leaving you with split engine behavior and no native ES Modules.
- Original `flutter_qjs` (and the community `flutter_qjs_es2023` fork) had the right `dart:ffi` design, but it has been dormant for years. Modern Apple/Windows toolchains easily break the build, and passing large arrays or binary buffers across FFI slows to a crawl.

Eventually, I took `flutter_qjs_es2023` and kept iterating on it myself—which became [`flutter_qjs_next`](https://github.com/NanCunChild/flutter_qjs_next). Now that it has reached **v2.2.1**, after an API overhaul, several rounds of FFI/VM optimization, and long-haul soak testing, I want to write down what actually improved, what went wrong along the way, where its limits are, and how it stacks up against `flutter_js`, `flutter_qjs`, and `dart_qjs`—without turning this into a sales pitch.

---

## 1. Day-to-Day Experience: What Changed from 1.x to 2.2.1

If I had to sum up the biggest practical difference between early `1.x` releases and `2.x` (up through `v2.2.1`), it comes down to **restraint and API cleanup**.

### 1. A much cleaner API—at the cost of a clean break in 2.0

During `1.x`, the package carried over a dozen compatibility barrels, `JsEvalResult` wrappers, and millisecond-integer `timeout` parameters just to stay drop-in compatible with `flutter_js` and legacy `flutter_qjs`. Over time, even writing my own app code against it felt unnecessarily noisy.

In `2.0.0`, I stripped out all of those legacy shims and converged on two disjoint public entrypoints with zero symbol overlap:

- `package:flutter_qjs_next/flutter_qjs_next.dart` (28 core symbols, with zero `dart:ffi` types exposed on any public signature);
- `package:flutter_qjs_next/diagnostics.dart` (12 low-level diagnostics, native heap, and transfer symbols).

Calling JS feels much more direct now: `createJsRuntime()` returns a `QuickJsRuntime`, `js.eval(code)` returns the converted Dart value directly, and JS failures throw an immutable `JsError` (with `code`, `category`, and `interruptReason`). From `2.0.0` through `2.2.1`, those public signatures have stayed 100% compatible. The obvious trade-off is that upgrading from `1.x` is a breaking migration (there is a migration guide and `dart fix --apply` rules to soften the move).

### 2. One QuickJS (`2026-06-04`) across all five native platforms

`flutter_qjs_next` bundles the same embedded QuickJS engine (**`2026-06-04`**, covering modern ES2023+ syntax and newer language features) across Android, iOS, macOS, Linux, and Windows.

In practice, the relief is simple: you stop worrying about subtle edge cases that pass on iOS JSC and break on an old Android QuickJS build. One side note on Windows: the old tree used to keep a separate patched copy of QuickJS that quietly broke when upgrading upstream. Since `1.5.2`, Windows builds from the same `cxx/` directory as Android and Linux, which also forced us to fix two nasty MSVC bugs—signed enum bitfields corrupting global variable lookups, and the 1 MiB default JS C-stack limit overflowing Windows' 1 MiB default OS thread stack (Windows now defaults to 256 KiB via `kDefaultJsStackSize`, while other platforms stay at 1 MiB).

### 3. Explicit Web APIs and clearer capability boundaries

Every runtime starts with the `core` Web API module (timers, `queueMicrotask`, `console`, `performance`, `structuredClone`, `atob`/`btoa`, and `crypto` random values—roughly 320 KiB of QuickJS heap). The rest of the standard library (`URL`, streams, `Headers`/`Request`/`Response`, `crypto.subtle`, ~1 MiB) and `fetch` are strictly opt-in.

In particular, `fetch` does not exist unless you explicitly pass `JsFetchOptions`, and `allowUrl` checks both the initial URL and every redirect hop (including inside `JsIsolateRuntime`). That works nicely when running third-party scripts or adapters where network access should stay off by default and be explicitly mediated by the Dart host.

Still, it is important to be blunt here: **Web API module selection is a functional split, not a security sandbox.** Leaving modules out saves heap and reduces surface area, but containing untrusted scripts still depends on `callTimeout`, `memoryLimit` (64 MiB per runtime by default), and `JsIsolateRuntime`'s `wallDeadline` / `executionBudget`.

---

## 2. Performance: Looking at v2.2.1 Numbers in Context

Saying a package is "thousands of times faster" means very little without showing the harness and what actually caused the gap. The repository includes a 32-seed microbenchmark suite (`BENCH_RUNS=32`). The table below compares **`v2.2.1`** (commit `795291b`) against the original **`flutter_qjs`** baseline (commit `3261eb4`) on the same machine.

**Test setup:**

- Host: Intel Core Ultra 7 155H (22 logical CPUs, x86_64), Arch Linux
- Toolchain: Flutter `3.44.1`, Dart `3.12.1`, `flutter_tester`
- Methodology: The `flutter_qjs` baseline was measured with a Debug native `.so`, so the speedup column strictly compares **Debug vs. Debug**. For `v2.2.1`, I also include **Release (`-O3`) native `.so`** numbers alongside contemporaneous bare `native memcpy` timings as a memory-bandwidth ceiling reference.
- **Caveat:** These are single-host microbenchmarks. Read them as relative directional evidence across paths and versions, not as production SLOs.

| Scenario (`us/op`, lower is better) | Legacy `flutter_qjs` `3261eb4` (Debug) | `v2.2.1` Debug (mean / med) | `v2.2.1` Release `-O3` (mean / med) | Debug Speedup |
| :--- | ---: | ---: | ---: | ---: |
| `eval('1+1')` (cached script) | 4.1 | 0.7 / 0.6 | 0.2 / 0.2 | 5.9× |
| `eval` unique tiny (uncached compile+run) | — | 4.0 / 3.8 | 1.1 / 1.0 | — |
| Cached host `invoke (a,b)=>a+b` | 2.4 | 0.3 / 0.2 | 0.2 / 0.1 | 8.0× |
| Short string round-trip `Dart → JS → Dart` | 3.2 | 0.5 / 0.4 | 0.3 / 0.2 | 6.4× |
| Small Map round-trip `Dart → JS → Dart` | 21.1 | 6.1 / 5.3 | 3.4 / 2.4 | 3.5× |
| `eval` large array (direct `jsToDart`) | 3004.1 | 1301.2 / 1261.0 | 371.8 / 358.8 | 2.3× |
| `eval` large object (direct `jsToDart`) | 5934.5 | 913.1 / 885.1 | 372.7 / 355.3 | 6.5× |
| `Dart Float64List → JS` (10k elements) | 1863.5 | 3.1 / 2.8 | 2.2 / 1.9 | 601× |
| `Dart Uint8List → JS` (16 MiB) | 16102.4 | 817.9 / 747.5 | 948.1 / 934.0 | 19.7× |
| `JS Uint8Array → Dart` (1 MiB) | 975550.7 | 145.0 / 116.6 | 132.6 / 104.5 | 6728× |
| `JS` allocate `Uint8Array → Dart` (16 MiB) | — † | 1092.3 / 1034.5 | 1158.0 / 1241.7 | zero-copy steal + pool |
| Nested `{data: Uint8Array} → Dart` (1 MiB) | — | 128.1 / 106.9 | 123.4 / 97.2 | nested zero-copy steal |
| Contemporaneous bare `native memcpy` (1 MiB / 16 MiB) | — | 28.1 / 755.5 | 31.9 / 889.8 | bandwidth ceiling |

> † On `3261eb4`, 1 MiB JS→Dart already took almost a full second per call, so the 16 MiB 32-seed case could not finish in practical time and was omitted from the baseline.

The reasons behind those numbers are much more useful than the headline multipliers:

### 1. The huge TypedArray gap comes from removing per-element FFI round-trips

Legacy `flutter_qjs` took nearly a second on 1 MiB not because QuickJS itself was slow, but because the bridge walked TypedArrays across FFI almost element by element.

In `v2.2.1`, both directions have dedicated fast paths:

- **Dart → JS:** Buffers `<= 2 KiB` are inlined directly into the fused native call frame; `2 KiB .. 16 MiB` reuse a bounded native external buffer pool to avoid repeated `malloc`/`mmap` and cold zero-page faults. On 16 MiB `Uint8List → JS`, throughput sits at roughly 90%–94% of bare `native memcpy`.
- **JS → Dart:** Exclusively owned JS `TypedArray` / `ArrayBuffer` values (`>= 16 KiB`, non-shared, non-resizable, unaliased)—both top-level and nested inside objects like `{ data: new Uint8Array(...) }`—**transfer backing-buffer ownership directly to the Dart GC with zero copies**, detaching the ephemeral JS buffer to keep mutation isolation intact. Retained or aliased buffers fall back to a bulk `memcpy` backed by a unified two-tier native buffer pool. In `2.2.1`, moving `free()`/`munmap` out of the pool mutex, adding LRU eviction, and unifying QuickJS's own large raw allocations and stolen `QJS_STEAL_LIBC` buffers into the same pool brought 16 MiB `JS allocate Uint8Array → Dart` down from `1401 us` (`2.2.0`) to `1158 us` in Release.

### 2. A counterintuitive shift: direct `eval()` now beats `evalJson()` on `QuickJsRuntime`

If you used `1.x`, you probably built the habit of wrapping large objects or arrays in `evalJson()`, assuming one `JSON.stringify` + `jsonDecode` round-trip was always faster than recursive FFI conversion.

Since `2.1.0` introduced an iterative single-FFI binary wire codec (`qjs_encode_wire`, paired with direct Latin-1/UTF-16 string reads and deferred `DartObject` finalization), that rule flipped. On `v2.2.1` Release `.so`:

- Large array: direct `eval()` **371.8 us** vs. `evalJson()` **1001.0 us** (~**2.7×** faster);
- Large object: direct `eval()` **372.7 us** vs. `evalJson()` **635.4 us** (~**1.7×** faster).

So the updated rule of thumb is straightforward:

- On same-thread **`QuickJsRuntime`**, just use `eval()` for large arrays and nested objects.
- Keep **`evalJson()` / `evalJsonBatch()`** for **`JsIsolateRuntime`** (where serializing to a single JSON string avoids cloning deep Dart object graphs across Isolate ports) or for batching multiple expressions in one round-trip.

### 3. The high-frequency bottlenecks fixed in v2.2.0 / v2.2.1

Once bulk buffer transfers were out of the way, real workloads started showing overhead in high-frequency host callbacks, Promise drains, and pure-JS loops. Controlled Release `-O3` A/B runs (`n=7` medians against `2.2.0` on the same host) show where `2.2.1` focused:

- **Fused JS → Dart host callbacks (`2.2.1`):** Pre-classifying primitive/string/`DartObject` arguments into `HostArgRec`, wire-encoding plain objects in C, and returning primitives via `HostRet` (skipping per-call `new JSValue` heap boxes) cut `×1000` (2 ints) from `465.85` to `198.88 us` (**2.34×**, ~`0.21 us/call` median), `×200` (object arg) by **1.94×**, and `×500` (string echo) by **1.97×**.
- **Batched microtasks & coalesced `dispatch()` (`2.2.1`):** `executePendingJobs()` now drains batches in a single FFI transition (1,000 Promise jobs take `459.9 us` median in Release). Coalescing `dispatch()` wake-ups cut tiny `eval` with `dispatch()` active by **4.79×** (`0.91 → 0.19 us`), and draining the backlog after 20k evals dropped from `49 ms` to `0.14 ms`.
- **SWAR ASCII `TextEncoder` / `TextDecoder` (`2.2.1`):** 4 KiB ASCII encode/decode runs in `0.5 us` / `0.9 us` in Release (~`8.5 / 4.4 GiB/s`).
- **QuickJS Tier 1 & Tier 2 VM fast paths (`2.2.0+`):** Inline TypedArray opcodes, a 16-slot compiled eval bytecode cache (upgraded to a 4-lane 64-bit hash in `2.2.1`), and an upgrade-isolated header (`cxx/quickjs/qjs_opt_vm.h`) that leaves GC and bytecode formats untouched while adding **1.14×–1.46×** on pure-C `-O3` JS hot loops.

---

## 3. Lessons from Long-Haul Soak Tests

Fast microbenchmarks don't mean much if process RSS creeps upward until the OS kills your app a few hours later.

During high-concurrency soak runs (32-runtime pool, 32 concurrent workers), process RSS did climb linearly at first—even while QuickJS's own `mallocSize` stayed completely flat and native bridge `allocCalls == freeCalls`. My initial guess was glibc arena fragmentation or unreturned pages.

To stop guessing, I exposed `readNativeHeapUsage()` (backed by glibc `mallinfo2` on Linux) and `trimNativeHeap()` in `diagnostics.dart`, then plotted **process RSS, C native heap, and QuickJS heap** side by side. That turned up two surprises:

1. **The non-network RSS climb was a Dart-side `ReceivePort` leak.**
   An older path in `jsCall` posted a `#call` wake-up message to the runtime's event-loop `ReceivePort` on every call—even though pooled engines never started `dispatch()` to read from it. That unlistened port queued every message as a `_DelayedData` object on the Dart heap (over 417k objects in a 120-second snapshot).
   Once guarded—and later made lazy in `2.0` and coalesced in `2.2.1`—the same 1-hour mixed workload (`profile=all`, 32 pool / 32 workers) warmed up for ~5 minutes and then plateaued tightly in the **203–211 MB** band (compared to climbing to `947 MB` before the fix), while also making high-frequency `invoke` significantly faster.

2. **The `web_fetch` RSS growth belonged to `dart:io`'s `abort()` path.**
   When C heap stayed under 40 MB (`inUse` ~5 MB) while process RSS climbed near 700 MB, we knew QuickJS and `malloc` weren't to blame. Isolating each operation pointed strictly at `fetchAbort`. A standalone control test **with zero QuickJS in the process** confirmed it: normal reads and cancelled response streams plateaued around 200 MB, whereas calling `HttpClientRequest.abort()` 30k times drove RSS from `150 MB` to `1206 MB`.
   Since the package cannot reclaim retention inside `dart:io`, we documented the behavior plainly: **when possible, cancel `response.body` instead of repeatedly firing `AbortController.abort()`.**

3. **`hardReset()` is not a free memory cure.**
   It is tempting to assume that tearing down and rebuilding the entire native engine between pool leases (`JsResetMode.hard`) keeps memory lower. In our soak matrix, `hardReset` cut throughput by roughly 19% on `no_typed_array` without ending at a lower RSS.
   The practical guideline now:
   - Single-tenant / homogeneous workloads: warm reuse (`JsResetMode.none`);
   - Multi-tenant isolation (`globalThis`, timers, channels): prefer **`JsResetMode.soft`** (`softReset()` swaps the `JSContext` while keeping the underlying `JSRuntime`);
   - Reserve `hardReset()` for abnormal recovery.

---

## 4. Comparing `flutter_qjs_next`, `flutter_js`, `flutter_qjs`, and `dart_qjs`

Each embedded JS package in the Dart/Flutter ecosystem reflects different priorities and historical constraints. None of them is universally best:

| Dimension | `flutter_qjs_next` (`v2.2.1`) | `flutter_js` (`0.8.x`) | Legacy `flutter_qjs` | `dart_qjs` (`1.x`) |
| :--- | :--- | :--- | :--- | :--- |
| **Engine** | Unified QuickJS (`2026-06-04`) across all 5 platforms | QuickJS (Android/desktop) + system JSC (iOS/macOS) | Older QuickJS (long dormant) | Unified `quickjs-ng` |
| **Build pipeline** | Standard Flutter FFI plugin (SwiftPM primary on Apple, CocoaPods kept) | Traditional Flutter plugin (prebuilt libs / system JSC) | Traditional Flutter plugin | Dart Native Assets + `native_toolchain_cmake` on-demand builds |
| **Pure Dart (non-Flutter)** | No (relies on Flutter plugin loading & test harness) | Flutter plugin | Flutter plugin | **Yes** (Native Assets advantage) |
| **Data & binary bridge** | Single-FFI binary wire codec + top-level/nested TypedArray zero-copy steal + unified pool | Mostly string eval + `sendMessage` JSON channel | Per-element FFI marshalling (slow on large payloads) | Classic `flutter_qjs`-style FFI marshalling |
| **ES Modules** | Yes, plus `JsModuleBundle` precompiled bytecode bundles | No | Basic `moduleHandler` | Basic `moduleHandler` |
| **Web APIs / Network** | Modular opt-in; `fetch` off by default with `allowUrl` policy; no XHR | Built-in XHR / `fetch` polyfills | None built-in | Built-in `dart:io`-backed `fetch` |
| **Multi-tenant & limits** | `JsRuntimePool` + `softReset()`, `callTimeout` / `wallDeadline` / `executionBudget`, `getResourceUsage()` | Full `dispose()` rebuild | Full `close()` rebuild | Full `close()` rebuild + basic `memoryLimit` |

How I would pick among them:

- **When `flutter_js` makes more sense:** If you only evaluate occasional snippets, depend on legacy XHR scripts, or care strongly about iOS binary size (reusing Apple's built-in JSC avoids bundling an engine on iOS), `flutter_js` (`0.8.x` still receives maintenance like 16 KB page-size updates) is simple and pragmatic. The trade-offs show up once you hit cross-engine edge cases, need ES Modules, or move substantial data across the bridge.
- **When `dart_qjs` makes more sense:** If you are building a **pure Dart CLI or server tool**, or want a modern Dart Native Assets + `quickjs-ng` workflow without Flutter platform glue directories, `dart_qjs` is a clean direction. Just account for its build-time dependency on local Git + CMake (which can need extra setup in air-gapped or restricted CI) and note that it focuses more on porting classic `flutter_qjs` ergonomics than on multi-tenant soft resets or zero-copy/fused bridge optimizations.
- **When `flutter_qjs_next` pays off:** If you are shipping a **5-platform Flutter app** where JavaScript drives a real plugin/adapter layer, protocol parsers, frequent JS↔Dart host callbacks, large TypedArrays or structured payloads, or multi-tenant tasks that need clean context resets and explicit timeout/CPU/memory visibility.

### Known limitations of `flutter_qjs_next`

To save anyone from discovering these the hard way:

1. **No Flutter Web support:** It is a native `dart:ffi` plugin only.
2. **Recent SDK floor:** `v2.2.1` requires `Dart ^3.10.0` and `Flutter >= 3.44.0` (largely driven by adopting SwiftPM as the primary Apple build path). Older Flutter codebases cannot adopt it without upgrading.
3. **Do not run it with bare `dart run`:** Recent Dart SDKs can crash the compiler on standalone compilation of certain `Pointer.fromFunction` FFI callbacks. Run scripts and tests through `flutter test` or `flutter run`.
4. **QuickJS is still an interpreter with no JIT:** Even with Tier 1/2 VM fast paths in `2.2.x`, heavy pure-JS compute loops will not match JIT engines like V8 or JSC. Its strengths are tiny footprint, fast startup, and low FFI crossing overhead.
5. **Process-level C-heap diagnostics vary by OS:** `getResourceUsage()` and `getMemoryUsage()` work on all five platforms, whereas `readNativeHeapUsage()` in `diagnostics.dart` currently reports non-zero figures only on glibc ≥ 2.33 (desktop Linux), and `trimNativeHeap()` primarily takes effect on Linux and Android API 28+.
6. **Not an OS-level security sandbox:** `memoryLimit` caps a single QuickJS heap, not Dart heap or total process RSS. If you run genuinely adversarial code, an in-process VM is not enough—you need OS-level process isolation.

---

## 5. Quick Start with v2.2.1

Add the package in `pubspec.yaml` (or run `flutter pub add flutter_qjs_next`):

```yaml
dependencies:
  flutter_qjs_next: ^2.2.1
```

### 1. Same-thread runtime pool with soft resets

On `QuickJsRuntime`, direct `eval()` uses the single-FFI binary wire codec and handles structured objects and `Uint8List` payloads directly. For multi-tenant reuse, pair `JsRuntimePool` with `JsResetMode.soft`:

```dart
import 'package:flutter_qjs_next/diagnostics.dart';
import 'package:flutter_qjs_next/flutter_qjs_next.dart';

Future<void> runWithPool() async {
  final pool = JsRuntimePool(
    maxSize: 4,
    config: const JsRuntimePoolConfig(
      callTimeout: Duration(seconds: 3), // per-call wall-clock timeout
      memoryLimit: 32 * 1024 * 1024,     // 32 MiB QuickJS heap cap (default 64 MiB)
      resetMode: JsResetMode.soft,       // swap JSContext on release instead of rebuilding
    ),
  );

  try {
    final result = await pool.withRuntime((js) {
      // Since 2.1.0, direct eval() is generally faster than evalJson() on QuickJsRuntime.
      return js.eval('''
        const items = [1, 2, 3, 4].map(x => x * 10);
        ({ ok: true, items });
      ''');
    });
    print(result); // {ok: true, items: [10, 20, 30, 40]}

    // Optional process-level C heap inspection/trimming via diagnostics.dart
    final nativeHeap = readNativeHeapUsage();
    if (nativeHeap.isSupported) {
      print('C heap inUse=${nativeHeap.inUseBytes}, arena=${nativeHeap.arenaBytes}');
      trimNativeHeap();
    }
  } finally {
    pool.dispose();
  }
}
```

### 2. Off-UI execution with `JsIsolateRuntime`

For work that can take more than a few milliseconds—or when you need whole-run deadlines (`wallDeadline`) and cumulative JS budgets across `await`s (`executionBudget`)—run it in a background worker isolate:

```dart
import 'package:flutter_qjs_next/flutter_qjs_next.dart';

Future<void> runInBackgroundIsolate() async {
  final worker = JsIsolateRuntime(
    callTimeout: const Duration(seconds: 2),            // per-call timeout
    wallDeadline: const Duration(seconds: 5),           // whole-run wall deadline
    executionBudget: const Duration(milliseconds: 500), // cumulative active JS budget
    memoryLimit: 32 * 1024 * 1024,
    // Network stays off unless explicitly enabled with an allowUrl policy
    webApis: JsWebApis.standard(
      fetch: JsFetchOptions(allowUrl: (url) => url.host == 'api.example.com'),
    ),
    hostFunctions: {
      'sign': (String input) => 'sig_$input',
    },
  );

  try {
    // Cross-isolate hostFunctions return a Promise in JS; worker.eval awaits it.
    final signed = await worker.eval('sign("payload")');
    print(signed);

    // Across isolates, evalJson() sends one JSON string instead of cloning a Dart object graph.
    final payload = await worker.evalJson('({ ok: true, count: 42 })');
    print(payload);

    // O(1) non-blocking snapshot of QuickJS heap and worker OS thread CPU time
    final usage = worker.getResourceUsage();
    print('qjs malloc=${usage?.mallocBytes}, cpu=${usage?.cpuTime}');
  } on JsError catch (e) {
    print('JS error (${e.code}, ${e.interruptReason}): ${e.message}');
  } finally {
    await worker.dispose(grace: const Duration(seconds: 1));
  }
}
```

---

## Closing Notes

What started as an attempt to fix slow TypedArray transfers across FFI turned into a much broader lesson by `v2.2.1`: **microbenchmarks are only half the story; the other half is lifecycle hygiene, edge-case errors, cross-platform builds, and long-haul soak testing.** Tracking down the unlistened `ReceivePort` leak, MSVC bitfield and stack bugs, mutex-held `munmap` calls, and the real crossover between `eval()` and `evalJson()` is what finally made the package solid enough for me to rely on in my own apps.

The source code, raw 32-seed benchmark archives, soak RSS write-ups, and production checklist are all in the [NanCunChild/flutter_qjs_next](https://github.com/NanCunChild/flutter_qjs_next) repository if you want to inspect the numbers or test it against your own workload.
