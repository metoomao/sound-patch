# Sound Patch

Windows 桌面音频跳线与处理工具：把声卡、虚拟声卡和音频插件连成可视化链路，自由编排系统声音。

![Sound Patch 主界面](docs/screenshots/main.png)

## 功能特色

- **可视化音频跳线**：拖入声卡或插件节点，在端子之间拉线即可建立路由；支持增益、静音、节点重命名、画布缩放与一键整理布局。
- **实时音频插件**：内置音量控制、RNNoise 降噪、Freeverb 混响、三段均衡器（双击打开完整均衡器）与压缩器，可任意串联。
- **双音轨录音与编辑**：录音轨与通用轨独立录制，支持渐进波形、切分/删除分段、撤销重做、片段级效果以及导出 WAV。
- **Mix 方案与场景快照**：保存多套路由、插件与布局方案并一键切换；自动保存快照，误操作可随时恢复。
- **系统音频控制**：切换系统默认播放/录制设备、调节系统音量与静音，一键打开 VB-CABLE 或 Windows 设备面板。
- **低延迟独占模式**：支持物理声卡独占输出与麦克风独占输入，绕过 Windows 共享混音器降低延迟；独占输出时自动隐藏对应回采端口，打开失败自动回退共享模式。

![低延迟独占设置](docs/screenshots/settings.png)

- **AI 音频助手**：接入兼容 OpenAI 接口的模型，用自然语言调整路由与插件参数；支持语音音色分析并推荐 EQ/混响参数。
- **本地 API 与 CLI**：内置本地 HTTP 接口和 `sp` 命令行工具，支持脚本控制与 MCP 接入。
- **后台常驻**：关闭窗口自动最小化到系统托盘，音频与路由在后台继续运行；左键托盘恢复窗口，右键菜单退出。
- **自动更新与开机自启**：内置检查更新并校验签名安装新版本，可设置登录 Windows 后自动启动。

## 安装 Sound Patch

系统要求：Windows 10 / 11（64 位），WebView2 Runtime（Windows 11 通常已预装）。

前往 [Releases](https://github.com/metoomao/sound-patch/releases) 下载最新版 `Sound.Patch_x.y.z_x64-setup.exe`，双击安装即可。默认安装到当前用户目录，无需管理员权限；后续可在应用内点击「检查更新」升级。

## 安装依赖：VB-CABLE 虚拟声卡

使用虚拟声卡路由前，需要先安装 VB-CABLE 驱动（第三方软件，由 VB-Audio 提供）：

1. 从 Release 附件下载 `VB-CABLE.zip`（或前往 [vb-audio.com/Cable](https://vb-audio.com/Cable/) 下载）；
2. 解压后进入 `VBCABLE_Driver_Pack46` 文件夹，右键 `VBCABLE_Setup_x64.exe`，选择「以管理员身份运行」并点击 **Install Driver**；
3. 重启电脑后，系统会新增 `CABLE Input`（播放设备）与 `CABLE Output`（录音设备），即可在 Sound Patch 中使用。

> 可选依赖：AI 助手需要配置兼容 OpenAI 接口的模型服务；不使用 AI 功能无需配置。

## 快速上手

1. 启动 Sound Patch，左侧声卡菜单会列出当前系统的播放/录制设备与虚拟声卡；
2. 把声卡或插件拖到右侧画布，按住节点端子拖到另一个端子即可建立路由；
3. 需要录音时打开底部「音轨」面板，把声源接到「录音机」对应端子后点击录音；
4. 点击顶栏「AI 助手」配置模型并对话，或使用 `sp` 命令行与本地 API 控制（详见 [AI_API.md](./AI_API.md)、[SKILL.md](./SKILL.md)）。
