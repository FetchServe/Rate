# Crypto Static Rate

<div align="center">
    <a href="https://github.com/FetchServe/Rate" title="Crypto Static Rate">
        <img src="https://raw.githubusercontent.com/FetchServe/Rate/media/CryptoStat.png" alt="Crypto Static header" width="40%">
    </a>
</div>

---

:bar_chart: JSON Format : [Latest Update](https://github.com/FetchServe/Rate/raw/main/rateStatic.json 'rate static free api crypto')

:white_check_mark: Direct : `https://github.com/FetchServe/Rate/raw/main/rateStatic.json`

:zap: Source : KuCoin public API &nbsp;|&nbsp; Pairs : `22` &nbsp;|&nbsp; Updated : `2026-12-19 00:01:19 UTC`

---

| Pair | Last Price | High 24h | Low 24h | Change 24h |
|:-----|-----------:|---------:|--------:|-----------:|
| `ADA-USDT` | `0.1315` | `0.1322` | `0.1248` | `+3.70%` |
| `ALGO-USDT` | `0.1046` | `0.1076` | `0.1` | `+2.64%` |
| `ATOM-USDT` | `0.9566` | `0.9657` | `0.9176` | `+2.44%` |
| `AVAX-USDT` | `6.056` | `6.103` | `5.815` | `+2.31%` |
| `BCH-USDT` | `178.08` | `182.27` | `171.7` | `-1.07%` |
| `BTC-USDT` | `45755.6` | `46230.2` | `43807` | `+1.94%` |
| `CAKE-USDT` | `1.419` | `1.434` | `1.338` | `+2.08%` |
| `DASH-USDT` | `28.56` | `28.82` | `27.62` | `+2.91%` |
| `DGB-USDT` | `0.002158` | `0.002235` | `0.002127` | `-1.28%` |
| `DOGE-USDT` | `0.04797` | `0.04849` | `0.04531` | `+5.08%` |
| `DOT-USDT` | `0.5835` | `0.5922` | `0.5629` | `+2.22%` |
| `ETC-USDT` | `4.8609` | `4.8847` | `4.6208` | `+5.18%` |
| `ETH-USDT` | `1515.78` | `1534.18` | `1415.01` | `+5.17%` |
| `LINK-USDT` | `7.8432` | `7.8683` | `7.4548` | `+5.21%` |
| `LTC-USDT` | `41.67` | `42.4` | `38.6` | `+1.51%` |
| `QTUM-USDT` | `0.578` | `0.58` | `0.557` | `+2.30%` |
| `SHIB-USDT` | `0.000003229` | `0.000003259` | `0.000003127` | `+1.28%` |
| `SOL-USDT` | `57.81` | `58.49` | `54.71` | `+2.84%` |
| `TRX-USDT` | `0.2811` | `0.2821` | `0.2776` | `+0.89%` |
| `UNI-USDT` | `4.3579` | `4.4479` | `3.9581` | `+9.46%` |
| `XLM-USDT` | `0.1181` | `0.1212` | `0.1138` | `-0.67%` |
| `XRP-USDT` | `0.77153` | `0.78029` | `0.74699` | `+1.05%` |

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
    "lastUpdated": "2026-12-19 00:01:19 UTC"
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

