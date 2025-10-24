# Data Science Assignment - Trader Behavior and Market Sentiment Analysis

## Overview
Analysis of Bitcoin trader behavior on Hyperliquid platform in relation to market sentiment (Fear & Greed Index).

## Objective
- Analyze trader profitability across different market sentiment periods
- Identify patterns in trading volume and position-taking behavior
- Explore the correlation between market sentiment and trading outcomes
- Deliver insights for sentiment-aware trading strategies

## Datasets
**Historical Trader Data (Hyperliquid):** Account, Coin, Execution Price, Size USD, Side, Timestamp, Closed PnL  
**Market Sentiment (Fear & Greed Index):** Classifications - Extreme Fear, Fear, Neutral, Greed, Extreme Greed

## Project Structure
```
ds_vikram/
├── csv_files/
│   ├── trader_data.csv
│   ├── sentiment_data.csv
│   ├── processed_data.csv
│   └── summary_statistics.csv
├── outputs/
│   ├── pnl_by_sentiment.png
│   ├── volume_by_sentiment.png
│   ├── trades_by_sentiment_side.png
│   ├── pnl_distribution.png
│   └── avg_transaction_size.png
├── README.md
└── ds_report.pdf
```

## Tools Used
- Python 3.12 (Pandas, NumPy, Matplotlib, Seaborn)
- Google Colab
- GitHub

## Key Findings
- Extreme Greed: 46.49% profitability rate (highest)
- Fear periods: $483.3M trading volume (highest)
- Traders take larger positions during Fear ($7,816 avg)
- Contrarian strategies show strong performance

## Analysis Details
1. Merged trader data with sentiment classifications by date
2. Calculated profitability metrics across sentiment categories
3. Analyzed trading volume and position sizing patterns
4. Created 5 visualizations showing behavioral trends

## Visualizations
1. Average PnL by Sentiment
2. Trading Volume by Sentiment
3. Trades by Sentiment and Side (BUY vs SELL)
4. PnL Distribution
5. Average Transaction Size

## Notebook & Repository
- Google Colab: [https://colab.research.google.com/drive/1fx1f5WvNMsoLBioPZFH_FZdpZbF943XJ?usp=sharing]
- GitHub: [https://github.com/grizzlybear-tech]
