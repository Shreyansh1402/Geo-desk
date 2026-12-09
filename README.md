# Geo Desk

A private page of ready-to-post geopolitical tweet drafts. Static site, no build step.

## How it works

- `index.html` is the whole app.
- `data/index.json` lists the available batches, newest first: `{"batches": ["2026-12-05-0900", "2026-12-05-0800", "2026-12-04"]}`
- A batch id is `YYYY-MM-DD-HHMM` (hourly, India time) or `YYYY-MM-DD` (daily). Each batch lives in `data/<id>.json`.
- `data/stats.json` is the library behind the random stat panel: `{"stats": [{"value", "label", "source", "category", "visual"}]}`. Numbers from the current batch are mixed in automatically.
- An open page checks for a newer batch every 5 minutes and offers to load it. The "Get latest" button checks at once.

Netlify redeploys whenever a commit lands on the main branch, so adding a new batch file and updating `data/index.json` is all an update needs. Batches are made on demand, not on a schedule.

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

Categories in use: Russia-Ukraine, Middle East, Europe, Asia, India, Americas, Africa, Tech & Trade, Science, Infrastructure.

`visual` picks the illustration on the image card: ship, missile, atom, chip, talks, shield, train, ballot, gavel, flood, globe, helmet, satellite, chart, water, rocket, bridge, flask. New ones can be added to `ART` in `index.html`. `stat` and `fact` are optional; use them only when a solid number or fact exists. Illustrations are symbolic and never depict real people.

`photo_query` drives the free-photo search on Wikimedia Commons; use a place, building or object, never a person's name. `image_prompt` describes a scene without real people, text or logos.

## Explainer threads

A batch may also carry `"threads"` next to `"items"`:

```json
"threads": [
  {
    "id": "short-unique-slug",
    "title": "Why the Strait of Hormuz matters to India",
    "category": "India",
    "visual": "ship",
    "tweets": ["Tweet 1, the hook", "Tweet 2", "Tweet 3", "Tweet 4", "Tweet 5, the takeaway"],
    "source_name": "Reuters",
    "source_url": "https://..."
  }
]
```

Each thread has 4 or 5 tweets of 270 characters or fewer. The site adds the 1/5 numbering when the whole thread is copied, so do not write numbers into the tweets.

## Editorial rules

- A batch has 10 items: 7 on politics and geopolitics, 3 on science and infrastructure (categories `Science` and `Infrastructure`), plus 1 or 2 explainer threads.
- Simple language. Short sentences, everyday words, no jargon. If a term is needed, explain it in a few words. A 14-year-old should follow every tweet.
- India first. Lead with stories that matter to India, show what each world story means for India where there is a real link, and highlight real Indian achievements in space, science, infrastructure, defence, economy and technology. Aim for at least 4 of the 10 items to be about India or its direct interests when real news exists.
- India focus never bends the facts: no exaggeration, no invented numbers, no false claims, no insults toward other countries or peoples, and no taking sides between Indian political parties.
- Built to travel. Open with the most striking fact or number. One idea per tweet. Say why it matters. Use 1 to 3 hashtags people really follow. Pick stories people are talking about right now. No clickbait and nothing misleading: the hook must be true.
- New developments first. Never repeat a tweet or headline from the previous 24 hours of batches.
- Every tweet states only what a named outlet or official reported, in original wording. No copied sentences.
- Where accounts conflict, say who says what.
- The take adds context: why it matters, what to watch, what it means for India.
- Always look for a direct article link as `source_url` so X shows that article's preview image.
- Keep the newest 72 batches in `data/index.json`.
- Only add to `data/stats.json` figures that are verified, dated and sourced.

## Deploy

Netlify: Add new site, Import from Git, pick this repo. Leave the build command empty and set the publish directory to `.`.


## Hosting on Cloudflare (Workers static assets)
- `wrangler.jsonc` serves this folder as a static site. `.assetsignore` keeps config and README files off the public site. `_headers` sets no-cache for `/data/*` and noindex for all pages.
- In Cloudflare: Workers & Pages > geo-desk > Settings > Build: build command empty, deploy command `npx wrangler deploy`. Every push to `main` redeploys.
