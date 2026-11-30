# Crypto Static Rate

<div align="center">
    <a href="https://github.com/FetchServe/Rate" title="Crypto Static Rate">
        <img src="https://raw.githubusercontent.com/FetchServe/Rate/media/CryptoStat.png" alt="Crypto Static header" width="40%">
    </a>
</div>

---

:bar_chart: JSON Format : [Latest Update](https://github.com/FetchServe/Rate/raw/main/rateStatic.json 'rate static free api crypto')

:white_check_mark: Direct : `https://github.com/FetchServe/Rate/raw/main/rateStatic.json`

:zap: Source : KuCoin public API &nbsp;|&nbsp; Pairs : `23` &nbsp;|&nbsp; Updated : `2026-11-30 02:49:12 UTC`

---

| Pair | Last Price | High 24h | Low 24h | Change 24h |
|:-----|-----------:|---------:|--------:|-----------:|
| `ADA-USDT` | `0.1448` | `0.1476` | `0.14` | `+0.13%` |
| `ALGO-USDT` | `0.0778` | `0.0804` | `0.0756` | `+0.25%` |
| `ATOM-USDT` | `1.1789` | `1.2307` | `1.1293` | `+1.10%` |
| `AVAX-USDT` | `6.425` | `6.564` | `6.25` | `-0.32%` |
| `BCH-USDT` | `212.29` | `216.26` | `203.25` | `-0.03%` |
| `BTC-USDT` | `60366.9` | `60986.6` | `58255.1` | `+1.76%` |
| `CAKE-USDT` | `1.554` | `1.582` | `1.503` | `+0.58%` |
| `DASH-USDT` | `35.97` | `37.71` | `34.38` | `+1.18%` |
| `DGB-USDT` | `0.00251` | `0.002933` | `0.002372` | `+1.49%` |
| `DOGE-USDT` | `0.05774` | `0.05869` | `0.05534` | `+2.24%` |
| `DOT-USDT` | `0.6352` | `0.6487` | `0.6148` | `-0.31%` |
| `ETC-USDT` | `5.7654` | `5.8235` | `5.5837` | `+1.71%` |
| `ETH-USDT` | `1669.97` | `1680.81` | `1603.22` | `+1.50%` |
| `LINK-USDT` | `9.1657` | `9.369` | `8.97` | `+1.04%` |
| `LTC-USDT` | `43.58` | `44.6` | `42.77` | `-0.43%` |
| `QTUM-USDT` | `0.605` | `0.617` | `0.595` | `-0.81%` |
| `SHIB-USDT` | `0.000003605` | `0.000003682` | `0.000003477` | `+1.46%` |
| `SOL-USDT` | `71.73` | `72.88` | `69.12` | `+1.80%` |
| `TRX-USDT` | `0.2982` | `0.3012` | `0.2966` | `-0.36%` |
| `UNI-USDT` | `4.6627` | `4.7894` | `4.51` | `-0.82%` |
| `XLM-USDT` | `0.1223` | `0.1245` | `0.1199` | `-0.64%` |
| `XMR-USDT` | `414.64` | `454.5` | `401.48` | `-2.49%` |
| `XRP-USDT` | `0.94222` | `0.95545` | `0.91496` | `+0.47%` |

---

## JSON Schema

Each record in `rateStatic.json`:

```json
{
    "symbol": "BTC-USDT",
    "lastPrice": "63042.8",
    "highPrice24h": "63500",
    "lowPrice24h": "62480.1",
    "changeRate": "0.0049",
    "lastUpdated": "2026-11-30 02:49:12 UTC"
}
```

`changeRate` is a fraction of the 24h open price, not a percentage: `0.0049` means `+0.49%`.

---

Hit Cryptocurrency Rate Reporter and Ticker (Auto Update)

![](https://raw.githubusercontent.com/FetchServe/Rate/media/rateStatic.png)

---

## Example Code in Various Languages

We have provided example code for utilizing the **FetchServe Rate API** in different programming languages. You can find these examples in the following pages:

- [C Example Code](https://github.com/FetchServe/Rate/wiki/C-Example-Code)
- [C++ Example Code](https://github.com/FetchServe/Rate/wiki/C-Plus-Plus-Example-Code)
- [Go Example Code](https://github.com/FetchServe/Rate/wiki/GO-Example-Code)
- [Haskell Example Code](https://github.com/FetchServe/Rate/wiki/Haskell-Example-Code)
- [JavaScript Example Code](https://github.com/FetchServe/Rate/wiki/JavaScript-Example-Code)
- [PHP Example Code](https://github.com/FetchServe/Rate/wiki/PHP-Example-Code)
- [PowerShell Example Code](https://github.com/FetchServe/Rate/wiki/Powershell-Example-Code)
- [Python Example Code](https://github.com/FetchServe/Rate/wiki/Python-Example-Code)
- [Rust Example Code](https://github.com/FetchServe/Rate/wiki/Rust-Example-Code)
- [Shell Example Code](https://github.com/FetchServe/Rate/wiki/Shell-Example-Code)
- [TypeScript Example Code](https://github.com/FetchServe/Rate/wiki/Typescript-Example-Code)

Each of these links will take you to the corresponding wiki page, where you'll find detailed instructions and examples for using the API in your preferred language.

If you'd like to contribute or have any questions, feel free to check the [Issues](https://github.com/FetchServe/Rate/issues) section.

