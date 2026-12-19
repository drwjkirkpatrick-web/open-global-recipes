# Open Global Recipes

[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![recipes](https://img.shields.io/badge/recipes-2%2C828%2C602-1565c0)
![countries](https://img.shields.io/badge/countries-137%20of%20200-2f86d6)
![sources](https://img.shields.io/badge/sources-17%20recipe%20sources-2f86d6)
![food.com ratings](https://img.shields.io/badge/food.com%20ratings-489%2C698%20rated-7fb4e3)
![BTD](https://img.shields.io/badge/BTD%20scores-301%2C281-7fb4e3)

A free, open-source recipe database for global cuisine — **2,828,602 recipes** across **137 of 200 countries**, with food.com ratings (489,698 rated), optional Blood Type Diet (BTD) scoring, and daily PDF curation.

**Live on:** https://github.com/drwjkirkpatrick-web/open-global-recipes

---

## What This Is

- **2,828,602 recipes** from 17 recipe sources — 75,321 curated open-source originals plus 2,753,281 from the December 2026 Kaggle bulk import (RecipeNLG, Food.com, over-2M, Epicurious, …)
- **489,698 rated recipes** — food.com ratings (avg 4.63) + review counts, backfilled from the irkaal/foodcom-recipes-and-reviews dataset
- **137 of 200 countries** represented — from Afghanistan to Zambia
- **SQLite-based** — zero-dependency, runs anywhere Python 3 runs
- **Optional BTD add-on** — score any recipe for ABO blood type compatibility (beneficial / neutral / avoid)
- **Daily PDF generator** — cron-ready script to deliver a curated trio of recipes via Telegram, Discord, email, or local directory

**Not included in Git:** The actual `recipes.db` (~3.5 GB) — see "Get the Database" below.

---

## Repository Layout

```
open-global-recipes/
├── README.md                 # This file
├── LICENSE                   # MIT (code), data provenance in docs/
├── .gitignore                # Ignores large DB files, exports, raw_data
├── .github/
│   └── workflows/
│       └── ci.yml            # Placeholder CI — tests schema integrity
├── schema/
│   └── 001_schema.sql        # Full SQLite schema + seed data (countries, data_sources)
├── scripts/
│   ├── import_dpapathanasiou.py       # Bulk import ~78K MIT-licensed dump
│   ├── import_themealdb.py            # TheMealDB area-by-area importer
│   ├── import_wikibooks.py            # Wikibooks Cookbook scraper
│   ├── btd_scorer.py                  # BTD scoring add-on (optional)
│   ├── btd_query.py                   # CLI for BTD-scored recipes
│   ├── query_export.py                # Country search, CSV/JSON/PDF export
│   └── daily_curation.py              # Daily 3-recipe PDF curation
├── docs/
│   ├── ARCHITECTURE.md                # Schema rationale, source decisions
│   ├── DATA_SOURCES.md                # Every source we imported, with license
│   ├── BTD_ADDON.md                   # How to enable blood-type scoring
│   ├── DAILY_CURATION.md              # Cron setup for PDF delivery
│   ├── CONTRIBUTING.md                # Add recipes, normalize, report gaps
│   └── KNOWN_ISSUES.md                # Sparse countries, unicode pitfalls
└── examples/
    ├── sample-query.py                # Python snippet for querying
    ├── sample-cron.sh                 # Daily cron example
    └── sample-pdf-output.txt          # What the daily PDF looks like
```

---

## Quick Start

### 1. Clone

```bash
git clone https://github.com/drwjkirkpatrick-web/open-global-recipes.git
cd open-global-recipes
```

### 2. Get the Database

The full database (~3.5 GB, 2.8M recipes) is too large for Git and no dump release has been published yet. Two ways to get it:

```bash
# Option A: rebuild from sources — clone the companion working repo and
# follow its "Kaggle Datasets — Acquisition & Import" steps
git clone https://github.com/drwjkirkpatrick-web/global-recipe-db.git
#   import_kaggle.py adapters: recipenlg, foodcom, over2m, epicurious, …
#   scripts/backfill_ratings.py adds food.com ratings at the end

# Option B: request a copy — open an issue on either repo
```

### 3. Verify

```bash
sqlite3 recipes.db "SELECT COUNT(*) FROM recipes;"
# → 2828602

sqlite3 recipes.db "SELECT name FROM countries WHERE id IN (SELECT country_id FROM recipes GROUP BY country_id) ORDER BY name LIMIT 10;"
# → Afghanistan, Algeria, Argentina, Australia, Austria, Bahamas, Bangladesh, Belarus, Belgium, Benin
```

### 4. Query

```bash
# List 10 Thai recipes
python3 scripts/query_export.py --country "Thailand" --limit 10

# Find recipes with lemongrass
python3 scripts/query_export.py --ingredient "lemongrass" --limit 10

# Pick one at random
python3 scripts/query_export.py --random

# Export a country to PDF
python3 scripts/query_export.py --pdf-book "Thailand"
```

**Note:** All scripts default to `~/projects/global-recipe-db/recipes.db` for historical convenience. Set `OPEN_GLOBAL_RECIPES_DB` to override:

```bash
export OPEN_GLOBAL_RECIPES_DB="$(pwd)/recipes.db"
python3 scripts/query_export.py --random
```

---

## Core Features

### Country Search & Export

| Flag | What it does |
|------|-------------|
| `--country "Japan"` | List recipes for a country |
| `--ingredient "ginger"` | Search normalized ingredient names |
| `--match-all "garlic,onion,tomato"` | Recipes containing ALL listed ingredients |
| `--random` | One random recipe with full details |
| `--id 42` | Full recipe by ID |
| `--export-csv "Mexico"` | Write `exports/Mexico_recipes.csv` |
| `--export-json "Mexico"` | Write `exports/Mexico_recipes.json` |
| `--pdf-book "Mexico"` | Styled PDF recipe book |

### Scripts are Modular

Every import script is independent. You can run just the sources you trust:

```bash
python3 scripts/import_themealdb.py --db recipes.db       # ~470 recipes
python3 scripts/import_wikibooks.py --db recipes.db       # ~80 recipes (slower, web rate-limits)
# dpapathanasiou_bulk is ~78K — see docs/DATA_SOURCES.md for download link
```

---

## Optional: Blood Type Diet Scoring

The BTD add-on is **completely optional**. The core database works without it.

### What It Does

For any recipe in the database, the scorer:
1. Parses each raw ingredient string
2. Matches it to canonical foods in a BTD food database
3. Computes a composite compatibility score (0–100) for each ABO blood type
4. Labels the recipe **green** (0 avoid ingredients), **yellow**, **red**, or **mixed**

### How to Enable

1. **Get the BTD food database** (separate project, not included here). See `docs/BTD_ADDON.md` for instructions.
2. **Set the BTD database path:**
   ```bash
   export BTD_DIET_DB="/path/to/btdiet.db"
   ```
3. **Initialize the score table:**
   ```bash
   python3 scripts/btd_scorer.py --init
   ```
4. **Backfill all recipes (one-time, ~30 minutes):**
   ```bash
   python3 scripts/btd_scorer.py --backfill
   ```
5. **Query:**
   ```bash
   python3 scripts/btd_query.py green B --limit 20
   python3 scripts/btd_query.py top O --limit 5 --with-recipe
   ```

See `docs/BTD_ADDON.md` for the full matching heuristic, alias expansion, and confidence levels.

---

## Daily PDF Curation

A cron-ready script picks **3 recipes from 3 different countries** each day and renders a styled PDF.

### Basic usage

```bash
python3 scripts/daily_curation.py --text     # Print to stdout
python3 scripts/daily_curation.py --pdf      # Write to exports/daily_<date>.pdf
```

### With BTD filtering

```bash
export BTD_BLOOD_TYPE=B
python3 scripts/daily_curation.py --pdf --blood-type B
```

### Cron setup (daily 8:00 AM PT)

```bash
# Add to crontab
crontab -e
0 8 * * * cd /path/to/open-global-recipes && python3 scripts/daily_curation.py --pdf --blood-type B >> /var/log/daily_recipes.log 2>&1
```

Or use Hermes cron:
```bash
hermes cronjob create --name "Daily Type B Recipes" \
  --schedule "0 8 * * *" \
  --script "python3 /path/to/open-global-recipes/scripts/daily_curation.py --pdf --blood-type B"
```

See `docs/DAILY_CURATION.md` for Telegram/Discord delivery, flag maps, and customization.

---

## Data Sources & Licenses

| Source | License | Recipes | Notes |
|--------|---------|---------|-------|
| RecipeNLG (Kaggle) | Research use (derived from Food.com) | 2,231,142 | Kaggle bulk import, Dec 2026. Source links per recipe. |
| Food.com Recipes (Kaggle) | Public / scraped (Food.com) | 231,623 | Tags + nutrition. |
| Recipe Dataset over 2M (Kaggle) | Unknown | 201,953 | 2.03M source rows deduped against RecipeNLG URLs. |
| dpapathanasiou/recipes | MIT | 73,284 | Scraped Allrecipes/Epicurious. Keyword-inferred country. |
| Recipe Ingredients Dataset (Kaggle) | Unknown | 39,774 | Cuisine-labeled; ingredients only. |
| Epicurious Recipes w/ Ratings (Kaggle) | Unknown | 20,109 | Rating + nutrition. |
| Indonesian Food Recipes (Kaggle) | Unknown | 14,992 | Indonesian-language, by protein category. |
| Food Ingredients & Recipes w/Images (Kaggle) | Unknown | 13,495 | NYT Cooking style with instructions. |
| German Recipes Dataset (Kaggle) | Unknown | 193 | German-language (chefkoch). |
| Food.com Ratings — irkaal (Kaggle) | CC0-1.0 | 0 new recipes — 489,698 ratings backfilled | Adds `rating` + `rating_count` onto existing food.com recipes. |
| world-wide-dishes | Unknown / CC | 750 | Explicit country fields. Heavy African coverage. |
| blood-type-diet | — | 674 | Internal BTD recipes (separate project). |
| TheMealDB | CC BY-SA-like | 472 | Area-tagged; ~30 areas have data. |
| Wikibooks Cookbook | CC BY-SA | 83 | Manual scrape. Structured but thin. |
| Scraped web sources | Fair use | 29 | Assorted gap-fills. |
| INLUS / Food.com | Fair use | 20 | Iceland gap-fill. |
| Hawaii Nutrition Center | None / fair use | 8 | Filtered to actual "Recipes" type only. |
| photo_import | — | 1 | OCR pipeline test. |

**All data is for personal use only.** Do not redistribute recipe text commercially.

See `docs/DATA_SOURCES.md` for full provenance and download instructions.

---

## Contributing

1. **Add a country** — check `schema/001_schema.sql` for the country list; PR with additions
2. **Import a new source** — write a script in `scripts/`, document it in `docs/DATA_SOURCES.md`
3. **Normalize ingredients** — the `recipe_ingredients` table is partially populated; help fill gaps
4. **Report sparse coverage** — open an issue for countries with < 5 recipes

See `docs/CONTRIBUTING.md` for the full workflow.

---

## Known Issues

- **Sparse countries:** 37 countries have < 5 recipes; 63 have zero. See `docs/KNOWN_ISSUES.md`
- **Unicode in PDFs:** fpdf2 core fonts only support latin-1. Use `weasyprint` for non-ASCII recipes.
- **Country inference errors:** ~92% of dpapathanasiou recipes default to USA. Post-import reassign scripts help, but bias remains.
- **BTD alias gaps:** Non-Western ingredients under-match. Add aliases to your BTD `food_aliases` table.

---

## Roadmap

- [x] Kaggle bulk import — 2,753,281 recipes across 8 datasets (Dec 2026; see the companion repo's Kaggle pipeline)
- [x] RecipeNLG import — 2,231,142 recipes (Dec 2026)
- [x] food.com ratings backfill — 489,698 recipes rated (Dec 2026)
- [ ] Full ingredient normalization pipeline (quantity + unit parsing)
- [ ] Web UI for browsing
- [ ] Weekly meal-plan PDF generator
- [ ] Nutrition data overlay (USDA FoodData Central?)
- [ ] BTD backfill for the 2.75M Kaggle recipes (301,281 scores cover the legacy 75K set)

---

## License

Code in this repository is released under the **MIT License**.

Recipe data is compiled from multiple open sources with mixed licenses (MIT, CC BY-SA, and fair-use scraped content). See `docs/DATA_SOURCES.md` for per-source licensing. **Do not redistribute recipe text commercially without verifying source licenses.**

---

Made with curiosity and stomachs growling. Bon appetit.
