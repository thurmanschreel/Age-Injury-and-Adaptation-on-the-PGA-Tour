# Age, Injury, and Adaptation on the PGA Tour

ISA 401 Final Project, Fall 2026, Team 17, Section B

<!--
How to use this template (delete this comment block once your team is set up):

1. One teammate clicks "Use this template" > "Create a new repository" on GitHub.
   Owner: that teammate. Name: something descriptive (for example, ohio-housing-affordability).
   Visibility: Public.
2. That teammate opens Settings > Collaborators and adds every other team member.
3. Every team member clones the new repository in GitHub Desktop (File > Clone repository)
   to M:\isa401\ and opens project.Rproj in RStudio.
4. Replace every [bracketed] placeholder below. Keep the headings: they follow the
   Project page on Canvas, and this README is the index of your final submission.

Never commit API keys. Keep them in a .Renviron file in this folder (already in .gitignore).
-->

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | [link] |
| Recorded technical presentation (YouTube, unlisted) | [link] |
| This repository | [link] |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Thurman Schreel | Acquired Wikipedia bios, golfastr leaderboards/ShotLink data, Swing Man Golf speed rankings, and Google News injury feeds | https://thurmanschreel.github.io/portfolio/# |
| Nathan Federer | Built text-cleaning functions, standardized player/tournament keys, summary diagnostics, and parsed unstructured injury headlines | https://federena.github.io/portfolio/ |
| Phillippe' Harris | Engineered multi-grain relational joins, automated validation rules, and Tableau Storyboard | [ ] |

Each member adds this project to their own portfolio site, in their own words, with a link
back to this repository and the dashboard, and updates the Skills section of their portfolio
and of their `business_intelligence` README with skills they used in this project.

## The Question

How do driver clubhead speed and Strokes Gained performance evolve across PGA Tour careers, and how do major injuries or surgeries, highlighted by Tiger Woods's 2017 spinal fusion, force players to adapt their playing styles?

While existing public golf datasets typically offer static season-level leaderboards, they rarely connect biomechanical swing speed trends and granular ShotLink Strokes Gained components with longitudinal injury timelines. By combining four distinct real-world sources into a unified relational pipeline, this project isolates whether injured or aging golfers trade off-the-tee power for approach and short-game precision to remain competitive.

## Data Sources

At least three real-world sources, collected with at least two methods (web scraping, API,
LLM extraction from text).

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| Wikipedia | https://en.wikipedia.org/wiki/<Player_Name> | Web Scraping | One peer golfer's biographical birth date | `markdowns/01_acquire.Rmd` |
| Golfastr API / Package | https://cran.r-project.org/web/packages/golfastr/index.html | API | One player's tournament finish (leaderboards) | `markdowns/01_acquire.Rmd` |
| Google News RSS | https://news.google.com/rss/search | Web Scraping | One scraped news headline matching a targeted PGA Tour player injury query | `markdowns/01_acquire.Rmd` |
| Swing Man Golf | https://swingmangolf.com/2025-pga-tour-club-head-speed-rankings/ | Web Scraping | One PGA Tour golfer's annual clubhead speed ranking and average/fastest/slowest speeds in a given season | `markdowns/01_acquire.Rmd` |

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Checks robots.txt permissions, scrapes Wikipedia bios/tables, pulls 2004–2026 leaderboards and 2012–2026 Memorial/PLAYERS ShotLink data via golfastr, scrapes Google News injury RSS feeds with regex entity extraction, scrapes 2007–2025 clubhead speed rankings, and saves raw .rds snapshots to data/raw/ |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Enforces snake_case naming and proper data types, fixes a 2022 swing speed column shift, parses RSS timestamps, deduplicates injury statuses, standardizes tournament name variations across sponsors/eras via standardize_tournament(), harmonizes player names via standardize_player(), and saves clean .rds files to data/processed/ |
| 3. Merge | `markdowns/03_merge.Rmd` | Aggregates round-level Strokes Gained to the player-tournament grain, deduplicates lookup tables, executes sequential left_join() operations with row-count audits (stopifnot), engineers had_injury, had_surgery, is_tiger, and tiger_era flags, rolls up a secondary player-season table, and exports .rds and .csv master files to data/processed/ |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Runs automated stopifnot() data-quality checks (key uniqueness, zero missing SG totals, valid years/rounds, boolean consistency), generates the validation summary table, computes descriptive career/injury comparisons, and renders exploratory ggplot2 trend charts. |

Raw files go in `data/raw/`; the cleaned and merged files go in `data/processed/`.

## How to Reproduce

1. R version: 4.5.1. Packages: tidyverse, rvest, httr2, robotstxt, janitor, knitr, and golfastr.
2. API keys: No private API keys or .Renviron credentials are required to run this pipeline
3. Knit the four files in `markdowns/` in order, 01 to 04.

