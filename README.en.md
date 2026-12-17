<h1 align="center">Zhupi (朱批) · zhupi-axi</h1>
<p align="center">
  <a href="https://github.com/jiangan-code/zhupi-axi/actions/workflows/ci.yml"
    ><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/zhupi-axi/ci.yml?style=flat-square&label=ci"
  /></a>
  <a href="https://github.com/jiangan-code/zhupi-axi/actions/workflows/release-please.yml"
    ><img alt="Release" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/zhupi-axi/release-please.yml?style=flat-square&label=release"
  /></a>
  <a href="https://www.npmjs.com/package/zhupi-axi"
    ><img alt="npm" src="https://img.shields.io/npm/v/zhupi-axi?style=flat-square"
  /></a>
  <a href="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue?style=flat-square"
    ><img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue?style=flat-square"
  /></a>
  <a href="LICENSE"
    ><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-C93F2B?style=flat-square"
  /></a>
</p>

<h3 align="center">Unroll the page, mark it in vermilion — for when a rich editor is not rich enough.</h3>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <img alt="Zhupi review loop banner" src="assets/zhupi-banner.svg" width="960" />
</p>

HTML is the new scroll. **Zhupi (朱批)** is the vermilion review desk for your HTML artifacts.

In classical Chinese scholarship and statecraft, **_Zhupi_ (朱批, vermilion annotation)** meant unrolling a presented scroll or memorial and marking feedback directly in cinnabar ink — circling exact passages and jotting marginalia right beside the line instead of writing a separate letter explaining _"third paragraph, second column on the left."_

Today your agent writes a plan, comparison, architecture diagram, or report as a local web page. **Zhupi** opens it in your browser: you click what you want changed, write your note in place, and your agent receives that exact instruction. No more screenshots, and no more describing DOM coordinates in prose.

## Install

```sh
npx skills add jiangan-code/zhupi-axi --skill zhupi
```

Then ask your agent:

```text
/zhupi let's discuss our technical plan here
```

Or install nothing and paste this to any agent that can run shell commands:

```text
Use `npx -y zhupi-axi` to write an interactive product or technical plan for what we discussed.
```

Works with Claude Code, Codex, OpenCode, GitHub Copilot CLI, Cursor, and VS Code.
[Session hook, plugin, and source installs](docs/install.md)

## What you can do

- **Point instead of describing** - mark any element or selected text range with marginalia and send it straight to your agent.
- **Edit diagrams by hand** - your agent's Mermaid diagrams open directly as an interactive whiteboard.
- **Step through revisions** - each round can list its edits so you inspect changes one by one in place.
- **Catch broken layout** - clipped, overflowing, or covered text is flagged passively, and you pick what your agent should fix.
- **Get well-crafted pages by default** - built-in playbooks teach your agent how to lay out plans, comparisons, and design explorations.
- **Share when you choose** - export a self-contained single-file HTML bundle, or publish an opt-in link.

## What leaves your computer

Zhupi stores your pages and review notes locally on your computer. Zhupi can listen on Tailscale automatically. When Zhupi listens on Tailscale or another non-loopback address, devices that can reach the review server can open reviews without a Zhupi login. See [Network binding](docs/reference.md#network-binding).
`zhupi-axi share` publishes a page to [ht-ml.app](https://ht-ml.app), a third-party hosting service, only when you explicitly run it, and publicly unless you pass `--private`.
Telemetry is disabled by default unless an Umami endpoint is explicitly configured at build time or via environment variables; setting `ZHUPI_AXI_TELEMETRY=0` guarantees it stays off, and your files or prompts are never sent.

## How it works

Zhupi is an [AXI](https://axi.md) (Agent eXperience Interface): a zero-setup CLI built for agents, with no MCP server required.

```text
agent presents page.html  →  zhupi-axi page.html unrolls it  →  you mark it in vermilion  →  agent reads your notes & revises the file
```

- [Reference](docs/reference.md) - every command, flag, environment variable, and keyboard shortcut
- [Host your own share server](docs/self-hosting-share.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Acknowledgments

Derived from [`kunchenguid/lavish-axi`](https://github.com/kunchenguid/lavish-axi) by [Kun Chen](https://github.com/kunchenguid) under the MIT License, reimagined around the classical Chinese tradition of _Zhupi_ (朱批, vermilion scroll annotation and textual criticism).
