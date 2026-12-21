<div align="center">

<a href="https://vein.angoren.com/zh/">
  <img src="assets/vein-icon.png" alt="Vein 应用图标" width="72" height="72" />
</a>

# vein.

记录自己，自然影响世界。

面向 Apple 芯片 Mac 的本地优先 AI 工作空间。把日常笔记、照片、文档和本机 Claude Code / Codex 会话留在本地，整理成可发布的文章。

<p>
  <a href="https://vein.angoren.com/zh/">官网</a> ·
  <a href="https://vein.angoren.com/zh/product/">产品设计</a> ·
  <a href="https://vein.angoren.com/zh/scenarios/">使用场景</a> ·
  <a href="https://vein.angoren.com/zh/guide/">使用指南</a> ·
  <a href="https://vein.angoren.com/zh/film/">30 秒短片</a> ·
  <a href="https://github.com/gorenx/vein/releases">发行版本</a> ·
  <a href="https://github.com/gorenx/vein/issues/new/choose">问题反馈</a>
</p>

<p>
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

</div>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/zh/hero-desk-dark.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/zh/hero-desk-light.webp" />
    <img src="assets/zh/hero-desk-light.webp" alt="Vein 桌面创作台" width="100%" />
  </picture>
</p>

<br />

## 工作流

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-capture.webp" alt="Vein 素材库与实景照片" width="100%" />
      <p><strong>1. 记录素材与工作会话</strong><br />
      随手记下文字、照片和文档，不用先建文件夹；也可以直接从本机 <strong>Claude Code / Codex</strong> 会话提取素材。同一份素材可在多篇文章里反复引用，原件保持不变。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-canvas.webp" alt="Vein 文章画布与溯源连线" width="100%" />
      <p><strong>2. 对话与画布溯源</strong><br />
      选中素材快照发起对话，把提纲、摘录和配图排布在画布上。连线标出每段内容对应的原始材料，点击可直接定位正文段落。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-review.webp" alt="Vein 逐句差异审阅" width="100%" />
      <p><strong>3. 逐句审阅与版本历史</strong><br />
      AI 的修改以红绿差异逐句展示，勾选确认后才会写入正文，不会直接覆盖原稿。每次保存自动生成不可变历史版本，随时可对比或恢复。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-publish.webp" alt="Vein 手机阅读排版实时预览" width="100%" />
      <p><strong>4. 多平台分支与导出</strong><br />
      从同一篇原稿拆出公众号、知乎、X 等平台分支稿，在编辑区旁按手机宽度实时预览排版，支持发送到平台草稿箱、复制富文本或导出纯 Markdown。</p>
    </td>
  </tr>
</table>

## 数据与模型边界

- **本地存储**：素材、对话、画布、文稿和历史版本保存在本机 SQLite，本地使用无需登录账号。
- **模型与本机 Agent**：可配置自己的模型 API，或直连本机 **Claude Code / Codex**。只有主动发出的消息、当前对话上下文和明确选中的素材快照会发送给云端模型。
- **开放导出**：随时可导出纯 Markdown 或复制富文本。

## 品牌短片

<table>
  <tr>
    <td width="36%" valign="middle">
      <a href="https://vein.angoren.com/zh/film/">
        <img src="assets/film-poster.webp" alt="Vein 品牌短片《半个春天》" width="100%" />
      </a>
    </td>
    <td width="64%" valign="middle">
      <p><strong>《半个春天》</strong>（00:30）</p>
      <p>前往 <a href="https://vein.angoren.com/zh/film/">vein.angoren.com/zh/film</a> 观看 30 秒动画短片，支持中英字幕和文字版。</p>
    </td>
  </tr>
</table>

## Vein 桌面版

本仓库用于发布 Vein 的公开安装包、版本说明和问题跟踪。

- **适用设备**：配备 Apple 芯片（M 系列）的 Mac。
- **安装**：从 [GitHub Releases](https://github.com/gorenx/vein/releases) 下载 `.dmg`，打开后将 **Vein** 拖入「应用程序」。
- **更新**：保存正在编辑的文稿并退出 Vein，用新版 `.dmg` 替换旧版，原有本地数据和历史版本会保留。

## 问题反馈

- [报告问题](https://github.com/gorenx/vein/issues/new?template=bug.yml)
- [提出建议](https://github.com/gorenx/vein/issues/new?template=suggestion.yml)

> 本仓库的所有 Issue 均公开可见，提交前请移除私人笔记、账号信息和 API 密钥。
