# ATHAR Charity: MIS & Data Cleaning Project

An end-to-end data cleaning and management project for a **simulated** charity association in Gaza (Khan Younis, Rafah, Deir al-Balah). Built entirely on a phone using Google Sheets. All data is fictional and created for learning.

## The problem
A charity tracks beneficiaries, volunteers, donors and distributions in four separate tables, with inconsistent and duplicated records. This makes it hard to prioritize families and to assign volunteers fairly.

## Data (1,470 records)
- Beneficiaries: 400
- Volunteers: 120
- Donors: 150
- Distributions: 800

## What I did
- Cleaned names (extra spaces, spelling normalization) and split full names into first and family name.
- Standardized status values from 3 categories to 2.
- Detected duplicate phones and names and flagged them for review instead of deleting blindly.
- Flagged illogical income cases and validated IDs across tables (orphan IDs in distributions).
- Built a rule-based priority score (High / Medium / Low).
- Built a KPI dashboard with live COUNTIF / SUMIF formulas.
- Documented every step in a cleaning log.

## Key findings
- 6 of 92 active volunteers carried 100% of the cases in the first assignment.
- After redesigning the assignment (priority first, max 5 cases per volunteer, skill tiers), 243 active beneficiaries were spread across 56 volunteers.
- Priority: 41 High, 122 Medium, 237 Low.
- 10 distribution records referenced IDs that do not exist (6 beneficiaries, 4 volunteers).

## Tools
Google Sheets, TRIM, COUNTIF / COUNTIFS, IF, LEFT / MID / FIND, conditional formatting.

## Files
- `ATHAR_Project_Final.xlsx`: all sheets (Summary, Dashboard, Cleaning_Log, clean tables, raw tables, Assignment)

## Note
All names, phone numbers and figures are fictional.
