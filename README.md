<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-airbnb"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Airbnb Scraper for Python. Rental listings and property details." width="100%">
  </picture></a>
</p>

# Airbnb Scraper for Python

Use `scrape_listings` to search a destination. Pass the listing URLs you want to inspect to `scrape_properties`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-airbnb) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/airbnb-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [airbnb.py](airbnb.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_listings` | `query` | `check_in`, `check_out`, `adults`, `max_pages` |
| `scrape_properties` | `urls` | `check_in`, `check_out`, `adults` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_listings '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_listings`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "url": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "room_type": {"type": ["string", "null"]},
      "rating": {"type": ["number", "null"]},
      "review_count": {"type": ["integer", "null"]},
      "price_total": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · url, id, title, description</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": "string"},
      "id": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "room_type": {"type": ["string", "null"]},
      "overview": {"type": ["array", "null"], "items": {"type": "string"}},
      "amenities": {"type": ["array", "null"], "items": {"type": "string"}},
      "images": {"type": ["array", "null"], "items": {"type": "string"}},
      "host": {
        "type": ["object", "null"],
        "properties": {
          "name": {"type": ["string", "null"]},
          "is_superhost": {"type": ["boolean", "null"]}
        }
      },
      "coordinates": {
        "type": ["object", "null"],
        "properties": {"lat": {"type": "number"}, "lng": {"type": "number"}}
      },
      "location": {"type": ["string", "null"]},
      "person_capacity": {"type": ["integer", "null"]},
      "rating": {"type": ["number", "null"]},
      "review_count": {"type": ["integer", "null"]},
      "price_per_night": {"type": ["string", "null"]},
      "price_total": {"type": ["string", "null"]},
      "reviews": {
        "type": ["array", "null"],
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "string"},
            "reviewer": {"type": ["string", "null"]},
            "rating": {"type": ["integer", "null"]},
            "date": {"type": ["string", "null"]},
            "text": {"type": ["string", "null"]},
            "response": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/airbnb-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · The [collection license](LICENSE) is NPOSL-3.0. The source [package metadata](pyproject.toml) lists MIT. This example only installs dependencies.
