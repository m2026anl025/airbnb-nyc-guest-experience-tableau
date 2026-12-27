# Methods & calculated fields

## Data

- 41,503 NYC listings × 19 fields (listing, host, location, room type, capacity, price, review count, last review date). See `data/data-dictionary.csv`.
- Snapshot reference date: **11 Dec 2022** (latest last-review / host-since date in the data). All recency calculations are anchored to this date, not to today.
- Missing values are concentrated where expected: `Last Review` is empty exactly for the 9,379 zero-review listings; bedrooms/beds have partial missingness and are not used in headline metrics.

## Dashboard views

1. **KPI tiles** — listings with zero reviews, average price per night, average reviews per listing.
2. **Blind-spot map** — concentration of no-review listings across NYC boroughs/neighbourhoods.
3. **What do review blind spots have in common?** — zero-review share by segment characteristics.
4. **Review visibility** — no / stale / recent review mix across price bands and room types.
5. **No-review rate vs host portfolio size** — does managing more listings imply weaker review visibility?
6. **Latest feedback** — recency of the most recent review.

## Key calculated fields (Tableau)

| Field | Logic |
|---|---|
| Zero-review flag | `IF [Number of Reviews] = 0 THEN 1 ELSE 0 END` |
| No-review % | `SUM(zero-review flag) / COUNT([Listing ID])` |
| Host listing count | `{ FIXED [Host ID] : COUNTD([Listing ID]) }` (LOD expression) |
| Host size band | 1 / 2–5 / 6–10 / 11–20 / 20+ listings from the LOD count |
| Price band | $0–50, $51–100, $101–150, $151–200, $201–250, $251–300, $300+ |
| Review visibility | No reviews / stale (last review > 12 months before 11 Dec 2022) / recent (≤ 12 months) |
| Host tenure | Years since host joined, banded <1 / 1–3 / 3–5 / 5+ |
| Established host, no reviews | Zero reviews despite host tenure ≥ 3 years |

## Belief check

| Client belief | Verdict |
|---|---|
| Shared rooms & cheapest listings concentrate risk | **Partly** — shared rooms are worst by room type (27.8% zero reviews) and the $0–50 band is high (33.2%), but the $300+ premium band is equally invisible (33.7%). |
| No-feedback listings are a blind spot | **Confirmed, and large** — 22.6% of inventory, plus 26.5% stale. |
| Large-portfolio hosts give a weaker experience | **Strongly supported on visibility** — 20+ listing hosts: 47.8% zero reviews, 7.6 avg reviews. |
| Risk is uneven geographically | **Confirmed** — Manhattan 27.4% zero reviews vs Staten Island 12.6%. |

## Limitations

Review volume is not review quality; there are no ratings, bookings, occupancy or revenue. Zero reviews can mean new, rarely booked, or poor quality. Findings identify where feedback visibility is weakest — the right place to aim an intervention and further investigation — not proven dissatisfaction.
