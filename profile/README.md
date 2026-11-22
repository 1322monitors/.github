# 1322 Monitors

1322 sends real-time alerts and API feeds of new posts from the accounts you choose on eight sources, all managed from one dashboard.

## Sources

| Source | What arrives | Docs |
|---|---|---|
| X (Twitter) | Posts, replies, quotes and reposts, deletes, profile, follow and pin changes | [Quick start](https://1322.io/docs/x) · [Platform](https://1322.io/platforms/x) |
| Truth Social | Posts, retruths and quotes | [Quick start](https://1322.io/docs/truth) · [Platform](https://1322.io/platforms/truth) |
| Instagram | Posts, Reels, Stories and carousels | [Quick start](https://1322.io/docs/instagram) · [Platform](https://1322.io/platforms/instagram) |
| YouTube | New videos and Shorts, thumbnail upgrades and deletions | [Quick start](https://1322.io/docs/youtube) · [Platform](https://1322.io/platforms/youtube) |
| TikTok | Uploads, reposts and LIVE start and end | [Quick start](https://1322.io/docs/tiktok) · [Platform](https://1322.io/platforms/tiktok) |
| Binance Square | Posts with coin pairs, hashtags and sentiment, plus pin changes | [Quick start](https://1322.io/docs/binance) · [Platform](https://1322.io/platforms/binance) |
| FOMO | Theses and trades for the users and coins you track, plus token verifications and the other FOMO feed signals you subscribe to | [Quick start](https://1322.io/docs/fomo) · [Platform](https://1322.io/platforms/fomo) |
| News | Full-text articles from the news outlets you subscribe to (15+ outlets available) | [Quick start](https://1322.io/docs/news) · [Platform](https://1322.io/platforms/news) |

## How delivery works

- **A WebSocket feed and key for each source.** Each source has its own WebSocket feed and its own key, shown on the API access page of your dashboard. Events arrive as JSON. WebSocket access is included or an add-on depending on the source; see [pricing](https://1322.io/pricing).
- **REST management.** Add and remove tracked accounts, channels, creators, coins or news feeds for each source over its REST API, or in the dashboard.
- **Webhooks, Discord and Telegram.** Events can also go to a signed webhook (one destination per source, [guide](https://1322.io/docs/webhooks)), a Discord channel through the 1322 bot, or a Telegram chat through the [1322 Telegram bot](https://1322.io/docs/telegram-bot).
- **Server-side.** Run your client on your server: your key is private, and the API is not built for browser (CORS) requests.

## Published speed profiles

From [1322.io/speed](https://1322.io/speed). The published number is a typical operating range or average for the named delivery lane.

| Lane | Published profile |
|---|---|
| X / Twitter Standard | 150-250ms typical |
| X / Twitter Ultimate | ~100ms average (selected, manually provisioned X accounts) |
| Instagram Standard | ~350ms median |
| Truth Social Standard | 150-250ms typical |
| Truth Social Priority | ~50ms average (dedicated priority watch lanes) |

Binance Square, YouTube, TikTok and News run in real time and are typically sub-second; 1322 does not publish a millisecond figure for them or for FOMO.

## Example code and clients

Open-source examples, client libraries and reference data in this organization. The examples and clients run against the 1322 feeds and need a 1322 API key.

| Repository | What it is |
|---|---|
| [social-monitor-examples](https://github.com/1322monitors/social-monitor-examples) | Copy-paste Python WebSocket consumers, one folder per source |
| [1322-python](https://github.com/1322monitors/1322-python) | Async Python client for the X, Truth Social, Instagram, YouTube, Binance Square and News feeds, with REST management (`pip install 1322-python`) |
| [1322-client](https://github.com/1322monitors/1322-client) | TypeScript/JavaScript client for the X, Truth Social, Instagram, YouTube, Binance Square and News feeds, with typed events, reconnects and tracked-list REST (`npm install 1322-client`) |
| [twitter-websocket-client](https://github.com/1322monitors/twitter-websocket-client) | Minimal Node and Python clients that print each new post from the X accounts you track |
| [truthsocial-stream](https://github.com/1322monitors/truthsocial-stream) | Python monitor for Truth Social posts, retruths and quotes from the accounts you track |
| [instagram-realtime](https://github.com/1322monitors/instagram-realtime) | Node example for posts, Stories, Reels and carousels from public Instagram accounts |
| [binance-square-realtime](https://github.com/1322monitors/binance-square-realtime) | Node and Python clients for new Binance Square posts with their coin pairs |
| [kol-tweet-alert-bot](https://github.com/1322monitors/kol-tweet-alert-bot) | Python bot that spots contract addresses and tickers in tracked X posts and sends a Telegram alert |
| [social-trading-signals](https://github.com/1322monitors/social-trading-signals) | Python harness that hands each new post event to a strategy function you write |
| [prediction-market-router](https://github.com/1322monitors/prediction-market-router) | TypeScript router: X posts in, keyword match and dedupe, JSON out to your own webhook |
| [1322-benchmark](https://github.com/1322monitors/1322-benchmark) | CLI that measures publish-to-delivery timing on a JSON WebSocket feed, with p50/p90 output |
| [1322-signal-observatory](https://github.com/1322monitors/1322-signal-observatory) | The published 1322 speed profiles as JSON and CSV, with the methodology |
| [awesome-realtime-social-monitoring](https://github.com/1322monitors/awesome-realtime-social-monitoring) | Curated list of real-time social monitoring APIs, tools and example code |

## Links

- Docs: [1322.io/docs](https://1322.io/docs)
- Pricing: [1322.io/pricing](https://1322.io/pricing) (machine-readable: [pricing.md](https://1322.io/pricing.md))
- Platforms: [1322.io/platforms](https://1322.io/platforms)
- Docs for AI tools: [MCP server](https://1322.io/docs/mcp) · [llms.txt](https://1322.io/llms.txt)

## Evaluation and contact

1322 is a paid service. A one-day evaluation is available on request, reviewed by the team, no card ([details](https://1322.io/trial)).

Email [support@1322.io](mailto:support@1322.io) or open a ticket in the [1322 Discord](https://discord.gg/1322).

<sub>FOMO is an independent social trading app; 1322 is not affiliated with or endorsed by FOMO.</sub>
