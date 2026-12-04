# Geo Desk

A private page of ready-to-post geopolitical tweet drafts. Static site, no build step.

## How it works

- `index.html` is the whole app.
- `data/index.json` lists the available days, newest first: `{"dates": ["2026-12-05", "2026-12-04"]}`
- `data/YYYY-MM-DD.json` holds one day's drafts.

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
      "source_name": "Reuters",
      "source_url": "https://..."
    }
  ]
}
```

Categories in use: Russia-Ukraine, Middle East, Europe, Asia, India, Americas, Africa, Tech & Trade.

## Editorial rules for the daily update

- About 15 items, the most consequential first, spread across regions.
- Every tweet states only what a named outlet reported, in original wording. No copied sentences.
- Where accounts conflict, say who says what.
- The take is analysis, not advocacy: what to watch, why it matters, both sides' logic.
- Prefer a direct article link as `source_url` so X shows that article's preview image.
- Keep the last 30 days in `data/index.json`.

## Deploy

Netlify: Add new site, Import from Git, pick this repo. Leave the build command empty and set the publish directory to `.`.
