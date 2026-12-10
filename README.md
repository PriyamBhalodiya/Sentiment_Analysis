# Sentiment Analysis of Product Reviews

Sentiment analysis of Amazon food reviews using Python and TextBlob.

## What the project does
1. Loads the first 5,000 rows of `Reviews.csv`
2. Removes empty and duplicate review texts (4,984 reviews remain)
3. Labels each review Positive, Negative or Neutral using TextBlob polarity
4. Saves charts of the results

## Results
| Sentiment | Reviews | Share |
|---|---|---|
| Positive | 4,403 | 88.3% |
| Negative | 501 | 10.1% |
| Neutral | 80 | 1.6% |

![Sentiment count](charts/bar_chart.png)
![Sentiment distribution](charts/pie_chart.png)
![Rating vs sentiment](charts/rating_vs_sentiment.png)

## Limitations
- TextBlob is a simple word-based method and can mislabel reviews. For example, one 2-star review in the first five rows is labelled Positive.
- Only the first 5,000 rows are analysed, which is not a random sample.

## How to run
1. Download `Reviews.csv` from the [Amazon Fine Food Reviews dataset](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews) on Kaggle.
2. Put it in the same folder as `analysis.ipynb`.
3. Install the libraries: `pip install -r requirements.txt`
4. Run `jupyter notebook analysis.ipynb`

## Files
- `analysis.ipynb`: code
- `Summary.pdf`: written summary
- `charts/`: saved charts
