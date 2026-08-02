# customer-feedback-sentiment

Tags customer comments in a CSV with sentiment (positive/neutral/negative)
and a one-sentence summary using the Claude API.

## Setup

```bash
pip install anthropic
```

Requires an Anthropic API key, set as an env var.

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## Usage

```bash
python sentiment_tagger.py input.csv output.csv
```

Example, using the sample `bike_comments.csv` in this repo:

```bash
python sentiment_tagger.py bike_comments.csv bike_comments_tagged.csv
```

### Options

- `--comment-column` — name of the column holding comments (default: `comment`)
