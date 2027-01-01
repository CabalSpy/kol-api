# KOL API: KOL, Smart Money, Whale, Deployer, Sniper & Insider Data for Solana and EVM

[![Chains](https://img.shields.io/badge/chains-Solana%20%7C%20Ethereum%20%7C%20BNB%20%7C%20Base%20%7C%20Robinhood%20%7C%20Elysium-brightgreen?style=flat-square)](#coverage)
[![Wallets](https://img.shields.io/badge/labeled%20wallets-6%2C700%2B-blue?style=flat-square)](#coverage)
[![Deployers](https://img.shields.io/badge/token%20deployers-546%2C000%2B-blue?style=flat-square)](#deployer-api)
[![Free tier](https://img.shields.io/badge/free%20tier-yes-success?style=flat-square)](https://apidashboard.cabalspy.xyz/register)
[![Docs](https://img.shields.io/badge/docs-docs.cabalspy.xyz-informational?style=flat-square)](https://docs.cabalspy.xyz/)

**See what crypto KOLs (Key Opinion Leaders), smart money wallets and whales buy and sell, in real time, and who launched, sniped or holds the token as an insider.** One API for **Solana, BNB Chain, Base, Ethereum, Robinhood Chain and Elysium**: REST, WebSocket, webhooks, SDKs for TypeScript, Python and Rust, and an MCP server for AI agents.

| Data | What you get | Chains |
|---|---|---|
| **[KOL API](https://www.cabalspy.xyz/kol-api/)** | 3,400+ KOL wallets with name, picture and X profile: live trades, holdings, PnL, win rate, leaderboards | all 6 |
| **[Smart Money API](https://www.cabalspy.xyz/smart-money-api/)** | 3,200+ smart money wallets, picked by their on-chain track record, with the same data | all 6 |
| **Whale wallets** | 25+ whales with trades, holdings and PnL | Solana |
| **[Token Deployer API](https://www.cabalspy.xyz/deployer-api/)** | The dev behind any token: 546,000+ deployer wallets and 3.3M+ launches with tier, bond rate, rug ratio, linked wallets, dev sells and almost bonded tokens | all except Elysium |
| **[Sniper API](https://www.cabalspy.xyz/sniper-api/)** | 37,000+ sniper wallets that buy within 3 seconds of a token's first trade: PnL, win rate, entry speed, hold time, and the first buyers of any token | all except Elysium |
| **[Insider API](https://www.cabalspy.xyz/insider-api/)** | How many insiders hold a token and how much of the supply they own | all 6 (supply share: not Elysium) |
| **Token data** | Holders, trades, buy pressure, price and market cap of any token that tracked wallets trade | all 6 |
| **[Signals](https://www.cabalspy.xyz/use-cases/kol-signals/)** | Cluster buys, entries and exits of KOL and smart money wallets | all 6 |
| **[Bundle detection](https://www.cabalspy.xyz/use-cases/kol-bundle-detection/)** | KOLs that buy together with hidden side wallets | Solana |
| **[Crypto Calls API](https://www.cabalspy.xyz/calls-api/)** | Curated token calls with measured 24-hour performance | Solana, BNB Chain, Ethereum, Robinhood Chain |
| **Live data** | 9 WebSocket streams and signed webhooks for launches, bonds, rugs and the trades of a sniper wallet | see [docs](https://docs.cabalspy.xyz/get-started) |

Tier and bond rate exist on Solana, BNB Chain and Robinhood Chain, almost bonded tokens too. Snipers are tracked since December 29, 2026.

## What you can build

- **[Copy trading bots](https://www.cabalspy.xyz/use-cases/kol-signals/)** that react when several KOL or smart money wallets buy the same token
- **[Dev checks](https://www.cabalspy.xyz/use-cases/dev-check/)** and **[sniper checks](https://www.cabalspy.xyz/use-cases/sniper-check/)** for token pages: who launched it, who sniped it, who still holds
- **[Launch and rug alerts](https://www.cabalspy.xyz/use-cases/launch-alerts/)** for Telegram, Discord or your own app
- **[Wallet trackers](https://www.cabalspy.xyz/use-cases/kol-wallet-tracking/)** and **[leaderboards](https://www.cabalspy.xyz/use-cases/kol-leaderboard/)** with PnL and win rate
- **[Holder tables](https://www.cabalspy.xyz/use-cases/kol-holders-table/)** and **[chart markers](https://www.cabalspy.xyz/use-cases/kol-chart-events/)** for trading terminals

CabalSpy data runs in production at Axiom, Genius Terminal, Trojan and o1.exchange.

## Try it in 10 seconds

No account, no key — the public demo endpoint returns real KOL wallets (15 minutes delayed, 20 requests per day):

```bash
curl "https://demo-api.cabalspy.xyz/v1/wallets?blockchain=solana&type=kol"
```

For real-time data get a free API key at **[apidashboard.cabalspy.xyz](https://apidashboard.cabalspy.xyz/register)**.

## Coverage

| Chain | `blockchain` | KOL wallets | Smart money wallets | Whales | Token deployers | Snipers | Currency |
|---|---|---|---|---|---|---|---|
| Solana | `solana` | 1,300+ | 1,000+ | 25+ | 285,000+ | 32,000+ | SOL |
| BNB Chain | `bnb` | 2,100+ | 600+ | — | 60,000+ | 3,800+ | BNB |
| Base | `base` | 2,100+ | 110+ | — | 177,000+ | 200+ | ETH |
| Ethereum | `eth` | 2,100+ | 700+ | — | 4,900+ | 350+ | ETH |
| Robinhood Chain | `rh` | 2,100+ | 650+ | — | 19,000+ | 600+ | ETH |
| Elysium | `elysium` | 2,100+ | 50+ | — | — | — | HYPE |

*As of January 2027. A wallet active on several chains is listed on each of them. Live numbers: [cabalspy.xyz](https://www.cabalspy.xyz/).*

## Solana KOL API

Solana has the deepest coverage: KOL, Smart Money and Whale wallets, unrealized PnL, pump.fun tokens and **KOL bundle detection** (KOLs buying through Jito bundles together with their side wallets).

```bash
# Every Solana KOL wallet with name, X profile and picture
curl "https://api.cabalspy.xyz/v1/wallets?blockchain=solana&type=kol&api_key=YOUR_KEY"

# Best Solana KOLs of the last 7 days by PnL percentage
curl "https://api.cabalspy.xyz/v1/analytics?blockchain=solana&type=kol&mode=top_performers&period=7d&limit=25&api_key=YOUR_KEY"

# Live cluster signal: 5+ KOLs bought the same token within an hour
curl "https://api.cabalspy.xyz/v1/signals?blockchain=solana&type=kol&mode=cluster&min_wallets=5&hours=1&api_key=YOUR_KEY"

# Which KOLs hold a token right now
curl "https://api.cabalspy.xyz/v1/tokens/holders?blockchain=solana&mint=MINT_ADDRESS&type=kol&api_key=YOUR_KEY"
```

## Smart Money API

Smart money wallets are anonymous traders picked by their results, not by their following. Same endpoints, `type=smart`:

```bash
curl "https://api.cabalspy.xyz/v1/transactions/latest?blockchain=solana&type=smart&limit=50&api_key=YOUR_KEY"
curl "https://api.cabalspy.xyz/v1/wallets/leaderboard?blockchain=eth&type=smart&period=30d&api_key=YOUR_KEY"
```

Combine both in one signal: `kol` and `smart` filters gate a token on KOL **and** smart money buys at the same time.

## Deployer API

Who created this token, and how did their other launches end? 546,000+ deployer wallets and 3.3M+ launches on Solana, BNB Chain, Base, Ethereum and Robinhood Chain:

```bash
# The dev behind a token: record, rugs, own position
curl "https://api.cabalspy.xyz/v1/tokens/deployer?blockchain=solana&mint=MINT_ADDRESS&api_key=YOUR_KEY"

# Tokens close to completing their curve
curl "https://api.cabalspy.xyz/v1/tokens/almost-bonded?blockchain=solana&api_key=YOUR_KEY"
```

Bond rate and bond-based tiers exist on Solana, BNB Chain and Robinhood Chain. Launches, migrations, almost bonded tokens and rugs can be pushed to your server with [webhooks](https://docs.cabalspy.xyz/webhooks), and the [deployer widget](https://docs.cabalspy.xyz/deployer-widget) shows a dev's launches on your site for free.

## Sniper API

Who bought within 3 seconds of the first trade, and what did they make of it? On Solana, BNB Chain, Base, Ethereum and Robinhood Chain:

```bash
# The best sniper wallets of the last 30 days
curl "https://api.cabalspy.xyz/v1/snipers/leaderboard?blockchain=solana&period=30d&api_key=YOUR_KEY"

# Every sniper of a token: entry, sells, PnL, what they still hold
curl "https://api.cabalspy.xyz/v1/tokens/snipers?blockchain=solana&mint=MINT_ADDRESS&api_key=YOUR_KEY"
```

The `sniper` stream sends snipes, further buys, sells and exits live, and a [webhook](https://docs.cabalspy.xyz/webhooks) follows a single sniper wallet.

## Insider API

How many insiders hold a token, and how much of the supply do they own? `insider_count` comes with the token stats and holders on all six chains, the supply share with the deployer data on all chains except Elysium. It is a number per token, not a list of wallets.

```bash
curl "https://api.cabalspy.xyz/v1/tokens/stats?blockchain=solana&mint=MINT_ADDRESS&type=kol&api_key=YOUR_KEY"
```

## Multichain KOL API

One schema for every chain — only `blockchain` changes.

- **Ethereum KOL API** — KOL and smart money wallets on Ethereum mainnet, values in ETH.
- **BNB Chain KOL API** — KOL and smart money wallets, values in BNB.
- **Base KOL API** — KOL and smart money wallets on Base, values in ETH.
- **Robinhood Chain KOL API** — KOL and smart money wallets on Robinhood's Ethereum L2.
- **Elysium KOL API** — KOL and smart money wallets on Elysium, the Hyperliquid L2, values in HYPE.

```bash
curl "https://api.cabalspy.xyz/v1/transactions/volume?blockchain=bnb&type=kol&hours=24&api_key=YOUR_KEY"
curl "https://api.cabalspy.xyz/v1/wallets/lookup?address=0xWALLET&api_key=YOUR_KEY"   # searches every chain
```

## Real-time WebSocket

Trades arrive within a second of landing on-chain. One socket at `wss://stream.cabalspy.xyz` carries every stream:

| Stream | What you get |
|---|---|
| `tx` | every KOL, smart money or whale trade with wallet profile, token and position after the trade |
| `holder` | live holder table of a token |
| `balance` | native balance of a wallet |
| `signal` | cluster, entry and exit signals |
| `count` | how many KOL wallets are in a token |
| `bundle` | KOL bundle and side-wallet detection (Solana) |
| `deployer` | token launches, migrations and the dev's own trades (all chains except Elysium) |
| `sniper` | snipes, further buys, sells and exits of sniper wallets (all chains except Elysium) |
| `call` | curated token calls |

## REST endpoints

| Area | Endpoints |
|---|---|
| Wallets | `/v1/wallets` · `/v1/wallets/lookup` · `/v1/wallets/leaderboard` · `/v1/wallets/history` · `/v1/wallets/tracker` · `/v1/wallets/holdings` · `/v1/wallet/pnl_calendar` · `/v1/wallets/connections` · `POST /v1/wallets/batch` |
| Tokens | `/v1/tokens/transactions` · `/v1/tokens/stats` · `/v1/tokens/holders` · `POST /v1/tokens/batch` |
| Feed | `/v1/transactions/latest` · `/v1/transactions/timerange` · `/v1/transactions/count` · `/v1/transactions/volume` |
| Signals | `/v1/signals` · `/v1/signals/history` · `/v1/analytics` |
| Calls | `/v1/calls` · `/v1/calls/stats` |
| Bundles | `/v1/bundle` (Solana) |
| Deployers | `/v1/tokens/deployer` · `/v1/tokens/almost-bonded` · `/v1/deployers/profile` · `/v1/deployers/tokens` · `/v1/deployers/activity` · `/v1/deployers/history` · `/v1/deployers/linked` · `/v1/deployers/best-tokens` · `/v1/deployers/leaderboard` · `/v1/deployers/feed` · `/v1/deployers/stats` ([docs](https://docs.cabalspy.xyz/deployer-profile)) |
| Snipers | `/v1/snipers/leaderboard` · `/v1/snipers/profile` · `/v1/snipers/snipes` · `/v1/snipers/activity` · `/v1/snipers/calendar` · `/v1/snipers/linked` · `/v1/snipers/stats` · `/v1/tokens/snipers` · `/v1/tokens/first-buyers` · `/v1/tokens/snipers/chart` · `/v1/deployers/snipers` · `POST /v1/tokens/snipers/batch` · `POST /v1/wallets/classify` ([docs](https://docs.cabalspy.xyz/sniper-leaderboard)) |
| Webhooks | `/v1/webhooks` ([docs](https://docs.cabalspy.xyz/webhooks)) |

Full reference: **[docs.cabalspy.xyz](https://docs.cabalspy.xyz/)**

## SDKs and integrations

| | Install | Repository |
|---|---|---|
| TypeScript / JavaScript | `npm install cabalspy` | [cabalspy-js](https://github.com/CabalSpy/cabalspy-js) |
| Python | `pip install cabalspy` | [cabalspy-python](https://github.com/CabalSpy/cabalspy-python) |
| Rust | `cargo add cabalspy` | [cabalspy-rust](https://github.com/CabalSpy/cabalspy-rust) |
| MCP server (Claude, Cursor) | see repo | [CabalSpy-MCP-Server](https://github.com/CabalSpy/CabalSpy-MCP-Server) |
| x402 pay-per-request (no key) | `npm install cabalspy-x402` | [cabalspy-x402](https://github.com/CabalSpy/cabalspy-x402) · [Python](https://github.com/CabalSpy/cabalspy-x402-python) |
| SocialFi (CabalSpy ID) | `npm install cabalspy-id` | [cabalspy-id-js](https://github.com/CabalSpy/cabalspy-id-js) · [Python](https://github.com/CabalSpy/cabalspy-id-python) |

```ts
import { CabalSpy } from 'cabalspy';

const client = new CabalSpy({ apiKey: process.env.CABALSPY_API_KEY });
const board = await client.wallets.leaderboard({ blockchain: 'solana', type: 'kol', period: '7d' });
```

```python
from cabalspy import CabalSpy

client = CabalSpy()  # reads CABALSPY_API_KEY
board = client.wallets.leaderboard(blockchain="solana", type="kol", period="7d")
```

### Example projects

- [Leaderboard-Demo](https://github.com/CabalSpy/Leaderboard-Demo) — KOL and smart money leaderboard
- [Wallet-Tracker-Demo](https://github.com/CabalSpy/Wallet-Tracker-Demo) — wallet tracker in TypeScript
- [kol-realtime-holder-table](https://github.com/CabalSpy/kol-realtime-holder-table) — live KOL holder table with bundle detection
- [kol-tradingview-integration](https://github.com/CabalSpy/kol-tradingview-integration) — KOL buys and sells on TradingView charts

## FAQ

**What is a KOL API?**
A KOL API delivers the on-chain activity of Key Opinion Leaders — crypto influencers whose calls move markets. CabalSpy links each KOL wallet to the person's X profile, so you see who bought, when, how much, and how the position performs.

**How is smart money different from a KOL?**
KOLs are known personalities. Smart money wallets are anonymous traders selected purely by track record. Both are available through the same endpoints with `type=kol` or `type=smart`.

**Which chains does the KOL API support?**
Solana, Ethereum, BNB Chain, Base, Robinhood Chain and Elysium. Solana additionally has whale wallets and bundle detection.

**Can I check the dev of a token?**
Yes. The Deployer API covers 546,000+ deployer wallets with their launch history, rugs and own trades, on every chain except Elysium.

**Can I track sniper wallets?**
Yes. The Sniper API lists wallets that buy within 3 seconds of a token's first trade, with entry, exits, PnL and win rate, on every chain except Elysium.

**Can I see the insiders of a token?**
Yes. The Insider API returns how many insiders hold a token on all six chains, and their share of the supply on every chain except Elysium.

**Is there a free tier?**
Yes — the demo endpoint needs no key, and the free plan includes monthly credits. See [pricing](https://www.cabalspy.xyz/pricing/).

**Can I get KOL data into an AI agent?**
Yes — through the [MCP server](https://github.com/CabalSpy/CabalSpy-MCP-Server) or keyless via [x402](https://github.com/CabalSpy/cabalspy-x402).

## Links

[Website](https://www.cabalspy.xyz/) · [KOL API](https://www.cabalspy.xyz/kol-api/) · [Solana KOL API](https://www.cabalspy.xyz/solana-kol-api/) · [Smart Money API](https://www.cabalspy.xyz/smart-money-api/) · [Deployer API](https://www.cabalspy.xyz/deployer-api/) · [Sniper API](https://www.cabalspy.xyz/sniper-api/) · [Insider API](https://www.cabalspy.xyz/insider-api/) · [Docs](https://docs.cabalspy.xyz/) · [Pricing](https://www.cabalspy.xyz/pricing/) · [Leaderboard](https://leaderboard.cabalspy.xyz/) · [X @CabalSpySol](https://x.com/CabalSpySol) · [Discord](https://discord.gg/YgTPeZ2UYc) · [Telegram](https://t.me/CabalSpyPortal)

## License

MIT — see [LICENSE](LICENSE).
