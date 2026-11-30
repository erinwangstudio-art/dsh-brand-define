# dsh-brand-define

<p align="center">
  <img src="./icon.webp" width="76" alt="dsh-brand-define 的 Meeseeks Box 图标">
</p>

<p align="center">
  <strong>把 DeepSeek Harness 调成你的样子。</strong><br>
  自定义品牌图像、欢迎语、首页背景和生成中状态。用自己工作室/品牌的视觉打开DSH。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.4.5-blue" alt="版本 1.4.5">
  <img src="https://img.shields.io/badge/DSH-Desktop-4b6bdb" alt="DSH Desktop 插件">
  <img src="https://img.shields.io/badge/macOS-compatible-555555?logo=apple" alt="macOS 兼容">
  [![DSH Market 已收录](https://raw.githubusercontent.com/2BingLing/dsh-market/master/assets/readme/badge-listed-zh.svg)](https://dsh.market/)
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT 许可证">
</p>

## 效果示例

### 品牌与首页

![DSH 中自定义侧栏品牌、欢迎语和新对话首页背景的效果](./docs/settings-overview.webp)

### 生成中状态

![生成中状态的自定义提示语与鲸鱼图标](./docs/running-status-example.webp)

## 在哪里使用

安装插件并启用后，打开 **DSH 设置 → 品牌自定义**。所有配置都集中在这个设置分区内；图片导入后立即生效，文案修改后点击「应用」。

## 可以自定义什么

| 配置项 | 说明 |
|---|---|
| 侧栏 Logo | 替换左上角品牌图标；同时用于浏览器标签页图标和品牌行小鱼标记。 |
| 侧栏字标 | DeepSeek 与 Harness 可分别设为官方、隐藏、自定义文字或图片。 |
| 新对话首页 Logo | 替换欢迎语左侧图标，独立于侧栏 Logo。 |
| 欢迎语 | 将「探索未至之境」替换为自己的文字。 |
| 预览版徽章 | 保留官方徽章、隐藏，或使用自定义文字。 |
| 生成中状态 | 自定义「深度求索中」文案和鲸鱼图标；图标支持静态图片 / GIF 与缩放。 |
| 首页背景 | 保留官方鲸鱼、隐藏，或用图片 / GIF 替换空白新对话首页背景。 |

## 安装

### 方式一：让 DSH 帮你装

打开 DSH，把下面这段话发给 Agent，它会自动完成安装：

> 请帮我安装 dsh-brand-define 插件。仓库地址是
> https://github.com/erinwangstudio-art/dsh-brand-define，
> 请用 `dsh plugin --profile desktop add https://github.com/erinwangstudio-art/dsh-brand-define.git`

Agent 执行安装时可能会弹窗请求批准，点同意即可。
本插件没有构建脚本，不需要额外的构建授权。

### 方式二：手动安装

在终端里执行：

dsh plugin --profile desktop add https://github.com/erinwangstudio-art/dsh-brand-define.git

安装后重启 DSH，进入 **设置 → 品牌自定义** 开始配置。若尚未发布到该 Git 地址，请将命令中的仓库地址替换为实际发布地址。

## 图片与隐私

- 支持 PNG、SVG、WebP、JPG、GIF 等图片格式；每张图片最大 **4 MiB**。
- 配置保存在本机浏览器存储中，不会上传。
- 每项可单独恢复官方；停用插件会还原 DSH 默认界面。

## 兼容性说明

兼容版本：DSH Desktop >= 0.2.0

已验证系统：macOS

插件通过 DSH 的界面扩展点修改品牌和首页内容，不修改 DSH 安装包、应用图标、托盘图标或 macOS 应用名称。

「深度求索中」的文案和鲸鱼图标替换依赖当前运行状态 DOM 结构；DSH 大版本更新后可能需要适配。若遇到不生效或显示异常，请先恢复官方状态，再检查插件兼容版本。

## 来源与许可

基于 [charce526/dsh-logo-swap](https://github.com/charce526/dsh-logo-swap)（MIT）派生。

[MIT License](./LICENSE)

## 反馈与问题

遇到问题、有建议，或者想让我支持新的自定义项？欢迎去 GitHub Issues 告诉我：

[🐛 提交 Issue](https://github.com/erinwangstudio-art/dsh-brand-define/issues)


### 为了让问题更快被定位，麻烦附上

- DSH 版本
- macOS 版本
- 出问题的配置项
- 出问题的界面截图

### 也欢迎 PR

想加新的自定义项、修兼容问题、或者改进文档，直接提 PR 就好。 🙌

