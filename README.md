# AKTU Exam Planner

A study planner for AKTU B.Tech CSE, 5th semester.

**Made by:** Kartik Tyagi

## Features

- Live countdown to the next paper
- Today's target, or the next one coming up
- Date-wise time table from 25 Dec 2026 to 19 Jan 2027
- A day's tick box unlocks only on its date; past days stay open
- Unit-wise syllabus checklist with progress bars for each subject
- Black theme
- Responsive layout for phone, tablet and laptop

## Exam dates

All papers are from 9:30 AM to 12:30 PM.

| Date | Subject | Code |
|---|---|---|
| 6 Jan 2027 | COI | BNC501 |
| 8 Jan 2027 | DBMS | BCS501 |
| 11 Jan 2027 | MLT | BCS055 |
| 13 Jan 2027 | WT | BCS502 |
| 16 Jan 2027 | DAA | BCS503 |
| 19 Jan 2027 | DA | BCS052 |

## How to run

Open `AKTU_Exam_Planner.html` in any modern browser. No installation or server is needed.

## How to use

The menu has three tabs:

- **Aaj:** countdown, target and subject progress
- **Time table:** the full day-wise plan
- **Syllabus:** tap a subject, then tick the units you have finished

Subject progress counts the syllabus ticks, not the day-wise ticks.

## Built with

HTML, CSS and JavaScript in a single file. Fonts load from Google Fonts; without internet, the system font is used.

## Good to know

- Ticks are saved in the browser (`localStorage`). They do not sync between devices, and clearing browser data removes them.
- The date lock follows the device's date.

## How to edit

Inside the `<script>` tag:

- `P` holds the time table (date, target, and `1` for a paper day)
- `S` holds the subjects and their units
