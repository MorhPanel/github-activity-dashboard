# GitHub Activity Dashboard

A lightweight, zero-dependency dashboard that visualizes any GitHub user's public activity — contributions, languages, repositories, and recent events.

**[→ Live demo](https://morhpanel.github.io/github-activity-dashboard)**

---

## Features

- Contribution heatmap for the past 52 weeks
- Stats overview — stars, forks, followers, account age
- Language breakdown across all public repositories
- Top repositories sorted by stars
- Recent public activity feed
- Works with any public GitHub account

## Usage

Open the [live site](https://morhpanel.github.io/github-activity-dashboard), type in any GitHub username, and hit enter.

To run locally:

```bash
git clone https://github.com/MorhPanel/github-activity-dashboard.git
cd github-activity-dashboard
open index.html
```

No build step. No dependencies. Just open the file.

## How it works

Uses the [GitHub REST API](https://docs.github.com/en/rest) (public endpoints, no token required). The API allows up to 60 requests per hour per IP — enough for casual use.

## Tech

Vanilla HTML, CSS, and JavaScript. Fonts from Google Fonts. Hosted on GitHub Pages.

---

MIT License
