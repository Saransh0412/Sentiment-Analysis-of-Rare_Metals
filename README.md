# Sentiment Analysis of Rare Elements in News Headlines

This project performs sentiment analysis on financial news headlines related to rare elements using Natural Language Processing (NLP) techniques. The goal is to classify the sentiment (Positive, Negative, Neutral) of headlines and understand how news sentiment can affect the market performance of rare elements.

---

## Project Structure

```
sentimentofrarelements.ipynb   # Main Jupyter Notebook with full pipeline
requirements.txt               # List of dependencies
README.md                      # Project overview and setup guide
```

---

## Features

- Real-time scraping of financial news headlines using `newsapi`
- Text preprocessing and cleaning
- Sentiment labeling using TextBlob
- Model training using:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine
- Model evaluation using accuracy and confusion matrix
- Sentiment prediction for new/unseen headlines

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Saransh0412/Sentiment-Analysis-of-Rare_Metals.git
cd Sentiment-Analysis-of-Rare_Metals
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

1. **Open the notebook:**
   - Launch `sentimentofrarelements.ipynb` in Jupyter Notebook or [Google Colab](https://colab.research.google.com/).
   - Execute each cell sequentially.

2. **Test new headlines:**
   - Replace the example headlines in the input cell with your own.
   - Run the prediction cell to see the sentiment output.

---

## Example Output

| Headline | Predicted Sentiment |
|----------|---------------------|
| "Rare earth prices surge amid supply concerns" | Positive |
| "Demand for rare metals declines in Q1" | Negative |

---

## Technologies Used

| Tool / Library | Purpose |
|----------------|---------|
| Python | Core language |
| Pandas, NumPy | Data manipulation |
| Scikit-learn | ML models |
| TextBlob | Sentiment labeling |
| Matplotlib / Seaborn | Visualization |
| NewsAPI | News data source |

---

## Future Work

- [ ] Use advanced models like BERT or RoBERTa
- [ ] Integrate a live dashboard for real-time sentiment tracking
- [ ] Analyze correlation with market prices of rare elements
- [ ] Expand coverage to more rare metals and global news sources

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- [NewsAPI](https://newsapi.org/) — for providing financial news data
- [TextBlob](https://textblob.readthedocs.io/) — for sentiment analysis utilities
- [Scikit-learn](https://scikit-learn.org/) — for machine learning tools and contributors

---

## Authors

| Name | GitHub |
|------|--------|
| Saransh Bhargava | [@Saransh0412](https://github.com/Saransh0412) |
| Shruti Bajpayee | — |
| Anshul Yadav | — |
