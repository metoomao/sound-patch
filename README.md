# Sound Patch

面向 Windows 的桌面音频跳线与处理工具，基于 Tauri 2、Rust 和 Vue 3。把声卡、虚拟声卡和内置插件连成可视化链路，像操作模块化跳线台一样编排系统声音。

## 软件特色

- **可视化跳线**：拖入声卡/插件节点，在端子间拉线建立路由；支持增益、静音、重命名、画布缩放与自动布局。
- **实时音频插件**：音量、RNNoise 降噪、Freeverb 混响、三段 EQ（双击打开完整均衡器）、压缩器，可串联在路由中。
- **系统音频深度整合**：
  - 显示设备当前采样率/位深，两端采样率不一致时提示并自动重采样；
  - 支持播放回采（Loopback），以及绕过 Windows 共享混音器的低延迟独占输出/输入（失败自动回退共享模式，独占输出的声卡自动隐藏其回采端口）；
  - 切换系统默认设备、调节系统音量与静音，一键打开 VB-CABLE 或 Windows 设备面板。
- **双音轨录音与编辑**：录音轨/通用轨独立录制，渐进波形、切分/删除分段、撤销重做、片段级效果，支持导出 WAV。
- **Mix 方案与场景快照**：保存/切换多套路由、插件与布局方案，误操作可恢复快照。
- **AI 音频助手**：兼容 OpenAI 接口的模型可读取并调整实时路由与插件；支持语音音色分析并推荐 EQ/混响参数。
- **本地 HTTP API 与 CLI**：`127.0.0.1:17650` 提供 REST API，附带 `sp` 命令行（支持 JSON 输出与 MCP 模式）。
- **托盘常驻**：关闭窗口最小化到系统托盘，音频路由在后台继续运行；左键托盘恢复窗口，右键菜单退出。
- **自动更新与开机自启**：通过 GitHub Releases 检查并安装签名更新，可设置登录后自动启动。

## 安装方式

### 系统要求

- Windows 10 / 11（64 位）
- WebView2 Runtime（Windows 11 通常已预装）

### 安装 Sound Patch

前往 [Releases](https://github.com/metoomao/sound-patch/releases) 下载最新版 `Sound.Patch_x.y.z_x64-setup.exe`，双击安装。默认安装到当前用户目录，无需管理员权限；安装后可通过应用内「检查更新」升级。

### 安装依赖：VB-CABLE 虚拟声卡

虚拟声卡路由需要先安装 VB-CABLE（第三方驱动，由 VB-Audio 提供）：

1. 从 Release 附件下载 `VB-CABLE.zip`（或到 [vb-audio.com/Cable](https://vb-audio.com/Cable/) 下载）；
2. 解压后进入 `VBCABLE_Driver_Pack46`（主虚拟声卡；`A`、`B` 为可选扩展通道），右键 `VBCABLE_Setup_x64.exe` 以管理员身份运行，点击 **Install Driver**；
3. 安装完成后重启电脑，系统会多出 `CABLE Input`（播放）与 `CABLE Output`（录音）设备，即可在 Sound Patch 中使用。

## 依赖

**运行时依赖**

- Windows 10 / 11 x64、WebView2 Runtime
- VB-CABLE 驱动（仅使用虚拟声卡路由时需要，见上文）
- 可选：兼容 OpenAI 接口的模型服务（仅 AI 助手需要）

**构建依赖**

- Rust stable（MSVC 工具链）、MSVC Build Tools 与 Windows SDK
- Node.js 20+、Tauri CLI 2
- 前端：Vue 3、Vue Flow、Vite、TypeScript
- 后端 crates 见 [Cargo.toml](./Cargo.toml)，主要包含 `tauri`、`cpal`、`windows`、`nnnoiseless`、`freeverb`、`biquad`、`reqwest`、`tauri-plugin-updater`

## 快速开始

1. 启动 Sound Patch，左侧声卡菜单列出系统播放/录制设备与虚拟声卡；
2. 把声卡或插件拖到画布，按住端子拖到另一端子即可建立路由；
3. 打开底部「音轨」面板，把声源接到「录音机」端子后点击录音；
4. 顶栏「AI 助手」可配置模型对话；如需脚本控制，使用 `sp` CLI 或本地 API（详见 [AI_API.md](./AI_API.md)、[SKILL.md](./SKILL.md)）。

## 内置插件

| 插件 | 说明 |
| --- | --- |
| 音量 | 路由级增益，0–200% |
| 降噪 | RNNoise 实时语音降噪 |
| 混响 | Freeverb 空间混响 |
| 均衡器 | 三段参数均衡，双击节点打开完整均衡器 |
| 压缩器 | 阈值、压缩比、启动/释放与补偿增益 |

## 开发与构建

```bash
cd frontend && npm install
cd .. && cargo tauri dev      # 开发模式
cargo tauri build             # 构建 Windows 安装包（target/release/bundle/nsis/）
```

发布新版本时更新 `Cargo.toml` 与 `tauri.conf.json` 的版本号，配置签名私钥后执行 `cargo tauri build`，将安装包、`.sig` 签名与 `latest.json` 上传到对应 GitHub Release。

## 数据目录

配置与状态保存在 `%APPDATA%\sound-mixer`（路由、插件、Mix、快照、录音临时文件与 AI 配置等），卸载不会删除。

## 许可

本项目暂未指定开源许可证，保留所有权利。
