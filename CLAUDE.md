# body_data

Weekly body measurements live in `data/measurements.csv`; the dashboard (Vite + React, deployed to GitHub Pages on push to `main`) reads it.

## Adding a week's measurements

Every new row must have all 8 measurements before it is written, committed or pushed:

| CSV column | User may call it |
|---|---|
| Weight (lb) | weight |
| Waist at navel (in) | waist |
| Shoulders (in) | shoulders |
| Right arm (in) | biceps, arm |
| Right forearm (in) | forearm |
| Right quad (in) | quad |
| Right calf (in) | calf |
| Glutes (in) | glutes |

- If any value is missing, ask for it first. Do not save a row with blanks, even when told to push.
- Date is today's date (`YYYY-MM-DD`); one row per date, appended in date order.
- Write values with at least one decimal place (`191.0`, `15.75`), matching existing rows.
- After saving, report the change from the previous week (and weight/waist since the first entry).
- Commit as `Add YYYY-MM-DD measurements` and push to `main` when asked.
