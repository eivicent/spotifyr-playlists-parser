# My personal Spotify Listening Dashboard

Personal analytics over Spotify listening history: daily API scrape → aggregated tables → Quarto website on GitHub Pages.

**Live site:** [https://eivicent.github.io/spotifyr-playlists-parser/](https://eivicent.github.io/spotifyr-playlists-parser/)

This project is for personal use and educational purposes. Full listening history is stored in this public repo.

## Features

| Page | What it shows |
|------|----------------|
| **Home** | This-week glance, data coverage, recent trends |
| **Summary** | Songs/day trends, repetition KPI, diversity |
| **Monthly** | Month-over-month comparisons and seasonality |
| **Weekly Patterns** | Day-of-week patterns and weekly cumulatives |
| **Artists** | Top artists, streaks, diversity over time |
| **Discovery** | New artists/tracks and discovery rates |
| **Intraday** | Hour-of-day heatmap and listening sessions |
| **Lifecycle** | Artist stickiness, comebacks, drift |

## Pipeline

```text
Daily parsing (cron)  →  data/daily/YYYY-MM-DD.csv
        ↓
Process Data (targets) →  data/processed/*.rds
        ↓
Deploy Quarto site     →  GitHub Pages
```

1. **Daily parsing** (`.github/workflows/daily_parsing.yml`) — runs **3×/day** (`06:00`, `14:00`, `22:00` UTC), decrypts the OAuth token, calls Spotify Recently Played, appends/dedupes into per-day CSVs.
2. **Process Data** (`.github/workflows/process_data.yml`) — runs `targets` when tracked CSVs or processing code change, and commits the input fingerprint alongside the aggregates in `data/processed/`. A failed run doesn't advance the fingerprint, so the next successful scrape can retry processing even if it found no new plays. Run the workflow manually to force processing.
3. **Deploy** (`.github/workflows/deploy.yml`) — renders after successful processing if site inputs differ from the last successful Pages deployment, or if the site hasn't been published yet today (UTC). A daily scheduled check also refreshes date-sensitive pages. Site-source pushes and manual runs always build. The `docs/` output is built in CI only (not committed).

### Local development

```bash
# 1. Install R packages used by the site (see deploy.yml) plus targets
# 2. Aggregate raw CSVs (requires data/daily/)
Rscript src/scripts/process_data.R

# 3. Render the site
quarto render

# 4. Open docs/index.html
```

Scraping locally also needs `secrets/my_secret` (see below) and Spotify app credentials in the environment.
Install the packages listed in `.github/workflows/daily_parsing.yml` with `pak::pkg_install()` before running `Rscript src/scripts/daily_parsing.R`. The workflow pins the [spotifyr compatibility patch](https://github.com/sillyplots/spotifyr/pull/228) because CRAN's spotifyr 2.2.5 does not load with rvest 1.1.0.

## Data layout

```text
data/
├── daily/       # Per-day listening CSVs (source of truth)
├── processed/   # Aggregates produced by targets (*.rds)
└── weekly/      # Legacy Discover Weekly archives (kept; not used by the site)
```

### Daily CSV schema

Semicolon-separated, quoted. Shared reader/writer: `src/R/daily_io.R`.

| Column | Description |
|--------|-------------|
| `played_at` | Spotify timestamp |
| `track.name` | Track title |
| `track.id` | Spotify track ID (empty on older files) |
| `name` | Primary artist name |
| `artist.id` | Primary artist Spotify ID (empty on older files) |
| `featured_artists` | Additional artists, `\|`-separated (empty if solo / older files) |
| `featured_artist_ids` | Additional artist IDs, `\|`-separated (empty if solo / older files) |
| `played` | Parsed play time |
| `day` | Calendar date |

Charts and aggregates still key off the **primary** artist (`name` / `artist.id`). Featured columns are stored for collabs without changing existing top-artist logic.

Identity for analytics currently uses display names so historical rows without IDs stay continuous. `track.id` / `artist.id` are stored going forward for enrichment and a future ID-based key switch after backfill.

## Secrets & auth

GitHub Actions secrets:

- `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` — Spotify developer app
- `LARGE_SECRET_PASSPHRASE` — decrypts `config/my_secret.gpg` → `secrets/my_secret` (user OAuth token used by the scrape)

`secrets/` and `.httr-oauth` are gitignored. Do not commit plaintext tokens.

### Refreshing the OAuth token

Spotify no longer accepts `localhost` redirect URIs. In the [Developer Dashboard](https://developer.spotify.com/dashboard) register:

```text
http://127.0.0.1:1410/
```

Then locally (opens a browser):

```bash
export HTTR_SERVER=127.0.0.1 HTTR_SERVER_PORT=1410
# ensure SPOTIFY_CLIENT_ID / SPOTIFY_CLIENT_SECRET are in ~/.Renviron
Rscript -e 'readRenviron("~/.Renviron"); Sys.setenv(HTTR_SERVER="127.0.0.1"); tok <- httr::oauth2.0_token(httr::oauth_endpoint(authorize="https://accounts.spotify.com/authorize", access="https://accounts.spotify.com/api/token"), httr::oauth_app("spotifyr", Sys.getenv("SPOTIFY_CLIENT_ID"), Sys.getenv("SPOTIFY_CLIENT_SECRET")), scope="user-read-recently-played user-read-email user-read-private", use_basic_auth=TRUE, cache=FALSE); dir.create("secrets", showWarnings=FALSE); saveRDS(list(tok), "secrets/my_secret")'
# Re-encrypt with the same passphrase stored in LARGE_SECRET_PASSPHRASE, then commit config/my_secret.gpg
```


## Tech stack

- **R** + [`spotifyr`](https://github.com/charlie86/spotifyr), [`targets`](https://books.ropensci.org/targets/), tidyverse-ish stack
- **Quarto** website (`cosmo` theme, `styles.css`)
- **Viz:** ggplot2, ggiraph, gt, bslib value boxes
- **CI:** GitHub Actions → GitHub Pages
