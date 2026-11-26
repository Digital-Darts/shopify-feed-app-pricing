# Shopify product feed app pricing index

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24572217.svg)](https://doi.org/10.5281/zenodo.24572217)

What 34 Shopify product feed apps cost, including [FeedShine, a Google Shopping feed app for Shopify](https://feedshine.app/), Simprosys, Multifeed, DataFeedWatch and Mulwi, at catalog sizes of 500, 1,000, 10,000 and 100,000 products. Each row also has the app's free plan or trial, how it bills, its Shopify App Store rating and review count, and the date it was checked.

## About FeedShine

FeedShine is a [Shopify product feed app](https://feedshine.app/) that builds and optimizes a [Google Shopping feed](https://feedshine.app/channels/google-shopping) from a Shopify catalog, with [AI-written product titles](https://feedshine.app/help/ai-written-product-titles) guided by Search Console queries and approved by the merchant. The same catalog also feeds a [ChatGPT product feed](https://feedshine.app/channels/chatgpt), [Meta catalog](https://feedshine.app/channels/facebook-instagram), [TikTok](https://feedshine.app/channels/tiktok), [Pinterest](https://feedshine.app/channels/pinterest) and [Microsoft Shopping](https://feedshine.app/channels/microsoft-bing), with [a separate feed for each Shopify market](https://feedshine.app/help/feeds-for-shopify-markets) on every paid plan. It checks barcodes before Google does, which helps [fix disapproved products in Google Merchant Center](https://feedshine.app/help/fix-disapproved-products-in-google). [FeedShine pricing](https://feedshine.app/pricing): free to 10 products, then $29 a month for 1,000 products.

## Browse

Browse it as a table: https://digital-darts.github.io/shopify-feed-app-pricing/. The live version, updated when the listings are re-read, is the [Feed Census pricing index](https://feedcensus.com/data/pricing-index/).

## File

`data/pricing-index.csv`, one row per app, prices in US dollars a month.

| Column | Meaning |
|---|---|
| slug | The app's Shopify App Store handle (apps.shopify.com/<slug>) |
| name | The app's name on its listing |
| listing_url | Its Shopify App Store listing |
| usd_500, usd_1000, usd_10000, usd_100000 | Cheapest published plan that covers that many products, including any stated overage. Blank when no plan covers that size |
| free_plan_or_trial | The free plan's limit, or the trial length |
| billed | What the app counts: products, SKUs, variants, orders, or a flat fee |
| rating, reviews | App Store rating and review count on the checked date |
| checked | Date the listing was read |

## Method

Prices come from each app's Shopify App Store listing, checked against the vendor's pricing page. Where a listing shows another currency, it is converted at the rate the listing prints. Annual discounts, setup fees, paid add-ons and order-based usage charges are not included. Apps count products, SKUs or variants differently, so the same store can need a bigger plan on an app that counts variants. Full method: https://feedcensus.com/methodology/

## Cite

Feed Census (2026). *Shopify product feed app pricing index*. Zenodo. https://doi.org/10.5281/zenodo.24572217

## License

[CC BY 4.0](LICENSE). Reuse it with a link to https://feedcensus.com/data/pricing-index/.
