# Financial News Sentiment Analysis & Stock Price Correlation

### An NLP-Based Approach to Understanding the Relationship Between Financial News Sentiment and Stock Market Movements

**Author:** Anuj Namdeo  
**GitHub:** [Anuj-Namdeo](https://github.com/Anuj-Namdeo)

---

## Overview

Financial markets are influenced by multiple factors, including economic conditions, investor behaviour, corporate announcements, and financial news. This project explores the relationship between financial-news sentiment and historical stock-price movements using Natural Language Processing (NLP) and statistical analysis.

The project uses **FinBERT**, a pretrained language model specifically adapted for financial text, to classify news headlines into positive, negative, and neutral sentiment categories.

The extracted sentiment information is then analysed alongside historical stock-market data to investigate potential relationships between news sentiment and stock-price behaviour.

## Objectives

- Analyse financial-news headlines using NLP techniques.
- Apply FinBERT for financial sentiment classification.
- Retrieve and process historical stock-price data.
- Align news publication dates with market trading dates.
- Calculate sentiment scores for financial headlines.
- Investigate relationships between sentiment and stock-price movements.
- Visualise sentiment patterns and cross-correlation results.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming |
| FinBERT | Financial sentiment classification |
| Hugging Face Transformers | NLP model implementation |
| Pandas | Data processing |
| NumPy | Numerical computation |
| Pandas DataReader | Historical market data |
| Statsmodels | Statistical and time-series analysis |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Interactive analysis |

## Methodology

The project follows a structured analytical workflow:

1. **Data Collection:** Load financial-news headlines and historical stock-price information.
2. **Data Preprocessing:** Clean headline data and prepare publication dates.
3. **Sentiment Classification:** Use FinBERT to estimate positive, negative, and neutral sentiment probabilities.
4. **Sentiment Scoring:** Calculate a consolidated sentiment score using:

   `Sentiment Score = Positive Probability - Negative Probability`

5. **Time Alignment:** Align sentiment observations with corresponding market trading days.
6. **Statistical Analysis:** Examine relationships between sentiment and stock-price behaviour using cross-correlation.
7. **Visualisation:** Generate plots to interpret sentiment trends and statistical relationships.

## Analytical Workflow

```text
Financial News Headlines
          |
          v
    Data Preprocessing
          |
          v
   FinBERT NLP Model
          |
          v
 Sentiment Classification
   /       |        \
Positive  Neutral  Negative
   \       |        /
          v
    Sentiment Score
          |
          v
  Historical Stock Data
          |
          v
  Time-Series Alignment
          |
          v
 Statistical Correlation
          |
          v
   Visualisation & Insights
```

## Key Findings

The analysis examines selected stocks, including **TSLA (Tesla)** and **PCG (PG&E Corporation)**.

- PCG exhibits some negative cross-correlation at selected lags in the analysed period.
- TSLA does not demonstrate a comparable significant relationship in the selected analysis.
- The relationship between financial-news sentiment and stock-price movements can vary across companies and observation periods.

These findings are specific to the dataset and analysis period. Correlation does not establish causation or guarantee future market behaviour.

## Repository Structure

```text
Sentiment-Analysis-and-Stock-Prices/
│
├── img/
│   ├── pipeline.jpg
│   ├── data_headline_stock.jpg
│   ├── sentiment_analysis.jpg
│   ├── sentiment_score.jpg
│   └── cross_correlation.jpg
│
├── FinBERT sentiment analysis and stock prices.ipynb
│
└── README.md
```

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/Anuj-Namdeo/Sentiment-Analysis-and-Stock-Prices.git
```

Navigate to the project directory:

```bash
cd Sentiment-Analysis-and-Stock-Prices
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib pandas-datareader statsmodels transformers torch jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

`FinBERT sentiment analysis and stock prices.ipynb`

Execute the notebook cells sequentially.

## Future Improvements

- Expand the analysis to additional stocks and financial sectors.
- Incorporate financial news from multiple sources.
- Compare different financial NLP models.
- Investigate sentiment relationships across multiple time horizons.
- Develop an interactive financial analytics dashboard.
- Evaluate predictive hypotheses using rigorous out-of-sample testing.

## Disclaimer

This project is developed for educational and analytical purposes. It does not provide financial advice, investment recommendations, or guaranteed stock-price predictions.

---

**Developed by Anuj Namdeo**  
[GitHub Profile](https://github.com/Anuj-Namdeo)
