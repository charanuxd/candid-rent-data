# Candid rent medians

Median monthly rent by city and home type, from renter reports and public listings. Edition 2026-11.

Live page and latest CSV: https://candidrent.com/data
CSV: https://candidrent.com/data/candid-rent-medians.csv
License: CC BY 4.0. Credit "Candid, candidrent.com/data" and link back.

This copy is edition 2026-11. The live page is rebuilt as new rents arrive, so it is the source of truth.

## What is in the file

`candid-rent-medians.csv`: 12 rows, 5 cities, 1,256 rents behind the medians.

| column | meaning |
|---|---|
| city | Bengaluru, Bay Area, London, New York, Dublin |
| home_type | Room, Studio, 1BR, 2BR, 3BR, 4BR+, 2BHK, 3BHK |
| median_monthly_rent | the middle rent: half pay or ask less, half more |
| currency | INR, USD, GBP, EUR |
| rents | how many rents sit behind the median |
| published | the month this edition was built |

A row appears only when 20 or more rents are behind it. The smallest group is Bay Area 4BR+ (23 rents), then London Room (40). The largest is New York Room (300).

## What these numbers are

- Rents renters reported, plus asking rents read from public flatmate and room listings. Because part of the data comes from listings, a figure can sit nearer asking rents than signed leases.
- Not a price index. Not adjusted for season, building type or size. A median of a few dozen rents can move when a few more arrive.
- Rents read from listings are rounded (Bengaluru to 500 rupees, the others to 50) so no single rent can be traced.
- Individual rents, buildings and exact locations are never published.
- The "published" column is the month of the build, not when each rent was reported.

## Example

New York, Room: median $1,850 a month, 300 rents. Neighborhood medians differ a lot from this, so quote the neighborhood where you can: https://candidrent.com/rent/new-york

## Cite

Source: Candid, candidrent.com/data

Questions or corrections: hello@candidrent.com
