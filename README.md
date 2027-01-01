# Crypto Static Rate

<div align="center">
    <a href="https://github.com/FetchServe/Rate" title="Crypto Static Rate">
        <img src="https://raw.githubusercontent.com/FetchServe/Rate/media/CryptoStat.png" alt="Crypto Static header" width="40%">
    </a>
</div>

---

:bar_chart: JSON Format : [Latest Update](https://github.com/FetchServe/Rate/raw/main/rateStatic.json 'rate static free api crypto')

:white_check_mark: Direct : `https://github.com/FetchServe/Rate/raw/main/rateStatic.json`

:zap: Source : KuCoin public API &nbsp;|&nbsp; Pairs : `22` &nbsp;|&nbsp; Updated : `2027-01-01 02:21:00 UTC`

---

| Pair | Last Price | High 24h | Low 24h | Change 24h |
|:-----|-----------:|---------:|--------:|-----------:|
| `ADA-USDT` | `0.1238` | `0.131` | `0.1231` | `-4.25%` |
| `ALGO-USDT` | `0.1109` | `0.1227` | `0.1087` | `-8.57%` |
| `ATOM-USDT` | `0.9581` | `1.0398` | `0.9349` | `+2.48%` |
| `AVAX-USDT` | `5.495` | `5.765` | `5.45` | `-4.43%` |
| `BCH-USDT` | `183.04` | `193.19` | `181.34` | `-3.53%` |
| `BTC-USDT` | `49336.1` | `51400.4` | `48922` | `-2.96%` |
| `CAKE-USDT` | `1.477` | `1.542` | `1.475` | `-3.46%` |
| `DASH-USDT` | `33.48` | `37.04` | `33.1` | `-6.06%` |
| `DGB-USDT` | `0.002084` | `0.00225` | `0.001955` | `-4.97%` |
| `DOGE-USDT` | `0.04615` | `0.04835` | `0.04581` | `-3.43%` |
| `DOT-USDT` | `0.5222` | `0.5524` | `0.5178` | `-4.65%` |
| `ETC-USDT` | `4.6263` | `4.9111` | `4.6158` | `-3.93%` |
| `ETH-USDT` | `1592.64` | `1654.56` | `1577.39` | `-3.20%` |
| `LINK-USDT` | `7.3818` | `7.863` | `7.3104` | `-5.62%` |
| `LTC-USDT` | `39.87` | `41.72` | `39.62` | `-2.54%` |
| `QTUM-USDT` | `0.563` | `0.579` | `0.554` | `+0.71%` |
| `SHIB-USDT` | `0.000002988` | `0.000003112` | `0.00000293` | `-3.36%` |
| `SOL-USDT` | `59.84` | `63.15` | `59.17` | `-2.11%` |
| `TRX-USDT` | `0.2869` | `0.2873` | `0.2854` | `-0.03%` |
| `UNI-USDT` | `4.7845` | `5.0358` | `4.7471` | `-4.41%` |
| `XLM-USDT` | `0.1064` | `0.1115` | `0.1053` | `-3.71%` |
| `XRP-USDT` | `0.7421` | `0.77412` | `0.73519` | `-3.63%` |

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
    "lastUpdated": "2027-01-01 02:21:00 UTC"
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

