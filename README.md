# 📦 n8n Community Node Paket Rehberi

[n8n](https://n8n.io) — **439 built-in node** ile gelen açık kaynak otomasyon platformu.
Bunun üzerine npm'de **29.526 community node paketi** daha var. Bu repo, o 29.526 paket içinden **en kullanışlı olanları** kategorilere ayırarak listeler.

> 📥 Aylık indirme sayıları npm registry'den alınmıştır (Mayıs 2026).

---

## 📋 İçindekiler

- [🚀 Olmazsa Olmazlar (Top 10)](#-olmazsa-olmazlar-top-10)
- [🤖 AI / LLM](#-ai--llm)
- [💬 İletişim & WhatsApp](#-i̇letişim--whatsapp)
- [🕷️ Web Scraping & Otomasyon](#️-web-scraping--otomasyon)
- [📊 CRM & Satış](#-crm--satış)
- [💰 Muhasebe & Finans](#-muhasebe--finans)
- [☁️ Bulut & Depolama](#️-bulut--depolama)
- [📋 Proje & İş Araçları](#-proje--i̇ş-araçları)
- [🎵 Medya & İçerik](#-medya--i̇çerik)
- [🛠️ Diğer Altın Node'lar](#️-diğer-altın-nodelar)
- [⚡ Hızlı Kurulum](#-hızlı-kurulum)

---

## 🚀 Olmazsa Olmazlar (Top 10)

Bu 10 paket ile neredeyse her işi otomatize edebilirsin:

| # | Paket | Aylık İnd. | Açıklama |
|:-:|------|:--------:|----------|
| 1 | [`n8n-nodes-mcp`](https://www.npmjs.com/package/n8n-nodes-mcp) | 137.069 | **MCP Server** — Claude/Codex/Gemini ile konuşur |
| 2 | [`n8n-nodes-puppeteer`](https://www.npmjs.com/package/n8n-nodes-puppeteer) | 22.431 | Browser otomasyonu (tıklama, form doldurma, screenshot) |
| 3 | [`n8n-nodes-waha`](https://www.npmjs.com/package/n8n-nodes-waha) | 61.751 | WhatsApp HTTP API — mesaj gönder/al |
| 4 | [`n8n-nodes-chatwoot`](https://www.npmjs.com/package/n8n-nodes-chatwoot) | 64.387 | Açık kaynak müşteri destek platformu |
| 5 | [`n8n-nodes-htmlcsstopdf`](https://www.npmjs.com/package/n8n-nodes-htmlcsstopdf) | 48.769 | HTML/CSS → PDF (fatura, rapor, sertifika) |
| 6 | [`n8n-nodes-deepseek`](https://www.npmjs.com/package/n8n-nodes-deepseek) | 9.895 | DeepSeek AI — OpenAI'ye ucuz alternatif |
| 7 | [`@elevenlabs/n8n-nodes-elevenlabs`](https://www.npmjs.com/package/@elevenlabs/n8n-nodes-elevenlabs) | 34.910 | AI ses sentezi |
| 8 | [`@apify/n8n-nodes-apify`](https://www.npmjs.com/package/@apify/n8n-nodes-apify) | 46.697 | Web scraping platformu (Apify) |
| 9 | [`n8n-nodes-twenty`](https://www.npmjs.com/package/n8n-nodes-twenty) | 16.981 | Twenty CRM (açık kaynak) |
| 10 | [`n8n-nodes-minio`](https://www.npmjs.com/package/n8n-nodes-minio) | 23.019 | MinIO (S3-uyumlu depolama) |

---

## 🤖 AI / LLM

AI servisleri, LLM'ler, transkripsiyon ve içerik üretimi node'ları.

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-mcp`](https://www.npmjs.com/package/n8n-nodes-mcp) | 137.069 | MCP (Model Context Protocol) — Claude/Codex ile doğrudan iletişim |
| [`n8n-nodes-transcript-lol`](https://www.npmjs.com/package/n8n-nodes-transcript-lol) | 57.388 | AI destekli ses/video transkripsiyon |
| [`@elevenlabs/n8n-nodes-elevenlabs`](https://www.npmjs.com/package/@elevenlabs/n8n-nodes-elevenlabs) | 34.910 | ElevenLabs ses sentezi — metinden konuşmaya |
| [`n8n-nodes-deepseek`](https://www.npmjs.com/package/n8n-nodes-deepseek) | 9.895 | DeepSeek AI — OpenAI API ile uyumlu, çok daha ucuz |
| [`n8n-nodes-gemini-wolfhub`](https://www.npmjs.com/package/n8n-nodes-gemini-wolfhub) | 2.155 | Google AI Studio WolfHub: müzik (Lyria), TTS, Imagen, Veo |
| [`n8n-nodes-gemini-search`](https://www.npmjs.com/package/n8n-nodes-gemini-search) | 1.468 | Google Gemini API ile arama + içerik üretimi |
| [`n8n-nodes-crawl4ai-fixed`](https://www.npmjs.com/package/n8n-nodes-crawl4ai-fixed) | 2.105 | Crawl4AI v0.8 — AI web crawler + veri çekme |
| [`n8n-nodes-crawl4ai-plus`](https://www.npmjs.com/package/n8n-nodes-crawl4ai-plus) | 1.277 | Crawl4AI v0.8.5 gelişmiş sürüm |
| [`@alephantai/n8n-nodes-alephant`](https://www.npmjs.com/package/@alephantai/n8n-nodes-alephant) | 994 | AI Gateway maliyet kontrolü, analitik |
| [`n8n-nodes-difyai`](https://www.npmjs.com/package/n8n-nodes-difyai) | 18.230 | Dify AI platformu (LLM uygulama geliştirme) |
| [`n8n-nodes-sap-ai-core-orchestration`](https://www.npmjs.com/package/n8n-nodes-sap-ai-core-orchestration) | 1.634 | SAP AI Core Orchestration |
| [`@langfuse/n8n-nodes-langfuse`](https://www.npmjs.com/package/@langfuse/n8n-nodes-langfuse) | 9.230 | Langfuse — LLM izleme ve gözlemleme |
| [`@tavily/n8n-nodes-tavily`](https://www.npmjs.com/package/@tavily/n8n-nodes-tavily) | 18.719 | Tavily AI arama API'si |
| [`@brave/n8n-nodes-brave-search`](https://www.npmjs.com/package/@brave/n8n-nodes-brave-search) | 9.503 | Brave Search API AI arama |

---

## 💬 İletişim & WhatsApp

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-chatwoot`](https://www.npmjs.com/package/n8n-nodes-chatwoot) | 64.387 | ChatWoot — açık kaynak müşteri destek platformu |
| [`n8n-nodes-waha`](https://www.npmjs.com/package/n8n-nodes-waha) | 61.751 | WAHA WhatsApp HTTP API |
| [`n8n-nodes-evo-go`](https://www.npmjs.com/package/n8n-nodes-evo-go) | 58.703 | Evolution Go WhatsApp API (Go tabanlı) |
| [`n8n-nodes-wuzapi`](https://www.npmjs.com/package/n8n-nodes-wuzapi) | 52.380 | Wuzapi WhatsApp Multi-Device REST API |
| [`n8n-nodes-whatsapp`](https://www.npmjs.com/package/n8n-nodes-whatsapp) | 5.613 | WhatsApp Business API |
| [`n8n-nodes-whatsable`](https://www.npmjs.com/package/n8n-nodes-whatsable) | 6.012 | WhatsApp API alternatifi |
| [`n8n-nodes-fzap`](https://www.npmjs.com/package/n8n-nodes-fzap) | 1.336 | FZAP WhatsApp API |
| [`n8n-nodes-message-sync-ai`](https://www.npmjs.com/package/n8n-nodes-message-sync-ai) | 778 | MessageSync.ai WhatsApp otomasyon |
| [`@respond-io/n8n-nodes-respond-io`](https://www.npmjs.com/package/@respond-io/n8n-nodes-respond-io) | 980 | Respond.io çoklu kanal mesajlaşma |

---

## 🕷️ Web Scraping & Otomasyon

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`@apify/n8n-nodes-apify`](https://www.npmjs.com/package/@apify/n8n-nodes-apify) | 46.697 | Apify web scraping platformu (resmi node) |
| [`@nskha/n8n-nodes-scrappey`](https://www.npmjs.com/package/@nskha/n8n-nodes-scrappey) | 24.820 | Scrappey API — bulut tabanlı scraping |
| [`n8n-nodes-puppeteer`](https://www.npmjs.com/package/n8n-nodes-puppeteer) | 22.431 | Browser otomasyonu (Chrome/Chromium) |
| [`n8n-nodes-outscraper`](https://www.npmjs.com/package/n8n-nodes-outscraper) | 21.561 | Outscraper API — Google Maps, Amazon scraping |
| [`@mendable/n8n-nodes-firecrawl`](https://www.npmjs.com/package/@mendable/n8n-nodes-firecrawl) | 13.866 | Firecrawl — web scraping + markdown dönüşümü |
| [`@growsalesai/n8n-nodes-datacrazy`](https://www.npmjs.com/package/@growsalesai/n8n-nodes-datacrazy) | 17.341 | DataCrazy veri toplama |
| [`n8n-nodes-google-map-scraper`](https://www.npmjs.com/package/n8n-nodes-google-map-scraper) | 673 | Google Maps veri çekme |
| [`n8n-nodes-scrapeless`](https://www.npmjs.com/package/n8n-nodes-scrapeless) | 1.036 | Scrapeless resmi node |
| [`n8n-nodes-browseract`](https://www.npmjs.com/package/n8n-nodes-browseract) | 523 | Browser otomasyonu |
| [`n8n-nodes-browserless`](https://www.npmjs.com/package/n8n-nodes-browserless) | 7.920 | Browserless headless browser |

---

## 📊 CRM & Satış

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-twenty`](https://www.npmjs.com/package/n8n-nodes-twenty) | 16.981 | Twenty CRM (açık kaynak, modern) |
| [`@worktables/n8n-nodes-worktables`](https://www.npmjs.com/package/@worktables/n8n-nodes-worktables) | 2.363 | Monday.com entegrasyonu |

*Not: HubSpot, Salesforce, Pipedrive, Keap, Mailchimp — bunlar zaten n8n built-in olarak geliyor.*

---

## 💰 Muhasebe & Finans

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`@digital-boss/n8n-nodes-odoo-trigger`](https://www.npmjs.com/package/@digital-boss/n8n-nodes-odoo-trigger) | 73.267 | Odoo ERP tetikleyici |
| [`n8n-nodes-odoo-enhanced`](https://www.npmjs.com/package/n8n-nodes-odoo-enhanced) | 64.221 | Odoo ERP gelişmiş node |
| [`n8n-nodes-htmlcsstopdf`](https://www.npmjs.com/package/n8n-nodes-htmlcsstopdf) | 48.769 | HTML/CSS → PDF (fatura, rapor, sertifika) |
| [`n8n-nodes-serpapi`](https://www.npmjs.com/package/n8n-nodes-serpapi) | 16.112 | SerpApi — Google arama sonuçları API |
| [`@mercadopago/n8n-nodes-mercadopago`](https://www.npmjs.com/package/@mercadopago/n8n-nodes-mercadopago) | 15.766 | Mercado Pago ödeme (Latin Amerika) |

*Not: Stripe, PayPal, QuickBooks, Xero zaten built-in.*

---

## ☁️ Bulut & Depolama

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-minio`](https://www.npmjs.com/package/n8n-nodes-minio) | 23.019 | MinIO — S3-uyumlu depolama |
| [`n8n-nodes-nextcloud-ext`](https://www.npmjs.com/package/n8n-nodes-nextcloud-ext) | 5.056 | NextCloud genişletilmiş node |
| [`@winth03/n8n-nodes-minio`](https://www.npmjs.com/package/@winth03/n8n-nodes-minio) | 6.898 | MinIO alternatif node |
| [`@crowdin/n8n-nodes-crowdin`](https://www.npmjs.com/package/@crowdin/n8n-nodes-crowdin) | 712 | Crowdin lokalizasyon yönetimi |
| [`@nikolaymatrosov/n8n-nodes-yc`](https://www.npmjs.com/package/@nikolaymatrosov/n8n-nodes-yc) | 669 | Yandex Cloud servisleri |
| [`n8n-nodes-ovh`](https://www.npmjs.com/package/n8n-nodes-ovh) | 897 | OVH API entegrasyonu |
| [`n8n-nodes-ionos`](https://www.npmjs.com/package/n8n-nodes-ionos) | 895 | IONOS DNS, Domain, Cloud AI, Container |

---

## 📋 Proje & İş Araçları

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-pdfkit`](https://www.npmjs.com/package/n8n-nodes-pdfkit) | 10.255 | PDF oluşturma ve düzenleme |
| [`n8n-nodes-notion-markdown`](https://www.npmjs.com/package/n8n-nodes-notion-markdown) | 830 | Notion blok ve Markdown dönüşümü |
| [`n8n-nodes-obsidian`](https://www.npmjs.com/package/n8n-nodes-obsidian) | 456 | Obsidian notları ile çalışma |
| [`@docuseal/n8n-nodes-docuseal`](https://www.npmjs.com/package/@docuseal/n8n-nodes-docuseal) | 875 | DocuSeal e-imza platformu |
| [`n8n-nodes-pdf-excel`](https://www.npmjs.com/package/n8n-nodes-pdf-excel) | 421 | PDF ve Excel dosya işleme |

*Not: GitHub, GitLab, Jira, Linear, Notion, Trello, Asana, Todoist — built-in.*

---

## 🎵 Medya & İçerik

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-palatine-speech`](https://www.npmjs.com/package/n8n-nodes-palatine-speech) | 565.987 | Konuşma transkripsiyon, diarization, duygu analizi |
| [`@mookielianhd/n8n-nodes-instagram`](https://www.npmjs.com/package/@mookielianhd/n8n-nodes-instagram) | 20.485 | Instagram API |
| [`n8n-nodes-instagram-integrations`](https://www.npmjs.com/package/n8n-nodes-instagram-integrations) | 19.457 | Instagram OAuth2 entegrasyonu |
| [`n8n-nodes-instagram-token`](https://www.npmjs.com/package/n8n-nodes-instagram-token) | 7.150 | Instagram access token ile |
| [`n8n-nodes-powerbi`](https://www.npmjs.com/package/n8n-nodes-powerbi) | 19.328 | Microsoft Power BI API |
| [`n8n-nodes-docx-to-md`](https://www.npmjs.com/package/n8n-nodes-docx-to-md) | 30.772 | DOCX → Markdown dönüşümü |
| [`@neayi/n8n-nodes-mediawiki`](https://www.npmjs.com/package/@neayi/n8n-nodes-mediawiki) | 1.099 | MediaWiki etkileşimi |
| [`n8n-nodes-video-api-hub`](https://www.npmjs.com/package/n8n-nodes-video-api-hub) | 2.545 | Video işleme, dönüştürme |
| [`n8n-nodes-ffmpeg-media-tools`](https://www.npmjs.com/package/n8n-nodes-ffmpeg-media-tools) | 2.676 | FFmpeg medya araçları |
| [`n8n-nodes-fishaudio`](https://www.npmjs.com/package/n8n-nodes-fishaudio) | 3.858 | Ses işleme |
| [`@firefliesai/n8n-nodes-fireflies`](https://www.npmjs.com/package/@firefliesai/n8n-nodes-fireflies) | 11.113 | Fireflies.ai toplantı notları |
| [`@fresent/n8n-nodes-tiktok`](https://www.npmjs.com/package/@fresent/n8n-nodes-tiktok) | 430 | TikTok API |
| [`@mazix/n8n-nodes-converter-documents`](https://www.npmjs.com/package/@mazix/n8n-nodes-converter-documents) | 29.192 | Belge dönüştürücü |

---

## 🛠️ Diğer Altın Node'lar

Kategorize edilemeyen ama çok kullanışlı node'lar:

| Paket | Aylık | Açıklama |
|------|:-----:|----------|
| [`n8n-nodes-chat-data`](https://www.npmjs.com/package/n8n-nodes-chat-data) | 318.719 | Chatdata — chatbot yönetimi, mesaj, lead toplama |
| [`n8n-nodes-soaprequest`](https://www.npmjs.com/package/n8n-nodes-soaprequest) | 17.575 | SOAP API istekleri |
| [`n8n-nodes-datadog`](https://www.npmjs.com/package/n8n-nodes-datadog) | 16.479 | Datadog log/monitoring |
| [`n8n-nodes-qrcode`](https://www.npmjs.com/package/n8n-nodes-qrcode) | 1.298 | QR kod oluşturma |
| [`n8n-nodes-binance`](https://www.npmjs.com/package/n8n-nodes-binance) | 1.247 | Binance borsa entegrasyonu |
| [`n8n-nodes-telegram-grammy`](https://www.npmjs.com/package/n8n-nodes-telegram-grammy) | 2.049 | Telegram Grammy — 400+ bot desteği |
| [`@probo/n8n-nodes-probo`](https://www.npmjs.com/package/@probo/n8n-nodes-probo) | 3.531 | Probo uyumluluk platformu |
| [`n8n-nodes-sqlite3`](https://www.npmjs.com/package/n8n-nodes-sqlite3) | 755 | SQLite3 veritabanı sorguları |
| [`n8n-nodes-merge`](https://www.npmjs.com/package/n8n-nodes-merge) | 1.992 | Veri birleştirme aracı |
| [`n8n-nodes-gleanclient`](https://www.npmjs.com/package/n8n-nodes-gleanclient) | 1.869 | Glean kurumsal arama |
| [`@blotato/n8n-nodes-blotato`](https://www.npmjs.com/package/@blotato/n8n-nodes-blotato) | 4.134 | Blotato içerik asistanı |
| [`@muench-dev/n8n-nodes-capacities`](https://www.npmjs.com/package/@muench-dev/n8n-nodes-capacities) | 448 | Capacities not uygulaması |

---

## ⚡ Hızlı Kurulum

En çok işe yarayacak 12 paketi tek seferde yükle:

```bash
# n8n'in kurulu olduğu dizinde çalıştır
cd ~/.n8n  # veya n8n custom nodes dizini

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

# veya n8n community nodes özelliğini kullan:
n8n community:install \
  n8n-nodes-mcp \
  n8n-nodes-puppeteer \
  n8n-nodes-waha
```

> n8n'de community node yüklemek için: **Settings → Community Nodes → Install** veya CLI:
> ```bash
> n8n community:install <paket-adi>
> ```

---

## 📊 Karşılaştırma

| Platform | Entegrasyon Sayısı | Fiyat | Hosting |
|----------|:-----------------:|:-----:|:-------:|
| **n8n** (built-in) | 439 | Ücretsiz | Kendi sunucun |
| **n8n** (+ community) | **~29.965** | Ücretsiz | Kendi sunucun |
| Zapier | ~7.000 | $20+/ay | Bulut |
| Make (Integromat) | ~2.000 | $9+/ay | Bulut |

---

## 📝 Not

- Bu liste npm registry'deki `n8n-nodes-*` ve `@*/n8n-nodes-*` paketlerinin taranmasıyla oluşturulmuştur.
- Toplam 29.526 paket içinden aylık indirmesi 500+ olan ve anlamlı açıklaması bulunan ~79 paket filtrelenmiştir.
- n8n built-in olarak gelen **439 node** (OpenAI, Gmail, Slack, Stripe, GitHub, PostgreSQL, vb.) bu listeye dahil değildir.
- Listede yerel/ülkeye özel (Brezilya, Vietnam vb.) ödeme ve iletişim sağlayıcıları bilinçli olarak filtrelenmiştir.

---

*Oluşturulma: Mayıs 2026 · [n8n.io](https://n8n.io) · [npm](https://www.npmjs.com/search?q=n8n-nodes)*
