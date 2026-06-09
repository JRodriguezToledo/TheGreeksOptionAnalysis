# The Greeks in Options Pricing

## Overview
This repository is a sensitivity analysis of the Black–Scholes option-pricing model **the
Greeks** (Delta, Gamma, Theta, Vega, Rho). The full analysis is implemented in the Jupyter
notebook `TheGreeksJRT.ipynb`, which derives the closed-form Black–Scholes prices and Greeks and reproduces seven figures. It also prints a reference table of Greek values for the at-the-money case. The reference case throughout is an at-the-money option with underlying price `Y = K = $100`,
risk-free rate `i = 5%`, volatility `σ = 20%`, and one year to expiry.
## Repository Structure
- `TheGreeksJRT.ipynb`: Jupyter notebook with the complete analysis, organized into four
  topic sections: (1) Black–Scholes pricing, (2) the analytical Greeks, (3) hedging and
  trade-offs, and (4) the gamma squeeze.
- `Figures/`: the seven figures produced by the notebook.
- `requirements.yml`: Conda environment specification (environment name: `the-greeks`).
- `LICENSE`: MIT license.

The notebook produces seven figures (PNG, 200 dpi), included pre-rendered in the
[`Figures/`](Figures) folder and regenerated whenever the notebook is re-run:
- [`option_prices.png`](Figures/option_prices.png): call and put price vs the underlying `Y`.
- [`greeks_vs_spot.png`](Figures/greeks_vs_spot.png): the five Greeks vs spot price.
- [`greeks_vs_time.png`](Figures/greeks_vs_time.png): Delta, Gamma, Theta vs time to expiry.
- [`delta_hedging.png`](Figures/delta_hedging.png): dynamic delta-hedging simulation over 252 trading days.
- [`real_greeks.png`](Figures/real_greeks.png) : Greeks from a live SPY options chain (requires internet).
- [`gamma_theta_tradeoff.png`](Figures/gamma_theta_tradeoff.png): the Gamma–Theta trade-off.
- [`gamma_squeeze.png`](Figures/gamma_squeeze.png): gamma-squeeze Monte-Carlo simulation.

## Getting Started

### 1. Clone the repository
```
git clone https://github.com/JRodriguezToledo/TheGreeksOptionsAnalysis.git
cd TheGreeksOptionsAnalysis
```

### 2. Create and activate the environment with Conda
Make sure you have [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or
[Anaconda](https://docs.anaconda.com/anaconda/install/) installed. Create the environment
from `requirements.yml`:
```
conda env create -f requirements.yml
conda activate the-greeks
```
The notebook needs Python 3.10+ (Python 3.14 was used for the published results) with
`numpy`, `pandas`, `matplotlib`, `scipy`, and `yfinance`. It also uses the standard-library modules `warnings` and `datetime` (no extra
installation needed). Alternatively, install with pip:
```
pip install numpy pandas matplotlib scipy yfinance jupyter
```

### 3. Run the analysis
No data file is required on disk: six of the seven figures are fully self-contained
(closed-form formulas and Monte-Carlo simulations). The exception is `real_greeks.png`, which downloads a live SPY options chain through `yfinance` and therefore
needs an internet connection; if `yfinance` is unavailable, that single figure is skipped
automatically and the other six still run. Pre-rendered copies of all seven figures are
already included in the [`Figures/`](Figures) folder. To reproduce them, launch Jupyter and
open the notebook:
```
jupyter notebook TheGreeksJRT.ipynb
```
Then choose **Kernel → Restart & Run All** to execute every section in order and regenerate
every numerical result and the seven figures.

> **Reproducibility:** The stochastic simulations use a fixed seed (`5721`), so the
> delta-hedging and gamma-squeeze results are deterministic from one run to the next. The
> reference case used throughout is `Y = K = $100`, `i = 5%`, `σ = 20%`, `T = 1 year`. Only
> the live SPY figure (Section 3.2) depends on external, time-varying market data, so its
> exact spot, expiry, and Greek values differ from the values in the committed
> `Figures/real_greeks.png` while the shapes of the curves are identical.

## Citation
If you use this repository, please cite as follows:
```
@misc{TheGreeksOptionsAnalysis2026,
  author       = {Jorge Rodríguez Toledo},
  title        = {The Greeks in Options Pricing},
  year         = {2026},
  howpublished = {\url{https://github.com/JRodriguezToledo/TheGreeksOptionsAnalysis}}
}
```
