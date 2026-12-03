---
title: Architecture
order: 3
---

## 2. 系统架构

GopherPurge 采用 Wails v2 标准的**前后端分离 + 绑定**结构：

```text
┌─────────────────────────────────────────────┐
│              WebView2 渲染层                   │
│  index.html / styles.css / app.js（原生 JS）   │
│  ┌───────────────┐   ┌──────────────────┐    │
│  │  内存仪表盘     │◄──┤ memory:update     │    │
│  │  释放按钮      │───►│ 事件流（1s 推送）  │    │
│  │  置顶 / 最小化 │   └──────────────────┘    │
│  └───────────────┘                            │
│              ↑ 绑定调用                        │
├──────────────────────────────────────────────┤
│            Go 后端（app.go / App）             │
│  GetMemoryInfo / ReleaseMemory /             │
│  ToggleAlwaysOnTop / MinimizeWindow /        │
│  CloseApp                                    │
│  startMemoryTicker（1s ticker 事件推送）       │
├──────────────────────────────────────────────┤
│      internal/memory（Windows 底层实现）        │
│  GlobalMemoryStatusEx / K32GetPerformanceInfo│
│  NtQuerySystemInformation / K32EmptyWorking │
│  Set / MemoryPurgeStandbyList /              │
│  SetSystemFileCacheSize                      │
├──────────────────────────────────────────────┤
│            Windows 内核 / 内存管理器           │
└─────────────────────────────────────────────┘
```

### 数据流

- **监控**：`app.startMemoryTicker()` 启动一个 `1 * time.Second` 的 ticker 协程，循环调用 `memory.GetMemoryInfo()`，成功后通过 `runtime.EventsEmit(ctx, "memory:update", info)` 推给前端；失败则 `continue`（静默跳过，不中断推送）。
- **释放**：前端调用绑定的 `ReleaseMemory(mode)`，后端加锁、归一化模式、执行清理、再用 `memory:update` 事件把释放后的最新状态推回前端，同时返回 `ReleaseResult` 作为绑定返回值。
- **窗口控制**：`ToggleAlwaysOnTop` / `MinimizeWindow` / `CloseApp` 分别映射到 `runtime.WindowSetAlwaysOnTop` / `WindowMinimise` / `Quit`。

---


---

## 3. 模块详解

### 3.1 `main.go` — 入口与窗口配置

- `//go:embed all:frontend/dist`：把前端产物编译期内嵌进二进制，因此最终产物是单文件、无运行时资源依赖。
- 窗口参数：`Width: 388`、`Height: 624`、`DisableResize: true`、`Frameless: true`。
- 背景色 `RGBA{11, 15, 23, 255}`（深近黑），与暗黑 UI 一致。
- Windows 选项：`WebviewIsTransparent: false`、`WindowIsTranslucent: false`、`DisableWindowIcon: false`、`Theme: windows.Dark`。
- `Bind: []interface{}{app}` 把整个 `App` 暴露给前端。

### 3.2 `app.go` — 后端绑定方法

`App` 结构体持有的状态：

| 字段 | 用途 |
|---|---|
| `ctx context.Context` | Wails 生命周期上下文 |
| `releaseMu sync.Mutex` | 释放操作的并发保护（用 `TryLock`，避免重复点击） |
| `pinMu sync.Mutex` | 置顶状态切换的互斥 |
| `alwaysOnTop bool` | 当前置顶状态 |
| `stopOnce sync.Once` + `stopCh chan struct{}` | 优雅停止 ticker 协程 |

关键方法：

- `startup(ctx)`：保存 ctx、调用 `memory.InitPrivileges()`、启动内存推送协程。
- `shutdown(_)`：用 `sync.Once` 关闭 `stopCh`，保证 ticker 协程干净退出。
- `ReleaseMemory(mode)`：`TryLock` 失败直接返回错误 `"正在清理中，请稍候"` —— 这是后端层的**防连点**第一道闸（前端另有 3 秒冷却条）。
- `NormalizeMode` 之后调用 `memory.Release`，成功则推送 `memory:update`。

### 3.3 `internal/memory/types.go` — 数据结构

