# Proof of copying: 2 of 2 opens follow the trader ✅

Checked **Dec 11 2026, 20:02 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/48864481521), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-12-04 22:56 | APT | Open Long | 50.06 @ 0.3181 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x568df80fa9f1990e5807044a40716a02123d00f544f4b7e0fa56a36268f572f8) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x1fff0088212bfd6c2178044a40712d020719006dbc2f1c3ec3c7abdae02fd756) |
| 2026-12-11 00:39 | xyz:NVDA | Open Long | 0.089 @ 125.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xe6f6742e0e46a943e870044ab153080203340013a949c8158abf1f80cd4a832e) | 0x720c…f4af Open Long 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x3bb885987b9b320d3d32044ab152ed020798007e169e50dfdf8130eb3a9f0bf7) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
