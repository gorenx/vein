<div align="center">

<a href="https://vein.angoren.com/">
  <img src="assets/vein-icon.png" alt="Vein icon" width="72" height="72" />
</a>

# vein.

Write from life. Leave a mark.

Local-first AI workspace for Apple silicon Macs. Keep notes, photos, documents, and local Claude Code / Codex sessions on your machine, then turn them into finished drafts.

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

## How it works

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/en/flow-capture.webp" alt="Vein Materials with notes and photos" width="100%" />
      <p><strong>1. Capture notes and work sessions</strong><br />
      Save text notes, photos, and documents without folder setup, or extract material from local <strong>Claude Code / Codex</strong> sessions. Cite the same item across multiple drafts while the original record stays untouched.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/en/flow-canvas.webp" alt="Vein Article Canvas linking outline sections to materials" width="100%" />
      <p><strong>2. Link outline and sources on a canvas</strong><br />
      Bring selected snapshots into conversation, then place outline blocks, excerpts, and images on a canvas. Edges connect each section back to its source and locate the matching paragraph in the draft.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/en/flow-review.webp" alt="Vein sentence-level diff review" width="100%" />
      <p><strong>3. Review edits line by line</strong><br />
      AI changes open as selectable sentence diffs rather than overwriting your text. Every saved edit creates an immutable version you can compare or restore later.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/en/flow-publish.webp" alt="Vein live mobile reading preview" width="100%" />
      <p><strong>4. Branch for platforms and export</strong><br />
      Create platform editions (WeChat Official Account, Zhihu, X) from one source piece, preview mobile reading layout beside the editor, send to platform draft boxes, copy rich text, or export plain Markdown.</p>
    </td>
  </tr>
</table>

## Data and models

- **Local storage:** Materials, conversations, canvases, drafts, and version history live in SQLite on your Mac. No account is required for local use.
- **Models and local agents:** Connect your own model APIs or local **Claude Code / Codex**. Remote models only receive the current message, thread context, and material snapshots you explicitly select.
- **Portable output:** Export plain Markdown or copy formatted rich text at any time.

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

- **System:** macOS on Apple silicon (M-series).
- **Install:** Download the `.dmg` from [GitHub Releases](https://github.com/gorenx/vein/releases) and drag **Vein** into `Applications`.
- **Update:** Save open drafts, quit Vein, and replace the app from the newer `.dmg`. Local data and version history are preserved.

## Feedback

- [Report a bug](https://github.com/gorenx/vein/issues/new?template=bug.yml)
- [Suggest a change](https://github.com/gorenx/vein/issues/new?template=suggestion.yml)

> All issues in this repository are public. Remove personal notes, account details, and API keys before posting.
