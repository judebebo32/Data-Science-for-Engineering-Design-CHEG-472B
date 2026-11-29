# Getting Started with Google Colab

Google Colab runs Python notebooks in your browser on Google's computers. It is free, needs no installation, and has NumPy, pandas, scikit-learn and matplotlib preinstalled.

## Setup (10 minutes)
1. Sign in to a Google account (your Bucknell Google account works).
2. Open the Week 2 notebook: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/01_Getting_Started_with_Python_in_Colab.ipynb)
3. Click **File → Save a copy in Drive**. You now own an editable copy in `My Drive/Colab Notebooks`.
4. Run the first code cell with **Shift + Enter**. If it prints the NumPy and pandas versions, you're ready.

## All course notebooks
| Week | Notebook |
|---|---|
| 2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/01_Getting_Started_with_Python_in_Colab.ipynb) Getting Started with Python in Colab |
| 3 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/02_NumPy_and_Pandas_with_Real_Engineering_Data.ipynb) NumPy and Pandas with Real Engineering Data |
| 4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/03_Statistics_and_Uncertainty_for_Engineers.ipynb) Statistics and Uncertainty for Engineers |
| 5 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/04_Messy_Engineering_Data_Challenge.ipynb) Messy Engineering Data Challenge |

## Loading course data
Every dataset loads straight from GitHub, so there's nothing to upload:
```python
import pandas as pd
DATA = "https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/"
df = pd.read_csv(DATA + "concrete_strength.csv")
```
To use your **own** file, either upload it from the folder icon on the left (it disappears when the session ends), or mount Drive:
```python
from google.colab import drive
drive.mount("/content/drive")
df = pd.read_csv("/content/drive/MyDrive/my_data.csv")
```

## Troubleshooting
| Problem | Fix |
|---|---|
| `NameError: name 'pd' is not defined` | Run the import cell first, or use **Runtime → Run all** |
| Variables behave strangely | **Runtime → Restart session**, then run from the top |
| `ModuleNotFoundError` | `!pip install packagename` in a cell |
| The session disconnected | Colab sessions time out when idle; just re-run the cells |
| My file disappeared | Uploaded files are temporary; use Google Drive |

## Prefer working on your own laptop?
Install [Anaconda](https://www.anaconda.com/download) (Python + Jupyter + the libraries) and [VS Code](https://code.visualstudio.com/). The course notebooks run unchanged.
