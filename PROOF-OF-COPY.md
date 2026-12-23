# Proof of copying: no opens in this window

Checked **Dec 23 2026, 10:48 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/51313386576), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-12-21 14:42 | xyz:GOOGL | Close Long | 0.063 @ 293.44 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xf63f04f873f63a71f7b8044b75480c020b3300de0ef959449a07b04b32fa145c) | 0x720c…f4af Close Long 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x9b071e6a707d77d59c80044b7547f702036400500b7096a73ecfc9bd2f7151c0) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
