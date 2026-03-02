<div align="center">

# 🔍 PulseWatch

### AI-Powered Website Change Monitoring & Instant Alerts

[![Website](https://img.shields.io/badge/Website-pulsewatch.watch-6366f1?style=for-the-badge&logo=google-chrome&logoColor=white)](https://pulsewatch.watch)
[![Product Hunt](https://img.shields.io/badge/Product%20Hunt-Launch-ff6154?style=for-the-badge&logo=producthunt&logoColor=white)](https://www.producthunt.com/products/pulsewatch-2)
[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/pulsewatch-website-monito/jdlclldlophdelagkgmccdmjegjocfpn)

**Monitor any website for changes. Get instant alerts. No CSS selectors needed.**

[🌐 Website](https://pulsewatch.watch) · [📖 API Docs](https://pulsewatch.watch/docs/api) · [📺 Demo Video](https://youtu.be/2SKgV4QqtNg) · [🧩 Chrome Extension](https://chromewebstore.google.com/detail/pulsewatch-website-monito/jdlclldlophdelagkgmccdmjegjocfpn)

</div>

---

## 🤔 The Problem

We all need to track changes on websites — price drops on Amazon, new job postings, API documentation updates, stock availability, or news articles. Existing tools either require complex CSS selectors or are too expensive for what they offer.

## ✨ The Solution

PulseWatch uses AI to make website monitoring effortless:

- **🤖 AI Visual Selector** — GPT-4o analyzes the page screenshot and suggests what to monitor. Just point and click.
- **📝 Plain-Language Summaries** — Instead of "something changed," get a clear summary of *what* changed.
- **📋 40+ Site Templates** — Pre-built selectors for Amazon, eBay, GitHub, LinkedIn, and more.
- **⚡ Instant Notifications** — Email, web push, iOS/Android push, Slack, Discord, or webhooks.
- **🔗 REST API** — Full API access to build your own integrations. [View docs →](https://pulsewatch.watch/docs/api)
- **🧩 Chrome Extension** — Right-click any page → "Monitor with PulseWatch" → done.
- **🌍 9 Languages** — Turkish, English, German, Spanish, French, Arabic, Japanese, Korean, Chinese.
- **📱 Cross-Platform** — Web app, iOS, Android, and Chrome extension.

## 🚀 How It Works

1. **Add a URL** — Paste any webpage URL you want to monitor
2. **Select what to track** — Use AI suggestions, point-and-click, or choose from templates
3. **Get notified** — Receive instant alerts when changes are detected with AI-powered summaries

## 💰 Pricing

| Plan | Monthly | Monitors | Check Interval | Features |
|------|---------|----------|----------------|----------|
| **Free** | $0 | 2 | Daily | Basic monitoring |
| **Starter** | $8.99 | 15 | 30 min | AI summaries, integrations |
| **Pro** | $18.99 | 50 | 5 min | API access, priority support |
| **Business** | $38.99 | 200 | 1 min | Webhooks, advanced features |

## 🔌 API Quick Start
```bash
# List all monitors
curl -H "X-API-Key: YOUR_KEY" https://api.pulsewatch.watch/api/watches

# Create a new monitor
curl -X POST -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","name":"My Monitor"}' \
  https://api.pulsewatch.watch/api/watches
```

📖 [Full API Documentation →](https://pulsewatch.watch/docs/api)

## 🔗 Links

| Resource | Link |
|----------|------|
| 🌐 Website | [pulsewatch.watch](https://pulsewatch.watch) |
| 📖 API Docs | [pulsewatch.watch/docs/api](https://pulsewatch.watch/docs/api) |
| 📺 Demo Video | [YouTube](https://youtu.be/2SKgV4QqtNg) |
| 🧩 Chrome Extension | [Chrome Web Store](https://chromewebstore.google.com/detail/pulsewatch-website-monito/jdlclldlophdelagkgmccdmjegjocfpn) |
| 🏹 Product Hunt | [Product Hunt](https://www.producthunt.com/products/pulsewatch-2) |
| 📰 Blog | [Dev.to](https://dev.to/karacatr/i-built-an-ai-powered-website-monitor-heres-how-it-works-3n2c) |

## 📄 License

PulseWatch is a commercial product. This repository serves as the public project page and documentation hub.

---

<div align="center">

**Built with ❤️ by [Ahmet Karaca](https://github.com/KaracaTR)**

⭐ Star this repo if you find PulseWatch useful!

</div>
