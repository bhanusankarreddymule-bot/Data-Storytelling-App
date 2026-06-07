# ▶️ Instructions to Run the Project

## Prerequisites

Make sure you have **Python 3.7 or higher** installed.  
Check with:
```bash
python --version
```

---

## Step 1 — Clone or Download the Project

Download or copy the project files into a folder on your machine.

---

## Step 2 — Install Dependencies

Open a terminal in the project folder and run:

```bash
pip install pandas plotly
```

> If you are using a virtual environment (recommended):
> ```bash
> python -m venv venv
> source venv/bin/activate        # On Windows: venv\Scripts\activate
> pip install pandas plotly
> ```

---

## Step 3 — Run the Script

```bash
python data_storytelling_app.py
```

---

## Step 4 — What to Expect

**In the terminal**, you will see:

```
=== Dataset Shape ===
(144, 3)

=== First 5 Rows ===
   year month  passengers
0  1949   Jan         112
...

=== Missing Values ===
year          0
month         0
passengers    0

=== Insights ===
1. The highest passenger traffic was observed in Jul (148 passengers).
2. The lowest passenger traffic was observed in Nov (104 passengers).

Conclusion: Passenger traffic in 1949 showed a strong seasonal pattern...
```

**In your browser**, an interactive Plotly chart will open showing monthly passenger counts for 1949.

---

## Step 5 — (Optional) Run in Jupyter Notebook

If you prefer to run cell-by-cell:

```bash
pip install jupyter
jupyter notebook
```

Then open the original `.ipynb` file in the Jupyter interface.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `ModuleNotFoundError: No module named 'plotly'` | Run `pip install plotly` |
| Chart doesn't open in browser | Try `fig.write_html("output.html")` and open manually |
| No internet access for dataset | Download the CSV from the dataset link and use `pd.read_csv("flights.csv")` instead |
