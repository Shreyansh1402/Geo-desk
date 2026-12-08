# Geo Desk

A private page of ready-to-post geopolitical tweet drafts. Static site, no build step.

## How it works

- `index.html` is the whole app.
- `data/index.json` lists the available batches, newest first: `{"batches": ["2026-12-05-0900", "2026-12-05-0800", "2026-12-04"]}`
- A batch id is `YYYY-MM-DD-HHMM` (hourly, India time) or `YYYY-MM-DD` (daily). Each batch lives in `data/<id>.json`.
- `data/stats.json` is the library behind the random stat panel: `{"stats": [{"value", "label", "source", "category", "visual"}]}`. Numbers from the current batch are mixed in automatically.
- An open page checks for a newer batch every 5 minutes and offers to load it.

Netlify redeploys whenever a commit lands on the main branch, so adding a new day file and updating `data/index.json` is all a daily update needs.

## Day file format

```json
{
  "date": "2026-12-04",
  "items": [
    {
      "id": "short-unique-slug",
      "category": "Middle East",
      "region": "Iran / Gulf",
      "headline": "Short headline, also used on the image card",
      "tweet": "The post itself, 280 characters or fewer, hashtags included.",
      "take": "One or two neutral sentences of context for a reply or thread.",
      "visual": "ship",
      "stat": {"value": "30%", "label": "what the number measures, with who reported it"},
      "fact": "One verifiable background fact, optional.",
      "photo_query": "Strait of Hormuz",
      "image_prompt": "Scene description for an AI image generator.",
      "source_name": "Reuters",
      "source_url": "https://..."
    }
  ]
}
```

Categories in use: Russia-Ukraine, Middle East, Europe, Asia, India, Americas, Africa, Tech & Trade.

`visual` picks the illustration on the image card: ship, missile, atom, chip, talks, shield, train, ballot, gavel, flood, globe, helmet, satellite, chart, water. New ones can be added to `ART` in `index.html`. `stat` and `fact` are optional; use them only when a solid number or fact exists. Illustrations are symbolic and never depict real people.

`photo_query` drives the free-photo search on Wikimedia Commons; use a place, building or object, never a person's name. `image_prompt` describes a scene without real people, text or logos.

## Editorial rules for the daily update

- Hourly batches carry 10 items: new developments first, then the biggest running stories with a fresh angle. Never repeat a tweet from the previous 24 hours of batches.
- Every tweet states only what a named outlet reported, in original wording. No copied sentences.
- Where accounts conflict, say who says what.
- The take is analysis, not advocacy: what to watch, why it matters, both sides' logic.
- Always look for a direct article link as `source_url` so X shows that article's preview image.
- Keep the newest 72 batches in `data/index.json`.
- Only add to `data/stats.json` figures that are verified, dated and sourced.

## Deploy

Netlify: Add new site, Import from Git, pick this repo. Leave the build command empty and set the publish directory to `.`.
