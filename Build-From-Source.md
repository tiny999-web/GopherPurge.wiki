---
title: 从源码构建
order: 6
---

# 从源码构建

已发布版本可直接 [下载 v1.0.0](https://github.com/tiny999-web/GopherPurge/releases/tag/v1.0.0)。本页面向想自己编译、改动的用户。

## 环境要求

| 项 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / Windows 11（构建产物仅 Windows 可执行） |
| Go | **1.24+** |
| Node | **18+** |
| Wails CLI | **v2.7+** |
| 浏览器引擎 | Microsoft Edge WebView2 Runtime（Windows 10/11 系统内置） |

## 安装 Wails CLI

```bash
go install github.com/wailsapp/wails/v2/cmd/wails@v2.7.0
```

## 克隆仓库

```bash
git clone https://github.com/tiny999-web/GopherPurge.git
cd GopherPurge
```

## 跑单元测试

```bash
go test -v ./...
```

覆盖 `internal/memory` 包的数据结构、模式归一化、进程树排除逻辑。

## 编译单文件 .exe

```bash
npm install
npm run build
```

或直接一步：

```bash
wails build -clean -ldflags "-s -w"
```

产物位于 **`build/bin/GopherPurge.exe`**——单文件绿色免安装，不依赖外部 DLL，双击即运行（UAC 已内嵌）。

`-ldflags "-s -w"` 去掉符号表与调试信息，体积更小。

## 目录结构

```text
GopherPurge/
├── main.go                           # Wails v2 应用入口与窗口配置
├── app.go                            # 后端绑定方法与 1s 内存事件推送
├── internal/memory/
│   ├── types.go                      # 数据结构、模式归一化与进程树排除逻辑
│   ├── memory_windows.go             # Windows 底层内存查询与工作集/缓存释放实现
│   └── memory_test.go                # 单元测试
├── frontend/dist/                    # 原生 HTML / CSS / Vanilla JS 暗黑界面（零构建依赖）
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── build/
│   ├── appicon.png                   # 应用图标源文件
│   └── windows/
│       ├── wails.exe.manifest       # UAC requireAdministrator 与 DPI 清单
│       └── info.json                 # Windows 可执行文件版本元数据
└── wails.json                        # Wails v2 打包配置
```

## 关键点

- **UAC 与 DPI 清单在 `build/windows/wails.exe.manifest`**——想改权限要求，改这里。
- **Windows 底层 API 调用**都在 `internal/memory/memory_windows.go`（`GlobalMemoryStatusEx` / `K32EmptyWorkingSet` / `MemoryPurgeStandbyList` / `SetSystemFileCacheSize`）。
- **前端零构建依赖**（原生 HTML/CSS/Vanilla JS），改 `frontend/dist/` 下的文件即可。
- `wails.json` 里 `productVersion` 决定发版号——发 v1.0.x 请确认这里已对齐 tag。

## 交叉编译注意

官方发布产物 `GopherPurge-v1.0.0-windows-amd64.exe` 是在 **Windows 真机**上编译的。**在 Linux 沙箱 / macOS 上交叉编译出的 .exe 未在真机验证**，不要直接当发布产物分发——这是团队的一致红线。

自己用请在本机 Windows 上 `wails build`。
