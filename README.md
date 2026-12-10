<img src="assets/header.svg" width="100%" alt="Souhail Elfahi. Data Scientist, aspiring AI Engineer. Econometrician by training, quantum computing enthusiast.">

<img src="https://i.pinimg.com/originals/42/b4/22/42b4229a9ec3145edaa895b2415dd720.gif" alt="Pixel-art night desk" width="100%" />

<img src="assets/h-about.svg" width="100%" alt="About me">

I build models that have to survive contact with real data. I came to data science through econometrics, so before I ask how well a model predicts, I ask what it actually identifies, where its uncertainty sits and what breaks when the assumptions do.

Today I am in an M2 Data Science for Economics at Université de Lille, working across machine learning, deep learning in PyTorch, big data on PySpark and Databricks, and causal inference. Where I am heading is AI engineering: taking models out of notebooks and into systems people use. On the side I am deep into quantum computing, especially what quantum algorithms could do for Monte Carlo estimation and optimisation, two things I already use every week.

```python
souhail = {
    "role":       "Data Scientist, aspiring AI Engineer",
    "education":  ["M2 Data Science for Economics, Lille", "M1 Applied Econometrics, Lille",
                   "Engineering programme, IAV Hassan II, Rabat"],
    "ml_ai":      ["scikit-learn", "PyTorch", "gradient boosting", "regularised regression", "NLP basics"],
    "econometrics": ["GLMs", "IV / 2SLS", "GMM", "VAR / VECM", "GARCH", "Monte Carlo", "Oaxaca-Blinder"],
    "big_data":   ["PySpark", "Databricks", "Hadoop", "BigQuery", "dbt", "DuckDB"],
    "curious_about": ["quantum machine learning", "quantum Monte Carlo", "LLM agents"],
    "available":  "6-month internship, January 2027",
}
```

<img src="assets/h-work.svg" width="100%" alt="Selected work">

<table>
<tr>
<td width="50%" valign="top">

**[Pay gap: signal or noise?](https://github.com/souhail-elfahi/pay-gap-signal-or-noise)**<br>
<sub>`Python` `R` `Monte Carlo` `Oaxaca-Blinder` `Apps Script`</sub>

A simulation engine that tests whether an observed 5 % gender pay gap is real or noise under the EU pay transparency directive. With no true gap, chance alone crosses the line in 28 % of 6-person teams. Ships with a three-state decision rule, a Google Sheets tool and a [live demo](https://souhail-elfahi.github.io/pay-gap-signal-or-noise/).

</td>
<td width="50%" valign="top">

**[freMTPL2 insurance pricing](https://github.com/souhail-elfahi/fremtpl2-insurance)**<br>
<sub>`SQL` `dbt` `DuckDB` `Poisson GLM` `Gamma GLM` `Python`</sub>

End-to-end pricing on 678,013 motor policies: a dbt + DuckDB pipeline with 14 data tests, frequency and severity GLMs, Lorenz and Gini evaluation over 20 resampled splits, and a logit that rejects MCAR for the 26.8 % of claims with no recorded amount.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Why cross-validated LASSO misses the true model](https://github.com/souhail-elfahi/lasso-ridge-monte-carlo)**<br>
<sub>`R` `glmnet` `Monte Carlo` `high-dimensional stats`</sub>

M1 thesis. 14 data-generating designs, 400 replications each, Ridge vs LASSO vs OLS vs oracle. LASSO keeps every relevant variable but recovers the exact true model in only 3 to 9 % of samples, because cross-validation optimises prediction, not identification.

</td>
<td width="50%" valign="top">

**[StageHunt](https://github.com/souhail-elfahi/stagehunt)**<br>
<sub>`Python` `Apify` `Google Sheets API` `Telegram` `pytest`</sub>

An automated job-intelligence pipeline running five times a day: multi-source scraping, fuzzy deduplication across LinkedIn and Indeed, a 0 to 100 fit score per offer, a Google Sheets cockpit and Telegram alerts. Built with an agentic workflow in Claude Code.

</td>
</tr>
</table>

<img src="assets/h-stack.svg" width="100%" alt="Stack">

<p align="center">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" alt="pandas" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" alt="NumPy" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" alt="Jupyter" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachespark/apachespark-original.svg" alt="PySpark" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/r/r-original.svg" alt="R" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azuresqldatabase/azuresqldatabase-original.svg" alt="SQL" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/duckdb/duckdb-original.svg" alt="DuckDB" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud / BigQuery" width="44" height="44" />&nbsp;
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" width="44" height="44" />
</p>

| | |
|---|---|
| **Machine learning & AI** | scikit-learn, PyTorch, gradient boosting, Ridge / LASSO, logistic models, model evaluation (AUC, Lorenz / Gini, calibration) |
| **Econometrics & statistics** | GLMs, IV / 2SLS, GMM, SUR, robust standard errors, VAR / VECM / TVAR, ARIMA, GARCH, VaR, bootstrap, Monte Carlo simulation |
| **Data engineering** | SQL, dbt, DuckDB, BigQuery, PySpark, Databricks, Hadoop |
| **BI & tooling** | Power BI, Dataiku, SAS, Google Apps Script, Git, pytest |

<img src="assets/h-activity.svg" width="100%" alt="Activity">

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=souhail-elfahi&theme=github-dark-blue&hide_border=true&background=0D1117&ring=7EE787&fire=79C0FF&currStreakLabel=79C0FF&cache_seconds=86400" alt="GitHub streak" />
</p>
<p align="center">
  <img height="260" src="https://www.gitskins.com/api/section/heatmap?username=souhail-elfahi&theme=github-dark&mode=dark" alt="Contribution heatmap" />
</p>

<img src="assets/h-contact.svg" width="100%" alt="Contact">

<p align="center">
  <a href="https://www.linkedin.com/in/souhail-elfahi"><img src="https://img.shields.io/badge/LinkedIn-souhail--elfahi-0D1117?style=for-the-badge&logo=linkedin&logoColor=79C0FF&labelColor=161B22" alt="LinkedIn"></a>
  <a href="https://github.com/souhail-elfahi?tab=repositories"><img src="https://img.shields.io/badge/GitHub-repositories-0D1117?style=for-the-badge&logo=github&logoColor=7EE787&labelColor=161B22" alt="Repositories"></a>
</p>
