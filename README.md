# volrisk — Volatility forecasting & market risk

**Question:** Can machine learning beat classical econometric models
(EWMA, GARCH, HAR) at forecasting volatility, and does it produce
better Value-at-Risk estimates?

**Status:** Step 1 — data pipeline and stylized facts (in progress).

## Data
## Methods
## Results

## How to run

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/a-vcdmn/volrisk.git
cd volrisk
uv sync
uv run pytest
```