## The Final Dataset

- File: `data/processed/pga_tournament_master.csv`
- One row is: One golfer's performance in one standardized benchmark PGA Tour tournament in a given season (player, year, tournament_name)
- Rows and columns: 20 columns, 3661 rows 

| Column | Type | Description | Source |
|---|---|---|---|
| player | character | Standardized PGA Tour golfer full name | Golfastr |
| year | integer | Tournament season year (2012–2026) | Golfastr |
| tournament_name | character | Standardized tournament name (Memorial Tournament or Players Championship) | Golfastr |
| rounds_played | integer | Number of tournament rounds recorded for the player (1 to 4) | Golfastr |
| sg_ott_avg | double | Tournament average Strokes Gained: Off-the-Tee per round | Golfastr |
| sg_app_avg | double | Tournament average Strokes Gained: Approach the Green per round | Golfastr |
| sg_arg_avg | double | Tournament average Strokes Gained: Around-the-Green per round | Golfastr |
| sg_putt_avg | double | Tournament average Strokes Gained: Putting per round | Golfastr |
| sg_t2g_avg | double | Tournament average Strokes Gained: Tee-to-Green per round | Golfastr |
| sg_total_avg | double | Tournament average Total Strokes Gained per round | Golfastr |
| position | integer | Official finishing position | Golfastr |
| birth_date | Date | Birthdates for Targeted Players | Wikipedia |
| avg_swing_speed | double | Official finishing position | Swing Man Golf |
| swing_speed_rank | integer | Seasonal PGA Tour driver clubhead speed rank | Swing Man Golf |
| injury_statuses | character | Semicolon-separated news status labels in that year (e.g., "Injury; Surgery", "Wd"; NA if none) | Google News RSS |
| body_parts | character | Semicolon-separated affected body parts from news (e.g., "Back", "Knee"; NA if none) | Google News RSS |
| had_surgery | logical | TRUE if surgery/fusion/microdiscectomy was reported that year, else FALSE | Google News RSS / Engineered |
| had_injury | logical | TRUE if any injury or surgery was reported that year, else FALSE | Google News RSS / Engineered |
| is_tiger | logical | TRUE if player == "Tiger Woods", else FALSE | Engineered |
| tiger_era | character | Career era relative to Tiger's fusion (Pre-2017 Fusion, 2017 Fusion Year, Post-2017 Fusion) | Engineered |


- File: `data/processed/pga_season_master.csv`
- One row is: One golfer's aggregated benchmark performance, swing speed, and injury status in a given season (player, year).
- Rows and columns: 18 columns, 2420 rows

| Column | Type | Description | Source |
|---|---|---|---|
| player | character | Standardized PGA Tour golfer full name | Golfastr |
| year | integer | Tournament season year (2012–2026) | Golfastr |
| tournaments_played | integer | Number of benchmark tournaments played that season (1 or 2) | Golfastr / Engineered |
| total_rounds | integer | Total benchmark rounds played that season (1 to 8) | Golfastr / Engineered |
| sg_ott_season | double | Season mean of tournament-average Strokes Gained: Off-the-Tee | Golfastr / Engineered |
| sg_app_season | double | Season mean of tournament-average Strokes Gained: Approach the Green | Golfastr / Engineered |
| sg_arg_season | double | Season mean of tournament-average Strokes Gained: Around-the-Green | Golfastr / Engineered |
| sg_putt_season | double | Season mean of tournament-average Strokes Gained: Putting | Golfastr / Engineered |
| sg_t2g_season | double | Season mean of tournament-average Strokes Gained: Tee-to-Green | Golfastr / Engineered |
| sg_total_season | double | Season mean of tournament-average Total Strokes Gained | Golfastr / Engineered |
| avg_swing_speed | double | Seasonal average driver clubhead speed in mph | Swing Man Golf |
| swing_speed_rank | integer | Seasonal PGA Tour driver clubhead speed rank | Swing Man Golf |
| had_injury | logical | TRUE if any injury or surgery was reported that year, else FALSE | Google News RSS / Engineered |
| had_surgery | logical | TRUE if surgery/fusion/microdiscectomy was reported that year, else FALSE | Google News RSS / Engineered |
| injury_statuses | character | Semicolon-separated news status labels in that year (e.g., "Injury; Surgery", "Wd"; NA if none) | Google News RSS |
| body_parts | character | Semicolon-separated affected body parts from news (e.g., "Back", "Knee"; NA if none) | Google News RSS |
| is_tiger | logical | TRUE if player == "Tiger Woods", else FALSE | Engineered |
| tiger_era | character | Career era relative to Tiger's fusion (Pre-2017 Fusion, 2017 Fusion Year, Post-2017 Fusion) | Engineered |

