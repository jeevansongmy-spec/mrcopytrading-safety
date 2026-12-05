# Proof of copying: 5 of 5 opens follow the trader ✅

Checked **Dec 5 2026, 12:33 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/47520239200), from Hyperliquid's public record only (no MrCopyTrading server).
Last 7 days, our own test copy wallets. Every trade our engine opened or added must follow the copied trader on the
same coin and side: the trader traded it first, or held it at that moment (a copy takes the trader's open positions when it
starts). Closes are always allowed.

## Copy wallet 0xde7d…67f7 · copies 0xf97a…ddd1, 0x1e5c…0ac1

No trades in this window.

## Copy wallet 0xc812…65f4 · copies 0x720c…f4af

| Time (UTC) | Coin | Our trade | Size @ price | Hyperliquid | The trader's trade it follows |
|---|---|---|---|---|---|
| 2026-11-28 15:47 | BTC | Open Short | 0.00023 @ 59489.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x32c03f97af98ef1c34390449cb3e04020525007d4a9c0deed688eaea6e9cc906) | 0x720c…f4af Open Short 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x9412e03292b67eef958c0449cb3dd30206dc00182db99dc137db8b8551ba58da) |
| 2026-11-28 15:48 | BTC | Close Short | 0.00023 @ 59516.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x5c38c1aa8dacd4f25db20449cb40230207d3009028aff3c400016cfd4ca0aedd) | 0x720c…f4af Close Short 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0xbc2c287c3344ed86bda50449cb400c0201f00061ce480c585ff4d3cef248c771) |
| 2026-11-28 22:26 | WIF | Open Short | 82.0 @ 0.13999 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x3c72ee6b12fc53a53dec0449d0645c0201130050adff7277e03b99bdd1f02d8f) | 0x720c…f4af Open Short 22 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0xff81a9a663c2087b00fb0449d06323020285008bfec5274ea34a54f922c5e266) |
| 2026-11-28 22:34 | WIF | Close Short | 82.0 @ 0.1365 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x9e30ad790e1f35c49faa0449d081df01c600c55ea912549641f958cbcd130faf) | 0x720c…f4af Close Short 1 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x8921f3fb0e078c338a9b0449d081d001a8000be0a90aab052cea9f4dcd0b661e) |
| 2026-11-29 21:53 | HYPE | Open Long | 0.47 @ 63.659 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x4a046fd8ea10b8474b7e0449e294700201f100be8513d719edcd1b2ba9149231) | 0x720c…f4af Open Long 5 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x0d5d8a717b583ae10ed70449e2942f02032a0057165b59b3b12635c43a5c14cb) |
| 2026-11-29 21:55 | HYPE | Close Long | 0.17 @ 63.626 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x0dd3fcf9a26bd1e00f4d0449e29b2d02024d00df3d6ef0b2b19ca84c616fabca) | 0x720c…f4af Close Long 2 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0xb6ae14999faf0bccb8270449e29b0d0205e1007f3aa22a9e5a76bfec5ea2e5b7) |
| 2026-11-29 21:57 | HYPE | Close Long | 0.22 @ 63.662 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x0f68e4f70b3c111910e20449e2a31a02010100dca63f2febb3319049ca3feb03) | 0x720c…f4af Close Long 1 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x96f5ab19e53cc801986f0449e2a31002015300ff803fe6d33abe566ca430a1ec) |
| 2026-11-29 21:57 | HYPE | Close Long | 0.08 @ 63.702 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x25ef1bc8741d27b327680449e2a33e02010b00ae0f104685c9b7c71b3311019d) | 0x720c…f4af Close Long 3 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x96f5ab19e53cc801986f0449e2a31002015300ff803fe6d33abe566ca430a1ec) |
| 2026-12-01 10:04 | xyz:NVDA | Close Long | 0.07 @ 156.87 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x5ad6e6705e90e8375c500449fe98c10205240055f9940709fe9f91c31d94c221) | close (the trader closed, a stop, or a stop-loss: always allowed) |
| 2026-12-03 20:04 | BTC | Open Long | 0.00034 @ 51257.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xd38c519579730fb4d506044a2b8c5b020d80007b14762e867754fce83876e99f) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x2068c021e024a4e421e2044a2b8c27020c2700077b27c3b6c4316b749f287ece) |
| 2026-12-03 20:21 | BTC | Close Long | 0.00034 @ 52316.0 | [tx](https://app.hyperliquid.xyz/explorer/tx/0xf79048d49211753ef90a044a2bc7a0020c8100ba2d1494119b58f42751154f29) | 0x720c…f4af Close Long 3 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0xfb45f72c9a1a2927fcbf044a2bc774020edd0012351d47fa9f0ea27f591e0312) |
| 2026-12-04 22:56 | APT | Open Long | 50.06 @ 0.3181 | [tx](https://app.hyperliquid.xyz/explorer/tx/0x568df80fa9f1990e5807044a40716a02123d00f544f4b7e0fa56a36268f572f8) | 0x720c…f4af Open Long 4 s before [tx](https://app.hyperliquid.xyz/explorer/tx/0x1fff0088212bfd6c2178044a40712d020719006dbc2f1c3ec3c7abdae02fd756) |

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
