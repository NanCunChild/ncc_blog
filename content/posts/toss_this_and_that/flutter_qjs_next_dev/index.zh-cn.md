---
title: "搓出dart新轮子——flutter_qjs_next的性能评测和应用评估"
date: 2026-12-17T13:57:17+08:00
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
description: "记录 flutter_qjs_next（v2.2.1）的实际使用感受、32-seed 基准与长时 soak 压测结果，以及和 flutter_js、flutter_qjs、dart_qjs 的横向取舍。"
---

之前在 Flutter 项目里需要嵌一个轻量的 JavaScript 运行时，用来跑一些动态脚本和扩展逻辑。当时把社区里能用的方案都翻了一遍，发现各有各的别扭：

- 塞一个隐藏 WebView，内存和冷启动开销都太重，后台还容易被系统回收；
- 用 `flutter_js`，Android 和桌面端是较老的 QuickJS，iOS/macOS 切到系统 JSC，两边引擎和语法表现不一致，也没有原生 ES Modules；
- 用老牌的 `flutter_qjs`（以及社区的 `flutter_qjs_es2023` 分支），FFI 绑定的路子其实很对胃口，但停更多年，不仅新版 Apple/Windows 工具链容易踩编译坑，一旦跨语言传大数组或二进制 Buffer，性能就会直接掉进坑里。

