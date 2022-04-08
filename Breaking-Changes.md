The changelog is essentially the git commit history, so I won't go into full details. But, anytime a change actually impacts the structure or function of the API (and thus will break frontends), I will document the date, version, and the change here.

### April 7th, 2022 8:05pm EST (v3.0.0.245):
- All datetime formats in the database have been standardized to https://en.wikipedia.org/wiki/ISO_8601 format. The original format was like `2022-04-07 20:05:09.12345`, the new format is `2022-04-07T20:05:09.12345Z`. 
- New datetime fields added after this point will only have 3 decimals of precision for seconds (millisecond precision)
- Removed `AutoFixAllDates` and `AutoFixDates` functions from api.js