- `CleanMode`：`ModeLight = "light"`、`ModeDeep = "deep"`。
- `Info`：`TotalBytes`、`UsedBytes`、`AvailableBytes`、`CachedBytes`、`CacheSource`、`UsedPercent`、`IsAdmin`、`Timestamp`。
  - `CacheSource` 取值：`"standby"`（`NtQuerySystemInformation` 成功）或 `"system_cache"`（回退到 `K32GetPerformanceInfo` 的 `SystemCache`）。
- `ReleaseResult`：模式、物理释放量、缓存释放量、工作集修剪量、已处理/跳过进程数、`StandbyPurged`、`FileCacheFlushed`、`DurationMs`、`Before`/`After` 快照、`CompletedAt`、`Warnings`。
- `NormalizeMode(raw)`：**默认回退到 deep** —— 空串、非法值都按深度净化处理。
- `collectExcludedPIDs(selfPID, parentByPID)`：构造永不修剪的 PID 集合（见 [6.3 进程排除逻辑](#63-进程排除逻辑)）。
- `safeSub(a, b)`：无符号安全减法，`a > b` 才减，否则返回 0 —— 避免 `uint64` 下溢产生巨大假数值。---


---

## 4. 内存模型与监控原理

`GetMemoryInfo()` 一次调用聚合三类数据源，优先级与回退关系如下：

### 4.1 物理内存：`GlobalMemoryStatusEx`

- 结构体 `memoryStatusEx`：`TotalPhys`、`AvailPhys` 等字段。
- 计算：
  - `UsedBytes = safeSub(TotalPhys, AvailPhys)`
  - `UsedPercent = round(UsedBytes * 100 / TotalPhys * 10) / 10`，保留 1 位小数。
- 调用返回 0 时直接报错，`GlobalMemoryStatusEx failed: %w`。

### 4.2 缓存字节数：`NtQuerySystemInformation` 优先，`K32GetPerformanceInfo` 回退

`queryCachedBytes()` 的逻辑：

1. 页大小默认 `4096`；先用 `K32GetPerformanceInfo` 取真实 `PageSize` 与 `SystemCache`，得到回退值 `fallbackCache = SystemCache * pageSize`。
2. 再用 `NtQuerySystemInformation(SystemMemoryListInformation)`，其中：
   ```go
   systemMemoryListInformation = 80
   ```
   成功（`int32(status) >= 0`）时，把 `memList.PageCountByPriority`（8 个优先级桶）求和得到 `standbyPages`，返回 `standbyPages * pageSize`，标记来源为 `"standby"`。
3. 失败则返回回退值，标记 `"system_cache"`。

> **为什么两者不同**：`SystemCache` 是系统文件缓存总量；`PageCountByPriority` 求和是 **Standby（备用）列表**页数的合计。前者偏宽，后者更贴近"可被快速回收的干净备用页"。界面如实标注来源，不混为一谈。

### 4.3 管理员状态

`IsAdmin()` 用 `windows.GetCurrentProcessToken().IsElevated()` 判断，随 `Info` 一起推送，前端可据此提示权限情况。

---


---

## 5. 释放流程深入

`Release(mode)` 的完整时序：

```text
1. InitPrivileges()
2. before = GetMemoryInfo()          # 释放前快照
3. trimAllProcessWorkingSets()       # 两种模式都执行
4. if mode == deep:
      purgeStandbyList()            # Standby 列表回收
      flushSystemFileCache()        # 系统文件缓存修剪
5. time.Sleep(120ms)                # 给内存管理器一个计数器沉降窗口
6. after = GetMemoryInfo()          # 释放后快照
7. 汇总差值、耗时，返回 ReleaseResult
```

### 5.1 工作集修剪 `trimAllProcessWorkingSets()`

- 用 `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)` 快照进程表，`Process32First` / `Process32Next` 遍历，同时收集 `parentByPID` 与全部 `pids`（供进程树排除用）。
- 打开句柄的**权限两级降级**策略：
  ```go
  desiredAccess  = PROCESS_QUERY_INFORMATION | PROCESS_SET_QUOTA
  fallbackAccess = PROCESS_QUERY_LIMITED_INFORMATION | PROCESS_SET_QUOTA
  ```
  首选权限打不开就降级再试；仍打不开则该进程 `skipped++`。
- 修剪调用：`procEmptyWorkingSet.Call(handle)`，即 `K32EmptyWorkingSet`。失败则 `skipped++`。
- 量差统计：修剪前后各调一次 `readWorkingSet`（`K32GetProcessMemoryInfo` 取 `WorkingSetSize`），`trimmedBytes += safeSub(beforeWS, afterWS)`。
- 每个句柄用完即 `CloseHandle`。
- 进程枚举本身出错时，结果里追加 `Warnings`（`"进程枚举部分异常: %v"`），不整体失败。

### 5.2 Standby 列表回收 `purgeStandbyList()`

- 先 `enablePrivilege(SeProfileSingleProcessPrivilege)`。
- 核心调用：
  ```go
  memoryPurgeStandbyList uint32 = 4
  NtSetSystemInformation(systemMemoryListInformation, &cmd, sizeof(cmd))
  ```
- 失败（`int32(status) < 0`）时返回带 NTSTATUS 的错误，上层把 warning 写成 `"清理 Standby 缓存需要管理员权限"`，并**不会**置 `StandbyPurged = true`。

### 5.3 系统文件缓存修剪 `flushSystemFileCache()`

- 调用 `SetSystemFileCacheSize`。**刻意不使用 `MemoryFlushModifiedList`（强制刷盘）** —— 在显著回收缓存的同时尽量避免磁盘 I/O 尖峰，这是本工具一个明确的取舍。

### 5.4 结果量化的口径

- `PhysicalFreedBytes = safeSub(after.AvailableBytes, before.AvailableBytes)`
- `CacheFreedBytes   = safeSub(before.CachedBytes, after.CachedBytes)`
- `WorkingSetTrimmedBytes`：各进程修剪前后差值之和
- `DurationMs`：整段耗时
- `Warnings` 只在发生降级/失败时出现（`omitempty`）

> **120ms 沉降**：第 5 步的 `time.Sleep(120 * time.Millisecond)` 是刻意的——Windows 内存管理器更新计数器需要时间，立即读数会低估效果。

---


---

## 6. 权限与安全模型

### 6.1 特权启用 `InitPrivileges()`

```go
SeDebugPrivilege
SeProfileSingleProcessPrivilege
SeIncreaseQuotaPrivilege
```

用 `sync.Once` 保证只启用一次。**缺失的特权被优雅忽略**（`_ = enablePrivilege(...)`），因此即便在非提权环境运行，监控功能依然可用，只是清理能力降级——这是"功能可用 > 硬报错"的设计。

### 6.2 惰性加载

所有 DLL 与函数指针都通过 `LazySystemDLL` / `NewProc` 延迟绑定：`kernel32.dll`、`ntdll.dll`。避免启动期硬依赖、也便于按需解析。

### 6.3 进程排除逻辑 `collectExcludedPIDs`

永不修剪的 PID 集合：

- **内核伪进程**：`0`（System Idle Process）、`4`（System）
- **自身**：`selfPID`
- **自身的全部后代**：通过 `parentByPID` 建父子图，BFS 收集 `selfPID` 的子、孙……——这覆盖 Wails 自带的 `msedgewebview2` 宿主与渲染子进程。修剪掉它们会直接打断界面渲染，导致"清理时界面卡死"。

边界处理：

- 遍历父子图时跳过 `pid == 0 || pid == ppid` 的自指边（测试用例 `500: 500` 即此场景），避免死循环。
- 已排除的节点不再重复入队。

单元测试 `memory_test.go` 断言：`{0,4,100,200,300}` 必须被排除，`{400,500}` 不得被排除。

### 6.4 UAC 清单 `build/windows/wails.exe.manifest`

- `<requestedExecutionLevel level="requireAdministrator" uiAccess="false"/>` —— 双击即弹 UAC，无需用户自行"以管理员身份运行"。
- 兼容声明覆盖 Win7 / 8 / 8.1 / 10 / 11。
- 高 DPI：`dpiAware = true/pm`、`dpiAwareness = permonitorv2,permonitor` —— 多显示器不同缩放比例下不糊。
- 依赖 `Microsoft.Windows.Common-Controls 6.0.0.0`。

### 6.5 版本元数据 `build/windows/info.json`

`file_version = 1.0.0.0`、`ProductName = GopherPurge`、`FileDescription = "GopherPurge - Windows 内存净化工具"`、`LegalCopyright = "Copyright © 2026 GopherPurge"`。任务管理器 / 文件属性里显示的就是这份元数据。---

