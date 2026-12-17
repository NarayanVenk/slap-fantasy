<p align="center">
  <img src="slap-fantasy/public/logo.png" alt="SLAP Fantasy Logo" width="220">
</p>

<h1 align="center">SLAP Fantasy</h1>

<p align="center"><strong>Beyond the Standings.</strong></p>

<p align="center">
  <a href="https://slap-fantasy.vercel.app">
    <strong>Explore the Live Application</strong>
  </a>
</p>

SLAP Fantasy is a fantasy football analytics platform powered by the Sleeper API. It helps fantasy football managers evaluate their teams beyond traditional win-loss records through advanced statistics, interactive visualizations, and detailed performance analysis.

A team's record doesn't always tell the full story. SLAP Fantasy provides deeper insights into scoring performance, schedule difficulty, and matchup luck to help managers better understand how their teams are actually performing.

## Features

### League Overview

- Traditional league standings and scoring statistics
- All-play records
- Expected wins and luck scores
- Points scored and points allowed
- Interactive, sortable standings

### Team Analysis

- Weekly scoring performance
- Actual wins versus expected wins
- Average, highest, and lowest weekly scores
- Average opponent scoring
- Interactive performance charts
- Detailed weekly matchup history

### Weekly Results

- Week-by-week matchup results
- Weekly scoring rankings
- League-wide performance comparisons
- Interactive week selection

### League Discovery

- Search using a Sleeper username
- Browse leagues across multiple seasons
- Support for different league sizes and regular-season schedules
- No additional account or login required

## Analytics Methodology

SLAP Fantasy calculates advanced statistics using historical matchup data retrieved from the Sleeper API.

| Metric | Description |
|---|---|
| All-Play Record | A team's hypothetical record if it played every other team in its league each week. |
| Expected Wins | The sum of weekly win probabilities estimated from each team's scoring performance relative to the rest of the league. |
| Luck Score | Actual head-to-head win equivalents minus expected wins. Positive values indicate more wins than expected, while negative values indicate fewer. |
| Average Opponent Score | The average number of points scored by a team's head-to-head opponents, providing insight into schedule difficulty. |

Advanced season statistics are calculated using completed regular-season matchups.

## Technology Stack

| Technology | Purpose |
|---|---|
| Angular | Frontend application framework |
| TypeScript | Application logic and type safety |
| HTML & CSS | Responsive user interface and styling |
| Chart.js | Interactive data visualizations |
| Angular HttpClient | API integration |
| Sleeper API | Fantasy football league and matchup data |

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

```bash
git clone https://github.com/NarayanVenk/slap-fantasy.git
cd slap-fantasy/slap-fantasy
npm ci
```

### Running Locally

```bash
npm start
```

Open http://localhost:4200 in your browser.

Enter a valid Sleeper username, select a season, and choose a league to begin exploring its analytics.

### Production Build

```bash
npm run build
```

Production build artifacts are generated in the application's `dist/` directory.

## Design and Accessibility

SLAP Fantasy is designed to provide a consistent experience across desktop and mobile devices.

- Modern dark-themed sports analytics dashboard
- Responsive layouts and interactive charts
- Horizontally scrollable tables with sticky team names on mobile
- Distinct chart line styles and point shapes for colorblind accessibility
- Explicit win-loss labels and signed luck scores
- Visible keyboard focus indicators
- Context-aware navigation

## Roadmap

Potential future improvements include:

- [ ] Custom team power rankings
- [ ] Playoff probability projections
- [ ] Historical and multi-season analytics
- [ ] Dynasty trade evaluation tools
- [ ] Shareable team performance graphics
- [ ] Performance optimization
- [ ] Expanded automated testing

## Resources and Acknowledgments

- [Sleeper API Documentation](https://docs.sleeper.com/)
- [Angular Documentation](https://angular.dev/)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)

ChatGPT was used as a development assistant for planning, implementation, debugging, styling, and testing.

SLAP Fantasy is an independent project and is not affiliated with or endorsed by Sleeper.

## Author

**Narayan Venkataramana**

[GitHub](https://github.com/NarayanVenk)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

The original starter repository copyright notice of Linden Reid (2026) is retained.