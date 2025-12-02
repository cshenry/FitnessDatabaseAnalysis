# FitnessDatabaseAnalysis

A Python and Jupyter notebook project for analyzing fitness data from databases.

## Project Structure

```
FitnessDatabaseAnalysis/
├── notebooks/          # Jupyter notebooks for analysis
│   └── analysis.ipynb  # Main analysis notebook
├── src/                # Python source code
├── data/               # Data files (databases, CSVs)
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Setup

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On macOS/Linux
   # or
   venv\Scripts\activate     # On Windows
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter:
   ```bash
   jupyter lab
   ```

## Usage

1. Place your fitness database in the `data/` directory
2. Open `notebooks/analysis.ipynb`
3. Configure the database connection path
4. Run the analysis cells

## Dependencies

- pandas: Data manipulation and analysis
- numpy: Numerical computing
- matplotlib & seaborn: Static visualizations
- plotly: Interactive visualizations
- sqlalchemy: Database connectivity
- jupyter: Notebook environment
