# Philo-Lib — Primary-Text Philosophy MCP Server & Research Workbench

[![Website](https://img.shields.io/badge/Website-philo--lib.com-1e293b)](https://philo-lib.com/en/)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563eb)](https://philo-lib.com/mcp)
[![Philo-Lib MCP connector](https://glama.ai/mcp/connectors/com.philo-lib/philo-lib/badges/score.svg)](https://glama.ai/mcp/connectors/com.philo-lib/philo-lib)
[![Desktop Releases](https://img.shields.io/badge/Desktop-macOS%20%26%20Windows-0f766e)](https://github.com/wit-bcdv/philo-lib-releases/releases/latest)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-64748b)](LICENSE)

**Stop letting LLMs hallucinate Kant's AA pages, Aquinas's *Summa*, or Plato's Stephanus numbers.**

**Philo-Lib** ([philo-lib.com](https://philo-lib.com/en/)) is a primary-text philosophy archive, desktop workbench, and remote **Model Context Protocol (MCP)** server grounded directly in **20 complete philosophical corpora (~967 works, 203,800+ indexed passages)** in original **Ancient Greek, Latin, German, French, and English**, with deterministic scholarly pagination (**Stephanus, Bekker, Corpus Thomisticum, AT, Gebhardt, AA/A-B, GA, SW, TWA/GW, KSA/KGB, SKS, MEW/MEGA², BEE/Nachlass**).

![Philo-Lib primary-source verification screenshot showing Plato's Divided Line vs Kant with clickable KrV A50-A52/B74-B76 (AA III: 74-75) source card](assets/philo-lib-demo.png)

---

## Remote MCP Endpoint

Connect any MCP-compatible AI client directly to the Philo-Lib primary-text archive — no local database, no vector index setup, no local runtime:

- **Endpoint URL:** `https://philo-lib.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** `Authorization: Bearer pl_live_<your_token>` (or `?token=pl_live_<your_token>`)
- **Official MCP Registry ID:** `com.philo-lib/philo-lib`

### Get Your Token Key

1. Sign in at [philo-lib.com/en/](https://philo-lib.com/en/) and click **MCP** in the bottom bar to generate your personal `pl_live_...` token key.
2. **10 free trial credits** are granted upon phone registration/verification (used solely to prevent automated scraping), or skip phone verification and **pay-as-you-go directly from $2** — no monthly subscription required.
3. Because MCP runs against your own AI client, **the same research depth costs roughly half the credits of Web chat**.

---

## Quickstart Configuration

### Claude Code

```bash
claude mcp add --transport http philo-lib https://philo-lib.com/mcp \
  --header "Authorization: Bearer pl_live_YOUR_TOKEN_KEY"
```

### Cursor / VS Code / Antigravity / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "philo-lib": {
      "url": "https://philo-lib.com/mcp",
      "headers": {
        "Authorization": "Bearer pl_live_YOUR_TOKEN_KEY"
      }
    }
  }
}
```

### Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.philo-lib]
url = "https://philo-lib.com/mcp"
http_headers = { Authorization = "Bearer pl_live_YOUR_TOKEN_KEY" }
```

### Clients Using URL Token Parameter

If your MCP client does not support custom HTTP headers, pass the token as a query parameter:

```text
https://philo-lib.com/mcp?token=pl_live_YOUR_TOKEN_KEY
```

---

## Available MCP Tools

| Tool | Purpose | Credit Cost |
| :--- | :--- | :--- |
| `list_philosophers` | List all indexed philosophical corpora, work counts, critical editions, and citation schemes | Free |
| `get_research_guide` | Retrieve corpus-specific research & scholarly citation conventions before deep searches | Free |
| `archive_search` | Hybrid lexical + semantic search across 203,800+ primary-text passages with pinpoint pagination | Metered |
| `archive_read` | Read complete primary-text passages and surrounding critical-edition context by passage ID | Metered |
| `archive_lexicon` | Look up key philosophical terminology in Greek, Latin, German, French, and English | Metered |
| `archive_verify_citations` | Cross-check whether candidate quotes and critical-edition citations match the indexed archive | **Free** |
| `check_balance` | Inspect your current Philo-Lib credit balance and entitlements | Free |

---

## Indexed Philosophical Corpora (20 Complete Corpora · 967 Works · 203,800+ Passages)

| Tradition | Philosopher / Corpus | Critical / Standard Edition & Pagination |
| :--- | :--- | :--- |
| **Ancient** | **Plato** | Burnet OCT / Stephanus pagination (complete dialogues + letters) |
| **Ancient** | **Aristotle** | Bekker pagination (complete corpus in Greek & English) |
| **Medieval** | **Augustine of Hippo** | 109 works in Latin & English (*Confessiones*, *De Civitate Dei*, *De Trinitate*, etc.) |
| **Medieval** | **Thomas Aquinas** | *Corpus Thomisticum* complete Latin & English (*Summa Theologiae*, *SCG*, *De Veritate*, *Scriptum*, commentaries) |
| **Early Modern** | **René Descartes** | Adam & Tannery (**AT**) French/Latin pagination |
| **Early Modern** | **Baruch Spinoza** | **Gebhardt** Latin/Dutch pagination (*Opera*, *Ethics*, letters) |
| **German Idealism** | **Immanuel Kant** | Akademieausgabe (**AA**) & *KrV* **A/B** pagination (complete works, lectures, *Reflexionen*, correspondence) |
| **German Idealism** | **Reinhold, Maimon, Schulze, Jacobi** | Complete foundational post-Kantian polemics & critical editions |
| **German Idealism** | **J. G. Fichte** | Bayerische Akademie **GA** pagination |
| **German Idealism** | **F. W. J. Schelling** | Sämmtliche Werke (**SW**) pagination |
| **German Idealism** | **G. W. F. Hegel** | Theorie-Werkausgabe (**TWA**) & Gesammelte Werke (**GW**) pagination |
| **19th Century** | **Arthur Schopenhauer** | Complete works (*WWR*, *Parerga*, *Fourfold Root*, etc.) |
| **19th Century** | **Philipp Mainländer** | *Philosophie der Erlösung* & primary writings |
| **19th Century** | **Friedrich Nietzsche** | **KSA / eKGWB** + 5,000+ correspondence letters (**KGB**) |
| **19th Century** | **Søren Kierkegaard** | Søren Kierkegaards Skrifter (**SKS**) & journals |
| **19th Century** | **Karl Marx & Friedrich Engels** | **MEW / MEGA²** primary works & correspondence |
| **20th Century** | **Ludwig Wittgenstein** | Bergen Electronic Edition (**BEE**) & complete *Nachlass* |

---

## Web Reader, Web AI & Desktop Workbench

MCP is part of the unified Philo-Lib ecosystem (one account & shared balance across all surfaces):

- **Web Archive & AI Research** — [philo-lib.com/en/](https://philo-lib.com/en/): Browse full bilingual critical editions and ask research questions with clickable primary-source verification cards.
- **Philo-Lib Desktop App (macOS Apple Silicon & Windows x64)** — [Download latest release](https://github.com/wit-bcdv/philo-lib-releases/releases/latest): Drag in local PDFs or seminar drafts, cross-verify quotations against all 20 corpora, and export **Word `.docx` with native Word footnotes**, multilingual Greek/Latin/German **`.pdf`**, or academic slide decks.

---

## Anti-Subscription Pricing

No $20/month lock-in, no auto-renewal traps, and one shared balance across Web, Desktop, and MCP:

- **Free Trial:** **10 free credits** after quick phone verification (anti-scraping measure; full MCP access with zero feature restrictions).
- **Pay-As-You-Go Credits:** Top up any whole dollar from **$2** (`7.5 credits / $1` — e.g. `$2 = 15 credits`, `$5 = 37.5 credits`), **never expires**.
- **30-Day Research Pass:** From **$10** (`12.5 credits / $1`, save 40%), **strictly one-time payment**, stackable, **no auto-renewal**.
- **Research Fellowship (30 Days):** **$59.90** for `50 credits/day × 30 days` for thesis sprints and intensive seminar work.

---

## Support & Links

- Website: [https://philo-lib.com/en/](https://philo-lib.com/en/)
- Remote MCP Docs: [https://philo-lib.com/mcp-server.html](https://philo-lib.com/mcp-server.html)
- Glama MCP Connector: [https://glama.ai/mcp/connectors/com.philo-lib/philo-lib](https://glama.ai/mcp/connectors/com.philo-lib/philo-lib)
- Desktop Releases: [https://github.com/wit-bcdv/philo-lib-releases](https://github.com/wit-bcdv/philo-lib-releases)
- Technical Walkthrough: [DEV Community Showcase](https://dev.to/thomas_huang/philo-lib-a-primary-text-philosophy-archive-desktop-workbench-and-mcp-server-203800-1aim)
- Contact: `support@philo-lib.com`
