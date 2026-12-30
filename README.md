# Public and school holidays as open data

Public holidays, school holidays and working days for 37 countries and their regions, 2025 to 2028, as plain CSV files. Each country was checked against its law or its ministries, and every date carries the day of that check.

| File | One row is | Rows |
|---|---|---|
| [`public-holidays.csv`](data/public-holidays.csv) | a holiday: date, weekday, local and English name, regions | 2,320 |
| [`school-holidays.csv`](data/school-holidays.csv) | a school break of a region: first and last day | 1,413 |
| [`working-days.csv`](data/working-days.csv) | a month of a region: weekdays, holidays on them, working days | 7,488 |
| [`regions.csv`](data/regions.csv) | a region code with its names | 129 |
| [`holiday-law-changes.csv`](data/holiday-law-changes.csv) | a change in holiday law, with date and source | 17 |

## Use it

Python:

```python
import pandas as pd

days = pd.read_csv("data/public-holidays.csv")
days[(days.country_code == "PL") & (days.year == 2027)][["date", "name", "name_en"]]
```

Command line:

```sh
curl -s https://dayoffpilot.com/data/public-holidays.csv | grep "^DE,.*,2027,"
```

JavaScript, without downloading anything at run time: [`npm install public-and-school-holidays`](https://www.npmjs.com/package/public-and-school-holidays).

## Good to know

- **Regions:** `nationwide` is true when everybody in the country has the day. Otherwise `regions` lists the codes that have it; `regions.csv` gives their names.
- **Weekends:** a holiday on a Saturday or Sunday is in the list on its own date. Where the law gives another day instead, that day has its own row.
- **School holidays** come from the ministries' own calendars. A year that is missing has not been published yet; we do not guess.
- **Working days** follow the usual working week of the place, so Friday and Saturday are the weekend where that is the custom.

## Where the dates come from

Public holidays build on the open-source project [date-holidays](https://github.com/commenthol/date-holidays), corrected and completed from each country's law. The sources are named on the country pages of [Day Off Pilot](https://dayoffpilot.com). Changes in the law, each with its source, are in `data/holiday-law-changes.csv` and at [dayoffpilot.com/holiday-law-changes](https://dayoffpilot.com/holiday-law-changes/).

## A wrong date?

Please open an issue with the country, the date and, if you have it, a link to the law or the official calendar. The files here are generated, so a correction goes into the source first and then appears in all of them.

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Credit Day Off Pilot with a link to https://dayoffpilot.com, and share changed versions under the same licence.
