# VeryClever

Mirror of the `https://clever.com` landing page.

- `index.html` is the page, served from `./`.
- `wp-content/` and `wp-includes/` hold its CSS and scripts at the same paths the original uses, so `index.html` references them relatively.
- Images, fonts and the Google Fonts / jsDelivr (select2) files still load from their original hosts.
- The OneTrust cookie-consent scripts were removed, since they only work on clever.com.

The `pull-clever` workflow (Actions tab) can re-crawl the page into `Site/` if it needs refreshing.
