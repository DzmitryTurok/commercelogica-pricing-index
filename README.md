# E-commerce Software Pricing Index

An open dataset of published prices for e-commerce operations software: shipping, order and inventory management, 3PL fulfillment, reviews and UGC, e-commerce accounting and email tools.

- **Live version and source:** https://commercelogica.com/pricing-index/
- **File:** `pricing_index.csv`, refreshed monthly from https://commercelogica.com/pricing-index/csv/ by a GitHub Action
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Commercelogica Pricing Index" with a link to https://commercelogica.com/pricing-index/

## What's inside

As of December 2026: 52 tools and 167 plans. Each row is a plan or a volume tier within a plan.

| Column | Meaning |
|---|---|
| row_type | `plan` or `tier` (a volume tier within a plan) |
| tool_slug, tool_name | Tool identifier and name |
| category | Tool category (for example Shipping, Inventory, Reviews & UGC, E-commerce Accounting) |
| plan_name | Plan name as the vendor shows it |
| currency | Currency of the price (USD, EUR, ...) |
| price_monthly | List price per month on monthly billing |
| price_annual_per_month | Monthly equivalent on annual billing, when published |
| volume_up_to, volume_unit | Upper limit of the tier and its unit (orders, shipments, labels, ...) |
| usage_limit | Plan limit as published |
| surcharges | Per-unit fees and paid extras |
| price_note | Notes such as "Quote only" or "Starting price" |
| source_url | Vendor page where the price was checked |
| verified_date | Date the price was checked (YYYY-MM-DD) |

## Method

Every price comes from the vendor's own pricing page or app-store listing and is recorded with its URL and the date it was checked. Quote-only plans are listed without a price. Prices are list prices as the vendor shows them; postage, carrier fees and taxes are not included unless a row says so.

Found an outdated price? Open an issue or write to dzmitry@commercelogica.com.

## Citation

Commercelogica (2026). *E-commerce Software Pricing Index*. https://commercelogica.com/pricing-index/
