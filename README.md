# What matters most for a developer's salary — in each country?

An interactive world map. For each country with enough data, it shows which group of
variables explains the most salary differences **inside** that country. Click a country (or its
little developer next to the red capital pin) to see a pixel developer who tells you the answer.
A side board shows the numbers behind it.

**What you can do on the site**
- **Click a country** to meet its developer and see the side board (tabs *Overview*, *Career*, *Country*).
- **Career tab:** pay over a 30-year career as a multiple of starting pay, from each country's experience spline.
  **+ Compare** adds up to 3 countries; with exactly 2, the two developers talk to each other.
- **Start tour:** 6 surprising results, picked from the data by fixed rules.
- **Day and night:** the shadow shows where it is night right now; developers there are asleep.
- **Save my developer:** downloads a picture card (PNG) of your developer.
- **Sound** (bottom right, off by default): 8-bit sounds made in code.
- **Take the survey:** countries without enough data can be added through our own anonymous survey.

![Screenshot of the map, the developer and the side board](screenshot.png)

**Live site:** <https://blessing-f.github.io/developer-salary-map/>

## The question

A global salary model (one model for all countries) says that **country** matters most for a
developer's salary. But what matters most *inside* one country? Experience? Company size?
Remote work? This site fits one model per country to answer that.

## Data

- **Stack Overflow Developer Survey 2023, 2024, 2025 and 2026**, the public results files.
  Download them from the official page: <https://survey.stackoverflow.co/>.
  The raw CSV files are **not** in this repository (each is about 120–160 MB).
- The survey data is published by Stack Overflow under the Open Database License (ODbL).
  `country_results.json` is a summary computed from it.
- Sample: 68,358 developers with a yearly salary above 0 (log salary trimmed at mean ± 3 SD per
  year), work experience of 50 years or less, and no missing predictors.
  Only answers that mean the same thing in all four years were kept.

## Method

1. **One OLS model per country** for log yearly salary (USD). Variable groups: experience
   (spline with knots at 5, 10 and 20 years), people manager, company size, remote work,
   education, developer type, AI use (yes/no), number of programming languages and employment
   type. Year dummies are controls.
2. A country gets its own model only with **at least 300 people**. Categories with fewer than
   20 people in a country are merged into "Other (rare)". **37 countries** pass.
3. **Importance** = how much the 5-fold cross-validated R² drops when a whole group is removed.
4. **How sure** = 200 bootstrap resamples. A group is called "most important" only if it is #1
   in at least 50% of them. Otherwise the country has "no clear winner" (striped on the map).
5. **Effects** in % = (e^b − 1) × 100 with HC3 robust 95% confidence intervals.
6. Median salaries in local currency use the exchange rate in the Stack Overflow Developer
   Survey 2026 data.

**Main result:** experience is the #1 group in 34 of the 37 countries. The exceptions are Russia
(company size), Argentina (no clear winner: remote work vs experience) and Pakistan (no clear
winner: number of languages vs experience). The second place changes much more between countries.

## Limits

- These are associations, not causes.
- It is a self-reported, opt-in survey. It is not a random sample of all developers.
- The same person may answer in several years. There is no ID that links the answers.
- The typical error of the main (global) model is about 25.5% (median error; 30.6% with smearing, for mean salary).
- Pooling 2023–2026 meant dropping Industry, AI agents and MainBranch, and reducing AI use to yes/no.
- In some countries the model explains very little (CV R² below 0.10, e.g. Turkey and Japan).
  The site shows a warning there.
- 136 countries have fewer than 300 answers, so they get no model (grey on the map).
  Very small countries (e.g. Singapore, Malta) have no shape on the 1:110m world map. Use
  "Find a country" under the map.

## Our own survey

Grey countries have too few Stack Overflow answers. Visitors can answer our short anonymous survey
(English, Russian, Kazakh, Uzbek): <https://forms.gle/zYaKUJ47npKFrz336>.
The questions use the Stack Overflow 2025 wording (`survey_questions.md`). These answers are kept
separate from the Stack Overflow data, and only summaries of 10 or more people will be published.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site in one file (the results are embedded in it). |
| `country_results.json` | The same results as a separate file, for anyone who wants the numbers. |
| `screenshot.png` | The picture above. |
| `fortunes.json` | The "bonus messages" on the picture card (edit freely). |
| `FUTURE_IDEAS.md` | Ideas for later: what, why, what it needs, size. |
| `data_sources_review.md` | Other data sources we checked (salary? raw data? licence?). |
| `survey_questions.md` | Our survey questions in 4 languages, with the mapping to Stack Overflow categories. |

The page loads D3, TopoJSON and the world map (`world-atlas`) from cdn.jsdelivr.net and fonts
from Google Fonts, so it needs an internet connection.