后来干脆基于 `flutter_qjs_es2023` 自己一路改了下来，也就是现在的 [`flutter_qjs_next`](https://github.com/NanCunChild/flutter_qjs_next)。折腾到最新的 **v2.2.1**，前前后后做过 API 重构、跨边界优化，也跑了不少微基准和长时 soak 压测。这篇文章尽量抛开“王婆卖瓜”的滤镜，按实际写业务和压测下来的体感，聊聊这几个版本到底改出了什么效果、踩过哪些坑，以及面对 `flutter_js`、`flutter_qjs`、`dart_qjs` 时应该怎么选。

---

## 一、用下来的真实感受：从 1.x 到 2.2.1 变化在哪

如果只说写业务代码时的直接体感，和早期 1.x 版本相比，2.x（目前到 `v2.2.1`）最明显的区别其实是**克制和收敛**。

### 1. API 干净了不少，但代价是 2.0 断了旧兼容

1.x 时期为了迁就从 `flutter_js` 或老 `flutter_qjs` 过来的习惯，包里留了十几个兼容入口、`JsEvalResult` 包装类、还有毫秒整数的 `timeout`。写久了自己都觉得绕。

到了 `2.0.0`，干脆做了一次彻底清理，把历史兼容层全砍掉了，只留下两个完全不重叠的公开入口：

- `package:flutter_qjs_next/flutter_qjs_next.dart`（28 个核心符号，不暴露任何 `dart:ffi` 类型）；
- `package:flutter_qjs_next/diagnostics.dart`（12 个诊断、原生堆统计和底层传输符号）。

调用方式也回归直觉：`createJsRuntime()` 创建实例，`js.eval(code)` 直接返回转换后的 Dart 值，JS 侧抛异常时 Dart 侧直接抛不可变的 `JsError`（带 `code`、`category`、`interruptReason`）。从 `2.0.0` 一路迭代到 `2.2.1`，这两套公共 API 保持了 100% 兼容，没再动过签名。当然，老项目从 1.x 升上来需要做一次迁移（仓库配了 `dart fix --apply` 规则和迁移文档）。

### 2. 五端统一到 QuickJS `2026-06-04`，少了跨端玄学

`flutter_qjs_next` 在 Android、iOS、macOS、Linux、Windows 五个原生平台跑的都是同一份内嵌 QuickJS（目前是 **`2026-06-04`** 版本，覆盖现代 ES2023+ 语法与近年的语言特性）。

对我来说最省心的地方在于：不用再写一套脚本后提心吊胆地分别测 Android QuickJS 和 iOS JSC 的边角差异。顺带一提，之前 Windows 端因为历史原因单独留过一份旧源码拷贝，升级引擎时差点炸掉；1.5.2 之后统一合并回 `cxx/` 一套源码构建，顺手修掉了 MSVC 下有符号 enum 位域导致全局变量崩溃，以及默认 1 MiB JS 栈把 Windows 线程栈打爆的问题（现在 Windows 默认 C 栈限制收紧到了 256 KiB，其余平台保持 1 MiB）。

### 3. Web APIs 和能力边界拆得比较清楚

引擎默认只挂 `core` 模块（定时器、`queueMicrotask`、`console`、`performance`、`structuredClone`、`atob`/`btoa`、`crypto` 随机数，大概占 320 KiB 堆）；`URL`、Streams、`crypto.subtle` 这些标准库（约 1 MiB）以及 `fetch` 都是按需开。

特别是 `fetch`，不显式传 `JsFetchOptions` 就完全不存在；开了也可以用 `allowUrl` 对首个 URL 和每一次重定向跳转做校验（在 `JsIsolateRuntime` 上同样生效）。这点在跑第三方插件或动态脚本时很实用——默认不给脚本直连网络的能力，需要什么就由 Dart 宿主显式注入。

不过这里也得泼盆冷水：**Web API 模块拆分只是功能拆分，不是安全沙箱**。不装某个模块只能省内存、少暴露接口，真正限制不可信脚本还得靠 `callTimeout`、`memoryLimit`（默认每个运行时 64 MiB）以及 `JsIsolateRuntime` 的 `wallDeadline` / `executionBudget`。

---

## 二、性能提升：不喊口号，直接看 v2.2.1 的实测数据

以前聊性能很容易只甩一句“提速上千倍”，但脱离测试条件和场景其实没太大参考价值。`flutter_qjs_next` 仓库里固定了一套 32 组随机种子的微基准测试（`BENCH_RUNS=32`），下面这组数据来自 `v2.2.1`（commit `795291b`）与原始 `flutter_qjs` 基线（commit `3261eb4`）在同一台机器上的对比。

**先交代测试前提**：

- 机器：Intel Core Ultra 7 155H（22 逻辑核心，x86_64），Arch Linux；
- 环境：Flutter `3.44.1` / Dart `3.12.1`，`flutter_tester`；
- 口径：`flutter_qjs` 基线只跑了 Debug 原生 `.so`，所以横向倍数严格按 **Debug 对 Debug** 算；同时列出 `v2.2.1` 在 **Release（`-O3`）原生 `.so`** 下的表现，以及同期测得的裸 `native memcpy` 耗时作为内存带宽天花板参照。
- **提醒**：这些都是单机微基准，适合看不同版本和路径之间的相对差距，不要直接拿来当线上 SLO。

| 测试场景（单位：`us/op`，越小越好） | 原版 `flutter_qjs` `3261eb4` (Debug) | `v2.2.1` Debug (mean / med) | `v2.2.1` Release `-O3` (mean / med) | Debug 同口径提速 |
| :--- | ---: | ---: | ---: | ---: |
| `eval('1+1')`（命中编译缓存） | 4.1 | 0.7 / 0.6 | 0.2 / 0.2 | 5.9× |
| `eval` 未缓存短表达式（每次编译+执行） | — | 4.0 / 3.8 | 1.1 / 1.0 | — |
| 缓存函数调用 `invoke (a,b)=>a+b` | 2.4 | 0.3 / 0.2 | 0.2 / 0.1 | 8.0× |
| 短字符串往返 `Dart → JS → Dart` | 3.2 | 0.5 / 0.4 | 0.3 / 0.2 | 6.4× |
| 小 Map 往返 `Dart → JS → Dart` | 21.1 | 6.1 / 5.3 | 3.4 / 2.4 | 3.5× |
| `eval` 大数组（直接转 Dart） | 3004.1 | 1301.2 / 1261.0 | 371.8 / 358.8 | 2.3× |
| `eval` 大对象（直接转 Dart） | 5934.5 | 913.1 / 885.1 | 372.7 / 355.3 | 6.5× |
| `Dart Float64List → JS`（10k 元素） | 1863.5 | 3.1 / 2.8 | 2.2 / 1.9 | 601× |
| `Dart Uint8List → JS`（16 MiB） | 16102.4 | 817.9 / 747.5 | 948.1 / 934.0 | 19.7× |
| `JS Uint8Array → Dart`（1 MiB） | 975550.7 | 145.0 / 116.6 | 132.6 / 104.5 | 6728× |
| `JS` 新建 `Uint8Array → Dart`（16 MiB） | — † | 1092.3 / 1034.5 | 1158.0 / 1241.7 | 零拷贝移交 + 池化 |
| 嵌套 `{data: Uint8Array} → Dart`（1 MiB） | — | 128.1 / 106.9 | 123.4 / 97.2 | 嵌套零拷贝移交 |
| 同期裸 `native memcpy`（1 MiB / 16 MiB） | — | 28.1 / 755.5 | 31.9 / 889.8 | 带宽参考线 |

> † 原版 `flutter_qjs` `3261eb4` 在 1 MiB JS→Dart 上单次就要将近 1 秒，16 MiB 的 32-seed 用例根本跑不完，因此基线里省略了该项。

看懂这些数字背后的原因，比单纯看倍数更有意义：

### 1. 二进制和 TypedArray 差距最夸张，本质是消除了逐元素 FFI 往返

老版 `flutter_qjs` 慢到 1 MiB 要花接近 1 秒，不是 QuickJS 慢，而是旧桥接把 TypedArray 当普通 JS 对象逐元素跨 FFI 搬运。

`v2.2.1` 这边把两个方向都做成了快路径：

- **Dart → JS**：`<= 2 KiB` 直接内联塞进单次 FFI 调用帧；`2 KiB ~ 16 MiB` 复用有界的原生缓冲池，减少反复 `malloc`/`mmap` 和缺页中断。16 MiB `Uint8List → JS` 的吞吐已经做到同期裸 `native memcpy` 的 90%~94%。
- **JS → Dart**：对于 `>= 16 KiB` 且由当前表达式独占（非共享、非 resizable、未被外部保留引用）的 `TypedArray` / `ArrayBuffer`——无论是顶层返回值还是嵌套在 `{ data: new Uint8Array(...) }` 里——直接把底层内存块所有权**零拷贝移交**给 Dart GC（0 字节拷贝），原 JS Buffer 同步 detach 保证语义隔离；如果是被 JS 保留引用的缓冲区，则走统一的两级原生外部缓冲池做批量 `memcpy`（`2.2.1` 还把 `free()`/`munmap` 挪到了锁外并加上 LRU 淘汰，同时把 QuickJS 自身大块分配与移交后的 `QJS_STEAL_LIBC` 块收进同一个有界池里回收，16 MiB 分配并回传的均值从 `2.2.0` 的 `1401 us` 降到了 `1158 us`）。

### 2. 一个挺反直觉的变化：同线程上直接 `eval()` 已经比 `evalJson()` 更快

早期用过 1.x 的人（包括我自己）往往有个惯性：要拿大对象、大数组就用 `evalJson()`，觉得走一次 `JSON.stringify` + `jsonDecode` 肯定比 FFI 逐层转换快。

但从 `2.1.0` 引入迭代式单次 FFI 二进制线缆编解码（`qjs_encode_wire`，支持 Latin-1/UTF-16 直接读取和延迟释放 `DartObject`）之后，情况反过来了。在 `v2.2.1` Release `.so` 下：

- 大数组：直接 `eval()` **371.8 us** vs `evalJson()` **1001.0 us**（`eval` 快约 **2.7×**）；
- 大对象：直接 `eval()` **372.7 us** vs `evalJson()` **635.4 us**（`eval` 快约 **1.7×**）。

所以现在经验法则要改一下：

- 在 **`QuickJsRuntime`**（同线程）上，大对象、大数组直接用 `eval()` 就好；
- `evalJson()` / `evalJsonBatch()` 现在的价值主要在 **`JsIsolateRuntime`** 上——把结果在 worker 里序列化成单条 JSON 字符串再跨 Isolate 传输，避免 Dart Isolate 间递归拷贝复杂对象图，或者一次打包求值多个小表达式。

### 3. v2.2.0 / v2.2.1 补上的最后几块高频短板

跨边界大块数据打通之后，实际业务里真正磨人的其实是高频小回调、Promise 队列和 JS 热循环。最近两个版本基本都在抠这些地方（以下为同机 Release `-O3` 控制变量 A/B，取 7 次中位数）：

- **JS → Dart 宿主回调融合封送（2.2.1）**：把基础类型、字符串、对象参数预分类，普通对象直接在 C 侧走线缆编码，基础返回值用 `HostRet` 跳过每次 `new JSValue` 堆分配。对比 `2.2.0`，2 个 int 参数调用 ×1000 从 `465.85` 降到 `198.88 us`（**2.34×**，单次中位数约 `0.21 us`），传对象 ×200 提速 **1.94×**，字符串回显 ×500 提速 **1.97×**。
- **批量微任务与 `dispatch()` 唤醒合并（2.2.1）**：`executePendingJobs()` 改成单次 FFI 批量排空（1000 个 Promise job 在 Release 下中位数 `459.9 us`）；开启 `dispatch()` 事件循环后对唤醒消息做合并，活跃 `dispatch()` 下小 `eval` 快了 **4.79×**（`0.91 → 0.19 us`），连续 2 万次 `eval` 后的排空耗时从 `49 ms` 掉到 `0.14 ms`。
- **原生 `TextEncoder`/`TextDecoder` SWAR 加速（2.2.1）**：4 KiB 纯 ASCII 编解码在 Release 下分别是 `0.5 us` / `0.9 us`（约 `8.5 / 4.4 GiB/s`）。
- **QuickJS VM 快路径（2.2.0+）**：在独立头文件 `cxx/quickjs/qjs_opt_vm.h` 里做了一层可开关的 Tier 1 + Tier 2 VM 优化（内联 TypedArray 访问、16 槽编译缓存 + 4-lane 64 位哈希、常见内置方法/字典自增直达路径，不改字节码和 GC 结构，方便跟进上游 QuickJS）。纯 C `-O3` 实测热循环能再提 **1.14× ~ 1.46×**。

---

## 三、长时 Soak 压测的教训：微基准好看，不代表跑一天不炸

做嵌入式引擎最怕的不是单次调用慢两微秒，而是开着池子连跑几个小时、一天之后进程 RSS 莫名其妙涨到 OOM。

在跑多轮高并发长时 soak（32 并发 worker、32 实例池）的过程中，进程 RSS 确实出现过线性上涨。一开始看 QuickJS 自己的 `mallocSize` 一动不动、原生桥接 `allocCalls == freeCalls`，我还以为是 glibc 内存碎片或者系统不还页。

后来干脆把 `readNativeHeapUsage()`（Linux glibc 下读 `mallinfo2`）和 `trimNativeHeap()` 加进了 `diagnostics.dart`，把**进程 RSS、C 原生堆、QuickJS 堆**三条曲线放在一张图里对照，结果抓出两个完全意想不到的真相：

1. **非网络负载的线性涨内存，竟然漏在 Dart 侧的 `ReceivePort` 里**
   定位到早期 `jsCall` 每次进 JS 都会往运行时的事件循环 `ReceivePort` 发一条 `#call` 唤醒消息，但池化引擎根本没启动 `dispatch()` 去读它。结果这个没人听的端口把每条消息都攒成了 Dart 堆里的 `_DelayedData`——120 秒堆快照里就积了 41 万多条。
   加上守卫（并在 2.0 改成 `ReceivePort` 惰性创建、2.2.1 又做了唤醒合并）之后，同样的 1 小时全混合负载压测（32 池 / 32 worker），预热 5 分钟后 RSS 就稳在 **203–211 MB** 的窄带里不再往上爬了（之前同样 1 小时能涨到 947 MB），还顺手把高频 `invoke` 的耗时压低了一大截。

2. **`web_fetch` 压测里的 RSS 上涨，锅在 `dart:io` 的 `abort()`**
   当 `nativeHeap` 曲线显示 C 堆稳在 40 MB 以内（实际在用仅 5 MB），而进程 RSS 已经冲到近 700 MB 时，就确定问题不在 QuickJS 也不在 C 分配器。逐个拆分操作做单点压测，最后把范围锁死在 `fetchAbort`；紧接着写了个**完全不含 QuickJS** 的纯 `dart:io` 对照测试：正常读完、取消订阅响应流，RSS 都稳在 200 MB 出头，但只要频繁调用 `HttpClientRequest.abort()`，3 万次请求就能把进程 RSS 拉到 1.2 GB。
   这是目前对应 Dart SDK 下 `dart:io` 自身的行为，库里没法替它回收，所以我们只在文档里老老实实标明：**业务上能通过取消 `response.body` 结束的请求，尽量别高频触发 `AbortController.abort()`**。

3. **关于池化重置策略的一个反常识结论**
   不少人直觉上觉得“多租户每次用完 `hardReset()` 重建引擎，内存肯定更干净”。实际压测下来完全不是这么回事：`hardReset` 会让 `no_typed_array` 场景吞吐掉将近 19%，但最终进程 RSS 并没有更低。
   现在的经验很明确：
   - 单租户/同类任务直接热复用（`JsResetMode.none`）；
   - 多租户需要隔离 `globalThis`、定时器和通道时，优先用 **`JsResetMode.soft`**（`softReset()` 只替换 `JSContext` 清干净上下文，保留底层 `JSRuntime`）；
   - 只有在极端异常恢复时才用 `hardReset()`。

---

## 四、横向对比：`flutter_qjs_next`、`flutter_js`、`flutter_qjs`、`dart_qjs` 怎么选

目前 Flutter / Dart 生态里做内嵌 JS，绕不开这四个名字。平心而论，它们各自解决的问题和历史包袱不同，没有谁能通吃所有场景：

| 对比项 | `flutter_qjs_next` (`v2.2.1`) | `flutter_js` (`0.8.x`) | 原版 `flutter_qjs` | `dart_qjs` (`1.x`) |
| :--- | :--- | :--- | :--- | :--- |
| **底层引擎** | 五端统一 QuickJS (`2026-06-04`) | Android/桌面 QuickJS + iOS/macOS 系统 JSC | 旧版 QuickJS（分支停更较久） | 统一 `quickjs-ng` |
| **构建方式** | 标准 Flutter FFI 插件（iOS/macOS 主推 SwiftPM，保留 CocoaPods） | 传统 Flutter 插件（预编译库 / 系统 JSC） | 传统 Flutter 插件 | Dart Native Assets + `native_toolchain_cmake` 构建期拉取编译 |
| **纯 Dart (非 Flutter)** | 不适合（依赖 Flutter 插件与测试加载链路） | 依赖 Flutter 插件 | 依赖 Flutter 插件 | **支持**（Native Assets 原生优势） |
| **跨边界数据与大 Buffer** | 单次 FFI 二进制线缆编解码 + 顶层/嵌套 TypedArray 零拷贝移交 + 缓冲池 | 以字符串求值和 `sendMessage` JSON 通道为主 | 早期 FFI 逐元素映射，大块传输瓶颈大 | 延续经典 `flutter_qjs` FFI 映射 |
| **ES Modules** | 支持，提供 `JsModuleBundle` 预编译字节码打包 | 不支持 | 基础 `moduleHandler` | 基础 `moduleHandler` |
| **Web APIs / 网络** | 按需模块，`fetch` 默认关闭且支持 `allowUrl` 策略，无 XHR | 内置 XHR / `fetch` polyfill | 无内置 Web APIs | 内置基于 `dart:io` 的 `fetch` |
| **多租户与资源管控** | `JsRuntimePool` + `softReset()`、`callTimeout` / `wallDeadline` / `executionBudget`、`getResourceUsage()` | 整实例 `dispose()` 重建 | 整实例 `close()` 重建 | 整实例 `close()` 重建，基础 `memoryLimit` |

如果让我按项目需求客观推荐：

- **什么时候选 `flutter_js` 更省事？**
  如果你的需求只是偶尔跑几段简单脚本、已有依赖 XHR 的老代码，或者特别在意 iOS 包体积（利用系统自带 JSC 不额外打一份引擎进包），`flutter_js`（目前 0.8.x 也在维护 16 KB 页对齐等适配）依然够用、上手门槛低。缺点是双引擎差异会在复杂脚本上逐渐暴露，且没有原生 ES Modules。
- **什么时候选 `dart_qjs` 更合适？**
  如果你写的是**纯 Dart CLI / 服务端工具**，或者希望彻底摆脱传统 Flutter 插件各平台胶水目录、拥抱 Dart Native Assets + `quickjs-ng` 生态，`dart_qjs` 的架构方向非常现代。需要评估的代价是：它在构建期依赖本机 Git + CMake 现拉现编，在离线环境或受限企业 CI 里需要提前处理工具链与源码缓存；另外它目前更偏经典 API 移植，没有做多租户软重置、零拷贝 TypedArray 和融合宿主回调这类深水区优化。
- **什么时候选 `flutter_qjs_next`？**
  当你在做 **Flutter 五端原生应用**，并且 JS 不只是“偶尔算个公式”，而是承载插件生态、动态协议解析、频繁 JS↔Dart 双向回调、大块 TypedArray / 结构化数据交换，或者需要多租户上下文隔离与较细粒度的超时/预算/内存观测时，这一套优化的收益才会真正体现出来。

### 顺便把 `flutter_qjs_next` 自己的局限摊开说

为了避免读者踩完坑来骂我，这几点局限必须提前写清楚：

1. **不支持 Flutter Web**：底层是 `dart:ffi` 原生动态库，Web 端跑不了。
2. **SDK 版本门槛不低**：`v2.2.1` 要求 `Dart ^3.10.0`、`Flutter >= 3.44.0`（主要为了对齐 Apple SwiftPM 主路线；老版本 Flutter 项目暂时接不进来）。
3. **不要用裸 `dart run` 执行**：新版 Dart 编译器在独立编译某些 `Pointer.fromFunction` FFI 回调模式时会直接崩溃，本地跑脚本或测试统一走 `flutter test` / `flutter run`。
4. **QuickJS 依然是纯解释器，没有 JIT**：哪怕 `2.2.x` 加了 Tier 1/2 VM 快路径，如果你要在端侧跑重度纯 JS 数值计算，算力还是比不过带 JIT 的 V8/JSC。它的强项是冷启动极快、体积和内存占用极小、跨 FFI 边界几乎不拖后腿。
5. **进程级诊断有平台差异**：`JsResourceUsage` / `JsMemoryUsage` 五端都有，但 `diagnostics.dart` 里的 `readNativeHeapUsage()` 目前只在 glibc ≥ 2.33（桌面 Linux）上返回非零统计，`trimNativeHeap()` 也主要在 Linux 和 Android API 28+ 生效。
6. **不是操作系统级安全沙箱**：`memoryLimit` 只管单个 QuickJS 运行时堆，管不住 Dart 堆或进程总 RSS；如果面对的是强对抗的恶意脚本，进程内引擎是不够的，还是得上独立子进程或 OS 隔离策略。

---

## 五、v2.2.1 快速上手示例

在 `pubspec.yaml` 中添加最新版本依赖（或者直接 `flutter pub add flutter_qjs_next`）：

```yaml
dependencies:
  flutter_qjs_next: ^2.2.1
```

### 1. 同线程引擎与多租户引擎池

同线程场景下，`QuickJsRuntime` 的 `eval()` 已经走了单次 FFI 二进制线缆编解码，直接传取结构化数据或 `Uint8List` 就够快；多租户轮流执行时配合 `JsRuntimePool` 和 `JsResetMode.soft` 即可：

```dart
import 'package:flutter_qjs_next/diagnostics.dart';
import 'package:flutter_qjs_next/flutter_qjs_next.dart';

Future<void> runWithPool() async {
  final pool = JsRuntimePool(
    maxSize: 4,
    config: const JsRuntimePoolConfig(
      callTimeout: Duration(seconds: 3), // 单次调用挂钟超时
      memoryLimit: 32 * 1024 * 1024,     // 单个 QuickJS 堆上限 32 MiB（默认 64 MiB）
      resetMode: JsResetMode.soft,       // 归还时仅替换 JSContext，不重建整个引擎
    ),
  );

  try {
    final result = await pool.withRuntime((js) {
      // 2.1.0+ 起，同线程上大对象/大数组直接 eval() 通常比 evalJson() 更快
      return js.eval('''
        const items = [1, 2, 3, 4].map(x => x * 10);
        ({ ok: true, items });
      ''');
    });
    print(result); // {ok: true, items: [10, 20, 30, 40]}

    // 需要排查进程 C 堆水位时，通过 diagnostics.dart 入口按需观测与整理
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

### 2. 后台 Isolate 隔离执行（不卡 UI 线程）

如果有耗时超过几毫秒的解析任务，或者需要跨 `await` 的整段超时与累计 CPU 预算控制，直接放进 `JsIsolateRuntime`：

```dart
import 'package:flutter_qjs_next/flutter_qjs_next.dart';

Future<void> runInBackgroundIsolate() async {
  final worker = JsIsolateRuntime(
    callTimeout: const Duration(seconds: 2),            // 单次引擎调用超时
    wallDeadline: const Duration(seconds: 5),           // 整次运行挂钟截止时间
    executionBudget: const Duration(milliseconds: 500), // 跨 await 累计 JS 执行预算
    memoryLimit: 32 * 1024 * 1024,
    // 按需开启标准 Web APIs 与受控 fetch，默认网络是关闭的
    webApis: JsWebApis.standard(
      fetch: JsFetchOptions(allowUrl: (url) => url.host == 'api.example.com'),
    ),
    hostFunctions: {
      'sign': (String input) => 'sig_$input',
    },
  );

  try {
    // 跨 Isolate 注册的 hostFunctions 在 JS 侧返回 Promise，worker.eval 会等待其完成
    final signed = await worker.eval('sign("payload")');
    print(signed);

    // 跨 Isolate 传大段纯 JSON 数据时，evalJson() 只跨边界传一条字符串，开销更低
    final payload = await worker.evalJson('({ ok: true, count: 42 })');
    print(payload);

    // O(1) 非阻塞读取当前容器的内存与线程 CPU 统计（即使 worker 正在忙也能读）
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

## 小结

从最初只是想解决老包跨 FFI 搬大数组太慢的问题，一路写到 `v2.2.1`，最大的体会反而是：**性能跑分只是半场，另一半全在生命周期、边界异常、跨平台构建和长时压测里**。把 `ReceivePort` 泄漏、MSVC 位域和栈溢出、锁内 `munmap`、`eval()` 与 `evalJson()` 的实际开销对比这些细节一个个抠出来之后，整个包才算真正达到我自己敢放心放进主项目里长期跑的状态。

源码、完整的 32-seed 基准日志、soak 压测分析以及生产检查清单都放在 GitHub 仓库 [NanCunChild/flutter_qjs_next](https://github.com/NanCunChild/flutter_qjs_next) 里，如果刚好也在给 Flutter 选嵌入式 JS 方案，可以按自己的平台约束和负载形态对照着评估。
