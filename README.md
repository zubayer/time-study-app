# Time Study Studio

A small browser app for doing a stopwatch time study the way an industrial engineer does on the shop floor: time each work element, rate the pace, add allowances, and get the **standard time**, **output per hour**, **takt time** and **operators needed**.

> Status: working prototype (December 2026). Sample data in the app is made up for demonstration and is labeled as sample.

**Live app:** https://timedates.netlify.app (opens in any browser, nothing to install).

**New here?** Read the [user manual](docs/USER_MANUAL.md): step-by-step use, what every result and chart means, and a worked example checked by hand.

## Problem
Industrial and manufacturing engineers set labor standards and staffing from time studies. In practice the readings often live on paper or in one-off spreadsheets, so the math (rating, allowances, sample size, takt) is redone by hand and is easy to get wrong or hard to check.

Job postings read on Dec 17 2026 ask for this work directly, for example:
- RECARO Aircraft Seating, Industrial Engineer I: "time study", capacity-labor analysis, workload balancing to takt
- Bell (Textron), Industrial Engineer: manpower forecasts from standard loads, work sampling to keep time standards accurate
- Siemens, Industrial Engineer: time studies and workflow analysis
- Saddle Creek Logistics, Industrial Engineer II: labor management systems and productivity benchmarking

## Objective
One page that takes raw stopwatch readings and produces a checkable standard time and staffing number, with every step shown.

## Method
For each work element:

| Step | Formula |
|---|---|
| Observed time | mean of readings (seconds) |
| Normal time (NT) | observed mean × performance rating ÷ 100 |
| Standard time (ST), allowance on normal time | NT × (1 + A) |
| Standard time, allowance on the workday | NT ÷ (1 − A) |
| Per unit | element time × frequency per unit (e.g. 0.1 for once every 10 units) |
| Readings needed | n = (z · s ÷ (a · x̄))², z = 1.645 / 1.96 / 2.576 for 90 / 95 / 99 % confidence, a = accuracy |
| Outlier flag | reading outside mean ± k · s (flagged, optionally left out of the mean) |

For the whole job:

- Units per hour = 3600 ÷ ST per unit
- Takt time = available time per shift ÷ demand per shift
- Operators needed = ST per unit ÷ takt time (rounded up)
- Labor hours = ST per unit × demand ÷ 3600

A = personal + fatigue + delay allowance (PF&D).

## Features
- Element table with live mean, standard deviation, normal and standard time
- Continuous-timing stopwatch: press Lap (or space bar) at the end of each element; laps fill the elements in order, cycle after cycle; undo last lap
- Sample-size check that says how many more readings each element needs
- Outlier flagging on a run chart with mean ± k·σ lines
- Bar chart of observed, normal and standard time per element
- Takt time, labor hours and operators needed for a shift demand
- CSV export, study file save and open (JSON), print summary
- Saves in the browser only; nothing is sent anywhere

## Tools
HTML, CSS and plain JavaScript (no libraries, no build step). Calculations live in `calc.js` and are checked by `test/calc.test.js` with hand-worked numbers. Hosts as a static site (Netlify free tier, GitHub Pages).

## My contribution
> **TO BE FILLED IN BY ZUBAYER before this is shown as evidence.**
>
> - What I chose and why: _(fill in)_
> - What I built or changed myself: _(fill in)_
> - How I tested it (real study, hand calculation): _(fill in)_
> - What I would improve next: _(fill in)_

The first version was drafted with an AI assistant from his choice of problem (job postings he targets). Before listing it on a resume he plans to run one real time study with it, check its numbers against a hand calculation, and make his own changes to the code and this README.

## Results
None yet from real data. The built-in sample (made-up readings for a bench assembly) shows how the output reads: one flagged reading, two elements that need more readings, standard time per unit, units per hour, takt and operators. Real results go here once a real study is done.

## Limitations
- Sample size uses the normal (z) approximation; for very few readings a t-value is more exact.
- Performance rating is a judgment the observer types in; the app does not rate pace.
- Frequency-1 elements are timed by the stopwatch in order; occasional elements are typed in.
- Not a replacement for a labor management system or predetermined time systems (MOST, MTM).

## Business value
Turns a time study into a standard time and staffing number in minutes, shows the math so a supervisor can check it, and flags when there are too few readings to trust the result.

## Documentation
- [User manual](docs/USER_MANUAL.md): how to run a study, what each result means, how to read the charts, worked example with the sample data, common mistakes.

## Project files
| File | Purpose |
|---|---|
| `index.html` | The page |
| `styles.css` | Layout, light and dark mode, print layout |
| `calc.js` | All calculations (works in the browser and in Node) |
| `app.js` | Page behavior: table, stopwatch, charts, save and export |
| `sample-data.js` | Made-up sample study, labeled as sample |
| `test/calc.test.js` | Calculation checks against hand-worked numbers |
| `docs/USER_MANUAL.md` | User manual |
| `netlify.toml` | Netlify settings (static site, no build) |

## Run it
Use the live app at https://timedates.netlify.app, or run it locally: open `index.html` in a browser, or serve the folder:

```
npx serve .
```

Run the calculation checks:

```
node test/calc.test.js
```
