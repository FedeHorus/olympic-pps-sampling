# Two-Stage PPS Statistical Sampling — Rio 2016 Olympic Athletes

*[Leer en Español](README.es.md)*

Complex survey design and estimation benchmark applied to $M = 10,956$ unique athletes across $N = 203$ National Olympic Committees (NOCs) from the Rio 2016 Summer Olympics dataset (curated via Excel Power Query).

**Authors:** Esteban Matías Cancino, Lorenzo Alliot, Sergio Eduardo Álvarez, Federico Alejandro Acevedo Haedo, María Baigorria

## Design & Empirical Findings
* **Self-Weighting Two-Stage PPS:** Selected $n = 10$ delegations with Probability Proportional to Size (PPS) and $m = 10$ athletes per delegation ($100$ total observations, constant expansion weight $w = 109.56$), estimating female athlete share at $41.0\%$ ($95\%\text{ CI}: [30.3\%, 51.7\%]$ vs. true population parameter $45.1\%$).
* **Design Effect ($deff$) & Precision Planning:** Demonstrated why equal-probability cluster sampling fails under extreme cluster asymmetry ($\pm 60.9\%$ margin of error) vs. PPS ($deff = 1.24$, effective sample size $n_{\text{eff}} = 81$). Derived optimal allocation ($411$ athletes across $82$ draws) to achieve a $\pm 5\%$ margin of error.
* **Auxiliary Regression Estimation:** Leveraged known population mean height ($\bar{Y} = 176.69\text{ cm}$) to estimate mean body weight at $73.86\text{ kg}$ ($95\%\text{ CI}: [69.84, 77.88]\text{ kg}$, true mean: $71.92\text{ kg}$), reducing estimator variance by **36.4%** compared to simple random sampling.

## Repository Contents
* `report/Olympic_PPS_Sampling_Report_EN.pdf` — Full Technical Report (English).
* `report/Muestreo_Bietapico_PPS_Olimpicos.pdf` — Full Technical Report & Appendices (Spanish).
* `README.es.md` — Project documentation in Spanish.
