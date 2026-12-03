---
title: GopherPurge Wiki
order: 1
---

# GopherPurge Wiki

欢迎使用 GopherPurge 官方文档。

GopherPurge 是一款**极简、绿色免安装**的 Windows 内存净化工具，基于 Go + Wails v2 与原生暗黑 Web UI 构建，面向大内存主机（如 32 GB）缓解工作集与 Standby 缓存长期偏高的问题。

版本：**v1.0.0**（已发布）

## 这是什么

一个窗口，三件事：

1. **看**——每秒刷新物理已用 / 可用 / 系统缓存（Standby / Cache）与占用率。
2. **清**——两种手动模式释放内存，一次给你完整明细。
3. **省**——单文件绿色免安装，双击即运行，无磁盘配置残留。

## 目录

| 页面 | 内容 |
| --- | --- |
| [快速开始](Getting-Started) | 下载、运行、第一次清理 |
| [功能详解](Features) | 双模式到底清了什么，逐条说明 |
| [常见问题](FAQ) | 数字为什么没降？会伤系统吗？要管理员吗？ |
| [故障排除](Troubleshooting) | UAC 被拦、窗口不显示、清理无反应 |
| [从源码构建](Build-From-Source) | 自己编译 .exe |

## 30 秒速览

```
下载 GopherPurge-v1.0.0-windows-amd64.exe
   → 双击运行（会弹 UAC，点是）
   → 看实时内存数字
   → 点「深度净化」释放
   → 读释放明细
```

就这么简单。详细操作见[快速开始](Getting-Started)。

## 它不是什么（请照实了解）

- **不是内存优化神器**。Windows 会把"空闲"内存用起来，这是正常行为，不是故障。GopherPurge 帮你把**已被占用的工作集与缓存**回收，不是为了把任务管理器数字刷低。
- **不提供自动清理**。工具刻意只做手动按需触发，且有 3 秒冷却——避免频繁触发页面文件交换导致卡顿。
- **不保证任务管理器数字明显下降**。轻度修剪后，Windows 会把部分页转入 Standby 缓存，"使用中"数值可能变化不明显。详见[常见问题](FAQ)。

## 相关

- [Release v1.0.0（含下载）](https://github.com/tiny999-web/GopherPurge/releases/tag/v1.0.0)
- [GitHub 仓库与源代码](https://github.com/tiny999-web/GopherPurge)
