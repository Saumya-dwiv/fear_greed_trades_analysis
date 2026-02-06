# Fear & Greed Sentiment vs Trader Behavior

This project analyzes how market sentiment (Fear & Greed Index) impacts trader performance and behavior.

## Objective

To understand whether traders change their performance, risk, and trading patterns based on market sentiment.

## Dataset

* Trader trades data (PnL, size, side, account, date)
* Fear & Greed Index historical data

## Methodology

1. Cleaned and normalized timestamps
2. Merged trades with daily Fear & Greed classification
3. Created daily PnL per trader
4. Analyzed:

   * PnL vs sentiment
   * Trade size vs sentiment (leverage proxy)
   * Long/short bias
   * Trade frequency
5. Segmented traders into:

   * High vs Low leverage
   * Consistent vs Inconsistent (based on win rate)

## Key Insights

* Traders take larger positions during Greed and suffer higher volatility during Fear.
* High leverage traders experience larger drawdowns on Fear days.
* Consistent traders perform well during Greed, while inconsistent traders overtrade.
* Long/Short bias changes with sentiment.

## Strategy Recommendations

1. Reduce position size by 40–60% during Fear days for high leverage traders.
2. Increase trade frequency during Greed only for consistent traders; cap trades for inconsistent traders.

## How to Run

```bash
pip install pandas matplotlib seaborn
jupyter notebook analysis.ipynb
```
