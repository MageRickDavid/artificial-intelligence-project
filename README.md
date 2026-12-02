# Remaining Useful Life of jet engines: NASA C-MAPSS

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MageRickDavid/artificial-intelligence-project/blob/main/artificial_intelligence_project.ipynb)

One notebook, **`CMAPSS_RUL_project.ipynb`**, compares **Random Forest, XGBoost, LSTM and GRU** for predicting how many cycles a turbofan engine has left before failure. It follows the team's 6-step plan:

1. **EDA**: understand the data, plot the sensors, compare FD001–FD004
2. **Data preparation**: RUL capped at 125, train/validation split by engine, sensor selection, per-condition normalisation, 30-cycle windows
3. **Evaluation protocol** (fixed before training): same data for every model, 3 seeds, RMSE / MAE / PHM score / times, real vs capped RUL
4. **Random Forest & XGBoost** on window features (mean, std, slope…), tuned on validation
5. **GRU & LSTM** on the full windows, tuned on validation, early stopping
6. **Final comparison**: fairness checks, accuracy, cost, variability, important sensors, conclusions

The data is included in `data/`, so the notebook does **not** download anything from NASA.

## Run it in Google Colab

**Option A: from GitHub (recommended for the professor)**
1. Push this folder to a GitHub repository named `cmapss-rul-colab`.
2. Open `https://colab.research.google.com/github/<user>/cmapss-rul-colab/blob/main/CMAPSS_RUL_project.ipynb`.
3. In the *Find the data* cell, set `REPO_URL = "https://github.com/<user>/cmapss-rul-colab.git"`. Save this change to GitHub once, so nobody else has to set it.
4. *Runtime → Run all*. The repository, data included, is copied into the session in a few seconds.

**Option B: from Google Drive (handy for the team)**
1. Upload the whole `cmapss-rul-colab` folder to *My Drive* and share it with the team.
2. Double-click `CMAPSS_RUL_project.ipynb` → *Open with Google Colaboratory*.
3. *Runtime → Run all* and allow Drive access when asked.

**Locally:** `pip install -r requirements.txt`, then open the notebook inside this folder.

## Quick or full run
In the configuration cell, set `MODE`:

| MODE | What runs | Time |
|---|---|---|
| `"quick"` (default) | FD001, 1 seed, small grids | ~5 min |
| `"full"` | 4 subsets × 3 seeds, full grids: **the final results** | ~1 h with a GPU (*Runtime → Change runtime type → T4 GPU*) |

## Working as a team
* Colab saves notebooks to the cloud. Agree on **one person editing at a time** (Colab doesn't merge edits).
* To try something, use *File → Save a copy in Drive*, experiment there, and copy the good cells back.
* With GitHub: *File → Save a copy in GitHub* commits your changes. Pull before you start working.
* Clear the outputs before saving to GitHub (*Edit → Clear all outputs*). This keeps the file small and diffs readable.
* The conclusions cell at the end of step 6 is for the team to write.

## Contents
```
CMAPSS_RUL_project.ipynb   the whole project
data/                      NASA C-MAPSS: train_FD00x, test_FD00x, RUL_FD00x, readme.txt,
                           Damage_Propagation_Modeling.pdf (paper describing the simulation)
requirements.txt           only needed outside Colab
```

Data: A. Saxena, K. Goebel, D. Simon, N. Eklund, "Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation", PHM 2008. NASA Prognostics Data Repository.
