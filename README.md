# 💸 Expense Tracker

A web-based expense tracking app built with Python and Flask — log your spending, categorize it, and visualize trends with auto-generated charts.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web_Framework-black?logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-11557C?logo=python&logoColor=white)

---

## ✨ Features

- **Add Expenses** — Log entries with a date, category, and amount
- **Expense Table** — View all recorded expenses in a sortable, paginated table
- **Delete Entries** — Remove any expense by ID
- **Spending by Category** — Bar chart showing total spend per category
- **Spending Over Time** — Line chart tracking monthly expense trends
- **CSV Persistence** — All data is stored locally in a CSV file — no database setup required

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3 | Language |
| Flask | Web server + routing |
| pandas | Data storage and manipulation |
| matplotlib | Chart generation |
| HTML (inline templates) | Frontend UI |
| CSV | Lightweight file-based storage |

---

## 🚀 Setup & Running

### Prerequisites
- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/ThaiBenjamin/expense-tracker.git
cd expense-tracker

pip install flask pandas matplotlib

python app.py
```

Open **http://localhost:5000** in your browser.

> Expenses are saved to `expenses.csv` in the project directory and persist between sessions.

---

## 🧠 What I Built and Why

I built this project to practice building a complete full-stack Python web app without any frameworks beyond Flask. Instead of using a traditional database, I used a CSV file with pandas to manage the data — which forced me to think carefully about data integrity, type coercion, and ID management.

The chart generation was the most interesting part: matplotlib normally renders to a screen window, so I had to configure it for a headless server (`matplotlib.use("Agg")`) and encode charts as base64 strings to embed them directly in HTML responses. It was a good exercise in understanding how data flows through a Flask request lifecycle from storage to rendered UI.
