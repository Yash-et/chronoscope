# ChronoScope: Discover the Day

A responsive Flask web app that explores historical events associated with any calendar date. It retrieves event summaries from Wikipedia's On-this-day feed and discovers related images through Wikimedia Commons.

## Features

- Detects today's date automatically.
- Explore any date using the date picker.
- Shows historical events, births, deaths and holidays.
- Displays up to three related images when the source data provides them.
- Includes source links and image attribution/license metadata where available.
- Responsive editorial-style layout.

## Requirements

- Python 3.10+
- Internet connection

## Run on Windows (PowerShell)

```powershell
cd path\to\chronoscope
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000

You can also double-click `run.bat` to create the virtual environment, install dependencies and launch the app.

## API route

`GET /api/day?date=YYYY-MM-DD`

Example: `http://127.0.0.1:5000/api/day?date=2026-11-08`

## Data and image sourcing

- Historical events: Wikimedia/Wikipedia On-this-day feed.
- Image discovery: Wikimedia Commons MediaWiki API.
- The app prefers article thumbnails included with event records, then searches Commons for additional images.
- Image pages and available author/license metadata are included in the API response. Always retain attribution and verify the specific file's license before reusing images outside this app.

This uses Wikimedia's structured public APIs rather than scraping arbitrary websites' HTML. That is more stable and makes image source/attribution information easier to preserve. Wikimedia's On-this-day feed may change or be retired; keep the data-fetching functions in `app.py` isolated so the source can be replaced later.

## App Images

<img width="1920" height="1080" alt="Screenshot (6962)" src="https://github.com/user-attachments/assets/03e9926b-59e4-466e-8cbf-b029bee9c8be" />
<h3 align="center">Homepage v1.0 </h3>

## Important note about dates

The On-this-day feed is keyed by month and day. Selecting a different year changes the displayed calendar date, but the feed still returns events historically associated with that month/day; it does not reconstruct what happened only in the selected year.

## Updates

Work on hold, will be resumed soon.

Sorry for delay, work on something else is being carried out. @ Dec 4

This week a new project or an older project's update will be out.. @ Dec 5

This week this work's new update will be out.. @ Dec 9

No new work till ECS' latest Repos update...@ Dec 11-13

No new work ...@ Dec 15

ECS probably would be finished today @ Dec 16
