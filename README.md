# RandomnessLab

An interactive browser-based statistics learning lab that compares synthetic coin-toss experiments with a fair-coin reference model.

## Features

- Configurable sample size and simulated coin bias.
- Cumulative heads proportion and observed-vs-expected charts.
- Monte Carlo reference distribution with up to 5,000 simulated experiments.
- Exact two-sided binomial hypothesis test.
- CSV export of experiment summary.
- Responsive layout, no dependencies, and no backend.

## Run locally

Open `index.html` in any modern browser. Alternatively, serve this folder:

```bash
python -m http.server 8000
```

Visit http://localhost:8000.

## Method

Each independent synthetic toss is sampled from the selected Bernoulli model. The reference simulations always use a 50% probability of heads. The exact two-sided binomial p-value is computed from the observed imbalance under the fair-coin null hypothesis. A p-value below 0.05 is evidence against that model, not proof of any particular cause.

## Deploy with GitHub Pages

In your repository, open Settings > Pages. Choose Deploy from a branch, select the main branch and root folder, and save.

## Scope and limitations

Educational synthetic coin-toss data only. There are no external data sources, accounts, or predictions. The simulation uses the browser's pseudorandom number generator and produces different results on each run.

## Tech stack

HTML, CSS, vanilla JavaScript, Canvas API.

