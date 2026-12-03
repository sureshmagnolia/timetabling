# Timetable Architect V5.1

A college timetable builder that runs entirely in the browser — no API key, no server, no account. Open `index.html` (or host it on GitHub Pages) and it works. It needs an internet connection the first time to load its libraries (Tailwind, React, Babel, Lucide icons — all pinned to fixed versions).

## Features

- **Import aSc Timetables XML** (teachers, subjects, classes, lessons including assistant teachers, and any lessons already placed)
- **Export XML:** a full backup (teachers, classes, subjects, cards, placements, hand-locks, unavailable times and rules) that you can re-import any time
- **Export CSV:** the timetable class by class, for Excel or Google Sheets
- **Card deck workflow:** add lesson cards per class (with an optional assistant teacher), place or move them by hand, block slots
- **Edit anything:** rename teachers, classes and subjects (pencil icon); edit a class's lessons (subject, teacher, assistant, periods per week) on the Workload tab. Deleting a teacher, class or subject asks first and tidies up its cards
- **Teacher availability:** mark the periods each teacher can't teach (Faculty tab → *Set unavailable times*)
- **Auto-Fill:** an autonomous solver fills every unlocked card, in a background worker with live progress. **Stop** keeps the best timetable found so far
- **Live timetable check** (Results tab): lists every clash or rule break, outlines the lessons involved in red, or confirms that every rule is met
- **Safe hand moves:** moving a card into a clash, a blocked slot or a teacher's unavailable time is refused; while moving, valid slots are shown in green and slots that break a limit in amber (you can place there after confirming)
- **Your data stays in the browser** (local storage), including the rules below

## Rules enforced by Auto-Fill (Constraints tab)

- No class or teacher (or assistant) is double-booked; blocked class slots and teachers' unavailable times stay empty
- Max periods per teacher per day, and max consecutive periods
- Optional: every teacher with 5+ periods teaches on every day they are available
- Optional: each subject spread evenly over the week (relaxed automatically if impossible)
- Cards you place or move by hand are locked (📌) and never moved; everything else is re-planned on each run. Auto-Fill won't start while hand-placed cards break a rule.

If a complete timetable can't be found within the time limit, the best partial result is kept (it still obeys every rule), the remaining cards stay in the deck, and the app says why (e.g. a teacher whose load exceeds the daily limit or their available periods).

## How the solver works

Most-constrained-subject-first backtracking with forward checking (it stops a branch as soon as any subject can no longer fit), symmetry breaking for identical lesson hours, and short randomised restarts. The same rule checker that drives the Results-tab check also verifies every timetable in testing. On a real department file (15 teachers, 27 classes, 234 lessons) it typically finishes in 0.1–5 seconds.

## Limits

The week is fixed at 5 days × 5 periods. Rooms/labs and double (back-to-back) periods are not modelled yet.
