# Nobel laureates per million inhabitants

**Scope:** this ranks the 25 countries with the most laureates, so it may not be the worldwide top 10 (see Missing data).

## Top 10

| Rank | Country | Laureates (kg-b) | Population (kg-a) | Population date | Laureates per million |
|--:|---|--:|--:|---|--:|
| 1 | Sweden | 34 | 10,623,148 | 2026-10-31 | 3.20 |
| 2 | Switzerland | 27 | 9,175,991 | 2026-09-30 | 2.94 |
| 3 | Austria | 25 | 9,228,795 | 2026-10-01 | 2.71 |
| 4 | Norway | 14 | 5,646,598 | 2026-10-30 | 2.48 |
| 5 | Denmark | 14 | 6,044,001 | 2026-10-01 | 2.32 |
| 6 | United Kingdom | 143 | 69,487,000 | 2025-06-30 | 2.06 |
| 7 | Ireland | 11 | 5,525,600 | 2026-04-01 | 1.99 |
| 8 | Hungary | 16 | 9,488,428 | 2026-01-01 | 1.69 |
| 9 | Germany | 116 | 83,298,787 | 2026-06-30 | 1.39 |
| 10 | Israel | 14 | 10,310,300 | 2026-10-31 | 1.36 |

## The other 15

| Rank | Country | Laureates (kg-b) | Population (kg-a) | Population date | Laureates per million |
|--:|---|--:|--:|---|--:|
| 11 | United States | 426 | 341,784,857 | 2025-07-01 | 1.25 |
| 12 | Netherlands | 22 | 18,192,693 | 2026-09-30 | 1.21 |
| 13 | France | 78 | 69,081,996 | 2026-01-01 | 1.13 |
| 14 | Belgium | 12 | 11,956,868 | 2026-10-01 | 1.00 |
| 15 | Canada | 30 | 41,798,407 | 2026-07-01 | 0.72 |
| 16 | Belarus | 6 | 9,056,080 | 2026-01-01 | 0.66 |
| 17 | Australia | 15 | 27,921,150 | 2026-03-31 | 0.54 |
| 18 | Poland | 19 | 37,212,000 | 2026-09-30 | 0.51 |
| 19 | Italy | 21 | 58,946,570 | 2026-08-31 | 0.36 |
| 20 | Japan | 34 | 122,430,000 | 2026-11-01 | 0.28 |
| 21 | Ukraine | 7 | 28,500,000 | 2026-07-01 | 0.25 |
| 22 | Russia | 30 | 146,028,325 | 2025-01-01 | 0.21 |
| 23 | South Africa | 12 | 63,522,380 | 2026-06-30 | 0.19 |
| 24 | Spain | 8 | 49,935,642 | 2026-10-01 | 0.16 |
| 25 | India | 13 | 1,429,404,000 | 2026-07-01 | 0.01 |

Formula: laureates / (population / 1,000,000).

## Which session gave each number

| Number | Session | Source |
|---|---|---|
| Laureates (all 25) | coordinator, `kg-b` | Text of the ByCountry sheet that the Nobel graph was built from, because the graph query (1,500-token budget) found country nodes but not their counts, and cut off 52 of 93 nodes: all-time totals from [Wikipedia](https://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country), retrieved 2026-12-08 |
| Population and date (all 25) | `kg-a-d2`, `kg-a` | Its reply from its countries graph: [Wikipedia](https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population), retrieved 2026-12-08 |
| Laureates per million | coordinator, `kg-b` | Calculated from the two above |

## Missing data

- **Among the 25:** none.
- **Taiwan:** no laureate count, because Wikipedia gives a range (1–6). Not ranked.
- **Tied for 25th:** Belarus, Czech Republic and Egypt each have 6 laureates. Belarus was used because it is listed first.
- **Not checked:** countries outside the 25, whose populations were not requested. Small ones could rank high, such as Faroe Islands (1 laureate), Saint Lucia (2), Luxembourg (2) and Iceland (3).

## Limits

- A laureate can count for several countries, including a country of birth only.
- Laureates are all-time totals, while populations are current (2025 for the United States, United Kingdom and Russia; 2026 for the rest).
