# Future ideas for the Developer Salary Map

Ideas for later, so we remember them. Size = rough amount of work (small / medium / big).

## 1. 📚 Join more survey years

- **What:** Join the Stack Overflow surveys 2024, 2025 and 2026 (and older years) with a Year variable, after checking that the question wording and answer options match.
- **Why it helps:** More people per country, so more countries pass the 300-row rule and results are more stable.
- **What it needs:** The CSVs (we have 2023–2026), a wording check per question. Status: done for the map (2023–26 pooled, Industry/AI agents/MainBranch dropped because wording changed). The main course model still uses 2025 only.
- **Size:** small

## 2. 📈 Does the #1 factor change over time?

- **What:** Fit the country model separately for each year and show whether the #1 factor changes (e.g. do AI tools start to matter?).
- **Why it helps:** Shows trends instead of one pooled picture.
- **What it needs:** Enough people in each year. Status: started: "#1 by year" is in the board's More details for countries with enough rows every year. Next: a small year-by-year chart.
- **Size:** small

## 3. 🧩 Multilevel Bayesian model

- **What:** One hierarchical model for all countries: each country has its own intercept and slopes, but they are pulled toward the world average when the country has few people (partial pooling).
- **Why it helps:** All countries get results, not only the 37 big ones, with honest uncertainty.
- **What it needs:** PyMC or brms, more computing time, Bayesian modelling skills, careful checks (convergence, priors).
- **Size:** big

## 4. 🗺️ Regional models

- **What:** For countries that are still too small, fit one model per region (e.g. Central Asia, Eastern Europe).
- **Why it helps:** Grey countries get at least a regional answer.
- **What it needs:** A region list, a clear label on the map that it is a regional result, not a country one.
- **Size:** medium

## 5. ⚖️ Fair money (PPP + inflation)

- **What:** Adjust salaries for purchasing power (PPP) and inflation.
- **Why it helps:** Makes salary levels comparable between countries and years.
- **What it needs:** World Bank PPP factors (CC BY 4.0, already found in data_sources_review.md) and consumer price indices.
- **Size:** medium

## 6. 📉 Own experience curve per country

- **What:** Let the experience curve be different in each country.
- **Why it helps:** Careers grow differently in different places (see the Career tab: fast starts vs slow but steady).
- **What it needs:** Status: partly done: each country already has its own spline slopes (Career tab). Next: let the bends (5, 10, 20 years) move, or smooth curves with the multilevel model.
- **Size:** medium

## 7. ❓ Better variables

- **What:** Add city, company size details, currency of pay and job title.
- **Why it helps:** These would raise accuracy more than adding more rows of the same questions.
- **What it needs:** A data source that asks them (our own survey, or a licensed dataset).
- **Size:** big

## 8. 🏛️ Check against official statistics

- **What:** Check our medians against official wage statistics (ILOSTAT).
- **Why it helps:** Shows how far a self-selected online survey is from official numbers.
- **What it needs:** ILOSTAT bulk tables (CC BY 4.0), matching occupations (an ICT-only series is not confirmed), currency conversion.
- **Size:** medium

## 9. 📏 Prediction intervals

- **What:** Show prediction intervals, not only averages.
- **Why it helps:** A typical error of about 25% is big; a range is more honest than one number.
- **What it needs:** The fitted models (we have them) and a little code.
- **Size:** small

## 10. 🌍 Country info for every country

- **What:** Country info for every country: World Bank facts, "Made here" and "Developers from here".
- **Why it helps:** Makes the map more interesting for visitors from every country.
- **What it needs:** Status: template done for 5 test countries (country_facts.json). Next: the same fact-checking rules for the rest (time).
- **Size:** medium

## 11. 📝 Our own anonymous survey

- **What:** My own anonymous survey (Google Form → Google Sheet) for countries without enough data.
- **Why it helps:** Grey countries could get results.
- **What it needs:** The form (draft questions in survey_questions.md), consent text, time to collect answers; show separately from Stack Overflow data; publish only summaries of 10+ people.
- **Size:** medium

## 12. 🔎 More public datasets

- **What:** Look for more public datasets.
- **Why it helps:** More people and new variables.
- **What it needs:** Start from data_sources_review.md; check licences before use.
- **Size:** medium

## 13. 🎮 Guessing game *(moved here from the feature list)*

- **What:** A guessing game: Round 1 "What matters most in <country>?" (3 options), Round 2 "Which country pays more?" (median salaries). The character reacts; 5 questions; score at the end. Only countries with a stable #1.
- **Why it helps:** A fun way to learn the results.
- **What it needs:** About half a day of work. The chosen sounds (4-1 correct, 5-5 wrong) are already in sound_picker.html.
- **Size:** small

## 14. 💵 Career path in dollars *(chosen for later)*

- **What:** Option B of the career chart: slide the curve so it passes through the country's median salary at its typical experience, and add the real median salary per experience band as dots.
- **Why it helps:** Visitors understand dollars faster than "× starting pay".
- **What it needs:** Median experience and median salary per experience band from the sample (new but simple analysis) and a note that the anchoring is an approximation.
- **Size:** small

## 15. 🧪 Robustness checks *(suggested by Claude Code)*

- **What:** Re-run the country models with other choices: MIN_ROWS 200 or 500, a different salary trimming rule.
- **Why it helps:** Shows the results do not depend on one arbitrary cut-off.
- **What it needs:** Only computing time (the notebook already saves checkpoints per country).
- **Size:** small

## 16. 🧮 Salary predictor + career advice

- **What:** A tool on the site with three parts. (1) Salary predictor: pick country, experience, company size, work mode, education and job type, and see a predicted salary with a likely range (prediction interval) from that country's model. (2) Interview chance: estimate how likely a profile is to get job interviews. (3) Advice: from the model effects, show which changes go with higher pay in that country (e.g. a bigger company, a manager role), clearly as associations, not guarantees.
- **Why it helps:** Personal and useful: visitors see what the results mean for them, not only for an average developer.
- **What it needs:** (1) The coefficients and residual spread of each country model in the JSON (we have the models; medium work). (2) Data on job searches (applications, interviews, offers): the Stack Overflow survey has no such question, so this needs new data, for example a question in our own survey. (3) Careful wording: associations, not causes; no promises about pay or jobs.
- **Size:** big

## 17. 🌐 Site in more languages *(suggested by Claude Code)*

- **What:** Translate the page text into the local languages already used for the greetings.
- **Why it helps:** More people can read it, and the survey invitation reaches them.
- **What it needs:** Translations checked by native speakers.
- **Size:** medium
