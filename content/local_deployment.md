# Local Deployment Guide — UCLA-MLM User Interface

> **Note:** This model is set up to run primarily in Google Colab. Running it locally may require troubleshooting and adjustments depending on your local system.

This guide explains how to run `UCLA_MLM_User_Interface.ipynb` on your local machine instead of Google Colab.

## Prerequisites

- Python 3.9 or later
- Git (to clone the repository)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/CAWaterBoardDataCenter/Mono_Lake_Model.git
cd Mono_Lake_Model
```

### 2. Create and activate a virtual environment

**Windows:**
```powershell
python -m venv venv_mlm
.\venv_mlm\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv_mlm
source venv_mlm/bin/activate
```

### 3. Install dependencies

```bash
pip install -r local_requirements.txt
```

### 4. Extract the model data

The climate model input data is bundled in `data.tar`. Extract it before running the notebook:

```bash
tar -xf data.tar
```

This creates the `For_Running_Model/` directory containing GCM data and ERA5 historical data.

### 5. Launch Jupyter

```bash
jupyter notebook
```

Then open **UCLA_MLM_User_Interface.ipynb** in your browser.

## Running the Notebook Locally

The first code cell in the notebook is designed for Google Colab — it uses `gdown` to download files from Google Drive. **When running locally, you can skip or comment out the `gdown` download lines** because all required files are already present in the repository:

- `Mono_Lake_Interface_lib_v4.py`
- `Mono_Lake_Area_Storage_Elev.txt`
- `details_for_model.csv`
- `data.tar` (extract with `tar -xf data.tar`)
- `images/` directory

The rest of the cell (library imports, file path setup, data loading) should run as-is.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Ensure the virtual environment is activated and dependencies are installed via `pip install -r local_requirements.txt` |
| `FileNotFoundError: For_Running_Model/` | Run `tar -xf data.tar` to extract the model data |
| Widgets not rendering | Run `jupyter nbextension enable --py widgetsnbextension` |
| Plots not displaying | Ensure `matplotlib` and `seaborn` are installed; try restarting the Jupyter kernel |

## Google Colab Deployment

To use this notebook on Colab, open `UCLA_MLM_User_Interface.ipynb` directly in Google Colab. The first cell will automatically download all required data files from Google Drive.
