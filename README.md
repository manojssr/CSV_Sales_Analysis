# CSV Sales Analysis

This project contains a Jupyter notebook that analyzes sales data from a CSV file.

## Structure

- `data/sales_data.csv` – the raw sales dataset
- `notebooks/Sales_Analysis.ipynb` – analysis notebook with pandas and visualization
- `charts/` – directory for generated chart images (optional)

## Setup

1. Create a Python virtual environment in the workspace:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install pandas matplotlib seaborn ipykernel
   ```
3. Register the environment as a Jupyter kernel:
   ```powershell
   python -m ipykernel install --user --name csv_sales_analysis_env --display-name "Python (csv_sales_analysis_env)"
   ```

## Usage

- Open `notebooks/Sales_Analysis.ipynb` in Jupyter or VS Code.
- Select the `Python (csv_sales_analysis_env)` kernel.
- Run cells to load the CSV and view summary statistics and visuals.

## Data Insights

The notebook includes simple grouping and plotting commands that:

- Summarize total sales by **Region** and **Product** (if columns exist).
- Display bar charts of sales totals.

Modify the notebook further to explore time-based trends, filtering, or additional metrics.

## Tips

- Save figures by adding `plt.savefig('charts/filename.png')` after plotting.
- If you extend the analysis, document steps in new notebook cells for reproducibility.

Happy analyzing!