# Zachary Adams

[zacharyadams03@gmail.com](mailto:zacharyadams03@gmail.com) · [LinkedIn](https://www.linkedin.com/in/zachary-adams-583858233) · [GitHub](https://github.com/zadams03) · [Download CV (PDF)](https://github.com/zadams03/Resume/blob/main/Zachary%20Adams%20CV.pdf?raw=true) 

---

## Education

**University of Reading** — Reading, UK  
*MSc Applied Meteorology and Climate* · Sep 2026 – Sep 2027

**University of Warwick** — Warwick, UK  
*BSc Physics (Honours), Upper Second-Class (2:1)* · Oct 2021 – Jul 2024
- **Dissertation (1st Class):** Dielectric Spectroscopy of Pure Water Confined in Nanometre Pores. Conducted empirical research with automated data collection, identifying an anomalous result near a phase transition and proposing a quantitative model. Methodology subsequently adopted by later student researchers.

---

## Research & Technical Projects

### GFS Temperature Forecast Bias Correction
*Personal Project · Python, LightGBM · 2026 – Present*
- Built a Model Output Statistics (MOS) style correction for NOAA GFS 2 m temperature, learning each airport's systematic forecast error from past forecasts and METAR observations, using one fixed recipe across airports on four continents.
- Ran every claim under a pre-registered protocol: pass rules committed before held-out data was opened, strict time-ordered splits, one look per test year and failures reported.
- Extended to a corrected hourly curve (3 to 48 h ahead) and daily maximum; at six randomly drawn, unseen airports it beat raw GFS and persistence in both held-out years, cutting MAE against raw GFS by 8 to 33% hourly and 3 to 57% for the daily maximum.
- Benchmarked against five operational forecasts with Diebold-Mariano tests (Benjamini-Hochberg corrected): lower error than ECMWF IFS at 12 of 12 airports, mixed against ECMWF's AIFS (better at 4, worse at 3 of 12), and trailing NBS station guidance hourly at all 5 US airports.

### Statistical Forecasting Hypothesis Test
*Personal Project · Python · 2026*
- Tested a popular Utah skier rule: that wave-height spikes at a buoy near Hawaii predict Wasatch storms about two weeks later. Used 22 years of NOAA buoy data and snow water equivalent from 5 SNOTEL stations.
- Sealed 6 of 22 winters before any analysis and fixed the decision rule in advance. Validated the storm detector against independent gauge precipitation: 111 of 111 events matched.
- Storm odds after a "pop" were 68% against a 63% base rate, well short of the pre-set bar. Documented why the rule feels convincing (a base-rate illusion) and tested the MJO mechanism proposed behind it.

### Systematic Weather Derivatives Trading
*Personal Project · Python, PostgreSQL, Streamlit · 2026 – Present*
- Developed an end-to-end quantitative weather derivatives trading system combining ensemble meteorological forecasts, probability estimation and market price analysis.
- Built an automated Python and PostgreSQL pipeline for market discovery, price ingestion, forecast processing, signal generation and paper trade execution.
- Backtested the strategy across 200+ historical trades using fee-adjusted execution modelling, evaluating the impact of trading costs on simulated performance (currently paper trading).

---

## Professional Experience

### Onyx Capital Group — London, UK
*Sales Trader, Oil Derivatives · Jan – Mar 2026*
- Covered naphtha and gasoline derivatives, handling execution for trade houses in a fast-paced trading environment.
- Monitored global derivatives flows and market structure daily, building working knowledge of energy markets and disciplined decision-making under time pressure.

### Gemsstock Ltd — London, UK
*Research Analyst Intern, Investment Research & Systems Development (Python) · Oct – Dec 2025*
- Conducted macroeconomic and cross-asset research with PMs to support discretionary trading strategies.
- Sourced and analysed macroeconomic data across 25 developed and emerging economies, producing country and cross-asset research packs used by portfolio managers in investment decisions.
- Built Python-based automation tools to streamline reporting and investor communications: tool used by 75% of employees, improving team efficiency.

---

## Skills

- **Python:** Pandas, NumPy, LightGBM, PostgreSQL, Streamlit, REST APIs · statistical modelling, automation, machine learning
- **Atmospheric & Statistical Methods:** ensemble forecast processing, probability calibration, forecast verification (RMSE, bias, ACC), time-based cross-validation
- **Data Sources:** NOAA (GFS), ECMWF/Open-Meteo, ERA5, Copernicus, FRED, EIA

## Interests

- **Rugby:** University First XV
- **Ultra Running:** Two ultramarathons completed
- **Travel:** Lived abroad for a year following graduation
- **Thru-hiking:** Completed the TMB and various sections of the GDT, amongst others
