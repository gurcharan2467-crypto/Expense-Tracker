# Week 4 Mini Project: Expense Tracker

A menu-based Python app that records expenses and saves them to a CSV file, built for the Yuva Intern Python internship.

## Features

- Add an expense with a date, category and amount
- View all expenses, sorted by date
- See the total spent per category
- Get a monthly summary: total spent, highest category and average per day
- Keep data between runs in `expenses.csv`
- Reject invalid dates and amounts

## How to run

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File → Upload notebook** and select `Week4_Expense_Tracker.ipynb`.
3. Run the cell and allow access to Google Drive.
4. Pick an option from the menu. Enter `5` to exit.

In Colab, the data is saved as `expenses.csv` in your Google Drive. Outside Colab, it is saved in the current folder.

## Sample data

If no saved file exists, the app creates one with 15 sample expenses for December 2026.

| Summary for 2026-12 | Result |
|---|---|
| Total spent | 5139.00 |
| Highest category | Shopping (1850.00) |
| Average per day | 165.77 (over 31 days) |

## Concepts used

Functions, lists, dictionaries, loops, input checking, exception handling and the `csv` module.

## Future improvements

- Edit and delete expenses
- Monthly budget warnings
- Charts of spending by category

## Author

Gurcharan Singh
