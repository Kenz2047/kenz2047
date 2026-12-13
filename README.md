## Kenza Driss

MSc Financial Technology, Imperial College London. BSc (Hons) Computer Science &
Communication Systems, EPFL.

I build systematic strategies and the research infrastructure under them: alternative-data
signals, factor and regime models, backtests that survive their own robustness tests. Most of
what I do ends in a number I am willing to defend, including when the number says the idea
does not work.

---

### Selected work

**[Gold Decoupling Factor](https://github.com/Kenz2047/gold-decoupling-factor)** · Imperial applied project · Python
Why gold stopped tracking US real yields after February 2022. Fifteen alternative-data signals
(central-bank purchases, ETF flows, geopolitical risk, physical trade flows), 24 analysis stages,
two pre-registered hypotheses.
Measured a **+21.7% annualised decoupling** against a frozen pre-break macro model (t=3.92,
p<0.0001) and traced it to a collapse in **recycling supply elasticity, 1.296 → 0.446**
(t=−3.06, p=0.0022) — responsiveness, not volume, with mine, jewellery and technology supply
as controls showing no break. The elasticity explains 15.7% of the structural residual.
Six of nine hypotheses were rejected, both pre-registered ones refuted. The repo says so.

**[Euro-area HICP](https://github.com/Kenz2047/euro-area-hicp)** · Python, Streamlit
End-to-end Eurostat pipeline: three-month headline inflation forecast, component- and
country-level shock simulator that re-runs the official chain-linked aggregation in the
browser, and a dashboard that opens with nothing to install. Intervals come from realised
errors across 174 out-of-sample origins, not from the model's own standard errors.

**[Optibook dual-listing arbitrage](https://github.com/Kenz2047/optibook-dual-listing-arbitrage)** · Optiver Optibook Academy · Python
Market-making bot on dual-listed equities: quotes both legs, lifts IOC when the cross-book
edge clears the spread, and keeps inventory inside position limits under exchange constraints.

**[Dog breed classification & localisation](https://github.com/Kenz2047/ml-dog-recognition)** · EPFL CS-233 · Python
Linear/logistic regression and k-NN from scratch, then CNN and transformer models in PyTorch,
on Stanford Dogs. Joint classification and centre-point regression.

---

### Work that isn't public

Some of the things I am most pleased with belong to other people's data or other people's teams.

- **QRT Trading Competition — 3rd place.** Daily beta-neutral STOXX 600 long-short across 400+
  EMEA equities, in a team of three: factor residual modelling, retail-shock neutralisation,
  Kalman filtering, portfolio optimisation. 2.57 realised Sharpe, $195k max drawdown.
- **Alken Asset Management ML Challenge.** Meta-labeling with tree-based models and purged
  cross-validation on Alken's own portfolio data, filtering unprofitable trades out of a primary
  directional model in crypto.
- **Imperial Student Investment Fund**, Quantitative Strategies Analyst. Alpha signal design and
  validation, robustness across regimes, Sharpe/drawdown/turnover attribution.
- **Scene4M** — BSc thesis, EPFL. Extended a multimodal transformer (nano4M) with video and
  audio tokenizers to generate scene descriptions for assistive navigation.
- **Microsoft × LSEG Hackathon.** AI investment adviser for UK charities, screening 332 UK
  companies against a client's own ethical constraints. I owned the finance: a Markowitz
  optimiser allocating £100k across 97 FTSE 100 names and cash into three portfolios at 3%, 8%
  and 15% target volatility.

Happy to talk through any of it.

---

### Tools

**Languages** Python · C++ · R · Java · C · SQL · MATLAB · Scala
**Quant** factor modelling · derivatives pricing · Monte Carlo · backtesting · purged CV ·
HAC inference · Markov-switching models · SHAP attribution
**Stack** NumPy/pandas/statsmodels · scikit-learn · PyTorch · Streamlit · Bloomberg Terminal ·
WRDS · LSEG Data Library · Eurostat & FRED APIs · Git

### Contact

[LinkedIn](https://www.linkedin.com/in/kenzadriss/)
