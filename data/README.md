# Data

## Sources

- Team payroll extracted from Spotrac (spotrac.com).
- Team performance and WAR data extracted from FanGraphs (fangraphs.com).

The dataset used in this project was prepared by combining these sources into a single analysis file, published here as used. The data cover the 2015 to 2025 seasons, excluding the shortened 2020 season: 30 teams over 10 seasons, 300 team-seasons.

## Files

### `mlb_finance_data_1.csv`

The analysis input used by the notebook. Columns:

| Column | Description |
|---|---|
| `Team` | MLB team name |
| `Season` | Season year |
| `Total_Payroll` | Team payroll for the season, as a currency string |
| `Win_%` | Team winning percentage for the season |
| `division_winner` | Whether the team won its division (TRUE/FALSE) |
| `playoff_appearance` | Whether the team appeared in the playoffs (TRUE/FALSE) |
| `world_series` | Whether the team appeared in the World Series (TRUE/FALSE) |
| `world_series_winner` | Whether the team won the World Series (TRUE/FALSE) |
| `WAR` | Team Wins Above Replacement for the season |
| `P_WAR` | WAR component column as provided in the project data |
| `PP_WAR` | WAR component column as provided in the project data |

### `WAR statistics per team (2015-2025).csv`

Per-team summary statistics for WAR across the ten seasons (count, mean, standard deviation, minimum, quartiles, maximum), as produced in the project.
