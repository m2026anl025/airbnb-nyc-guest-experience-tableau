# Airbnb NYC — Guest Experience & Trust (Tableau)

A group data-visualisation project analysing **41,503 Airbnb listings in New York City** to find where guest-experience risk hides in the inventory — and which segment a trust & quality team should target first with a single intervention programme.

Built in **Tableau** by **Sagnik Deb** (M.Sc. Analytics, TISS Mumbai) as part of a group project.

## My contribution

- **Data cleaning** — prepared and validated the listings dataset (41,503 rows, 19 fields): type checks, missing-value handling, and derived fields for analysis.
- **Analysis** — defined the review-visibility framework (no reviews / stale / recent) and segmented listings by borough, room type, price band, host portfolio size and host tenure.
- **Insights** — tested the client's starting beliefs against the data and identified the operationally targetable risk segments below.
- **Dashboard** — built the Tableau dashboard: KPI tiles, a blind-spot concentration map, review-visibility views, and price/host-size breakdowns.
- **Presentation** — structured the findings into a decision-focused story for the client.

## The decision

> As the Guest Experience & Trust lead, I need to decide **which segment of NYC inventory carries the most guest-experience risk**, so I can point one quality-intervention programme at a segment my team can filter for on Monday morning.

## Key findings

| Metric | Value |
|---|---|
| Total listings | 41,503 |
| Listings with zero reviews | **9,379 (22.6%)** |
| Average / median price per night | $214 / $131 |
| Average reviews per listing | 26.2 |
| Unique hosts | 26,803 |

- **The blind spot is big:** more than 1 in 5 listings has no guest feedback at all, and a further 26.5% have only stale feedback (last review over 12 months before the Dec 2022 snapshot). Only 50.9% have a recent review.
- **Risk is geographic:** Manhattan has the highest zero-review share (**27.4%**, 4,736 listings) despite being the most expensive borough (avg $302/night); Staten Island is lowest (12.6%).
- **Price cuts both ways:** zero-review share is U-shaped in price — highest at the cheapest band ($0–50: **33.2%**) *and* the premium band ($300+: **33.7%**), lowest in the $51–150 mid-range (~18%). The client's belief that only cheap listings are the problem is only half true.
- **Scale hosts are the sharpest segment:** listings from hosts managing **20+ properties** have a **47.8%** zero-review rate and just 7.6 reviews on average — far weaker visibility than single-listing hosts (21.1%) or 2–5 listing hosts (14.3%, the best).
- **Room type matters:** shared rooms (27.8% zero reviews) and private rooms (25.6%) lag entire homes (20.3%); hotel rooms are few (158) but the most reviewed (59.8 avg).

**Recommended target segment:** listings with no reviews from large-portfolio hosts (20+ listings), prioritising Manhattan — a filterable list where a host-education / listing-standards / review-prompt programme reaches the densest concentration of invisible inventory.

## Honest limitation

This is a supply-side snapshot: it shows what is listed, not what was booked. There are **no ratings, occupancy or revenue** in the data — review *counts and recency* measure feedback visibility, not satisfaction. A zero-review listing may be new, rarely booked, or genuinely poor; the dashboard treats it as a visibility risk to investigate, not proof of low quality.

## Repository contents

- `workbook/` — the Tableau workbook (`.twb`, plus the packaged `.twbx` with data embedded)
- `data/` — cleaned listings dataset and data dictionary
- `results/` — KPI and segment summary tables behind the dashboard
- `docs/` — client brief summary, methods and calculated fields

## Tools

Tableau · Excel · data cleaning · calculated fields (LOD expressions) · dashboard design
