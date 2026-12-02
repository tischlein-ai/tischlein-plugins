# tischlein – plugin for Claude & ChatGPT

🇩🇪 **Deutsche Version: [README.md](README.md)**

**tischlein** runs websites, menus and guest requests for restaurants, cafés, bars and Kneipen. There is no admin backend: the team manages everything by talking to Claude or ChatGPT, with a preview before every write.

This repository is the `tischlein` plugin marketplace. The `tischlein` plugin bundles the tischlein MCP server (`https://tischlein.pro/mcp`) and **skills** that activate on natural phrases ("import our menu from this PDF"). The skills here are **stubs** only: description and trigger phrases. The actual playbook is served live by the server through the MCP tool `get-guidance`, so it is current after every tischlein deploy without reinstalling the plugin.

> ⚠️ **Generated.** This repository is generated from the tischlein app (published on every merge to `main`). Manual edits are overwritten.

Version: **1.351.0**

## Skills

| Skill | `get-guidance` topic | Server-side guidance |
|---|---|---|
| `academy` | `academy` | partial, rest with milestone 10 |
| `answer-inquiries` | `answer-inquiries` | available |
| `answer-reviews` | `answer-reviews` | available |
| `audit-allergens` | `audit-allergens` | available |
| `book-invoices` | `book-invoices` | available |
| `business-plan` | `business-plan` | partial, rest with milestone 10 |
| `capture-applicant` | `capture-applicant` | available |
| `clean-up-data` | `clean-up-data` | available |
| `complete-venue-setup` | `complete-venue-setup` | available |
| `daily-specials` | `daily-specials` | available |
| `dish-costing` | `dish-costing` | available |
| `fixed-costs` | `fixed-costs` | partial, rest with milestone 10 |
| `go-live` | `go-live` | available |
| `google-business-profile` | `google-business-profile` | available |
| `import-menu-from-pdf` | `import-menu-from-pdf` | available |
| `insights` | `insights` | available |
| `inventory` | `inventory` | available |
| `link-page` | `link-page` | available |
| `mailbox` | `mailbox` | available |
| `maintain-legal-pages` | `maintain-legal-pages` | available |
| `measure-ads` | `measure-ads` | available |
| `migrate-website` | `migrate-website` | available |
| `month-close` | `month-close` | available |
| `newsletter` | `newsletter` | available |
| `onboard-restaurant` | `onboard-restaurant` | available |
| `online-ordering` | `online-ordering` | available |
| `partner-products` | `partner-products` | available |
| `photo-shoot` | `photo-shoot` | available |
| `plan-shifts` | `plan-shifts` | available |
| `purchasing` | `purchasing` | available |
| `quotes-invoices` | `quotes-invoices` | available |
| `real-estate` | `real-estate` | available |
| `recipes` | `recipes` | available |
| `request-website` | `request-website` | available |
| `sell-vouchers-and-tickets` | `sell-vouchers-and-tickets` | available |
| `send-feedback` | `send-feedback` | available |
| `seo-growth` | `seo-growth` | available |
| `setup-event-location` | `setup-event-location` | available |
| `setup-spa` | `setup-spa` | available |
| `show-rooms` | `show-rooms` | available |
| `staff-tasks` | `staff-tasks` | available |
| `startup-discount` | `startup-discount` | available |
| `suggest-landing-pages` | `suggest-landing-pages` | available |
| `table-plan` | `table-plan` | available |
| `theme-authoring` | `theme-authoring` | available |
| `translate-site` | `translate-site` | available |
| `weekly-review` | `weekly-review` | partial, rest with milestone 5 |
| `write-job-posting` | `write-job-posting` | available |
| `write-news-post` | `write-news-post` | available |

While a playbook is not published yet, `get-guidance` answers with the milestone it comes with and what already works today; the skill says so and continues with `overview` and the general tools. For questions about how tischlein works, `get-guidance` also searches the tischlein documentation (`search`, `read`). Any skill can also be started explicitly, e.g. `/tischlein:import-menu-from-pdf`.

## Installation

### Claude Desktop and Claude Code (recommended: hosted marketplace)

```
/plugin marketplace add https://tischlein.pro/plugins/marketplace.json
/plugin install tischlein@tischlein
```

Alternatively via GitHub: `/plugin marketplace add tischlein-ai/tischlein-plugins`.

The connector login happens in a Claude Code session: `/mcp` → **tischlein** → **Authenticate**, sign in to tischlein in the browser and enter the 6-digit code. In chat, use a custom connector instead (see below). Claude Code also prompts on the first tool call.

Updating: `/plugin marketplace update tischlein`, then `/plugin update tischlein@tischlein`.

### Claude Desktop / claude.ai / Cowork (connector)

Without the plugin: **Settings → Connectors → Add custom connector** with the URL

```
https://tischlein.pro/mcp
```

Sign-in via OAuth. All tools are available; Claude fetches the playbooks through `get-guidance`.

### ChatGPT / Codex

- **ChatGPT:** Settings → Apps & Connectors → (developer mode) → create a connector with the URL `https://tischlein.pro/mcp`, authentication OAuth.
- **Codex:** `codex plugin marketplace add tischlein-ai/tischlein-plugins`, then `codex plugin add tischlein@tischlein` and `codex mcp login tischlein`. Without the plugin: `codex mcp add tischlein --url https://tischlein.pro/mcp`.

## Security

- The plugin carries no data and no workflow instructions – only trigger phrases. Everything else is served by the server after sign-in, within your permissions.
- Every write is shown as a preview first (`confirmed:false`) and only runs after you confirm.

## Layout

```
.claude-plugin/marketplace.json        Claude Code marketplace "tischlein"
.agents/plugins/marketplace.json       Codex/ChatGPT marketplace
plugins/tischlein/
  .claude-plugin/plugin.json           Claude plugin manifest
  .mcp.json                            MCP server for Claude (http)
  plugin.json, mcp.json                portable Agent Plugins package (OpenAI, streamable-http)
  .codex-plugin/plugin.json            Codex fallback manifest
  skills/<slug>/SKILL.md               stub skills
  skills/<slug>/scripts/               helper scripts (Python 3, no dependencies)
```
