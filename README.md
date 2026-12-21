<div align="center">

<a href="https://vein.angoren.com/">
  <img src="assets/vein-icon.png" alt="Vein icon" width="72" height="72" />
</a>

# vein.

Write from life. Leave a mark.

AI creation workstation for Apple silicon Macs, built with Go, SQLite, React, and Electron.

<p>
  <a href="https://vein.angoren.com/">Website</a> ·
  <a href="https://vein.angoren.com/product/">Product</a> ·
  <a href="https://vein.angoren.com/scenarios/">Use Cases</a> ·
  <a href="https://vein.angoren.com/guide/">Guide</a> ·
  <a href="https://vein.angoren.com/film/">30s Film</a> ·
  <a href="https://github.com/gorenx/vein/releases">Releases</a> ·
  <a href="https://github.com/gorenx/vein/issues/new/choose">Feedback</a>
</p>

<p>
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

</div>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/en/hero-desk-dark.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/en/hero-desk-light.webp" />
    <img src="assets/en/hero-desk-light.webp" alt="Vein Writing Desk" width="100%" />
  </picture>
</p>

<br />

## Capabilities

- **Materials & coding-session distillation**
  Capture text notes and read **PDF, DOCX, Markdown, images, and video** inline with global **SQLite FTS5/BM25** search. Run a resumable distillation pipeline over **Claude Code / Codex** sessions — directory discovery, task canvas, checkpoints, and evidence-linked outputs.
- **Multi-engine agents, Skills & sentence-level diffs**
  Connect model APIs or **Claude Code / Codex** CLIs on the same machine. Install and inspect **Skills**, handle structured clarifying questions (single-choice, multi-choice, free-form), and generate images in-thread. Highlight text or triple-click a paragraph for targeted edits; review proposals as selectable sentence diffs backed by an immutable version timeline.
- **Canvas, project graph & multi-platform delivery**
  Jump bidirectionally between canvas outline blocks, cited materials, and manuscript paragraphs. Organize projects in a dual-ring graph linking local folders, materials, source drafts, and platform editions (**WeChat Official Account, Zhihu, X posts & long posts**). Preview with pluggable themes, push fixed revisions straight to platform draft boxes via the built-in browser, schedule on a publishing calendar, copy rich text, or export plain Markdown.
- **Architecture & data boundaries**
  Electron + React/TypeScript + Go domain service + SQLite. Go owns domain rules, transactions, and revision-conflict guards behind replaceable adapters; agent runtimes and model sessions never act as business truth. Citations bind to fixed snapshots so later source edits never alter past work. Data defaults to on-device SQLite and works without an account; remote models only receive the active message, thread context, and snapshots you explicitly select.

## Interface

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/en/flow-capture.webp" alt="Vein Materials with notes and photos" width="100%" />
      <p><strong>Materials library</strong> · Notes, documents, media, and distilled session items in one searchable library.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/en/flow-canvas.webp" alt="Vein Article Canvas linking outline sections to materials" width="100%" />
      <p><strong>Bidirectional canvas</strong> · Outline nodes linked back to source materials and exact manuscript paragraphs.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/en/flow-review.webp" alt="Vein sentence-level diff review" width="100%" />
      <p><strong>Sentence-level review</strong> · Selectable red/green diffs with revision checks before anything touches the draft.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/en/flow-publish.webp" alt="Vein live mobile reading preview" width="100%" />
      <p><strong>Layout preview &amp; delivery</strong> · Pluggable reading themes beside the editor for draft-box push, rich-text copy, or Markdown export.</p>
    </td>
  </tr>
</table>

## Brand film

<table>
  <tr>
    <td width="36%" valign="middle">
      <a href="https://vein.angoren.com/film/">
        <img src="assets/film-poster.webp" alt="Half of Spring — 30-second Vein film" width="100%" />
      </a>
    </td>
    <td width="64%" valign="middle">
      <p><strong>Half of Spring</strong> (00:30)</p>
      <p>Watch the animated short film with English and Chinese subtitles at <a href="https://vein.angoren.com/film/">vein.angoren.com/film</a>.</p>
    </td>
  </tr>
</table>

## Vein for Mac

This repository hosts public releases, release notes, and issue tracking for Vein.

- **Status:** The first public Apple silicon `.dmg` build is being prepared. Click **Watch → Custom → Releases** at the top right of this repository to get notified when it publishes.
- **System:** macOS on Apple silicon (M-series).
- **Install & update:** Open the `.dmg` from [GitHub Releases](https://github.com/gorenx/vein/releases) and drag **Vein** into `Applications`. Updating preserves all SQLite data and version history.

## Feedback

- [Report a bug](https://github.com/gorenx/vein/issues/new?template=bug.yml)
- [Suggest a change](https://github.com/gorenx/vein/issues/new?template=suggestion.yml)

> All issues in this repository are public. Remove personal notes, account details, and API keys before posting.
