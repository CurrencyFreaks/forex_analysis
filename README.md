# Historical exchange rate analysis in Python

A command-line script that downloads historical rates, time series or fluctuation data from the [CurrencyFreaks API](https://currencyfreaks.com/documentation), then saves a CSV file or draws a line, bar or candlestick chart.

## Run it

You need Python 3.10 or later and a CurrencyFreaks API key ([sign up](https://currencyfreaks.com/signup)).

```bash
pip install -r requirements.txt
export CURRENCYFREAKS_API_KEY=your_api_key
python forex_analysis.py
```

| Option | Plan it needs |
| --- | --- |
| Historical | Starter and above |
| Time series | Professional and above |
| Fluctuation | Professional and above |

The candlestick chart builds each candle from one daily rate, with high and low set 1% either side. For real daily candles, use the [OHLC API](https://currencyfreaks.com/ohlc-exchange-rates-api).

The CSV and PNG files in this repository are sample output.

Step-by-step guide: [Historical forex data: batch download to CSV and Excel](https://currencyfreaks.com/blog/Historical-Forex-Data-for-Scalable-Data-Science-Workflows)

More runnable examples, in more languages: [currencyfreaks-examples](https://github.com/CurrencyFreaks/currencyfreaks-examples)
