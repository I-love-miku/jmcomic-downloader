# JM 漫画

一款用于搜索漫画、按章下载和导出 PDF / CBZ 的桌面应用。你可以从搜索结果、每周必看或个人收藏进入章节页，在任务中心跟踪下载和导出进度。

本项目基于 [lanyeeee/jmcomic-downloader](https://github.com/lanyeeee/jmcomic-downloader) 开发。[**v1.0.0 正式版**](https://github.com/I-love-miku/jmcomic-downloader/releases/tag/v1.0.0) 已在 Windows x64 和 Apple 芯片 Mac 上实机测试。

![漫画搜索首页，可按名称、作者或 JM 编号搜索](docs/screenshots/search.png)

## 下载与运行

| 平台 | 文件 | 使用方法 |
| --- | --- | --- |
| Windows x64 | [JM.exe](https://github.com/I-love-miku/jmcomic-downloader/releases/download/v1.0.0/JM.exe) | 双击运行，无需解压或另附 DLL。 |
| macOS · Apple 芯片 | [JM-v1.0.0-macOS-arm64.dmg](https://github.com/I-love-miku/jmcomic-downloader/releases/download/v1.0.0/JM-v1.0.0-macOS-arm64.dmg) | 打开磁盘映像，将应用拖入「应用程序」后启动。 |

Windows 单文件版已静态链接 WebView2 加载器，界面仍需要系统中的 **WebView2 Runtime**。如果启动时提示缺少运行环境，请从[微软官方下载页](https://developer.microsoft.com/microsoft-edge/webview2/)安装 Evergreen Runtime 后重试。

## 从搜索到导出

1. **搜索作品**。在「漫画搜索」输入标题、作者或 JM 编号。结果支持网格和列表两种视图，也可以按分类筛选当前页。
2. **选择章节**。点击封面，勾选章节后点「下载所选」。想补齐整部作品时，直接点「下载全部未下载章节」。
3. **查看进度**。进入「任务中心」查看「未完成」「已完成」和「导出进度」。双击未完成的任务可暂停或继续，也可以框选后批量操作。
4. **导出文件**。回到章节页，切换到「导出」，勾选已下载的章节，选择「导出 PDF」或「导出 CBZ」。手选章节会重新导出，PDF 按章保存，不自动合并。

![章节详情示例，前四话已下载，其余 34 话已选中](docs/screenshots/chapters.png)

*截图来自当前版本的前端界面。章节页使用虚构的作品信息和示例下载状态，封面用应用图标代替。*

点击「返回列表」可以回到原来的浏览位置。切换到任务中心或设置再回来，也会保留当前浏览状态。要清空本次搜索，点「重新搜索」。

## 设置与排查

在「设置 → 下载」选择漫画保存目录，在「设置 → 导出」选择导出目录。整部导出时，可以跳过已有文件、跳过曾导出的章节，或每次重新导出。

### 能搜索，但图片加载失败怎么办？

打开「设置 → 网络」，根据出问题的环节选择对应的「检测连接」。

| 遇到的情况 | 优先检查 |
| --- | --- |
| 搜索或每周必看加载失败 | API 线路和代理设置 |
| 搜索结果有标题，但看不到封面 | 封面下载地址 |
| 能看到封面，但章节图片下载失败 | 漫画图片下载地址 |

自定义地址只填域名，不加 `https://` 或路径。将图片或封面地址切回「默认」会清除对应的自定义值。连接检测通过后，可以先下载一话确认图片是否完整。

网络不稳定时，可以降低章节或图片并发数，也可以增加下载间隔。**修改并发数后需要重启应用**。间隔设为 0 表示不等待。

![网络设置中的 API 线路、两类图片地址、代理及下载速度选项](docs/screenshots/network.png)

### 账号与隐私

登录时勾选「记住我」，账号和密码会以**明文**保存到本机配置文件。共用电脑上请勿勾选，也请勿分享配置文件。已保存的凭据可在「设置 → 日志与账号」中点击「清除记住的账号密码」移除。

## 本地开发

准备 Node.js、pnpm、Rust 和对应平台的 [Tauri 构建依赖](https://v2.tauri.app/start/prerequisites/)，在项目根目录执行以下命令启动开发环境。

```sh
pnpm install --frozen-lockfile
pnpm tauri dev
```

运行 `pnpm tauri build` 构建当前平台的安装包，默认输出目录为 `src-tauri/target/release/bundle/`。

要在 Windows x64 的 MSVC 开发环境中只构建可执行文件，运行以下命令。

```sh
pnpm tauri build --target x86_64-pc-windows-msvc --no-bundle
```

输出文件为 `src-tauri/target/x86_64-pc-windows-msvc/release/jmcomic-downloader.exe`，可重命名为 `JM.exe`。本项目当前使用的 WebView2 绑定在 MSVC 目标下静态链接加载器，GNU 目标则需要另附 `WebView2Loader.dll`。

## 许可与免责声明

原项目 © 2024–2026 lanyeeee，详见 [MIT License](LICENSE)。

本工具仅供学习、研究和交流。请仅下载和使用你有权访问、保存的内容，遵守适用法律并尊重第三方权益。使用本工具产生的风险、损失和法律责任由使用者自行承担。
