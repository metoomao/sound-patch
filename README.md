# Sound Patch

Sound Patch 是一款面向 Windows 的桌面音频跳线与处理工具，基于 Tauri 2、Rust 和 Vue 3 构建。它把声卡输入、输出、虚拟声卡与内置音频插件连接成可视化链路，让你像操作模块化跳线台一样自由编排系统声音，同时提供录音轨编辑、Mix 方案切换、AI 音频助手和本地 HTTP API。

## 功能特性

- **可视化音频跳线**：从左侧声卡菜单拖入节点，在节点端子之间拉线即可建立路由；支持增益、静音、节点重命名、画布平移缩放与自动整理布局。
- **实时音频处理插件**：内置音量控制、RNNoise 降噪、Freeverb 混响、三段参数均衡器与压缩器，可串联在任意路由中。
- **双音轨录音与编辑**：
  - 录音轨与通用轨独立录制，支持接入「录音机」端子后一键录音；
  - 渐进波形时间轴、点击定位、时间线缩放与播放；
  - 按轨道切分、删除分段、撤销 / 重做与轨道锁定；
  - 音频段可单独添加并编辑效果（EQ 折叠卡片，双击展开完整均衡器弹窗）；
  - 支持导出录音 WAV、混合 WAV，以及导出通用轨。
- **Mix 方案**：把当前路由、插件与布局保存为不同 Mix 标签页，一键切换，支持重命名、另存为与删除。
- **场景快照**：自动保存场景快照，误操作后可恢复到之前的状态。
- **AI 音频助手**：在应用内配置兼容 OpenAI 接口的模型，基于当前音频链路回答问题、调整路由与插件参数，并支持录音分析建议。
- **本地 HTTP API 与 CLI**：应用在 `127.0.0.1:17650` 提供本地 REST API，附带命令行工具 `sp`（支持 JSON 输出与 MCP 模式），方便脚本化控制与接入 AI 客户端。
- **系统音频控制**：查看与切换默认音频设备、调节系统音量与静音状态。
- **自动更新**：通过 GitHub Releases 检查、下载并安装新版本。

## 系统要求

- Windows 10 / 11（64 位）
- WebView2 Runtime（Windows 11 通常已预装）
- 如需使用虚拟声卡路由，请先安装 [VB-CABLE](https://vb-audio.com/Cable/)

## 下载与安装

前往 [Releases](https://github.com/metoomao/sound-patch/releases) 下载最新版本的安装包 `Sound Patch_x.y.z_x64-setup.exe`，双击安装即可（默认安装到当前用户目录，无需管理员权限）。

## 自动更新

应用通过 GitHub Releases 实现自动更新：

1. 新版本以 GitHub Release 的形式发布，包含签名后的安装包与 `latest.json` 更新清单；
2. 应用启动后会在后台检查更新，也可以点击顶栏的「检查更新」手动检查；
3. 检测到新版本后会显示版本说明，确认后自动下载并校验签名，安装完成后自动重启到新版本。

## 快速开始

1. 启动 Sound Patch，左侧「声卡菜单」会列出当前系统的播放 / 录制设备与虚拟声卡；
2. 把声卡或插件拖到右侧画布，按住节点端子拖到另一个节点端子即可建立路由；
3. 需要录音时，打开底部「音轨」面板，把声源接到「录音机」对应轨道端子（录音轨 / 通用轨），点击录音即可；
4. 点击顶栏「AI 助手」可配置模型并开始对话；如需脚本控制，可使用 `sp` CLI 或 HTTP API。

## 内置插件

| 插件 | 说明 |
| --- | --- |
| 音量控制 | 路由级增益，0–200% 可调 |
| 降噪 | RNNoise 实时语音降噪 |
| 混响 | Freeverb 空间混响，可调空间大小、阻尼、混响量 |
| 均衡器 | 三段参数均衡（低/中/高频增益与中频频点、Q 值） |
| 压缩器 | 动态范围压缩，可调阈值、压缩比、启动/释放时间与补偿增益 |

## CLI 与本地 API

应用运行后会在本地启动 HTTP API（`http://127.0.0.1:17650`），写操作需携带本机自动生成的 API Token。安装目录中的 `sp.exe` 封装了常用操作，例如：

```bash
sp health                 # 检查应用状态
sp state                  # 查看路由、插件与端口
sp route add <源> <目标>   # 添加路由
sp mix list               # 查看所有 Mix 方案
sp snapshot save <名称>    # 保存场景快照
sp mcp                    # 以 MCP 服务方式运行
```

完整接口与用法见仓库中的 [AI_API.md](./AI_API.md)，AI 工具接入说明见 [SKILL.md](./SKILL.md)。

## 开发与构建

环境要求：

- Rust（stable 工具链，MSVC）
- Node.js 20+
- Tauri CLI 2（`cargo install tauri-cli --version "^2"`，或使用 `cargo tauri`）

```bash
# 安装前端依赖
cd frontend
npm install

# 开发模式
npm run dev
# 在项目根目录另开终端运行
cargo tauri dev

# 构建 Windows 安装包
cargo tauri build
```

构建产物位于 `target/release/bundle/nsis/`，自动更新所需的签名文件与 `latest.json` 会随发布流程生成。

### 发布新版本（自动更新）

1. 更新 `Cargo.toml` 与 `tauri.conf.json` 中的版本号；
2. 配置签名私钥环境变量后执行 `cargo tauri build`（需开启 `bundle.createUpdaterArtifacts`）；
3. 创建对应版本的 GitHub Release，上传安装包、`.sig` 签名与 `latest.json`。

## 目录结构

```
.
├─ src/                 # Rust 后端：音频引擎、路由、插件、录音轨、AI 助手、HTTP API
├─ src/bin/sp.rs        # sp 命令行工具
├─ frontend/            # Vue 3 前端界面
│  └─ src/
│     ├─ App.vue        # 主界面
│     ├─ components/    # 画布节点、插件图标、音轨面板
│     ├─ composables/   # 音轨子系统状态
│     └─ lib/           # 离线渲染导出、插件模板等
├─ capabilities/        # Tauri 权限配置
├─ icons/               # 应用图标
├─ tauri.conf.json      # Tauri 应用与打包配置
└─ installer-hooks.nsh  # NSIS 安装钩子（安装 AI 使用文档）
```

## 数据目录

应用配置与状态保存在 `%APPDATA%\sound-mixer`（路由、插件、Mix、场景快照、录音临时文件与 AI 配置等），卸载应用不会删除该目录。

## 许可

本项目暂未指定开源许可证，保留所有权利。
