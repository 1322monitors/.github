# 1322 Monitors

1322 Monitors ([1322.io](https://1322.io)) sends real-time alerts and API feeds of new posts from the accounts you choose on eight sources: X (Twitter), Truth Social, Instagram, YouTube, TikTok, Binance Square, FOMO and news from 21 outlets (plans choose up to 15). Each source has its own WebSocket feed and key, and all of them are managed from one dashboard.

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
| News | Full-text articles from 22 news outlets (all included) | [Quick start](https://1322.io/docs/news) · [Platform](https://1322.io/platforms/news) |

## How delivery works

- **A WebSocket feed and key for each source.** Each source has its own WebSocket feed and its own key. The API keys are on the API access page of your dashboard, and Copy URL on the Workspace page gives the WebSocket URL of each source. Events arrive as JSON. WebSocket delivery is included in X, Instagram and FOMO plans. On Truth Social it is a paid add-on (+$150/month), and on YouTube, TikTok, Binance Square and News a paid add-on (+$100/month); it is included on every source in a Pack. See [pricing](https://1322.io/pricing).
- **REST management.** Add and remove tracked accounts, channels, creators, coins or news outlets for each source over its REST API, or in the dashboard.
- **Discord, Telegram and webhooks.** Events can also go to a Discord channel through the 1322 bot, a Telegram chat through the [1322 Telegram bot](https://1322.io/docs/telegram-bot), or a signed webhook (one destination per source, [guide](https://1322.io/docs/webhooks)). Telegram and signed webhooks depend on account configuration and enabled features.
- **Server-side.** Run your client on your server: your key is private, and the API is not built for browser (CORS) requests.

## Delivery speed

From [1322.io/speed](https://1322.io/speed).

| Source | Delivery |
|---|---|
| X (Twitter) | 150-250ms from publication on X, measured daily |
| X Ultimate (selected accounts, set up by the 1322 team) | ~100ms average, measured daily |
| Truth Social priority lanes (`@realDonaldTrump`, `@WhiteHouse`) | ~50ms average from the moment a post goes public |
| Truth Social regular lanes | 150-250ms |
| Instagram | ~350ms median from the moment a post goes public |
| YouTube | Uploads and Shorts sub-second from the moment they go public; a deletion once confirmed |
| TikTok | Uploads, reposts and go-lives sub-second from the moment they go public or live; a live end follows once it is confirmed |
| Binance Square | Sub-second from the moment a post goes public |
| FOMO | Within seconds |
| News | Sub-second from the moment the article is publicly available; an outlet's own publish time can be earlier than that moment, so 1322 clocks News from public availability |

Network distance from the 1322 WebSocket to your servers adds its own time.

## Example code and clients

Open-source examples, client libraries and reference data in this organization. The examples and clients run against the 1322 WebSocket feeds and need a 1322 key for each source, plus the WebSocket add-on on sources where it is not included ([pricing](https://1322.io/pricing)).

| Repository | What it is |
|---|---|
| [social-monitor-examples](https://github.com/1322monitors/social-monitor-examples) | Copy-paste Python WebSocket consumers, one folder per source |
| [1322-python](https://github.com/1322monitors/1322-python) | Async Python client for all eight sources, with REST management (`pip install 1322-python`) |
| [1322-client](https://github.com/1322monitors/1322-client) | TypeScript/JavaScript client for all eight sources, with typed events, reconnects and tracked-list REST (`npm install 1322-client`) |
| [twitter-websocket-client](https://github.com/1322monitors/twitter-websocket-client) | Minimal Node and Python clients that print each new post from the X accounts you track |
| [truthsocial-stream](https://github.com/1322monitors/truthsocial-stream) | Python monitor for Truth Social posts, retruths and quotes from the accounts you track |
| [instagram-realtime](https://github.com/1322monitors/instagram-realtime) | Node example for posts, Stories, Reels and carousels from public Instagram accounts |
| [binance-square-realtime](https://github.com/1322monitors/binance-square-realtime) | Node and Python clients for new Binance Square posts with their coin pairs |
| [youtube-discord-relay](https://github.com/1322monitors/youtube-discord-relay) | Python relay that posts new videos and Shorts from your YouTube feed to a Discord webhook |
| [tiktok-live-discord](https://github.com/1322monitors/tiktok-live-discord) | Python relay for TikTok go-live alerts in Discord, edited when the LIVE ends |
| [kol-tweet-alert-bot](https://github.com/1322monitors/kol-tweet-alert-bot) | Python bot that spots contract addresses and tickers in tracked X posts and sends a Telegram alert |
| [social-trading-signals](https://github.com/1322monitors/social-trading-signals) | Python harness that hands each new post event to a strategy function you write |
| [prediction-market-router](https://github.com/1322monitors/prediction-market-router) | TypeScript router: X posts in, keyword match and dedupe, JSON out to your own webhook |
| [1322-benchmark](https://github.com/1322monitors/1322-benchmark) | CLI that measures publish-to-delivery timing on a JSON WebSocket feed, with p50/p90 output |
| [1322-signal-observatory](https://github.com/1322monitors/1322-signal-observatory) | Open-source Node and Python Twitter Snowflake latency verifiers plus published 1322 speed profiles (JSON/CSV) |
| [awesome-realtime-social-monitoring](https://github.com/1322monitors/awesome-realtime-social-monitoring) | Curated list of real-time social monitoring APIs, tools and example code |

## Try live payloads without an API key

Stream real 60-second-delayed public events across all eight sources from the keyless sandbox ([1322.io/sandbox](https://1322.io/sandbox)):

```bash
curl -N "https://1322.io/api/v1/sandbox/stream"
```

## Links

- Public sandbox (keyless 60s-delayed SSE & JSON): [1322.io/sandbox](https://1322.io/sandbox)
- Docs: [1322.io/docs](https://1322.io/docs)
- Pricing: [1322.io/pricing](https://1322.io/pricing) (machine-readable: [pricing.md](https://1322.io/pricing.md)) · [2026 X API Cost Calculator](https://1322.io/blog/twitter-api-pricing)
- Platforms: [1322.io/platforms](https://1322.io/platforms)
- Speed & Snowflake latency verification: [1322.io/speed](https://1322.io/speed)
- AI coding agents & MCP (registered as `io.1322/docs`): [Agent quickstart](https://1322.io/agents) · [MCP server](https://1322.io/docs/mcp) · [llms.txt](https://1322.io/llms.txt)
- 简体中文: [概览](https://1322.io/zh) · [定价](https://1322.io/zh/pricing) · [X API](https://1322.io/zh/platforms/x) · [Truth Social](https://1322.io/zh/platforms/truth) · [Instagram](https://1322.io/zh/platforms/instagram) · [Binance Square](https://1322.io/zh/platforms/binance)

[![1322 API Docs MCP connector](https://glama.ai/mcp/connectors/io.1322/docs/badges/score.svg)](https://glama.ai/mcp/connectors/io.1322/docs)

## Plans, evaluation and contact

1322 is a paid service, with one subscription per source. Plans start at $79/month (FOMO Lite); X starts at $250/month for 100 accounts with the WebSocket included. A one-day evaluation is available on request, reviewed by the team, no card ([details](https://1322.io/trial)).

Email [support@1322.io](mailto:support@1322.io), message [@monitors1322](https://t.me/monitors1322) on Telegram or [+1 (307) 466-6068](https://wa.me/13074666068) on WhatsApp, or open a ticket in the [1322 Discord](https://discord.gg/1322). These are the only official 1322 contacts.

<sub>FOMO is an independent social trading app; 1322 is not affiliated with or endorsed by FOMO.</sub>
