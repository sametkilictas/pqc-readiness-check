# Post-Quantum Readiness Check

A one-page briefing and self-assessment for the move to post-quantum cryptography (PQC). It explains what is changing and why, lets a reader check seven layers of their infrastructure in about two minutes, and builds a dated migration plan to take away.

**Live page:** https://sametkilictas.github.io/pqc-readiness-check/

A personal project by Samet Kilictas, who works at IBM. It is unofficial and not an IBM publication. The page features IBM offerings by design, and the steps in the plan work with any supplier. It is not legal, security or investment advice.

## What is on the page

| Section | What it shows |
|---|---|
| Latest | Dated developments, and what is known, not known and unchanged |
| Risk | Published estimates of the qubits needed to break RSA-2048, and a calculator for data that is collected now and decrypted later |
| Markets | A dated record of how markets reacted in December 2026, and how far the web and enterprises have moved |
| Dates | Government and industry deadlines, with countdowns |
| Check | Nine questions: two about the organization and seven about infrastructure layers |
| Plan | A migration plan built from the answers, to copy, download or print |
| IBM | Where IBM products and services fit each layer |
| Sources | Every figure with its source, and the scoring method, on a separate view |

## How it works

- The page is one static file, `index.html`. There is no build step, no framework and no tracking, and the page makes no network calls. Fonts are served from `fonts/`.
- The check runs in the browser. Answers are kept in the browser's local storage so they survive a reload. They are never sent anywhere.
- Countdowns, the dates in the plan and the notice about the page's age are worked out from today's date each time the page loads.

## Keeping it current

Everything that goes out of date sits in two blocks at the top of the script in `index.html`:

1. `DATA` holds every fact shown on the page: the latest developments, qubit estimates, market and readiness figures, deadlines, IBM product details, standards and sources.
2. The model block right after it (`LAYERS`, `QUESTIONS`, `BIND`, `KEEP`, `ACTIONS`) holds the questions and the steps the plan is built from.

To update the page:

1. Edit the entries in `DATA`, and any plan step the change affects.
2. Set `DATA.updated` to the date of the edit, as `YYYY-MM-DD`.
3. Commit to `main`, then copy the site files to the `gh-pages` branch, which GitHub Pages serves.

How the page handles its own age:

- The top of the page shows the date of the last update and how long ago that was.
- Once the last update is older than `DATA.staleAfterDays` (60 days), a notice tells readers that news, market figures and product versions may have moved.
- A deadline that has passed is marked as passed, and switches to the wording in its `after` field when it has one.
- A plan step with a `deadline` switches to its `late` wording after that day.

## Scoring

Each of the seven layers scores 0 to 3 from the answer: blind spot, exposed, in progress, ready. The score is the weighted share of the maximum, from 0 to 100.

| Layer | Weight |
|---|---|
| Ownership and inventory | 20 |
| Data in transit | 20 |
| Applications and code | 15 |
| Identity and trust | 15 |
| Data at rest | 10 |
| Platforms and hardware | 10 |
| Suppliers and cloud | 10 |

The bands are Early (below 25), Exposed (25 to 49), Moving (50 to 74) and Strong (75 and above). Priority combines the sector with how long the data must stay secret. The score is a guide for a first conversation. It is not an audit, and it is not comparable with other indexes.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page |
| `fonts/` | IBM Plex Sans and IBM Plex Mono, Latin subsets, under the SIL Open Font License (`fonts/LICENSE.txt`) |
| `favicon.svg`, `apple-touch-icon.png` | Icons |
| `og.png` | The image used in link previews |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```
