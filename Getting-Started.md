---
title: Getting Started
order: 2
---

# 快速上手

## 系统要求

| 项 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11 x64 |
| WebView2 | 系统内置（Win10 1803+ 自带） |
| 内存 | 4GB+（演示效果更明显于 16GB+） |
| 磁盘 | 无需安装，绿色单文件 |

## 运行

双击 `GopherPurge-v1.0.0-windows-amd64.exe`。

- 首次运行：UAC 弹框（编译时已嵌入 `requireAdministrator`），点"是"
- 主窗口出现：388×624 暗黑面板，每秒自动刷新内存数据

## 首次释放

1. 观察当前内存状态（已用 / 可用 / 缓存 / 占用率）
2. 选择模式：**深度净化**（默认）或 **轻度修剪**
3. 点击释放按钮
4. 等待约 120ms（后端有沉降窗口），观察释放明细反馈

> 3 秒冷却期间按钮禁用，避免高频触发。

---

## 8. 构建与运行

### 8.1 环境要求

| 依赖 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11（需系统内置 Microsoft Edge WebView2 Runtime） |
| Go | `1.20+` |
| Wails CLI | `v2.7+` |
| 依赖 | `golang.org/x/sys`（Windows 系统调用） |

安装 Wails CLI：

```bash
go install github.com/wailsapp/wails/v2/cmd/wails/v2/cmd/wails@latest
```

### 8.2 运行测试

```bash
go test -v ./...
```

### 8.3 编译单文件 `.exe`

```bash
wails build -clean -ldflags "-s -w"
```

- 产物：`build/bin/GopherPurge.exe`
- `-s -w` 去掉符号表与 DWARF 调试信息，减小体积。
- 单文件、绿色免安装、不依赖外部 DLL，双击运行即弹 UAC。

### 8.4 目录结构

```text
GopherPurge/
├── main.go                           # Wails v2 应用入口与窗口配置
├── app.go                            # 后端绑定方法与 1s 内存事件推送
├── internal/memory/
│   ├── types.go                      # 数据结构、模式归一化与进程树排除逻辑
│   ├── memory_windows.go             # Windows 底层内存查询与工作集/缓存释放实现
│   └── memory_test.go                # 单元测试
├── frontend/dist/                    # 原生暗黑界面（零构建依赖）
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── build/
│   ├── appicon.png                   # 应用图标源文件
│   └── windows/
│       ├── wails.exe.manifest        # UAC requireAdministrator 与 DPI 清单
│       └── info.json                 # Windows 可执行文件版本元数据
├── wails.json                        # Wails v2 打包配置
├── go.mod / go.sum
└── .gitignore
```

### 8.5 获取发布产物

v1.0.0 已发布的 Windows 构建可从 GitHub Release 下载：
`https://github.com/tiny999-web/GopherPurge/releases/tag/v1.0.0`

---

