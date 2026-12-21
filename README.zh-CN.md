<div align="center">

<a href="https://vein.angoren.com/zh/">
  <img src="assets/vein-icon.png" alt="Vein 应用图标" width="72" height="72" />
</a>

# vein.

记录自己，自然影响世界。

面向 Apple 芯片 Mac 的 AI 创作工作站，基于 Go、SQLite、React 与 Electron 构建。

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

## 核心能力

- **多源素材与编码会话提炼**
  支持随手记与 **PDF / DOCX / Markdown / 图片 / 视频** 原生阅读，配合全局 **SQLite FTS5/BM25** 检索。内置面向 **Claude Code / Codex** 会话的可断点提炼流水线，支持按项目目录发现、任务画布、检查点续跑与原文证据回溯。
- **多引擎 Agent、Skills 与逐句审阅**
  可接入模型 API 或同机 **Claude Code / Codex** CLI；支持安装/审查 **Skills**、对话内结构化追问（单选/多选/自由回答）与配图生成。正文划词或三击整段即可发起局部改稿，以逐句红绿 Diff 勾选落盘，并自动留存不可变版本时间线。
- **画布、项目图谱与多平台交付**
  画布提纲、引用素材与正文段落双向定位；项目页以双环衍生图谱串联项目目录、关联素材、原稿与平台稿。支持一稿衍生 **公众号、知乎、X（短帖与长帖）** 分支稿，配可插拔排版主题、**内置浏览器直投平台草稿箱**、发布日历、富文本复制及纯 Markdown 导出。
- **工程架构与数据边界**
  采用 Electron + React/TypeScript + Go 业务服务 + SQLite，Go 独占业务规则、事务与修订冲突保护，外部能力经可替换适配层接入，Agent 运行时与模型会话不作为业务真值。引用绑定固定快照，原件后续修改不会破坏历史引用。数据默认存于本机 SQLite，无需账号即可使用；只有主动发出的消息、当前上下文和显式选中的素材快照会发送给远端模型。

## 界面实拍

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-capture.webp" alt="Vein 素材库与实景照片" width="100%" />
      <p><strong>素材库</strong> · 笔记、文档、照片视频与会话提炼素材统一检索与复用。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-canvas.webp" alt="Vein 文章画布与溯源连线" width="100%" />
      <p><strong>双向联动画布</strong> · 提纲节点连回原始素材，并可直接定位正文对应段落。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-review.webp" alt="Vein 逐句差异审阅" width="100%" />
      <p><strong>逐句差异审阅</strong> · 红绿 Diff 按句勾选确认并核对修订号，不静默覆盖原稿。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/zh/flow-publish.webp" alt="Vein 手机阅读排版实时预览" width="100%" />
      <p><strong>实时排版与交付</strong> · 编辑区旁对照手机阅读主题预览，支持直投草稿箱、复制富文本或导出 Markdown。</p>
    </td>
  </tr>
</table>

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

- **发布状态**：首个 Apple 芯片 Mac 公开安装包（`.dmg`）正在准备中。点击页面右上角 **Watch → Custom → Releases** 即可在首版发布时收到通知。
- **适用设备**：配备 Apple 芯片（M 系列）的 Mac。
- **安装与更新**：从 [GitHub Releases](https://github.com/gorenx/vein/releases) 下载 `.dmg`，拖入「应用程序」即可；覆盖更新会完整保留 SQLite 数据与历史版本。

## 问题反馈

- [报告问题](https://github.com/gorenx/vein/issues/new?template=bug.yml)
- [提出建议](https://github.com/gorenx/vein/issues/new?template=suggestion.yml)

> 本仓库的所有 Issue 均公开可见，提交前请移除私人笔记、账号信息和 API 密钥。
