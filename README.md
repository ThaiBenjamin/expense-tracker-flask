# Expense Tracker

A small Flask app for logging what you spend, categorizing it, and seeing where it goes.
Log an expense with a date, category, and amount, and it lands in a running table alongside
two charts — spend per category as bars, spend per month as a line — regenerated from the
data on every load.

## Running it

You'll need Python 3.8+.

```bash
git clone https://github.com/ThaiBenjamin/expense-tracker.git
cd expense-tracker
pip install flask pandas matplotlib
python app.py
```

Open http://localhost:5000.

Expenses are written to `expenses.csv` in the project directory and persist between
sessions.

## What it does

Add entries with a date, category, and amount. View everything in a table, delete any row
by ID, and see two charts rebuilt from the current data: total spend per category, and
spend per month over time.

## How it's put together

| Piece | Doing what |
|---|---|
| Flask | Routing and rendering |
| pandas | Grouping the data behind both charts |
| matplotlib | Drawing them |
| CSV | Storage |
| Inline HTML templates | The UI |

Storage is a plain CSV file rather than a database, which is the deliberate trade here. The
whole app runs from a clone and a `pip install` with nothing to provision, and the data
stays readable in any spreadsheet. The cost is that there's no schema enforcing anything, so
type coercion and ID management are on me.

## What I took from it

I wanted to build a complete web app in Python without reaching for anything beyond Flask.
Using a CSV with pandas instead of a real database forced me to think about data integrity
and ID assignment in a way an ORM would have handled quietly.

The charts were the most interesting part. Matplotlib normally renders to a screen window,
so getting it working meant configuring it for a headless server with `matplotlib.use("Agg")`
and encoding each chart as a base64 string to embed directly in the HTML response. Working
that out was a good way to understand how data actually flows through a Flask request, from
storage to rendered page.
