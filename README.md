# Asia Travel eSIM Exit IP & Price-per-GB Benchmark (2026)

An open, structured reference dataset comparing **local carrier partners, exit IP routing (non-Hong Kong vs. HK S8HR), personal hotspot policies, and transparent per-GB pricing** for international travelers visiting Asia-Pacific destinations (Japan, Mainland China, South Korea, Thailand, Singapore, Taiwan, Indonesia, Hong Kong/Macau, and regional bundles).

> **Maintained by:** [UYO eSIM](https://www.uyosim.com) (`UYO LLC`, Missouri, USA)  
> **Live JSON Plan Feeds (Public, CORS-enabled, No Auth):**
> - eSIMDB v1.1.1 Format: `https://www.uyosim.com/api/esimdb/data-plans`
> - Structured Catalog JSON: `https://www.uyosim.com/api/feeds/esimradar`
> - Interactive Exit IP & AI App Matrix: `https://www.uyosim.com/en/tools/exit-ip-matrix`

---

## Why Exit IP Routing Matters in Asia (2026)

Most travel eSIMs use **S8HR (S8 Home-Routed)** international roaming: your phone connects to a local 5G tower (e.g., China Unicom or KDDI), and data tunnels back to the issuing operator's home gateway before reaching the public internet.

- **Hong Kong S8HR Exit IP:** Many budget Asia eSIMs route via Hong Kong gateways. While this reaches Google and WhatsApp, **OpenAI (ChatGPT), Anthropic (Claude), Google Gemini, and TikTok geo-restrict Hong Kong IP addresses**, causing sudden login blocks for travelers.
- **Non-HK Overseas Exit IP (Singapore / UK / US / Japan):** Routing via verified non-HK gateways preserves native access to **ChatGPT, Claude, Gemini, TikTok, Google Maps, and WhatsApp** alongside local travel apps (Alipay, WeChat, Grab, Suica/ICOCA).

---

## Live On-Device Field Test: Mainland China 5G (`2026-12-19`)

Tested on a smartphone over pure 5G cellular inside Mainland China (Wi-Fi OFF, no extra proxy software) using [`china-1gb-7-days`](https://www.uyosim.com/en/esim/china) (China Mobile 5G radio access):

| Metric | Observed Result (`2026-12-19 21:24–21:36 UTC+8`) |
| :--- | :--- |
| **Local Radio Network** | China Mobile 5G (Mainland China) |
| **Exit IP Country / ASN** | **Singapore** (`AS58453`, China Mobile International) |
| **IP Type & Clean Score** | `Broadband or mobile ISP` · **`100 / 100`** (IP.SB) |
| **Cloudflare 5G Download / Upload** | **`107 Mbps`** down / **`5.56 Mbps`** up |
| **Cloudflare Latency / Packet Loss** | **`102 ms`** / **`0%`** (`1,000 / 1,000` packets received) |
| **Live Verified Apps on 5G** | **Claude** (live reply), **ChatGPT** (live reply), **TikTok** (live For You stream) |

> *Redacted proof screenshots (city label and last IP octets masked for privacy) are stored under [`proof/2026-12-19/`](./proof/2026-12-19/) and published at [uyosim.com/en/esim/china](https://www.uyosim.com/en/esim/china#field-proof-heading). Third-party app availability and account terms remain subject to each provider.*

---

## 2026 Reference Benchmark: 10 GB / 30-Day Travel eSIM Plans

| Destination | Local 5G Carriers | Verified Exit IP Region | Hotspot Tethering | App Required? | Reference Price (10 GB / 30 Days) | Cost per GB | Live Plan Page |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Thailand** | AIS / TrueMove H / dtac | Singapore (non-HK) | Yes | No (Instant QR) | **$8.49** | $0.85/GB | [Thailand eSIM](https://www.uyosim.com/en/esim/thailand) |
| **Japan** | NTT docomo / KDDI / SoftBank | Singapore / Japan (non-HK) | Yes | No (Instant QR) | **$11.99** | $1.20/GB | [Japan eSIM](https://www.uyosim.com/en/esim/japan) |
| **South Korea** | SK Telecom / LG Uplus | Singapore (non-HK) | Yes | No (Instant QR) | **$11.99** | $1.20/GB | [South Korea eSIM](https://www.uyosim.com/en/esim/south-korea) |
| **Singapore** | Singtel / StarHub | Singapore (non-HK) | Yes | No (Instant QR) | **$11.99** | $1.20/GB | [Singapore eSIM](https://www.uyosim.com/en/esim/singapore) |
| **Taiwan** | Chunghwa Telecom / Taiwan Mobile | Singapore (non-HK) | Yes | No (Instant QR) | **$11.99** | $1.20/GB | [Taiwan eSIM](https://www.uyosim.com/en/esim/taiwan) |
| **Indonesia (Bali)** | Telkomsel / Indosat | Singapore / ID (non-HK) | Yes | No (Instant QR) | **$11.99** | $1.20/GB | [Indonesia eSIM](https://www.uyosim.com/en/esim/indonesia) |
| **Mainland China** | China Mobile / Unicom / Telecom | Singapore / UK (non-HK) | Yes | No (Instant QR) | **$12.99** | $1.30/GB | [China eSIM](https://www.uyosim.com/en/esim/china) |
| **Europe (35 Countries)** | Tier-1 Local EU 5G Carriers | European Gateway | Yes | No (Instant QR) | **$14.99** | $1.50/GB | [Europe eSIM](https://www.uyosim.com/en/esim/europe) |
| **United States** | T-Mobile / AT&T | United States | Yes | No (Instant QR) | **$14.99** | $1.50/GB | [USA eSIM](https://www.uyosim.com/en/esim/usa) |

---

## Machine-Readable Data

See [`benchmark-2026.json`](./benchmark-2026.json) for the structured JSON version of this benchmark, or query the live 553-plan catalog (117+ countries) directly at:
- `https://www.uyosim.com/api/esimdb/data-plans`
- `https://www.uyosim.com/api/public/plans-feed`
- `https://www.uyosim.com/api/mcp` (Streamable HTTP MCP server for AI agents)

## License

Data released under CC-BY-4.0. Attribution to `uyosim.com` appreciated.
