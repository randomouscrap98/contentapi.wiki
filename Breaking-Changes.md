The changelog is essentially the git commit history, so I won't go into full details. But, anytime a change actually impacts the structure or function of the API (and thus will break frontends), I will document the date, version, and the change here.

### April 8th, 2022 2:32pm EST (v3.0.0.251):
- User format changed: added `createUserId` and `usersInGroup` fields. You can mostly ignore these, unless you're working with groups
- User writability changed: can no longer set `groups` on user.

Note that the 'groups' field is not going away and most likely never will, but the 'usersInGroup' may be a temporary field just for now. I changed how groups work fundamentally, and so this is kind of a transition period for groups. However, it does NOT impact users, so you do not need to worry about 'usersInGroups', just ignore the field, UNLESS you have an endpoint in your frontend that manages groups.

### April 7th, 2022 8:05pm EST (v3.0.0.245):
- All datetime formats in the database have been standardized to https://en.wikipedia.org/wiki/ISO_8601 format. The original format was like `2022-04-07 20:05:09.12345`, the new format is `2022-04-07T20:05:09.12345Z`. 
- New datetime fields added after this point will only have 3 decimals of precision for seconds (millisecond precision)
- Removed `AutoFixAllDates` and `AutoFixDates` functions from api.js