# 📦 n8n Community Node Package Guide

[n8n](https://n8n.io) — the open-source automation platform that ships with **439 built-in nodes**.
On top of that, npm hosts **29,526 additional community node packages**. This repo curates the **most useful ones** out of those 29,526 packages, organized by category.

> 📥 Monthly download counts are sourced from the npm registry (May 2026).

---

## 📋 Table of Contents

- [🚀 Must-Haves (Top 10)](#-must-haves-top-10)
- [🤖 AI / LLM](#-ai--llm)
- [💬 Messaging & WhatsApp](#-messaging--whatsapp)
- [🕷️ Web Scraping & Automation](#️-web-scraping--automation)
- [📊 CRM & Sales](#-crm--sales)
- [💰 Accounting & Finance](#-accounting--finance)
- [☁️ Cloud & Storage](#️-cloud--storage)
- [📋 Project & Work Tools](#-project--work-tools)
- [🎵 Media & Content](#-media--content)
- [🛠️ Other Gold Nodes](#️-other-gold-nodes)
- [⚡ Quick Install](#-quick-install)

---

## 🚀 Must-Haves (Top 10)

With these 10 packages you can automate almost any workflow:

| # | Package | Monthly DL | Description |
|:-:|------|:--------:|----------|
| 1 | [`n8n-nodes-mcp`](https://www.npmjs.com/package/n8n-nodes-mcp) | 137,069 | **MCP Server** — talks to Claude/Codex/Gemini |
| 2 | [`n8n-nodes-puppeteer`](https://www.npmjs.com/package/n8n-nodes-puppeteer) | 22,431 | Browser automation (clicking, form filling, screenshots) |
| 3 | [`n8n-nodes-waha`](https://www.npmjs.com/package/n8n-nodes-waha) | 61,751 | WhatsApp HTTP API — send/receive messages |
| 4 | [`n8n-nodes-chatwoot`](https://www.npmjs.com/package/n8n-nodes-chatwoot) | 64,387 | Open-source customer support platform |
| 5 | [`n8n-nodes-htmlcsstopdf`](https://www.npmjs.com/package/n8n-nodes-htmlcsstopdf) | 48,769 | HTML/CSS → PDF (invoices, reports, certificates) |
| 6 | [`n8n-nodes-deepseek`](https://www.npmjs.com/package/n8n-nodes-deepseek) | 9,895 | DeepSeek AI — a cheap alternative to OpenAI |
| 7 | [`@elevenlabs/n8n-nodes-elevenlabs`](https://www.npmjs.com/package/@elevenlabs/n8n-nodes-elevenlabs) | 34,910 | AI voice synthesis |
| 8 | [`@apify/n8n-nodes-apify`](https://www.npmjs.com/package/@apify/n8n-nodes-apify) | 46,697 | Web scraping platform (Apify) |
| 9 | [`n8n-nodes-twenty`](https://www.npmjs.com/package/n8n-nodes-twenty) | 16,981 | Twenty CRM (open source) |
| 10 | [`n8n-nodes-minio`](https://www.npmjs.com/package/n8n-nodes-minio) | 23,019 | MinIO (S3-compatible storage) |

---

## 🤖 AI / LLM

Nodes for AI services, LLMs, transcription, and content generation.

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-mcp`](https://www.npmjs.com/package/n8n-nodes-mcp) | 137,069 | MCP (Model Context Protocol) — direct communication with Claude/Codex |
| [`n8n-nodes-transcript-lol`](https://www.npmjs.com/package/n8n-nodes-transcript-lol) | 57,388 | AI-powered audio/video transcription |
| [`@elevenlabs/n8n-nodes-elevenlabs`](https://www.npmjs.com/package/@elevenlabs/n8n-nodes-elevenlabs) | 34,910 | ElevenLabs voice synthesis — text to speech |
| [`n8n-nodes-deepseek`](https://www.npmjs.com/package/n8n-nodes-deepseek) | 9,895 | DeepSeek AI — OpenAI API compatible, much cheaper |
| [`n8n-nodes-gemini-wolfhub`](https://www.npmjs.com/package/n8n-nodes-gemini-wolfhub) | 2,155 | Google AI Studio WolfHub: music (Lyria), TTS, Imagen, Veo |
| [`n8n-nodes-gemini-search`](https://www.npmjs.com/package/n8n-nodes-gemini-search) | 1,468 | Search + content generation via the Google Gemini API |
| [`n8n-nodes-crawl4ai-fixed`](https://www.npmjs.com/package/n8n-nodes-crawl4ai-fixed) | 2,105 | Crawl4AI v0.8 — AI web crawler + data extraction |
| [`n8n-nodes-crawl4ai-plus`](https://www.npmjs.com/package/n8n-nodes-crawl4ai-plus) | 1,277 | Crawl4AI v0.8.5 advanced version |
| [`@alephantai/n8n-nodes-alephant`](https://www.npmjs.com/package/@alephantai/n8n-nodes-alephant) | 994 | AI Gateway cost control and analytics |
| [`n8n-nodes-difyai`](https://www.npmjs.com/package/n8n-nodes-difyai) | 18,230 | Dify AI platform (LLM app development) |
| [`n8n-nodes-sap-ai-core-orchestration`](https://www.npmjs.com/package/n8n-nodes-sap-ai-core-orchestration) | 1,634 | SAP AI Core Orchestration |
| [`@langfuse/n8n-nodes-langfuse`](https://www.npmjs.com/package/@langfuse/n8n-nodes-langfuse) | 9,230 | Langfuse — LLM tracing and observability |
| [`@tavily/n8n-nodes-tavily`](https://www.npmjs.com/package/@tavily/n8n-nodes-tavily) | 18,719 | Tavily AI search API |
| [`@brave/n8n-nodes-brave-search`](https://www.npmjs.com/package/@brave/n8n-nodes-brave-search) | 9,503 | Brave Search API AI search |

---

## 💬 Messaging & WhatsApp

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-chatwoot`](https://www.npmjs.com/package/n8n-nodes-chatwoot) | 64,387 | ChatWoot — open-source customer support platform |
| [`n8n-nodes-waha`](https://www.npmjs.com/package/n8n-nodes-waha) | 61,751 | WAHA WhatsApp HTTP API |
| [`n8n-nodes-evo-go`](https://www.npmjs.com/package/n8n-nodes-evo-go) | 58,703 | Evolution Go WhatsApp API (Go-based) |
| [`n8n-nodes-wuzapi`](https://www.npmjs.com/package/n8n-nodes-wuzapi) | 52,380 | Wuzapi WhatsApp Multi-Device REST API |
| [`n8n-nodes-whatsapp`](https://www.npmjs.com/package/n8n-nodes-whatsapp) | 5,613 | WhatsApp Business API |
| [`n8n-nodes-whatsable`](https://www.npmjs.com/package/n8n-nodes-whatsable) | 6,012 | WhatsApp API alternative |
| [`n8n-nodes-fzap`](https://www.npmjs.com/package/n8n-nodes-fzap) | 1,336 | FZAP WhatsApp API |
| [`n8n-nodes-message-sync-ai`](https://www.npmjs.com/package/n8n-nodes-message-sync-ai) | 778 | MessageSync.ai WhatsApp automation |
| [`@respond-io/n8n-nodes-respond-io`](https://www.npmjs.com/package/@respond-io/n8n-nodes-respond-io) | 980 | Respond.io multi-channel messaging |

---

## 🕷️ Web Scraping & Automation

| Package | Monthly | Description |
|------|:-----:|----------|
| [`@apify/n8n-nodes-apify`](https://www.npmjs.com/package/@apify/n8n-nodes-apify) | 46,697 | Apify web scraping platform (official node) |
| [`@nskha/n8n-nodes-scrappey`](https://www.npmjs.com/package/@nskha/n8n-nodes-scrappey) | 24,820 | Scrappey API — cloud-based scraping |
| [`n8n-nodes-puppeteer`](https://www.npmjs.com/package/n8n-nodes-puppeteer) | 22,431 | Browser automation (Chrome/Chromium) |
| [`n8n-nodes-outscraper`](https://www.npmjs.com/package/n8n-nodes-outscraper) | 21,561 | Outscraper API — Google Maps, Amazon scraping |
| [`@mendable/n8n-nodes-firecrawl`](https://www.npmjs.com/package/@mendable/n8n-nodes-firecrawl) | 13,866 | Firecrawl — web scraping + markdown conversion |
| [`@growsalesai/n8n-nodes-datacrazy`](https://www.npmjs.com/package/@growsalesai/n8n-nodes-datacrazy) | 17,341 | DataCrazy data collection |
| [`n8n-nodes-google-map-scraper`](https://www.npmjs.com/package/n8n-nodes-google-map-scraper) | 673 | Google Maps data extraction |
| [`n8n-nodes-scrapeless`](https://www.npmjs.com/package/n8n-nodes-scrapeless) | 1,036 | Scrapeless official node |
| [`n8n-nodes-browseract`](https://www.npmjs.com/package/n8n-nodes-browseract) | 523 | Browser automation |
| [`n8n-nodes-browserless`](https://www.npmjs.com/package/n8n-nodes-browserless) | 7,920 | Browserless headless browser |

---

## 📊 CRM & Sales

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-twenty`](https://www.npmjs.com/package/n8n-nodes-twenty) | 16,981 | Twenty CRM (open source, modern) |
| [`@worktables/n8n-nodes-worktables`](https://www.npmjs.com/package/@worktables/n8n-nodes-worktables) | 2,363 | Monday.com integration |

*Note: HubSpot, Salesforce, Pipedrive, Keap, Mailchimp — these already ship built-in with n8n.*

---

## 💰 Accounting & Finance

| Package | Monthly | Description |
|------|:-----:|----------|
| [`@digital-boss/n8n-nodes-odoo-trigger`](https://www.npmjs.com/package/@digital-boss/n8n-nodes-odoo-trigger) | 73,267 | Odoo ERP trigger |
| [`n8n-nodes-odoo-enhanced`](https://www.npmjs.com/package/n8n-nodes-odoo-enhanced) | 64,221 | Odoo ERP advanced node |
| [`n8n-nodes-htmlcsstopdf`](https://www.npmjs.com/package/n8n-nodes-htmlcsstopdf) | 48,769 | HTML/CSS → PDF (invoices, reports, certificates) |
| [`n8n-nodes-serpapi`](https://www.npmjs.com/package/n8n-nodes-serpapi) | 16,112 | SerpApi — Google search results API |
| [`@mercadopago/n8n-nodes-mercadopago`](https://www.npmjs.com/package/@mercadopago/n8n-nodes-mercadopago) | 15,766 | Mercado Pago payments (Latin America) |

*Note: Stripe, PayPal, QuickBooks, Xero are already built-in.*

---

## ☁️ Cloud & Storage

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-minio`](https://www.npmjs.com/package/n8n-nodes-minio) | 23,019 | MinIO — S3-compatible storage |
| [`n8n-nodes-nextcloud-ext`](https://www.npmjs.com/package/n8n-nodes-nextcloud-ext) | 5,056 | NextCloud extended node |
| [`@winth03/n8n-nodes-minio`](https://www.npmjs.com/package/@winth03/n8n-nodes-minio) | 6,898 | MinIO alternative node |
| [`@crowdin/n8n-nodes-crowdin`](https://www.npmjs.com/package/@crowdin/n8n-nodes-crowdin) | 712 | Crowdin localization management |
| [`@nikolaymatrosov/n8n-nodes-yc`](https://www.npmjs.com/package/@nikolaymatrosov/n8n-nodes-yc) | 669 | Yandex Cloud services |
| [`n8n-nodes-ovh`](https://www.npmjs.com/package/n8n-nodes-ovh) | 897 | OVH API integration |
| [`n8n-nodes-ionos`](https://www.npmjs.com/package/n8n-nodes-ionos) | 895 | IONOS DNS, Domain, Cloud AI, Container |

---

## 📋 Project & Work Tools

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-pdfkit`](https://www.npmjs.com/package/n8n-nodes-pdfkit) | 10,255 | PDF creation and editing |
| [`n8n-nodes-notion-markdown`](https://www.npmjs.com/package/n8n-nodes-notion-markdown) | 830 | Notion block and Markdown conversion |
| [`n8n-nodes-obsidian`](https://www.npmjs.com/package/n8n-nodes-obsidian) | 456 | Work with Obsidian notes |
| [`@docuseal/n8n-nodes-docuseal`](https://www.npmjs.com/package/@docuseal/n8n-nodes-docuseal) | 875 | DocuSeal e-signature platform |
| [`n8n-nodes-pdf-excel`](https://www.npmjs.com/package/n8n-nodes-pdf-excel) | 421 | PDF and Excel file processing |

*Note: GitHub, GitLab, Jira, Linear, Notion, Trello, Asana, Todoist — built-in.*

---

## 🎵 Media & Content

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-palatine-speech`](https://www.npmjs.com/package/n8n-nodes-palatine-speech) | 565,987 | Speech transcription, diarization, sentiment analysis |
| [`@mookielianhd/n8n-nodes-instagram`](https://www.npmjs.com/package/@mookielianhd/n8n-nodes-instagram) | 20,485 | Instagram API |
| [`n8n-nodes-instagram-integrations`](https://www.npmjs.com/package/n8n-nodes-instagram-integrations) | 19,457 | Instagram OAuth2 integration |
| [`n8n-nodes-instagram-token`](https://www.npmjs.com/package/n8n-nodes-instagram-token) | 7,150 | Instagram via access token |
| [`n8n-nodes-powerbi`](https://www.npmjs.com/package/n8n-nodes-powerbi) | 19,328 | Microsoft Power BI API |
| [`n8n-nodes-docx-to-md`](https://www.npmjs.com/package/n8n-nodes-docx-to-md) | 30,772 | DOCX → Markdown conversion |
| [`@neayi/n8n-nodes-mediawiki`](https://www.npmjs.com/package/@neayi/n8n-nodes-mediawiki) | 1,099 | MediaWiki interaction |
| [`n8n-nodes-video-api-hub`](https://www.npmjs.com/package/n8n-nodes-video-api-hub) | 2,545 | Video processing and conversion |
| [`n8n-nodes-ffmpeg-media-tools`](https://www.npmjs.com/package/n8n-nodes-ffmpeg-media-tools) | 2,676 | FFmpeg media tools |
| [`n8n-nodes-fishaudio`](https://www.npmjs.com/package/n8n-nodes-fishaudio) | 3,858 | Audio processing |
| [`@firefliesai/n8n-nodes-fireflies`](https://www.npmjs.com/package/@firefliesai/n8n-nodes-fireflies) | 11,113 | Fireflies.ai meeting notes |
| [`@fresent/n8n-nodes-tiktok`](https://www.npmjs.com/package/@fresent/n8n-nodes-tiktok) | 430 | TikTok API |
| [`@mazix/n8n-nodes-converter-documents`](https://www.npmjs.com/package/@mazix/n8n-nodes-converter-documents) | 29,192 | Document converter |

---

## 🛠️ Other Gold Nodes

Nodes that don't fit a category but are still very useful:

| Package | Monthly | Description |
|------|:-----:|----------|
| [`n8n-nodes-chat-data`](https://www.npmjs.com/package/n8n-nodes-chat-data) | 318,719 | Chatdata — chatbot management, messaging, lead collection |
| [`n8n-nodes-soaprequest`](https://www.npmjs.com/package/n8n-nodes-soaprequest) | 17,575 | SOAP API requests |
| [`n8n-nodes-datadog`](https://www.npmjs.com/package/n8n-nodes-datadog) | 16,479 | Datadog log/monitoring |
| [`n8n-nodes-qrcode`](https://www.npmjs.com/package/n8n-nodes-qrcode) | 1,298 | QR code generation |
| [`n8n-nodes-binance`](https://www.npmjs.com/package/n8n-nodes-binance) | 1,247 | Binance exchange integration |
| [`n8n-nodes-telegram-grammy`](https://www.npmjs.com/package/n8n-nodes-telegram-grammy) | 2,049 | Telegram Grammy — support for 400+ bots |
| [`@probo/n8n-nodes-probo`](https://www.npmjs.com/package/@probo/n8n-nodes-probo) | 3,531 | Probo compliance platform |
| [`n8n-nodes-sqlite3`](https://www.npmjs.com/package/n8n-nodes-sqlite3) | 755 | SQLite3 database queries |
| [`n8n-nodes-merge`](https://www.npmjs.com/package/n8n-nodes-merge) | 1,992 | Data merging tool |
| [`n8n-nodes-gleanclient`](https://www.npmjs.com/package/n8n-nodes-gleanclient) | 1,869 | Glean enterprise search |
| [`@blotato/n8n-nodes-blotato`](https://www.npmjs.com/package/@blotato/n8n-nodes-blotato) | 4,134 | Blotato content assistant |
| [`@muench-dev/n8n-nodes-capacities`](https://www.npmjs.com/package/@muench-dev/n8n-nodes-capacities) | 448 | Capacities note-taking app |

---

## ⚡ Quick Install

Install the 12 most useful packages in one go:

```bash
# Run this in the directory where n8n is installed
cd ~/.n8n  # or your n8n custom nodes directory

npm install \
  n8n-nodes-mcp \
  n8n-nodes-puppeteer \
  n8n-nodes-waha \
  n8n-nodes-chatwoot \
  n8n-nodes-htmlcsstopdf \
  n8n-nodes-deepseek \
  @elevenlabs/n8n-nodes-elevenlabs \
  @apify/n8n-nodes-apify \
  n8n-nodes-twenty \
  n8n-nodes-minio \
  @docuseal/n8n-nodes-docuseal \
  n8n-nodes-palatine-speech

# or use n8n's community nodes feature:
n8n community:install \
  n8n-nodes-mcp \
  n8n-nodes-puppeteer \
  n8n-nodes-waha
```

> To install a community node in n8n: **Settings → Community Nodes → Install**, or via CLI:
> ```bash
> n8n community:install <package-name>
> ```

---

## 📊 Comparison

| Platform | Integration Count | Price | Hosting |
|----------|:-----------------:|:-----:|:-------:|
| **n8n** (built-in) | 439 | Free | Self-hosted |
| **n8n** (+ community) | **~29,965** | Free | Self-hosted |
| Zapier | ~7,000 | $20+/mo | Cloud |
| Make (Integromat) | ~2,000 | $9+/mo | Cloud |

---

## 📝 Note

- This list was compiled by scanning `n8n-nodes-*` and `@*/n8n-nodes-*` packages on the npm registry.
- Out of 29,526 total packages, ~79 were filtered based on 500+ monthly downloads and having a meaningful description.
- The **439 nodes** that ship built-in with n8n (OpenAI, Gmail, Slack, Stripe, GitHub, PostgreSQL, etc.) are not included in this list.
- Local/country-specific payment and messaging providers (Brazil, Vietnam, etc.) have been deliberately filtered out of the list.

---

*Generated: May 2026 · [n8n.io](https://n8n.io) · [npm](https://www.npmjs.com/search?q=n8n-nodes)*
