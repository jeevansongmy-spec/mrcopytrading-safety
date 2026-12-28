# Proof of copying: 2 of 2 opens follow the trader ✅

Checked **Dec 28 2026, 12:20 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/52293618778), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-12-21 14:42 | xyz:GOOGL | Close Long | 0.063 @ 293.44 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xf63f04f873f63a71f7b8044b75480c020b3300de0ef959449a07b04b32fa145c) | 0x720c…f4af Close Long 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x9b071e6a707d77d59c80044b7547f702036400500b7096a73ecfc9bd2f7151c0) |
| 2026-12-24 09:10 | xyz:GOOGL | Open Long | 0.049 @ 290.06 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xa9983b34177b2ff4ab11044ba866fd0201b60019b27e4ec64d60e686d67f09df) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x988f08aa7cce8fd89a08044ba866c6020326009017c1aeaa3c57b3fd3bc269c3) |
| 2026-12-24 15:56 | xyz:PLTR | Open Short | 0.08 @ 208.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xafc82cee550f339eb141044bad9eff02026d00d3f00252705390d84114030d89) | 0x720c…f4af Open Short 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x849a6d984538b13d8614044bad9ecf020658007de03bd00f286318eb043c8b28) |
| 2026-12-24 15:57 | xyz:PLTR | Close Short | 0.08 @ 208.03 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xd132a91cb5f28a37d2ac044bada2cd0204ce000250f5a90974fb546f74f66422) | 0x720c…f4af Close Short 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x2c2b2a8d3c12d92e2da4044bada2b102030c0072d715f800cff3d5dffb16b318) |
| 2026-12-27 15:18 | APT | Close Long | 50.06 @ 0.3427 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x7d54d9e2e8b828a37ece044be44427019800f1c883bb4775211d8535a7bc028e) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | io:NBIS | Close Long | 0.2 @ 94.638 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x90d851e96184f2409252044be4443801980069cefc88111234a0fd3c2088cc2b) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:GOOGL | Close Long | 0.124 @ 291.22 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x4fe378f68982e4cd515d044be4444702048d00dc2486039ff3ac24494886beb7) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:INTC | Close Long | 0.53 @ 56.803 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x3203acce09417368337d044be4445902020f00b3a444923ad5cc5820c8454d52) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-27 15:18 | xyz:NVDA | Close Long | 0.224 @ 141.98 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xe8601c7adcafedafe9d9044be4446a01a000346077a30c818c28c7cd9ba3c79a) | close (the trader closed, a stop, or a stop-loss: always allowed) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
