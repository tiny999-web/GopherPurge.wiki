---
title: Home
order: 1
---

# GopherPurge Wiki

> 版本 v1.0.0 ｜ 适用 Windows 10 / 11 ｜ 文档日期 2026-12-03
> 所有技术描述均基于 `tiny999-web/GopherPurge` 真实源码整理，不描述未经代码证实的行为。

## 这是什么

GopherPurge 是一款极简、绿色免安装的 Windows 内存净化工具，基于 **Go + Wails v2** 与原生暗黑 Web UI，面向大内存主机缓解工作集与 Standby 缓存长期居高不下的问题。

- 每秒刷新物理已用 / 可用 / 系统缓存 / 占用率
- 双模式手动释放（默认深度净化）
- 释放明细反馈
- 原生暗黑极简小窗 388×624，置顶 + 3 秒冷却
- 内嵌 UAC + 高 DPI，双击即具备完整清理权限

## 这不是什么（重要，不虚标）

- **不是"一键提速 X%"工具**：轻度修剪后任务管理器数字可能不明显下降（详见 FAQ Q1）
- **不是自动化工具**：仅手动触发 + 3 秒冷却，刻意不提供高频自动清理
- **不是"越清越好"**：请勿在游戏 / 录制 / 渲染期间点击释放

## 快速入口

- [Getting Started](Getting-Started)
- [技术原理与内存监控](Architecture)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Build From Source](Build-From-Source)

> 完整技术文档（含附录 A–F）见仓库 [docs/WIKI.md](https://github.com/tiny999-web/GopherPurge/blob/main/docs/WIKI.md)

## 下载

v1.0.0 Windows x64：[GopherPurge-v1.0.0-windows-amd64.exe](https://github.com/tiny999-web/GopherPurge/releases/download/v1.0.0/GopherPurge-v1.0.0-windows-amd64.exe)（约 8.6 MB）

> UAC 已内嵌，双击即可运行。
