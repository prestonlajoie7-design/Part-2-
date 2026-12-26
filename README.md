# NBA International Talent Trends

Where does NBA talent come from, and is the international share still growing? This project looks at players born outside the United States using two sources: a 1996-2023 player-season dataset and the NBA's official opening-night international player lists for 2023-24 through 2026-27.

**Live dashboard:** [View the interactive Tableau dashboard](https://public.tableau.com/views/NBAInternationalTalentTrends/Dashboard1)

## Key findings

**Long-run trend (1996-97 to 2022-23)**
- International players grew from 2.0% of NBA players in 1996-97 to 23.4% in 2022-23, peaking at 23.7% in 2016-17.
- Growth was rapid through the 2000s and early 2010s, then leveled off between roughly 21% and 24% from 2016-17 onward.
- By total player-seasons, Canada (205) and France (190) lead by a wide margin, followed by Australia (100), Spain (93), and Brazil (86).

**Recent seasons (opening-night rosters, 2023-24 to 2026-27)**
- The NBA's lists show 125, 125, 135, and 125 international players in each season, so the total has held steady.
- The mix is shifting. Europe's share rose from 52% (65 players) to 58% (72 players), while North America and the Caribbean fell from 26% (33) to 18% (23).
- Canada dropped from 26 players in 2023-24 to 16 in 2026-27, and France (17) overtook Canada as the most-represented country outside the U.S.

**Production comparison (2025-26 season)**
- Among 379 players with at least 500 minutes (91 international), the typical international and U.S.-born player look nearly identical on scoring, shooting efficiency, and overall-value metrics (median BPM -0.6 for both).
- The one clear gap is rebounding (about +1.9 per 36 minutes), which largely reflects position: 53% of qualified international players are bigs versus 33% of U.S.-born players.
- The top end is where international players stand out: they are 22% of all players but 9 of 28 All-Stars and 5 of 15 All-NBA selections, and the top five players by BPM are all international.

| Season | Players | Countries | Europe | N. America / Caribbean | Africa | Oceania |
|---|---|---|---|---|---|---|
| 2023-24 | 125 | 40 | 65 | 33 | 15 | 10 |
| 2024-25 | 125 | 43 | 62 | 28 | 17 | 14 |
| 2025-26 | 135 | 43 | 73 | 30 | 15 | 14 |
| 2026-27 | 125 | 43 | 72 | 23 | 17 | 10 |

(Asia and South America account for the remaining 1 to 4 players each season.)

## Definitions
- **International** means born outside the United States, as listed by the NBA and by the dataset's country field.
- **Player-season** means one player in one season. A player who played five seasons counts five times.
- **Opening-night roster** means the NBA's official list of players on rosters at the start of the season, including inactive and two-way players.
- **Region** is my own grouping, not the NBA's. Israel, Turkey, Georgia, and Russia are grouped with Europe, and the Bahamas, Jamaica, the Dominican Republic, Mexico, St. Lucia, and the British Virgin Islands are grouped with Canada.

## Data sources
- [Kaggle NBA Players dataset](https://www.kaggle.com/datasets/justinas/nba-players-data), 1996-97 to 2022-23 (not included in this repo; see the link to download).
- NBA official international player lists:
  - [2023-24](https://pr.nba.com/2023-24-nba-international-players)
  - [2024-25](https://www.nba.com/news/2024-25-international-players-opening-night-rosters-official-release)
  - [2025-26](https://pr.nba.com/international-players-2025-26-nba-rosters/)
  - [2026-27](https://www.nba.com/news/2026-27-international-players-opening-night)
  - Basketball Reference, 2025-26 per-game and advanced player stats

## Method
1. Used Python (pandas) to calculate the international share of players per season and total player-seasons by country from the Kaggle data, and exported the results for Tableau.
2. Entered the NBA's four opening-night lists into Excel (510 player rows) and counted players by country, season, and region. Each season's row and country counts match the NBA's published totals.
3. Built an interactive dashboard in Tableau Public combining a world map, the long-run share trend, and the regional breakdown for recent seasons.

## Limitations
- The two datasets use different definitions (every player who played in a season versus opening-night rosters), so they are shown side by side rather than combined into one trend line.
- The player-season data ends in 2022-23. The opening-night lists start in 2023-24 and only capture the start of each season.
- Player-seasons count repeat appearances, so a country with long-career players can look larger than its number of distinct players.
- Born-abroad is not the same as nationality. American-born players with family ties abroad are only included if the NBA's own lists include them.
- Region groupings involve judgment calls, described above.
- In the production comparison, players not on the NBA's opening-night list are assumed U.S.-born, and results cover a single season.

## Files
- `nba_international_analysis.ipynb`: analysis of the Kaggle data
- `players_by_country.csv`: player-seasons by country (1996-2023), used for the map
- `share_by_season.csv`: international share by season (1996-2023), used for the line chart
- `NBA International Players 2023-24 to 2026-27.xlsx`: opening-night player lists, country-by-season counts, season totals, and notes on sources and judgment calls
- NBA Production Comparison 2025-26.xlsx: per-player stats, group comparisons by region and position, and top-end counts.

## Next steps
- Compare production (points, rebounds, assists, and advanced stats) between U.S.-born and international players, by region and draft position.
- Add a per-capita view to see which countries produce the most NBA players relative to population.

## Tools
Python (pandas), Excel, Tableau Public
