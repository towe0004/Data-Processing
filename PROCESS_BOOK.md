# Process Book

Project: How do weather conditions influence tourist arrivals in Singapore?
---

## Entries

### 20 November 2026

**What I've worked on:**
- Set up the GitHub repository with the notebook and the project proposal.
- Used `kagglehub` to load the Kaggle Global Weather Repository (DS1) in the notebook.
- Changed the code so the dataset downloads into the repo's `data/` folder.
- Added a `.gitignore` so Kaggle's leftover download files are not committed.
- Included DS2 (SingStat weather) and DS3 (SingStat tourist arrivals), which includes profiling, structuring, enriching and cleaning.

**What problems I encountered:**
- The notebook crashed with `IndexError: list index out of range` when loading the CSV.
- The cause: the latest Kaggle version downloads as an empty archive, so no CSV was found.
- Fix: pinned the dataset to version 1105 such that results can be replicated.
- DS2 and DS3 are not loaded from SingStat directly. They come from Google Sheets copies, so they will not update by themselves and break if the Sheets are removed.

**What I learned:**
- `kagglehub.dataset_download()` has an `output_dir` option to save files to a chosen folder.
- Pinning a dataset version makes results reproducible, because Kaggle datasets can change daily.
- An empty download does not always raise an error. It is worth checking that files exist after downloading.
- Files on GitHub must be under 100 MB, so our 45 MB CSV can be stored in the repo.
- How to stage, commit and push changes with Git.

**Which resources did I use:**
- kagglehub documentation: https://github.com/Kaggle/kagglehub
- Kaggle Global Weather Repository (DS1): https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository
- SingStat Table Builder M890081, weather (DS2): https://tablebuilder.singstat.gov.sg/table/TS/M890081
- SingStat Table Builder M550001, tourist arrivals (DS3): https://tablebuilder.singstat.gov.sg/table/TS/M550001

### 27 November 2026

**What I've worked on:**
- Changed DS2 and DS3 to load straight from the SingStat Table Builder API instead of the Google Sheets copies since it is static data.
- The data now runs to October 2026 for DS2 (622 months) and September 2026 for DS3 (225 months). 
- Added Section 2.4 (merging) and Sections 3.1–3.2 (descriptive and diagnostic analysis):
  - **Merging (2.4):** checks that each month appears only once and that no months are missing. Missing values are now counted from the data instead of typed in.
  - **Pipeline diagram (2.4.1):** the labels are now calculated from the data instead of typed in.
  - **Cross-check (2.4.2):** compares the Kaggle weather (DS1) with the NEA weather (DS2) for the months where both exist.
  - **Descriptive (3.1):** added a seasonal index, and combined the four weather charts into one figure.
  - **Diagnostic (3.2):** tests each weather variable three ways: against raw arrivals, against the seasonal index, and as unusual weather vs unusual arrivals for the same calendar month.
- Wrote the commentary for Sections 2.4, 3.1 and 3.2 based on the results.

**What problems I encountered:**
- The SingStat API returns at most 5,000 data points per request, so the helper fetches the table in pages using `offset`.
- **Raw arrivals misled the correlations:** they doubled from 2008 to 2019, so correlating them with weather mostly measured that growth. Humidity looked linked to arrivals (r = −0.39) only because humidity also fell over the same years. Using the seasonal index removes this.
- **Years that distort the results:** 2020–2021 (COVID), 2022–2023 (recovery) and 2026 (only nine months) are left out of the seasonal and diagnostic analysis.

**What I learned:**
- Many government statistics sites have an API. Loading data from it keeps the analysis up to date and avoids copies that can go missing.
- A correlation between two series that both trend over time can be meaningless. Remove the trend (and the seasonal pattern) before reading anything into it.

**Results so far:**
- Once the growth trend and the holiday calendar are removed, no weather variable is linked to arrivals.
- Arrivals peak in July, August and December (school holidays), not in the months with the best weather.
- February is the sunniest and driest month but one of the quietest.

**Which resources did I use:**
- SingStat Table Builder API: https://tablebuilder.singstat.gov.sg/api/table/tabledata/M890081 and https://tablebuilder.singstat.gov.sg/api/table/tabledata/M550001
- SciPy documentation (Pearson, Spearman, Kruskal–Wallis tests): https://docs.scipy.org/doc/scipy/

### 3 December 2026

**What I've worked on:**
- Added the predictive and prescriptive analysis (Sections 3.3–3.4), which are aspects of data science
- Added to the diagnostic analysis (3.2):
  - **Formal test of the hypothesis (3.2.4):** tests all five weather variables together after accounting for each year and each calendar month, with an F-test and a permutation test that shuffles whole years of weather.
  - **Delayed weather effects (3.2.5):** checks whether weather 1–3 months earlier is linked to arrivals, since travellers book ahead.
  - **Conclusion (3.2.6)** on whether H₀ is rejected.
- Added to the predictive analysis (3.3):
  - An explanation of the five models (Linear, Ridge, Random Forest, Gradient Boosting, KNN): how each one predicts and which should suit this data.
  - An explanation of each comparison metric (MAPE, MAE, RMSE, R², direction accuracy) and why MAPE is used to choose the model.
  - A chart showing that the tree models and KNN cannot predict above the highest month they were trained on.
  - **Rolling-origin backtest (3.3.5):** repeats the with/without weather comparison for each year from 2013 to 2019 instead of relying on one split.
