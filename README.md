# Market Sentiment

Pulls posts from r/stocks, scores their sentiment with VADER, and shows the results in a Streamlit dashboard.

## How it works

1. **Scrape:** `data_pipeline/scrapers/reddit.py` fetches up to 100 hot posts with PRAW.
2. **Process:** `data_pipeline/processors/text_cleaner.py` scores each post with VADER and extracts its most frequent keywords. If a post has no body text, the title is used.
3. **Save:** `data_pipeline/storage/saver.py` writes a dated CSV to `share/outputs/`.
4. **Explore:** `app.py` shows the sentiment distribution, upvotes vs. sentiment, keywords, and the most positive and negative posts. You can filter by sentiment, keyword, and upvotes.

## Setup

You need Python 3.9+ and [Reddit API credentials](https://www.reddit.com/prefs/apps).

```bash
git clone https://github.com/dylanacosta/market-sentiment.git
cd market-sentiment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements/requirements-data.txt -r requirements/requirements-app.txt
```

Create a `.env` file in the repo root:

```
REDDIT_CLIENT_ID=your_id
REDDIT_CLIENT_SECRET=your_secret
REDDIT_USER_AGENT=market-sentiment by u/your_username
```

## Run

From the repo root:

```bash
python main.py            # scrape and score posts
streamlit run app.py      # open the dashboard
```

Run `main.py` first, because the dashboard needs at least one CSV.

## Why sentiment is scored on the original text

An earlier version scored the cleaned text. Cleaning removes punctuation, capitalization, and emoticons, which VADER uses as signals. For example, "Down 40% :(" scored as neutral after cleaning but negative in its original form. Cleaned text is now used only for keywords and search.

## Limitations

- VADER uses a fixed word list, so it misses sarcasm and trading slang.
- Scores have not been checked against hand-labeled posts.
- Each run is a snapshot of one subreddit's hot posts, not a trend over time.

## Contributors

- [Dylan Acosta](https://github.com/dylanacosta): dashboard and sentiment analysis
- Siddarth Velnati: Reddit scraper and CSV pipeline
