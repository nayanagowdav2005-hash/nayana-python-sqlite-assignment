# PyData Toolkit

Python toolkit that fetches data from REST APIs, stores it in SQLite, and visualizes it. Includes a CLI, CSV import, a bar chart of student scores, and offline pytest tests.

## Features

| # | Script | What it does |
|---|--------|--------------|
| 1 | `books_api_to_sqlite.py` | Fetches books (title, author, publication year) from the Open Library API, stores them in a SQLite `books` table, and prints them |
| 2 | `student_scores_chart.py` | Fetches student test scores from an API, calculates the average, and saves a bar chart |
| 3 | `csv_to_sqlite.py` | Reads user data (name, email) from a CSV file and inserts it into a SQLite `users` table |
| 4 | `main.py` | One command-line interface that runs all of the above |

## Project Structure

```
.
├── books_api_to_sqlite.py
├── student_scores_chart.py
├── csv_to_sqlite.py
├── main.py              # unified CLI
├── tests/test_core.py
├── users.csv            # sample input for the CSV import
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.8+
- Libraries: `requests`, `matplotlib`, `pytest` (SQLite and `csv` are built into Python)

## Setup

```bash
git clone https://github.com/<your-username>/pydata-toolkit.git
cd pydata-toolkit

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

## Usage

### 1. Books: API to SQLite

```bash
python books_api_to_sqlite.py
```

Creates `books.db` with a `books` table (`id`, `title`, `author`, `year`). Duplicate title and author pairs are ignored, so the script is safe to run repeatedly.

Example output:

```
ID  Title                                   Author                        Year
--------------------------------------------------------------------------------
1   Fluent Python                           Luciano Ramalho               2015
2   Automate the Boring Stuff               Al Sweigart                   2015
```

### 2. Student scores: average and bar chart

```bash
python student_scores_chart.py
```

Prints the average score and saves `scores_chart.png`.

Set `API_URL` at the top of the script to your own endpoint. The API should return JSON like:

```json
[{"name": "Asha", "score": 85}, {"name": "Ravi", "score": 72}]
```

### 3. CSV to SQLite

```bash
python csv_to_sqlite.py
```

Reads `users.csv` and inserts rows into `users.db`.

CSV format:

```csv
name,email
Asha Rao,asha@example.com
Ravi Kumar,ravi@example.com
```

Rows with a blank name or an invalid email are skipped, and duplicate emails are ignored.

## One CLI for Everything

```bash
python main.py books                   # fetch books and store them
python main.py scores                  # average and chart
python main.py import-users users.csv  # CSV to SQLite
python main.py stats                   # row counts for each database
```

## Run the Tests

```bash
pytest
```

Tests mock the API, so they run offline.

