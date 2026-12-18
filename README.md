# Cantilever — Python Mini Projects ✦

> Two internship-era desktop/command-line applications that practice core software engineering: data persistence, validation, modular functions and user-facing workflows.

**Python · Tkinter · SQLite · CSV · File I/O**

## Projects

| Application | Features | Storage |
|---|---|---|
| [Contact Book](contact%20book.py) | Add, search, list and delete contacts; validate phone input; prevent duplicate names | Local text file |
| [Expense Tracker](expense_tracker.py) | Add and delete expenses, filter by month, category summaries, CSV export, light/dark theme | SQLite database |

The contact book is a command-line program. The expense tracker has a Tkinter graphical interface.

## Getting started

Use Python 3.10+ (the contact book uses structural pattern matching). Tkinter must be available with your Python installation. No external Python packages are required by the included scripts.

```bash
git clone https://github.com/aarohi214/Canteliver.git
cd Canteliver
python "contact book.py"
python expense_tracker.py
```

The applications create local storage files during use; do not commit contact records, personal expense data or database exports.

## Skills demonstrated

- Input validation, string normalization and class-based organization.
- File persistence and SQLite queries for local data.
- Event-driven desktop programming with Tkinter.
- CSV export, basic filtering and data presentation.
- Handling duplicate records, user actions and deletion confirmation.

## Next steps

Add automated tests for validation and persistence, improve date/amount validation and separate the expense tracker data layer from the UI.

**Author:** Aarohi Patel · [GitHub](https://github.com/aarohi214)
