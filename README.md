<p align="center">
  <a href="https://scrapfly.io/scrapers/tiktok"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="TikTok Scraper for Python. Posts, channels and comments." width="100%">
  </picture></a>
</p>

# TikTok Scraper for Python

Run `scrape_search` with a keyword to find posts. To read the comments on one of them, give `scrape_comments` its URL.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-tiktok-python-json) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/tiktok-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [tiktok.py](tiktok.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_channel` | `url` | None |
| `scrape_comments` | `post_url` | None |
| `scrape_posts` | `urls` | None |
| `scrape_profiles` | `urls` | None |
| `scrape_search` | `keyword` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"keyword": "KEYWORD"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/tiktok-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
