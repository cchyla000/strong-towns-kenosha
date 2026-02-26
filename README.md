# Strong Towns Kenosha

Public advocacy site for Strong Towns Kenosha. Design inspired by [Strong Towns Metro Milwaukee](https://www.strongtownsmetromke.org/).

## Stack

- **Astro** (static site), content in repo (Option A). Structure supports adding a simple CMS later (Option B).

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

## Build

```bash
npm run build
npm run preview   # preview production build
```

## Content

- **Events:** Add or edit Markdown files in `src/content/events/`. Frontmatter: `title`, `date`, `time`, `location`, `link` (optional). See existing `2026-03-meetup.md` for the shape.
- **Site config:** Edit `src/data/site.ts` for tagline and contact email.

## Pages

| Path       | Purpose            |
|-----------|--------------------|
| `/`       | Home (hero, 4 steps, Show Up / Partners links) |
| `/show-up`| Events list        |
| `/progress` | Our progress     |
| `/connect` | Contact           |
| `/partners` | Support our partners |