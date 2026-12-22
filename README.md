# Synovia

Synovia is a local-first Obsidian desktop plugin for turning notes and selected source material into evidence-backed opinions.

## What It Does

- Ask a question over the current Markdown vault in the Synovia sidebar workbench.
- Retrieve relevant notes and inspect the reasoning, quoted evidence, tensions, and open questions before saving anything.
- Save reviewed opinions under `Wiki/Opinions` without overwriting original notes.
- Turn selected note text into a new question with the command `用选区形成观点` (also supports `打开工作台` and `清除检索缓存`).
- Organize generated material under `Wiki/Resources`, `Wiki/Evidence`, `Wiki/Knowledge`, `Wiki/Comparisons`, `Wiki/Topics`, and `Wiki/Opinions`.
- Keep incomplete or failed extraction visible instead of claiming the vault is fully covered.

Synovia supports existing whole-vault extraction, search, topic, and Zhihu workflows as compatibility paths. The primary workflow is the Agent-assisted opinion workbench.

## Requirements

- Obsidian desktop `1.11.4` or newer (`isDesktopOnly: true`).
- Node.js `22.17` or newer for building from source.
- An OpenAI Chat Completions-compatible model endpoint is optional and opt-in; local indexing and note storage work without remote services.
- Zhihu features using `知乎 CLI / Skill` require the official Zhihu Skill and its `zhihu-cli` binary to be installed on the same device.

## Installation

### Community Plugins

Once listed in the Obsidian Community directory:

1. Open **Settings → Community plugins → Browse**.
2. Search for **Synovia** and select **Install**, then **Enable**.

### Manual Install From GitHub Release

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest GitHub Release (version `0.2.2`).
2. Place those three files into your vault at `<vault>/.obsidian/plugins/synovia/`.
3. Reload Obsidian and enable **Synovia** under **Settings → Community plugins**.

> The Obsidian Markdown skill rules (`skills/obsidian-markdown/rules.json`) are bundled directly into `main.js`; no extra directories need to be copied manually.

## Quick Start

1. Click the Synovia ribbon icon or run the command **打开工作台** to open the right-sidebar workbench.
2. Open **Settings → Synovia** and configure:
   - **允许远程调用** (disabled by default; must be turned on before any remote request is sent).
   - **兼容 Chat Completions 的服务根地址**, **模型名称**, and **模型密钥** (stored via Obsidian's Secret Storage).
3. Enter a question in the workbench and click **形成观点**, or select text in an open note and run **用选区形成观点**.
4. Review the generated stance, quoted evidence, tensions, and open questions, then click **保存到 Wiki** if you want to save the opinion note.

## Network Use and Third-Party Services

Synovia includes **no telemetry, analytics, or ads**. All network requests are disabled by default and only run after you explicitly enable **允许远程调用** (`allowRemote`) in settings:

- **User-configured AI model endpoint (`modelBaseUrl`)**: Sends the active question, bundled Obsidian Markdown formatting rules, and only the note/source excerpts needed within your configured character budget to your chosen HTTPS Chat Completions endpoint (`/chat/completions`). Sensitive patterns (emails, phone numbers, common API token formats) are redacted before transmission when **发送前脱敏** is enabled.
- **Zhihu services (`https://developer.zhihu.com` and `https://www.zhihu.com`)**: Optional integration used when comparing local notes against Zhihu viewpoints or running Zhihu search/hot/question workflows via Zhihu HTTP Search API (`/api/v1/content/zhihu_search`), Zhihu MCP SSE (`/api/mcp/zhihu_search/v1/sse`), or the local `zhihu-cli`. Requires your own Zhihu credentials or authenticated CLI session.
- **User-submitted web URLs**: When you explicitly pass an HTTPS web URL to the web ingestion workflow, Synovia fetches that URL over HTTPS to extract readable Markdown content.

## Local CLI and Files Outside the Vault

Synovia is a desktop-only plugin (`isDesktopOnly: true`). When **知乎连接方式** is set to `知乎 CLI / Skill` and **允许远程调用** is enabled, Synovia locates and executes the user-installed `zhihu-cli` binary outside the Obsidian vault:

- It inspects standard user-level installation paths (`ZHIHU_CLI_HOME`, `%LOCALAPPDATA%/ZhihuCLI`, `~/Library/Application Support/zhihu-cli`, `~/.local/share/zhihu-cli`) or the explicit executable path you configure in **知乎 CLI 命令**.
- It runs the executable directly with `shell: false` (never through a shell or `.cmd`/`.bat` wrapper) so the plugin can reuse your device-local Zhihu CLI authentication without storing another machine's absolute paths or credentials inside the vault.
- Synovia does not install, download, or auto-update `zhihu-cli` or any other external binaries.

## Data and Privacy

- Original notes are never overwritten by automatic writes; generated notes are restricted to the configured Wiki folder (default `Wiki/`).
- API secrets are stored using Obsidian's built-in `SecretStorage`, not plaintext settings.
- Runtime state files (`extraction-jobs.json`, `.synovia/ingested-sources.json`, `.synovia/knowledge-graph.json`, `.synovia/transactions/*.json`) and generated vault notes may contain private note content. Do not publish them.
- This repository does not include any private vault, model secret, or runtime credentials.

## Build From Source

```bash
npm ci
npm run check
npm run package
```

`npm run check` runs ESLint (`eslint-plugin-obsidianmd`), the offline test suite, TypeScript checks, and the production `esbuild` bundle (`main.js`). To watch the source during development:

```bash
npm run dev
```

## Current Limitations

- PDF and DOCX import are not implemented.
- Attachment snapshots are not implemented.
- Search and Zhihu results may be excerpts rather than complete articles.
- A model response is not independent fact-checking; evidence links and source completeness remain visible for review.

## Copyright and License

Copyright (c) 2026 王一鸣.

This project is released under the MIT License. You may use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, provided that the copyright notice and permission notice are included in all copies or substantial portions of the software. See [`LICENSE`](LICENSE) for the complete terms.
