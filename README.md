# Movies Wrapped

A Spotify-Wrapped-style recap of your Letterboxd diary. It's one file (`index.html`) and needs no build step or server.

## Use it
1. Open `index.html` in Chrome, Edge or Firefox.
2. Click **Choose export folder** and pick the `letterboxd-…-utc` folder, or drop the folder or zip onto the page.
3. Switch between **2026 / 2025 / All time**, then hit **▶ Play your Wrapped**.

Your data stays in your browser (localStorage). Nothing is uploaded anywhere.

## Movie lookups (genres, actors, directors, studios, IMDb scores)
Click **Enrich with TMDB / IMDb**:
- **TMDB key (required, free):** https://www.themoviedb.org/settings/api. Provides genres, cast and crew, studios, runtime, release dates, keywords and the TMDB score.
- **OMDb key (optional, free):** https://www.omdbapi.com/apikey.aspx. Adds the IMDb rating, Metascore and Rotten Tomatoes score. IMDb has no free public API; OMDb is the usual way in.

Lookups are cached, so re-running only fetches new or missing films. If a title matches the wrong movie, paste the correct TMDB ID (the number in its themoviedb.org URL) into the film table and press Enter.

## How movies are matched
Every film is treated as a theater watch. When several movies share a title, the app picks the one TMDB lists as released in theaters between **Nov 1 of the previous year** and when you watched it, so *Obsession* matches the one that was actually playing. Older films fall back to title and year. If a match is still wrong, paste the right TMDB ID in the film table.

## Tier list
At the bottom of the page: drag posters into tiers, rename or recolor tiers, add, reorder or remove them, or use **Auto-place by my ratings** as a starting point. Each year keeps its own list. **Download image** saves it as a PNG, and it also appears near the end of the Wrapped story.

## Deploy (Render static site / GitHub Pages)
1. In the app, open **⋯ → Download snapshot** and save `wrapped-data.json` next to `index.html`.
2. Commit both files. When the page is served over http(s), it loads the snapshot automatically, export and lookups included.
   (Your diary and reviews will be public on that site, the same as they are on Letterboxd.)

## Updating
Export again from Letterboxd, then use **⋯ → Import a newer export**. Cached lookups are kept.
