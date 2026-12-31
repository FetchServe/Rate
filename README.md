# Crypto Static Rate

<div align="center">
    <a href="https://github.com/FetchServe/Rate" title="Crypto Static Rate">
        <img src="https://raw.githubusercontent.com/FetchServe/Rate/media/CryptoStat.png" alt="Crypto Static header" width="40%">
    </a>
</div>

---

:bar_chart: JSON Format : [Latest Update](https://github.com/FetchServe/Rate/raw/main/rateStatic.json 'rate static free api crypto')

:white_check_mark: Direct : `https://github.com/FetchServe/Rate/raw/main/rateStatic.json`

:zap: Source : KuCoin public API &nbsp;|&nbsp; Pairs : `22` &nbsp;|&nbsp; Updated : `2026-12-31 15:54:40 UTC`

---

| Pair | Last Price | High 24h | Low 24h | Change 24h |
|:-----|-----------:|---------:|--------:|-----------:|
| `ADA-USDT` | `0.1266` | `0.1315` | `0.1218` | `+1.19%` |
| `ALGO-USDT` | `0.1109` | `0.1227` | `0.1109` | `-6.57%` |
| `ATOM-USDT` | `0.9672` | `1.0398` | `0.9` | `+4.04%` |
| `AVAX-USDT` | `5.511` | `5.838` | `5.451` | `-1.44%` |
| `BCH-USDT` | `184.35` | `193.45` | `179.42` | `+0.08%` |
| `BTC-USDT` | `49917.1` | `51659.8` | `48165.7` | `+2.20%` |
| `CAKE-USDT` | `1.491` | `1.55` | `1.422` | `-0.33%` |
| `DASH-USDT` | `34.83` | `37.04` | `32.4` | `+4.12%` |
| `DGB-USDT` | `0.002061` | `0.00225` | `0.001955` | `-4.89%` |
| `DOGE-USDT` | `0.0467` | `0.04836` | `0.04543` | `+0.30%` |
| `DOT-USDT` | `0.5275` | `0.5548` | `0.5158` | `-1.25%` |
| `ETC-USDT` | `4.7461` | `4.9177` | `4.567` | `+1.21%` |
| `ETH-USDT` | `1614.79` | `1658.71` | `1548.15` | `+2.31%` |
| `LINK-USDT` | `7.4943` | `7.9285` | `7.2729` | `+0.08%` |
| `LTC-USDT` | `40.48` | `41.72` | `38.89` | `+1.60%` |
| `QTUM-USDT` | `0.566` | `0.579` | `0.558` | `+1.43%` |
| `SHIB-USDT` | `0.00000296` | `0.000003118` | `0.000002948` | `-3.14%` |
| `SOL-USDT` | `60.24` | `63.15` | `58.41` | `+0.36%` |
| `TRX-USDT` | `0.2865` | `0.2877` | `0.2854` | `-0.13%` |
| `UNI-USDT` | `4.8745` | `5.0534` | `4.6871` | `+0.90%` |
| `XLM-USDT` | `0.1069` | `0.1121` | `0.106` | `-2.01%` |
| `XRP-USDT` | `0.748` | `0.77922` | `0.74181` | `-0.54%` |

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
    "lastUpdated": "2026-12-31 15:54:40 UTC"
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

