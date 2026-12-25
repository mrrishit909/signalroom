# SignalRoom

A one-page retail analytics site you read by scrolling. A single ribbon shows 23 months of net
revenue (Nov 2024 to Sep 2026, with Sep 2026 a partial month) for a made-up retailer. Seven
scenes follow it: Year, Season, Promo, Slice, Shelf, Return and Proof.

- Drag the lens, or press the left and right arrow keys, to pick a month. A receipt-style slip
  shows that month from gross revenue down to net revenue and margin.
- The region, channel and category filters change the ribbon and the slip.
- The last scene, Proof, shows how the numbers on the page tie back to the data.

Live site: https://mrrishit909.github.io/signalroom/

## Data

All data is synthetic. `data/generate_seed_data.py` (seed 20260101) creates a fake retailer with
customers, products, stores, orders and inventory. It describes no real business or real people.
Metric definitions are in `docs/metrics.md`.

The site reads the JSON files in `site/public/data/`. They are committed, so you only need the
steps below if you want to rebuild the data:

1. `python3 data/generate_seed_data.py` writes CSV files to `data/raw/`.
2. From the repo root, `dbt seed`, `dbt run` and `dbt test` load those files and build the models
   in `models/` into `db/signalroom.duckdb`. The profile is `profiles.yml` (DuckDB), so dbt needs
   the `dbt-duckdb` adapter. `tests/reconciliation_fact_sales_matches_raw.sql` checks that every
   `fact_sales` row matches a separate calculation from the raw data.
3. `python3 scripts/export_fixtures.py` writes the JSON files in `site/public/data/`.
   `scripts/generate_parity_fixture.py` writes `site/src/lib/__fixtures__/parity_cases.json`,
   which a unit test uses to check the in-browser totals against SQL.

The repo has no Python requirements file. The two export scripts import `duckdb`.

## Run it locally

```sh
cd site
npm ci
npm run dev
```

The site is served under `/signalroom/`, the same path it has on GitHub Pages.

## Checks

```sh
cd site
npm run lint          # oxlint
npm test              # Vitest unit tests in src/
npm run build         # tsc -b, then vite build into site/dist
npx playwright test   # browser tests against the built site
```

Playwright runs `npm run preview` on port 4173, so build first. Outside CI it reuses any server
already listening on 4173, so make sure nothing else is using that port. The browser tests cover
axe accessibility checks at 1440 and 390 px wide, the keyboard controls, reduced motion, and a
check that the page makes no requests to other sites.

`site/tests/evidence-harness.mjs` takes screenshots, scroll recordings and frame timings of a
served build (`node tests/evidence-harness.mjs --base-url http://localhost:4173` from `site/`).
It writes to `artifacts/evidence/` at the repo root, which is not committed.

## Publish

GitHub Pages serves the root of the `gh-pages` branch. That branch holds only the built files
from `site/dist` plus an empty `.nojekyll` file. Nothing is built on push, so a push to `main`
does not change the live site. To publish, build and then replace the branch contents:

```sh
cd site && npm ci && npm run build && cd ..
git worktree add ../signalroom-gh-pages gh-pages
git -C ../signalroom-gh-pages rm -rq .
cp -R site/dist/. ../signalroom-gh-pages/
touch ../signalroom-gh-pages/.nojekyll
git -C ../signalroom-gh-pages add -A
git -C ../signalroom-gh-pages commit -m "Deploy site/dist (YYYY-MM-DDTHH:MM:SSZ)"
git -C ../signalroom-gh-pages push origin gh-pages
git worktree remove ../signalroom-gh-pages
```

Push `main` as well, so the source matches what is live.

## Layout

- `site/`: the React, TypeScript and Vite app. D3 draws the shapes and Motion runs the animation.
- `data/`, `models/`, `tests/`, `scripts/`: the data pipeline described above.
- `design/approved/`: the design, motion, scroll and responsive specs the site follows.
- `docs/metrics.md`: how each metric is defined.
- `CREDITS.md`: the third-party packages and fonts that ship with the site.
