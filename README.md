# Timetable Architect V5.0

A college timetable builder that runs entirely in the browser — no API key, no server, no account. Open `index.html` (or host it on GitHub Pages) and it works.

## Features

- **Import aSc Timetables XML** (teachers, subjects, classes, lessons including assistant teachers)
- **Card deck workflow:** add lesson cards per class, place or move them by hand, block slots
- **Auto-Fill:** an autonomous solver fills every unlocked card, in a background worker with live progress and a Stop button
- **Your data stays in the browser** (local storage), including the rules below

## Rules enforced by Auto-Fill (Constraints tab)

- No class or teacher (or assistant) is double-booked; blocked slots stay empty
- Max periods per teacher per day, and max consecutive periods
- Optional: every teacher with 5+ periods teaches on every day
- Optional: each subject spread evenly over the week (relaxed automatically if impossible)
- Cards you place or move by hand are locked and never moved; everything else is re-planned on each run

If a complete timetable can't be found within the time limit, the best partial result is kept, the remaining cards stay in the deck, and the app says why (e.g. a teacher whose load exceeds the daily limit).

## How the solver works

Most-constrained-subject-first backtracking with forward checking (it stops a branch as soon as any subject can no longer fit), symmetry breaking for identical lesson hours, and short randomised restarts. On a real department file (15 teachers, 27 classes, 234 lessons) it typically finishes in 0.1–5 seconds.
