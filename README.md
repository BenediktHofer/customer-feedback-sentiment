# customer-feedback-sentiment

Tags customer comments in a CSV with sentiment (positive/neutral/negative)
and a one-sentence summary using the Claude API.

## Setup

Install the required package:

```bash
pip install anthropic
```

Requires an Anthropic API key, set as an env var before running the script:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## Usage

Run `sentiment_tagger.py`, passing the path to your input CSV and the path
to write the output CSV to. `input.csv` and `output.csv` below are just
placeholder names — swap in your own file paths.

```bash
python sentiment_tagger.py input.csv output.csv
```

Example, using the sample `bike_comments.csv` in this directory:

```bash
python sentiment_tagger.py bike_comments.csv bike_comments_tagged.csv
```

### Options

- `--comment-column` — name of the column holding comments (default: `comment`)
