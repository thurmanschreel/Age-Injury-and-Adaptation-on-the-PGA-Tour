# Group 17 Data Pipeline, Explained in Plain English

Project: how age and injuries relate to PGA Tour performance (Tiger Woods as the main case).
This explains what the code in `01_acquire.Rmd`, `02_clean.Rmd`, `03_merge.Rmd` and the new `04_validate.Rmd` **actually does**. Where I'm not sure of something (for example, what a package returns), I say so.

---

## The big picture

```
01 Acquire  ->  ../data/raw/        (7 .rds files, nothing changed yet)
02 Clean    ->  ../data/processed/  (6 .rds files, tidy and consistent)
03 Merge    ->  ../data/processed/  (2 final datasets, .rds and .csv)
04 Validate ->  checks the final data (no new files saved)
```

**Final datasets** (these feed the Tableau dashboard):

| Dataset | One row is... | Saved as |
|---|---|---|
| `pga_tournament_master` | one player in one tournament in one year | `.rds` and `.csv` |
| `pga_season_master` | one player in one year (rolled up from the table above) | `.rds` and `.csv` |

---

## Step 1: `01_acquire.Rmd` (get the raw data)

We pulled from **four sources**, using two kinds of methods (web scraping and an API wrapper package).

| # | Source | Method | What we got | One row is |
|---|---|---|---|---|
| 1 | Wikipedia pages for 10 players (Tiger Woods, Phil Mickelson, Rory McIlroy, Brooks Koepka, Jason Day, Jordan Spieth, Justin Thomas, Will Zalatoris, Dustin Johnson, Scottie Scheffler) | Web scraping (`httr2` to download, `rvest` to read the page) | Birth date (from the page's `span.bday` tag) and every `wikitable` on the page | Bios: one player and their birth date |
| 2 | `golfastr` R package (ESPN/PGA Tour data) | API wrapper package | Leaderboards for every year 2004-2026 (`load_leaderboard`). Shot-by-shot data for just two events, the **Memorial Tournament** and **PLAYERS Championship**, 2012-2026 (`load_shots`), turned into strokes gained (`calculate_strokes_gained`, then `summarise_strokes_gained`) | Leaderboards: one player's finish in one tournament. Shots: one golf shot |
| 3 | Google News RSS search (10 injury-related searches) | Web scraping (RSS feed read as XML) | Headline and publish date for each article | One article headline |
| 4 | Swing Man Golf club head speed rankings, 2007-2025 | Web scraping (first table on each year's page) | Player, average speed, fastest speed, slowest speed, rank | One player in one year |

**Key functions and why we used them**

- `robotstxt::paths_allowed()` asks a site's robots.txt whether scraping is allowed. We did this for Wikipedia and Swing Man Golf (not for Google News).
- `httr2::request() |> req_perform() |> resp_body_html()` downloads a web page. `rvest::html_element()`, `html_elements()` and `html_table()` pick out pieces of the page. The code also sets a "user agent" for Wikipedia so the site knows who is scraping.
- `Sys.sleep(1 or 2)` pauses between requests so we don't hammer the websites.
- `for` loops go through every player, year, or search, then `bind_rows()` stacks the results into one table.
- `purrr::possibly()` wraps `load_shots` so that a year with no data returns an empty table instead of crashing the loop.
- `distinct(article_text, .keep_all = TRUE)` drops repeated headlines.

**How the injury data was built.** The headlines were run through `stringr::str_extract()` with three lists of keywords (called "regex patterns"): one for golfer names, one for body parts (back, knee, wrist...) and one for status words (surgery, withdraw, rehab, injur...). The year comes from the article's publish date. Rows with no golfer or no status were dropped.
> **Important:** this is keyword matching, not an LLM. The file is saved as `pga_injuries_llm_raw.rds`, but nothing in the code calls an LLM. The only AI use is comments saying AI helped write some code. Don't call it "LLM extraction" in the README or video unless you really used one.

**Saved to `../data/raw/`:** `wiki_peer_tables_raw`, `wiki_peer_bios_raw`, `golfastr_leaderboards_raw`, `golfastr_benchmark_shots_raw`, `golfastr_benchmark_sg_raw`, `pga_injuries_llm_raw`, `all_players_speeds_raw` (plus the raw RSS articles, saved earlier in the file).

---

## Step 2: `02_clean.Rmd` (fix types, formats, missing values, duplicates, names)

It reads the raw files and cleans each source separately.

| Table | What the code does |
|---|---|
| **Bios** | Drops the `wiki_name` column and renames `player_name` to `player`. (Only `player` and `birth_date` are left. `birth_date` is still text.) |
| **Swing speeds** | Turns the text columns into numbers (`as.numeric`, `str_squish`, `parse_number`). **In 2022 it uses the `Fastest` column instead of `Avg`** (`if_else`). Keeps `player`, `year`, `avg_swing_speed`, `rank`. |
| **Wikipedia tables** | A function cleans every table for every player: `janitor::clean_names()` makes column names consistent, `str_squish()` removes extra spaces, `na_if("")` turns blanks into `NA`, and empty columns and rows are removed. These tables are saved but **not used later**, because the leaderboards already have finishing positions. |
| **Leaderboards** | Trims spaces, makes `year` an integer, keeps `player`, `position`, `tournament_name`, `year`. |
| **Injuries** | Converts the publish date text to a real date (`lubridate::dmy_hms`) and takes the year from it. Standardizes the status words into groups (Injury, Surgery, Recovery, Return) and merges surgery-type body parts like "fusion" and "microdiscectomy" into "Back". Keeps only articles that actually mention the searched player. Then keeps **one article per player + year + status** (the earliest, using `slice_min()`). |
| **Strokes gained** | `clean_names()`, trims spaces, blank to `NA`, removes empty rows, removes exact duplicate rows (`distinct()`), renames columns (`season` to `year`, `player_name` to `player`, `benchmark_event` to `tournament_name`), and makes the numbers numeric. |

**Making names match across sources (this is what makes joins work)**

- `standardize_tournament()` is a long `case_when()` that maps sponsor and year variants of a tournament name to one name (for example, anything containing "players" becomes "Players Championship"). It is applied to strokes gained and leaderboards. The code then runs an `anti_join()` that is supposed to show 0 unmatched benchmark events.
- `standardize_player()` fixes 7 known spelling differences (for example, "Cam Smith" becomes "Cameron Smith", "Sebastian Munoz" becomes "Sebastián Muñoz"). It is applied to all five player tables.

**Saved to `../data/processed/`:** `pga_bios_clean`, `speeds_all_clean`, `pga_tables_processed`, `pga_leaderboards_clean`, `injuries_dedup`, `pga_sg_clean`.

---

## Step 3: `03_merge.Rmd` (combine into the final datasets)

**Idea:** start with the strokes gained table (the "base"), then use `left_join()` to add columns from each other table. A left join keeps every row of the base table and adds matching info; rows with no match get `NA`. This means the number of rows should never change.

**Before joining**, strokes gained is collapsed from one row per round to one row per player + year + tournament. This uses `group_by() |> summarize()` to get the number of rounds (`rounds_played`) and the average of each strokes gained part (off the tee, approach, around the green, putting, tee to green, total). Each lookup table is also reduced to one row per key, so a join can't create duplicates:

| Step | Table added | Join keys | Reduced to one row per key by |
|---|---|---|---|
| Base | Strokes gained (`pga_sg_tourney`) | player, year, tournament_name | `group_by` + `summarize` (averages) |
| 1 | Leaderboards (finish `position`) | player, year, tournament_name | `distinct()` (keeps the first) |
| 2 | Bios (`birth_date`) | player | `distinct()` |
| 3 | Swing speeds | player, year | `summarize`: mean speed, best (`min`) rank |
| 4 | Injuries | player, year = injury_year | `summarize`: pastes statuses and body parts together, plus `had_surgery` and `had_injury` TRUE/FALSE |

**After the joins**

- Missing injury flags become `FALSE` (`coalesce()`), because only injured players appear in the injury table.
- `is_tiger` is TRUE for Tiger Woods.
- `tiger_era` is "Pre-2017 Fusion", "2017 Fusion Year" or "Post-2017 Fusion" (from `year`).
- **Season master:** the tournament master is grouped by player + year. It counts tournaments and rounds, averages the strokes gained numbers, and keeps the first value of the swing speed, injury and Tiger columns.

**Checks already in `03`**

- A `join_audit` table shows rows before and after each join, the size of each lookup table, and how many base rows had no match (via `anti_join()`).
- `stopifnot()` stops the file if any join changed the row count, or if there are duplicate keys in either final dataset.

**Saved:** both final datasets, as `.rds` and `.csv`, in `../data/processed/`.

---

## Step 4: `04_validate.Rmd` (the new validation step)

**What it does, in order**

1. Reads the two final datasets and the cleaned tables that were joined in.
2. Adds an `age` column (season year minus birth year), since `03` only brings in `birth_date`.
3. Shows row counts through the pipeline and checks that the left joins kept the row count the same.
4. Shows summary statistics and a count of missing values in every column.
5. Runs **23 rules**. Each rule picks out the rows that break it. A helper function, `check_rule()`, records how many rows broke the rule and which rows they were.
6. Builds **one validation table** (`kable`): dataset, rule, PASS or CHECK, number flagged, percent flagged, and 3 example rows.
7. Draws 4 charts: strokes gained vs. age, strokes gained by injury flag, Tiger Woods over time, injury articles per year.
8. Ends with a "What we did about each issue" section. Parts in `[TEAM: ...]` are for you to fill in after you see your real results.

**The rule types**

- **Duplicates:** repeated keys in the final datasets and the lookup tables.
- **Impossible values:** year range, rounds 1-4, strokes gained beyond about +/-6 per round, swing speed 90-140 mph, rank 1-300, age 18-55.
- **Inconsistent values:** strokes gained parts that don't add up; `had_surgery` TRUE with `had_injury` FALSE; `is_tiger` or `tiger_era` not matching the player or year.
- **Invalid categories:** finish position format, injury status and body part labels, and `tiger_era` labels.
- **Failed joins:** `anti_join()` against leaderboards, bios, swing speeds and injuries. Also, player names in the bios, swing speed and injury tables that never appear in the leaderboards (a hint that a name is spelled differently).

**How to read it:** `PASS` means no rows broke the rule. `CHECK` means look at the examples and decide whether to fix the data, drop the rows, or keep them and explain why (that explanation is where the points are).

---

## Things to know before you present

These come directly from the code, so be ready to explain them.

1. **Strokes gained covers only two events** (Memorial Tournament and PLAYERS Championship, 2012 onward). So the final data has at most 2 tournaments per player per year, and Tiger has few rows in them.
2. **Only the 10 Wikipedia players have a birth date**, so age exists for only those 10 players. Everyone else will show up as a failed join to bios, and that is expected.
3. **Injury year is the year the article was published**, not when the injury happened. Google News RSS also may not reach back to older years. Check the "Injury articles per year" table and Chart 4 in `04`.
4. **`had_injury` only counts "Injury" and "Surgery" statuses.** Withdrawals, rehab, recovery and return are not counted.
5. **2022 swing speed uses the `Fastest` column**, not the average. Be ready to say why.
6. **Season averages are averages of tournament averages**, so a player with 1 tournament counts the same per tournament as one with 2.

---

## Likely professor and Q&A questions

1. **How many sources and methods did you use?**
   Four sources: Wikipedia, golfastr (ESPN/PGA Tour data), Google News RSS, and Swing Man Golf. Methods: web scraping for three of them, and an API wrapper package (golfastr) for the fourth. *(Don't claim LLM extraction. The injury step is keyword matching.)*

2. **How did you make sure the merge didn't create or lose rows?**
   We started from one row per player, year and tournament. We used only left joins, reduced each lookup table to one row per key first, and checked row counts after every join. `stopifnot()` stops the code if the count changes or a duplicate key shows up.

3. **How did you match names across sources?**
   We trimmed spaces, then used `standardize_player()` for known spelling differences and `standardize_tournament()` to map sponsor names to one tournament name. Then we used `anti_join()` to find names that still didn't match.

4. **What did you do about missing values?**
   Blank text became `NA`. Empty rows and columns were removed. Players with no injury article got `had_injury = FALSE`. Missing birth dates, speeds and positions stay `NA` and are shown in the validation table. *(Add what you decided to do with them.)*

5. **What does your validation table show?**
   It lists 23 rules (duplicates, impossible values, invalid categories, failed joins). For each, it gives the number of rows that broke the rule, a PASS or CHECK, and example rows. *(Add your real top findings after running it.)*

6. **What are the limitations?**
   Strokes gained covers only two events. Only 10 players have a birth date. Injury years come from article dates, not injury dates. The injury data comes from keywords in headlines, so some labels may be wrong.

7. **Why did you use a left join and not an inner join?**
   A left join keeps every tournament row even when other tables have no match. An inner join would silently drop players with no swing speed, no bio or no injury record, which would bias the results.

8. **Why `distinct()` or `summarize()` before joining?**
   If a lookup table has two rows for the same key, the join copies the base row twice. Reducing to one row per key first prevents that.

---

## 60-second video talking points

> "Our question is how age and injuries affect performance on the PGA Tour, with Tiger Woods as our main case. We pulled data from four sources in R. We scraped Wikipedia for birth dates, Google News for injury headlines, and Swing Man Golf for club head speeds, and we used the golfastr package to get leaderboards and strokes gained from ESPN and PGA Tour data.
>
> In the cleaning step, we fixed data types, turned blanks into NA, removed duplicates, and standardized player and tournament names so the sources could line up. For injuries, we matched keywords in headlines to get the golfer, body part and status, and kept one article per player, year and status.
>
> To merge, we started with strokes gained averaged to one row per player, year and tournament, and left-joined leaderboards, bios, swing speeds and injuries. We made each lookup table unique first and checked the row count after every join, so no rows were lost or duplicated. That gives us a tournament-level and a season-level dataset.
>
> Finally, we validated the data in R. We checked row counts, summary statistics and missing values, and ran rules for duplicates, impossible values, invalid categories and failed joins. The result is one validation table that shows how many rows broke each rule, plus notes on what we did about each one. The main limits are that strokes gained covers two events and that injury years come from article dates."
