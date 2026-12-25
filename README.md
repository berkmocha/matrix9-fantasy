# Matrix9 — 9-Category NBA Fantasy Basketball Analytics

Matrix9 is a read-only fantasy basketball analytics web application currently in private development for 9-category Head-to-Head (H2H) and Rotisserie leagues.

## Planned Features
- **Player Valuation Engine:** Classic 9-cat Z-scores, Yeo–Johnson transformed rankings, and weekly H2H G-scores with custom punt-category toggles.
- **Matchup Win-Probability Simulator:** Position-aware daily lineup optimization paired with Monte Carlo simulations for live weekly matchups.
- **Multi-Day Streaming Optimizer:** Schedule-aware add/drop sequencing across remaining games in the matchup week.
- **Playoff Schedule & Trade Signals:** Date-accurate fantasy playoff schedule grids and efficiency-regression Buy Low / Sell High indicators.

## Yahoo Fantasy API Usage
- Strictly **read-only (`GET`)** via OAuth 2.0 (`fspt-r`) for authenticated users to sync their own league settings, rosters, live matchup totals, and available free agents.
- Zero write operations, zero automated roster/waiver moves, and zero web scraping.
