# Daily Habit Tracker

A simple command-line habit tracker built with Python. Add habits, check them off daily, and track your current streaks—no external libraries required.

## Features

- Add and remove habits
- Mark habits as completed for the day
- View daily completion status and current streaks
- Automatically saves progress to `data/habits.json`

## Requirements

- Python 3.8 or higher

## Usage

Run commands from the root of the repository:

```bash
# Add a new habit
python src/tracker.py add "Read 10 pages"

# Mark a habit as done for today
python src/tracker.py done "Read 10 pages"

# List all habits and today's progress
python src/tracker.py list

# Delete a habit
python src/tracker.py remove "Read 10 pages"
