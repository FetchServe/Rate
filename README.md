# Crypto Static Rate

<div align="center">
    <a href="https://github.com/FetchServe/Rate" title="Crypto Static Rate">
        <img src="https://raw.githubusercontent.com/FetchServe/Rate/media/CryptoStat.png" alt="Crypto Static header" width="40%">
    </a>
</div>

---

:bar_chart: JSON Format : [Latest Update](https://github.com/FetchServe/Rate/raw/main/rateStatic.json 'rate static free api crypto')

:white_check_mark: Direct : `https://github.com/FetchServe/Rate/raw/main/rateStatic.json`

:zap: Source : KuCoin public API &nbsp;|&nbsp; Pairs : `22` &nbsp;|&nbsp; Updated : `2026-12-31 21:40:06 UTC`

---

| Pair | Last Price | High 24h | Low 24h | Change 24h |
|:-----|-----------:|---------:|--------:|-----------:|
| `ADA-USDT` | `0.1243` | `0.1315` | `0.1231` | `+0.56%` |
| `ALGO-USDT` | `0.1128` | `0.1227` | `0.1087` | `-1.82%` |
| `ATOM-USDT` | `0.9627` | `1.0398` | `0.9063` | `+6.03%` |
| `AVAX-USDT` | `5.53` | `5.838` | `5.45` | `-0.07%` |
| `BCH-USDT` | `185.22` | `193.45` | `181.34` | `+1.45%` |
| `BTC-USDT` | `49451.2` | `51659.8` | `48706.1` | `+1.07%` |
| `CAKE-USDT` | `1.491` | `1.55` | `1.422` | `-0.06%` |
| `DASH-USDT` | `33.99` | `37.04` | `32.8` | `+3.62%` |
| `DGB-USDT` | `0.002066` | `0.00225` | `0.001955` | `-5.14%` |
| `DOGE-USDT` | `0.04621` | `0.04836` | `0.04581` | `+0.34%` |
| `DOT-USDT` | `0.5265` | `0.5548` | `0.5178` | `+0.05%` |
| `ETC-USDT` | `4.6836` | `4.9177` | `4.6164` | `+1.38%` |
| `ETH-USDT` | `1596.98` | `1658.71` | `1565.28` | `+1.62%` |
| `LINK-USDT` | `7.4415` | `7.9285` | `7.3104` | `+0.06%` |
| `LTC-USDT` | `39.97` | `41.72` | `39.04` | `+1.26%` |
| `QTUM-USDT` | `0.556` | `0.579` | `0.554` | `-0.35%` |
| `SHIB-USDT` | `0.000002973` | `0.000003118` | `0.00000293` | `-0.70%` |
| `SOL-USDT` | `60.12` | `63.15` | `58.8` | `+1.21%` |
| `TRX-USDT` | `0.2868` | `0.2877` | `0.2854` | `+0.03%` |
| `UNI-USDT` | `4.814` | `5.0534` | `4.7471` | `-1.17%` |
| `XLM-USDT` | `0.1067` | `0.1121` | `0.1053` | `-0.28%` |
| `XRP-USDT` | `0.7457` | `0.77922` | `0.73519` | `-0.50%` |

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
    "lastUpdated": "2026-12-31 21:40:06 UTC"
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

