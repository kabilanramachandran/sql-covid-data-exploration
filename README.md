# COVID-19 Global Data Exploration — SQL

> Operations view: what needs attention, at a glance.

![COVID-19 Global Data Exploration — SQL dashboard](outputs/dashboard.png)

> MySQL exploration of global COVID-19 data: infection rates, death percentages, and country/continent trends for 2020.

## Business problem
Policy and resource decisions need comparable country-level rates, not just raw case counts.

## Method & tools
- MySQL: `covid_data_exploration.sq.sql` — GROUP BY aggregates, CAST/NULLIF handling, CTEs, CREATE VIEW (`v_covid_summary`)
- Query screenshots in repo: `covid_01`–`covid_07` PNGs
- Dashboard visual above summarises the headline results from the README/query outputs

## Key results
| Finding | Result |
|---|---|
| Countries analysed | 12 (2020) |
| USA total cases | 20.2M by end of 2020 |
| USA growth | 188K (Mar) → 20M (Dec) |
| Highest death rate | Italy 14.45% |
| Highest infection share | Albania 2.03% of population |
| India death rate | 1.79% |

## How to run
Load the COVID dataset into MySQL as `covid_data` in a `PortfolioProject` schema, then run `covid_data_exploration.sq.sql` top to bottom.

## Skills shown
SQL data exploration · aggregate/window analysis · view creation · insight reporting

## Honest limitations
Raw dataset is not included in this repo (queries + screenshots are). Headline figures are taken from the original query results documented in this repo; re-running requires the source dataset.

## Work with me

I help finance teams and founders with FP&A, dashboards, and automation — the same approach shown in this project, applied to your data.

**Portfolio & services:** https://kabilanramachandran.github.io/

*Kabilan Ramachandran — Finance, AI & Digital Solutions · MSc Business Analysis · CIMA in progress (Management Case Study level)*
