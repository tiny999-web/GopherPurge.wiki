---
title: Troubleshooting
order: 6
---

# 故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| 启动后立刻闪退 | UAC 被拒绝 / AV 误报 | 右键"以管理员身份运行"；临时关 AV |
| 界面数字不刷新 | WebView2 缺失 | 安装 [WebView2 运行时](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) |
| 释放按钮 3 秒才可点 | 正常冷却 | 等待 3 秒 |
| 释放后"已处理"数偏少 | 部分进程句柄打开失败 | 正常，计入 skipped；不影响结果 |
| 缓存释放为 0 | 系统当前 Standby 为空 / 无脏页 | 正常，说明缓存本身很干净 |
| `IsAdmin: false` 标注 | 未以管理员运行 | 右键以管理员身份运行 |
| 任务管理器数字不降 | 轻度修剪口径 | 改用深度净化 |
| 录制 / 游戏中卡顿 | 清理冻结了后台 | 停止清理，等录制/游戏结束再操作 |
| 高 DPI 下界面模糊 | PerMonitorV2 未生效 | 确认 Windows 缩放 150%+ 且 manifest 完整 |
| 多显示器拖动到副屏糊 | DPI 跨屏 | Wails v2.7 已支持；若仍糊，升级 wails CLI 重建 |
