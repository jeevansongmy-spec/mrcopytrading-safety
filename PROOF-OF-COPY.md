# Proof of copying: 2 of 2 opens follow the trader ✅

Checked **Dec 7 2026, 14:07 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/47838204359), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-12-01 10:04 | xyz:NVDA | Close Long | 0.07 @ 156.87 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x5ad6e6705e90e8375c500449fe98c10205240055f9940709fe9f91c31d94c221) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-03 20:04 | BTC | Open Long | 0.00034 @ 51257.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xd38c519579730fb4d506044a2b8c5b020d80007b14762e867754fce83876e99f) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x2068c021e024a4e421e2044a2b8c27020c2700077b27c3b6c4316b749f287ece) |
| 2026-12-03 20:21 | BTC | Close Long | 0.00034 @ 52316.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xf79048d49211753ef90a044a2bc7a0020c8100ba2d1494119b58f42751154f29) | 0x720c…f4af Close Long 3 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0xfb45f72c9a1a2927fcbf044a2bc774020edd0012351d47fa9f0ea27f591e0312) |
| 2026-12-04 22:56 | APT | Open Long | 50.06 @ 0.3181 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x568df80fa9f1990e5807044a40716a02123d00f544f4b7e0fa56a36268f572f8) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x1fff0088212bfd6c2178044a40712d020719006dbc2f1c3ec3c7abdae02fd756) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
