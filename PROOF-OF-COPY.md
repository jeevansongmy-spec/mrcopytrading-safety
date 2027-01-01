# Proof of copying: no opens in this window

Checked **Jan 1 2027, 11:46 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/53133930732), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-12-27 15:18 | APT | Close Long | 50.06 @ 0.3427 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x7d54d9e2e8b828a37ece044be44427019800f1c883bb4775211d8535a7bc028e) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | io:NBIS | Close Long | 0.2 @ 94.638 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x90d851e96184f2409252044be4443801980069cefc88111234a0fd3c2088cc2b) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:GOOGL | Close Long | 0.124 @ 291.22 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x4fe378f68982e4cd515d044be4444702048d00dc2486039ff3ac24494886beb7) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:INTC | Close Long | 0.53 @ 56.803 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x3203acce09417368337d044be4445902020f00b3a444923ad5cc5820c8454d52) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:NVDA | Close Long | 0.224 @ 141.98 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xe8601c7adcafedafe9d9044be4446a01a000346077a30c818c28c7cd9ba3c79a) | close (the trader closed, a stop, or a stop-loss: always allowed) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
