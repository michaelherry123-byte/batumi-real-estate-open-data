# Batumi real estate open data

Open data on apartment prices, rents and new-build projects in Batumi, Georgia, published by
[BatumiBuyRent.com](https://batumibuyrent.com/), an independent guide to buying and renting in Batumi.

Every figure is dated and sourced. The same numbers are shown, with charts and explanations, on
[Batumi in numbers](https://batumibuyrent.com/guide/batumi-in-numbers/); all files and how to cite them are on
[Open data](https://batumibuyrent.com/guide/open-data/).

Permanent identifier (all versions, on Zenodo): [10.5281/zenodo.25638028](https://doi.org/10.5281/zenodo.25638028).

## Files

| File | What it holds | Source |
|---|---|---|
| `batumi-new-build-price-index.csv` | New-build price index, one point per month from December 2024 (= 100) to December 2026, and the 12-month change by area | BatumiBuyRent calculation from Korter price histories (read 13 and 14 December 2026) |
| `batumi-new-build-price-index-by-area.csv` | The index for each of the five areas, month by month, from the first month with at least two projects compared (that month = 100), with the number of projects compared | BatumiBuyRent calculation from Korter price histories (read 13 and 14 December 2026) |
| `batumi-tbilisi-new-build-prices.csv` | Average price per m² on the new-build market in Batumi (turnkey) and Tbilisi (white frame), December 2024 to August 2026, with an index (December 2024 = 100). The finish differs: compare the changes, not the levels | Galt & Taggart |
| `batumi-apartment-prices-2026-11.csv` | Average price per m² by area (August 2026), price range, sales January–August 2026, long-term rent per m² | Galt & Taggart |
| `batumi-apartment-prices-2026-11.json` | The same, plus city averages, rental yield, utility tariffs and project completions | Galt & Taggart, Korter, GNERC |
| `batumi-construction-status-2026-12.csv` | Announced completion date of each new-build project we follow, buildings delivered | Korter (read December 2026) |
| `batumi-finished-new-builds-2026-12.csv` | New-build projects with at least one building delivered: starting price per m², apartments the developer lists as available, finishing, instalment plan, 12-month change of the starting price per m² | Korter (read December 2026) |
| `batumi-new-build-prices-2026-12.csv` | Developer starting price per m², cheapest apartment and announced completion of the new-build projects we follow in Old Batumi, New Boulevard, Alley of Heroes, Makhinjauri and Gonio-Kvariati; 12-month change of the starting price per m² where Korter's price history matches it (read 13 Dec 2026); rank of each project among those with a published figure (`3 of 41`): lowest price per m², cheapest apartment, closest to the sea, longest instalment plan | Korter (read December 2026) |

## How the index is made

Each month, only the projects priced both that month and the month before are compared; the index moves by the geometric
mean of their changes (matched sample, chain-linked). A project that joins later does not move the index by joining. The
price followed is the developer's lowest asking price per m² on Korter, for 29 projects at the end of the period and 18 at the
start. These are asking prices, not sale prices, and they also move when the cheapest apartments sell. Each area counts a few
projects only: read the area figures as a direction.

## Reading the prices

Prices are in US dollars, as quoted by developers in Georgia. Developer prices change often: each row carries the
date the developer last updated it on Korter.

## Licence

[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may reuse, quote and chart this data, including commercially, with a link to
[BatumiBuyRent.com](https://batumibuyrent.com/).

The licence covers our compilation, dating and calculations. The averages by area are figures published by Galt & Taggart, and
the new-build prices are the developers' offers shown on Korter: credit them too when you reuse those columns.

Suggested credit: *Source: BatumiBuyRent.com, from Galt & Taggart and Korter data, https://doi.org/10.5281/zenodo.25638028*

## Updates

The files are refreshed when the sources publish new figures. Corrections: contact@batumibuyrent.com.
