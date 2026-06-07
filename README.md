# ✈️ Data Storytelling App

A beginner-friendly data storytelling project that explores **airline passenger trends** using the classic Seaborn Flights dataset. The project performs exploratory data analysis (EDA), creates an interactive line chart with Plotly, and extracts key insights automatically.

---

## 📁 Project Structure

```
data_storytelling_project/
├── data_storytelling_app.py   # Main source code
├── README.md                  # Project documentation (this file)
├── dataset_info.md            # Dataset details and link
├── instructions.md            # How to run the project
└── screenshots/               # Sample output screenshots
    └── (see screenshots/ folder)
```

---

## 📊 Dataset

- **Name:** Seaborn Flights Dataset
- **Source:** [seaborn-data on GitHub](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/flights.csv)
- **Description:** Monthly airline passenger counts from 1949 to 1960.
- **Columns:** `year`, `month`, `passengers`
- **Rows:** 144

---

## 🔍 What the App Does

1. **Loads** the flights dataset directly from the URL
2. **Explores** the data: shape, head, info, describe, null checks
3. **Visualizes** 1949 passenger counts using an interactive Plotly line chart
4. **Generates insights** — highest/lowest traffic months
5. **Prints a conclusion** summarizing seasonal travel trends

---

## 🛠️ Requirements

- Python 3.7+
- `pandas`
- `plotly`

Install dependencies:

```bash
pip install pandas plotly
```

---

## ▶️ How to Run

```bash
python data_storytelling_app.py
```

See `instructions.md` for detailed step-by-step guidance.
