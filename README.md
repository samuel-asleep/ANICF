# ANICF — AnimePahe API & Streaming Toolkit

A self-hostable Next.js app that turns [AnimePahe](https://animepahe.si) into a clean REST API, with a built-in Kwik video extractor, a download proxy, and a documented landing page.

> AnimePahe is an unofficial source — this project is for educational purposes. The upstream site went down; the scraper code remains as a reference implementation of the extraction patterns (API session flow, Kwik link resolution, Cloudflare handling).

## What's inside

| Route | Description |
| --- | --- |
| `GET /api/animepahe/search/{query}` | Search anime by title |
| `GET /api/animepahe/info/{animeId}` | Metadata, episode list, session IDs |
| `GET /api/animepahe/sources/{episodeId}` | Resolve Kwik embed → direct stream URLs |
| `GET /api/download/[...link]` | Streaming download proxy for resolved links |

The landing page (`/`) documents the endpoints with clickable examples.

## Highlights

- **Kwik extractor** — resolves the Kwik player embed (obfuscated JS) to direct `.mpd`/`.mp4` links, without a browser
- **Configurable upstream** — `ANIMEPAHE_BASE_URL` env var, so domain changes are a one-line fix, no redeploy of extraction logic
- **Consumet-style parser architecture** — the `AnimePahe` parser extends a generic `AnimeParser` interface (`search`, `info`, `sources`), so swapping providers means writing one class
- **Next.js 15 + Tailwind + dark mode** — shadcn/ui components, theme toggle

## Run

```bash
git clone https://github.com/samuel-asleep/ANICF
cd ANICF
npm install
npm run dev        # http://localhost:3000

# optional
export ANIMEPAHE_BASE_URL="https://animepahe.ru"   # whatever the current mirror is
```

## Deploy

- **Cloudflare**: `wrangler.toml` included — `npx wrangler deploy`
- **Firebase Studio / App Hosting**: `apphosting.yaml` included

## Stack

Next.js 15 · TypeScript · Tailwind CSS · shadcn/ui · Cloudflare Workers · Node fetch (no headless browser)

## Related

- [moviebox-api](https://github.com/samuel-asleep/moviebox-api) — the same approach applied to a streaming app's signed REST backend
- [wa-bot](https://github.com/samuel-asleep/wa-bot) — WhatsApp command bot with HTML-to-image rendering
