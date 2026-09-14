## ✨ Aaalice Workflow v1.6 更新

> **⚠️ 重要：本版强烈建议关闭 Nodes 2.0**
>
> 当前 Nodes 2.0 存在明显性能问题，本工作流已不再依赖它的图像对比功能。请点击左上角 ComfyUI Logo，关闭 Nodes 2.0 后使用 **Classic 模式**。

### ⚡ VSR 放大升级为「N 卡放大」

- 在原有 VSR 放大后加入 **DLSS-NR 神经渲染**，进一步调整光影与局部结构；DLSS-NR 本身不再增加分辨率。
- 保留 **2 倍放大 + ULTRA 质量**，DLSS-NR 默认使用 **「电影」风格**。
- 侧边栏新增 **风格、强度、局部光影、局部细节、输出混合**，配套预设同步补齐。
- 「N 卡放大对比」、保存文件名及完成通知同步更新。

> 觉得效果太强，可以降低「输出混合」；设为 **0** 时保留 VSR 放大结果。当前 DLSS-NR 插件支持 **Windows + RTX 30 / 40 / 50 系列**，首次运行需联网下载对应运行文件。

### 📝 工作流说明整理

- 精简说明与排版，明确底图模式、放大阶段和可选功能的搭配关系。
- 勘误：**Anima 支持 Tag、自然语言及混合提示词**。
- 补充 Anima 使用建议：优先选择自带放大的 **「双采样底图」**，不建议再开启独立「潜空间放大」组；有需要时追加 **SeedVR2** 或 **N 卡放大**。

## 🧩 ComfyUI 内核

本版基于 **v0.35.1**，上一版要求 **v0.33.3**。

> **秋叶启动器用户：**请确认已切换到上述 ComfyUI 内核版本。如果版本列表中找不到该版本，请打开启动器左下角「设置」，关闭国内镜像相关功能后刷新版本列表；国内镜像的版本更新通常较慢。

## 📦 插件更新

- **ComfyUI-Aaalice-Nodes**：更新至本次修订，版本号仍为 **v0.18.6**，修复内容见下方。
- **ComfyUI-Autocomplete-Aaalice**：同步至当前修订，版本号仍为 **v1.13.8**，本次无功能性变化。
- 将 **ComfyUI-Aaalice-Image-Picker** 更新到最新版。
- 将 **ComfyUI-Inpaint-CropAndStitch** 更新到最新版。
- 将 **ComfyUI-KJNodes** 更新到最新版。
- 将 **ComfyUI-Lora-Manager** 更新到最新版。
- 将 **rgthree-comfy** 更新到最新版。

## 🆕 新增插件

- **DLSS5-Comfyui**：为「N 卡放大」提供 DLSS-NR 光影与局部结构处理。

## 🎨 ComfyUI-Aaalice-Nodes v0.18.6 修订

- 修复画廊执行下载时可能出现的报错崩溃。
- 修复切换工作流后，画廊浏览位置未正确恢复的问题。
- 修复切换画廊提示词格式后，预览没有同步更新的问题。

## 🛠️ ComfyUI-Aaalice-Workflow-Hub（安装工具）

当前版本为 **v1.2.7**。自上版工作流发布以来仅有文档更新，无新增功能或修复。

建议通过 ComfyUI-Manager 或启动器把 Workflow Hub 更新到最新版。

## 🔤 ComfyUI-Autocomplete-Aaalice v1.13.8

本次仅更新项目文档，提示词补全功能无变化。

## ⚠️ 重要提醒

> 新版 ComfyUI-Aaalice-Nodes 和旧版 ComfyUI-Danbooru-Gallery 可能存在一些神奇的冲突，记得卸载旧版插件！

## 💬 交流与安装

- Discord 服务器：[加入社区](https://discord.gg/R48n6GwXzD)
- 安装教程（需先加入服务器）：[查看教程](https://discord.com/channels/1349298998988771359/1374368542417223720)