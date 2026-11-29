# Proof of copying: 2 of 2 opens follow the trader ✅

Checked **Nov 29 2026, 12:29 UTC** by GitHub Actions (https://github.com/jeevansongmy-spec/mrcopytrading-safety/actions/runs/46262539537), from Hyperliquid's public record only (no MrCopyTrading server).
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

The check itself: [proof-of-copy.mjs](proof-of-copy.mjs) · schedule: [.github/workflows/proof-of-copy.yml](.github/workflows/proof-of-copy.yml)