- Added Section 4 (Share): key findings, stakeholder profile, an executive dashboard for STB, a short narrative, and limitations.
- Added Section 5 (Act): action plan with success measures, additional data needed, data ethics, privacy and security, methodological reflections, and a reproducibility cell that records package versions and the data snapshot.

**What problems I encountered:**
- **One validation split gave a misleading answer.** On 2017–2019, adding weather made every model worse. The rolling backtest showed this does not hold in general: weather slightly helped the linear models in 4 of 7 years and hurt them in 3, with no significant difference (Wilcoxon p = 0.26). I changed the conclusion from "weather makes forecasts worse" to "weather does not reliably improve them".
- **The test R² was close to zero or negative** (0.02 without weather, −0.50 with weather) even though MAPE was only 8–10%. The model follows the seasonal shape but sits too high after COVID, and R² punishes a shift in level heavily.
- **February's low arrivals are partly because February is shorter.** Arrivals are monthly totals and February has about 7% fewer days than an average month. Per day, February is about 2% busier than average, not 5% quieter, so the "February opportunity" in 3.4 and Section 4 is overstated. This is not corrected yet.

**What I learned:**

*Experimenting with different models*
- **Always compare with naive baselines.** A model is only useful if it beats "same as last month" (6.7% MAPE) and "same month last year" (5.1%). Linear and Ridge Regression did (3.0%); KNN did not (10.6%).
- **A more flexible model is not automatically better.** Random Forest and Gradient Boosting fit the training months almost perfectly (training R² 0.96 and 1.00) but explained far less of the validation months (0.24 and 0.32). With only 96 training months they memorise instead of learning, which is overfitting.
- **Tree models and KNN cannot extrapolate.** They predict by averaging training values, so they never go above the busiest training month. On a growing series they under-predict: about 4% too low for the trees and 11% too low for KNN, against about 1% for the linear models.
- **Ridge's penalty only matters when features are correlated.** Ridge and Linear Regression were almost identical without weather. Ridge did better once the correlated weather variables (rainfall, rainy days, sunshine) were added.
- **Features with no real signal make models worse.** Each extra feature is something more to estimate from the same data. KNN suffered most (+1.5 points of MAPE), because every feature counts equally when it decides which months are similar.
- **One train/validation split is not enough.** Repeating the comparison over several years (a rolling-origin backtest) gives a more honest answer than a single split.

*Understanding the different metrics*
- **Each metric answers a different question.** MAPE: how far off as a percentage. MAE: how many arrivals off. RMSE: like MAE, but punishing big misses more. R²: how much better than predicting the average. Direction accuracy: whether the ups and downs are right.
- **R² depends on the period being scored.** It compares the model with always predicting that period's own average, so it can go below zero when the level is off, even if the forecast follows the pattern well.
- **A big gap between training R² and validation R² is the clearest sign of overfitting.**
- **MAPE is the fairest metric for choosing a model here,** because it is a percentage and compares across periods with different arrival levels. It breaks down when actual values are near zero, which is another reason to leave out the COVID months.
- **Metrics can disagree.** The tree models had higher direction accuracy (77–83%) than the linear models (60%) but a worse MAPE: they get the timing right and the level wrong. For capacity planning the level matters more.
- **p-values rely on assumptions.** The usual F-test assumes months are independent. Shuffling whole years of weather (a permutation test) gives a p-value that does not depend on that assumption.

**Results so far:**
- **H₀ is not rejected.** Weather adds nothing beyond the year and the calendar month (F-test p = 0.28, permutation p = 0.44), and there is no delayed effect either.
- The best forecast (Ridge Regression) relies on arrivals in the same month last year. On 2024–2026 it scores 8.0% MAPE without weather and 10.4% with weather.
- Weather is the backdrop, not the driver: STB should plan forecasts around holidays, make the wet months rain-proof, and use events in the quiet months.

**Which resources did I use:**
- scikit-learn documentation (regression models, metrics, permutation importance): https://scikit-learn.org/stable/
- SciPy documentation (F distribution, Wilcoxon signed-rank test): https://docs.scipy.org/doc/scipy/

### 10 December 2026

**What I've worked on:**
- Made the presentation, which summarise the entire jupyter notebook

**What problems I encountered:**
- **The notebook has far more detail than a slide can hold.** Fix: each slide makes one point, and the extra detail goes into the speaker notes.

**What I learned:**
- **Start from the audience.** STB does not need to know how the code works. It needs to know whether weather is useful for planning, so the presentation opens with the question and ends with actions.
- **Put the finding in the slide title.** "Busy months follow school holidays" tells the audience more than "Seasonal pattern".
- **"Not rejected" does not mean "no effect".** It is more accurate to say what can be ruled out: effects above about 3% of arrivals for a typical change in weather (one standard deviation).
- **A result with no link is still useful.** It tells STB to leave weather out of its forecasts, and changes the question from "does weather attract tourists?" to "how do we plan around the weather?"

**Results so far:**
- The main message is that **weather is the backdrop, not the driver**. The year and the calendar month explain 96.6% of the variation in arrivals, and weather explains only 4.4% of what is left, which is not significant.
- The five actions for STB: forecast from past arrivals and holidays, run campaigns from February to May, rain-proof the wet months, hold events in the quiet months, and re-run the analysis every year.
