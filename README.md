# BillGuard

Hospital bill checker, recovery tracker, medicine reminders and a fun corner for patients.

## Problem
Private hospital bills are often inflated and patients cannot easily check them.
BillGuard checks each bill line against built-in reference prices, flags overcharges
and duplicates, and shows official helplines (National Consumer Helpline 1915).

## Run with one command
```
docker compose up --build
```
Then open http://localhost:8080

No secret keys or environment variables are needed.

## Features
- Bill line checker with built-in medicine and test reference prices
- Voice input for bill lines and prescriptions
- Bill photo scan (works when opened inside Claude)
- Recovery log with pain trend and warnings
- Medicine reminders with phone calendar export
- Helpline pop-up when an overcharge is found

## Note
Reference prices are indicative, not official. A flag means "ask for an explanation".
This is not medical or legal advice.
