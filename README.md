[![Verla Lab — Python data tools](https://raw.githubusercontent.com/Verla-lab/open-web-data-scrapers/main/verla.svg)](https://verla-lab.github.io/open-web-data-scrapers/)

Compare inventory reports, track search rankings, or turn public data into a spreadsheet. Start with the included sample files. No account or API key is needed for the offline examples.

[Explore tools](https://verla-lab.github.io/open-web-data-scrapers/#tools)　·　[Preview sample reports](https://verla-lab.github.io/open-web-data-scrapers/#samples)　·　[GitHub directory](https://github.com/Verla-lab/open-web-data-scrapers#readme)

## What do you want to do?

| Start here | What you get |
| --- | --- |
| [Audit TikTok Shop variants](https://github.com/Verla-lab/tiktok-shop-variant-audit#readme) | See which sizes are sold out and which have missing data. [Preview eight variants](https://github.com/Verla-lab/tiktok-shop-variant-audit/blob/main/examples/report.csv). |
| [Check a Walmart shopping list by store](https://github.com/Verla-lab/walmart-store-stock-check#readme) | Find stores with every item and distinguish a shortage from missing stock data. [Preview four sample stores](https://github.com/Verla-lab/walmart-store-stock-check/blob/main/examples/report.csv). |
| [Compare two Amazon inventory exports](https://github.com/Verla-lab/amazon-seller-sku-diff#readme) | A CSV of price, stock and promotion changes by SKU. Missing quantities stay separate from zero stock. |
| [Track Google ranking changes](https://github.com/Verla-lab/google-search-rank-tracker-python#readme) | A report showing which pages moved and which fell outside the saved results. |
| [Export Hacker News stories](https://github.com/Verla-lab/hacker-news-scraper-python#readme) | A spreadsheet of headlines, links, scores and timestamps. Try sample data or use the official public API. |

## A look at the output

One item in the [sample inventory report](https://github.com/Verla-lab/amazon-seller-sku-diff/blob/main/examples/report.csv) changed in three ways.

| SKU | Field | Before | After |
| --- | --- | ---: | ---: |
| BLUE-01 | Price (USD) | 24.90 | 19.90 |
| BLUE-01 | Quantity | 8 | 0 |
| BLUE-01 | Promotion | off | on |

[Run the comparison](https://github.com/Verla-lab/amazon-seller-sku-diff#run-the-example) · [Explore other tools](https://github.com/Verla-lab/open-web-data-scrapers#readme) · [Suggest a project](https://github.com/Verla-lab/open-web-data-scrapers/blob/main/CONTRIBUTING.md)

## Working with data

Use public or explicitly authorized data. Respect site terms, robots guidance, rate limits and privacy. Stop when a service asks for login or verification. Keep private information out of examples and issue reports.

These projects are independent educational examples. The websites named here do not sponsor or endorse them.