## Data Issues and How We Handled Them

Inconsistent tournament naming across years and sponsors: Event names changed over time (e.g., sponsor prefixes or "THE PLAYERS Championship" vs. "PLAYERS Championship"). We wrote standardize_tournament() using regex rules to strip years, sponsors, and articles so anti_join() confirmed 0 unmatched events.

Player name variants across sources: Shortened names, missing periods, and accented characters ("Cam Smith" vs. "Cameron Smith", "JT Poston" vs. "J.T. Poston", "Sebastian Munoz" vs. "Sebastián Muñoz") caused missed joins. We built standardize_player() with dplyr::case_match() across all datasets prior to merging.

2022 Swing Man Golf table column shift: In the 2022 HTML table on Swing Man Golf, columns shifted so the golfer's average swing speed appeared in the Fastest column instead of Avg. In 02_clean.Rmd, we used dplyr::if_else(year == 2022L, fastest_num, avg_num) to recover accurate speeds.

Noisy RSS headlines and false player matches: Broad Google News search queries returned multi-player roundup articles or duplicate syndicated headlines. We filtered articles so the extracted player had to appear in the headline or query, parsed published date strings via lubridate::dmy_hms(), collapsed surgical terms (Fusion, Microdiscectomy) into "Surgery" and "Back", and kept the earliest report per (player, injury_year, injury_status).

Missing values on left joins for healthy or non-peer players: Because Wikipedia bios covered 10 target peers and Google News only captured injured players, left joins produced NAs for healthy players and non-peer field participants. We coalesced had_injury and had_surgery NAs to FALSE while preserving NAs for unmeasured swing speeds or non-peer birth dates so averages were not distorted.

## Validation Table

The observations that break an expected rule (impossible values, duplicates, invalid labels or
codes, failed joins). Produced in `markdowns/04_validate.Rmd`.

| Rule | Rows that break it | What we did |
|---|---|---|
| Primary key uniqueness: (player, year, tournament_name) in pga_tournament_master and (player, year) in pga_season_master must have 0 duplicates. | 0 rows (enforced via stopifnot()) | Pre-aggregated round-level SG to tournament grain and deduplicated all lookup tables with distinct() / group_by() before joining. |
| Join cardinality preservation: Sequential left joins onto pga_sg_tourney must not add or drop rows. | 0 rows (enforced via stopifnot()) | Audited row counts before and after every join step (join_audit) to confirm 1:1 / many:1 key alignment. |
| Complete outcome metrics: sg_total_avg and sg_total_season must contain no NA values. | 0 rows (enforced via stopifnot()) | Stripped blank/empty rows during cleaning (02_clean.Rmd) and verified sum(is.na(...)) == 0 in 04_validate.Rmd |
| Valid season and round bounds: year must fall within 2012–2026 and rounds_played within 1–4. | 0 rows (enforced via stopifnot()) | Coerced year to integer and validated ranges across all tournament observations. |
| Logical flag integrity: had_injury, had_surgery, and is_tiger have 0 NAs, and had_surgery == TRUE implies had_injury == TRUE. | 0 rows (enforced via stopifnot()) | Applied dplyr::coalesce(..., FALSE) after joining injury records and defined had_injury to include both "Injury" and "Surgery" statuses. |

## Limitations

Benchmark tournament scope for ShotLink metrics: ShotLink shot-level Strokes Gained data (sg_ott, sg_app, sg_arg, sg_putt) was pulled for two flagship annual benchmark events—the Memorial Tournament and THE PLAYERS Championship (2012–2026)—rather than every full-field PGA Tour stop, so seasonal Strokes Gained averages reflect performance against elite fields on demanding courses rather than full-season Tour averages.

News-derived injury detection bias: Injury and surgery flags rely on English-language Google News RSS headlines matching a curated list of 20 prominent golfers and orthopedic keywords. Undisclosed minor injuries, non-surgical slumps, or injuries to lesser-known Tour players may be underreported (FALSE negatives), and headline publication dates reflect reporting dates rather than exact onset dates.

Partial coverage for biographies and swing speeds: Exact Wikipedia birth dates were scraped for the 10 primary focal peers rather than the entire 200+ player ShotLink field, and Swing Man Golf rankings only publish annual speeds for players meeting PGA Tour Radar/ShotLink qualification minimums (and span 2007–2025), resulting in NA values for non-qualified players.

Observational design: Because aging, swing speed decline, and injury occur simultaneously over a golfer's career, comparisons across pre- and post-surgery eras demonstrate behavioral and statistical adaptation rather than isolated causal effects.

