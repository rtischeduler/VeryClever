# VeryClever

Crawler workspace for `https://clever.com`.

## Pulling the site

Run the `pull-clever` workflow (landing page plus its CSS and scripts only, max 60 fetches, 2 levels deep) (Actions tab, Run workflow). Inputs: start page (default `https://clever.com`), output folder (default `Site`), extra hosts to follow (cdn or api hosts). It saves every text file it can reach into `Site/files/<host>/...` and writes `Site/index.tsv` (status per URL), `Site/urls.txt` and `Site/endpoints.tsv` (API-looking strings found in scripts), then commits the result.
