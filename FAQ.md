---
title: FAQ
order: 5
---

## 9. FAQ 与已知行为

### Q1：点了「轻度修剪」，任务管理器"使用中"数字几乎没变？

**这是预期行为，不是 bug。** Windows 在进程工作集被修剪后，会把部分内存页转入 **Standby（备用）缓存**。因此轻度修剪模式下任务管理器的"使用中"数值下降可能不明显，但界面上的工作集修剪量与系统缓存变化会如实反映。如需彻底回收备用缓存，请使用默认的「深度净化」。

### Q2：「深度净化」会强制刷盘、造成磁盘卡顿吗？

不会。实现**刻意跳过** `MemoryFlushModifiedList`（强制刷盘），只做 Standby 列表回收与文件缓存修剪，在显著回收内存的同时尽量避免磁盘 I/O 尖峰。

### Q3：为什么没有"自动定时清理"？

**刻意不提供。** 高频自动清理会让系统反复触发页面文件交换，反而导致卡顿。工具设计为**仅手动按需触发**，并内置 3 秒冷却（前端冷却条 + 后端 `TryLock` 双保险）。

### Q4：清理期间界面会不会卡死？

不会。`collectExcludedPIDs` 会把自身 PID 与其全部后代（含 `msedgewebview2` 宿主/渲染子进程）加入排除集，永不修剪，界面在清理期间保持流畅。

### Q5：未开启管理员权限时能用吗？

监控功能仍可用（特权启用失败被优雅忽略），但 Standby 列表回收、部分工作集修剪会降级，结果中会在 `Warnings` 里说明"需要管理员权限"。推荐直接双击带 UAC 的 `.exe` 运行以获得完整能力。

### Q6：`CachedBytes` 有时和任务管理器的"缓存"不一致？

正常。本工具的缓存口径优先取 **Standby 列表页数合计**（`CacheSource = "standby"`），这是比任务管理器"缓存"更贴近"可快速回收"的口径；`NtQuerySystemInformation` 不可用时才回退到 `K32GetPerformanceInfo` 的 `SystemCache`（此时 `CacheSource = "system_cache"`）。界面标注了来源，便于区分。

---


---

## 10. 设计取舍与后续版本

### 10.1 明确的取舍

| 取舍 | 理由 |
|---|---|
| 手动触发，不做高频自动清理 | 避免频繁页面文件交换导致系统卡顿 |
| 不强制刷盘 | 避免磁盘 I/O 尖峰，牺牲少量"脏页"回收换取流畅度 |
| 缓存口径优先取 Standby | 更贴近真实可回收量，且如实标注来源 |
| 自身与 WebView2 子树永不修剪 | 保证清理期间界面不卡死 |
| 特权缺失优雅降级而非报错 | 监控功能始终可用，清理能力按需降级 |
| 前端零构建依赖 | 保持项目极简、构建链路短 |

### 10.2 v1.0.1 计划

- **发布页 README 补充**：在 Release 页 README 中追加 Wiki 链接与更完整的下载说明（当前 Release README 已包含功能特性与构建说明，v1.0.1 将补充本文档入口）。
- **CI 自动化**：在 GitHub Actions 中添加 Windows 构建与 `go test ./...` 校验，减少手工发布环节。
- **缓存口径可视化**：在 UI 中显式展示 `CacheSource`，让用户清楚当前数据来自 Standby 还是 SystemCache。
- **释放前/后对比图**：在界面中加入更直观的内存变化可视化。

### 10.3 文档与代码的对应关系

本文档每一条技术描述均来自以下源码位置，便于交叉核对：

| 文档章节 | 源码位置 |
|---|---|
| 系统架构 | `main.go`、`app.go` |
| 内存监控 | `memory_windows.go` → `GetMemoryInfo`、`queryCachedBytes` |
| 释放流程 | `memory_windows.go` → `Release`、`trimAllProcessWorkingSets`、`purgeStandbyList` |
| 进程排除 | `types.go` → `collectExcludedPIDs`；`memory_test.go` |
| 权限模型 | `memory_windows.go` → `InitPrivileges`、`IsAdmin` |
| UAC / DPI | `build/windows/wails.exe.manifest` |
| 版本元数据 | `build/windows/info.json` |

---

