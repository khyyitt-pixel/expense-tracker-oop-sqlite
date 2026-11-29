# Personal Expense Tracker

A command-line app built with Python OOP and SQLite. It lets you record your daily spending and see where your money goes.

## Features
- Add, view, search by category, update and delete expenses
- Summary report: total spent and a breakdown by category
- All data is stored in a local SQLite file (`expenses.db`), created automatically on first run

## How it is built
| Class | Role |
|-------|------|
| `DatabaseManager` | Opens the SQLite connection, creates the table (`CREATE TABLE IF NOT EXISTS`) and runs every query with parameters (`?`) |
| `Expense` | Represents one expense: title, amount, category, date |
| `ExpenseTracker` | The logic: add, view, search, update, delete and the summary report |
| `run_cli()` | The text menu (options 1-7) that connects user input to `ExpenseTracker` |

## How to run
1. Install Python 3 (`sqlite3` is built in, nothing else to install).
2. Open `expense_tracker.ipynb` in VS Code or Jupyter.
3. Run all cells in order. The last cell starts the menu.
4. Type a number from 1 to 7 in the input box.

## Example session
```
=== Personal Expense Tracker ===
1. Add Expense
...
Select an option (1-7): 1
Title (e.g., Coffee, Books): Coffee
Amount: 35
Category (e.g., Food, Study, Transport): Food
Date (YYYY-MM-DD) [Leave blank for today]:
Expense added successfully.

Select an option (1-7): 2
--- All Expenses ---
[1] 2026-11-29 | Coffee (Food) - 35.00 EGP
```

## Menu options
1. Add Expense
2. View All Expenses
3. Search by Category
4. Update Expense
5. Delete Expense
6. View Summary Report
7. Exit

## Author
Anwar Zakaria
