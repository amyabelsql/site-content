# site-content

This is where I keep my blog site content. Right now that is the speaking list on the [About page](https://amyabelsql.com/about/#speaking) of [AmyAbelSQL.com](https://amyabelsql.com).

The About page reads `talks.json` from here every time someone opens it, so a change in this file shows up on the site within about five minutes. I never have to edit WordPress to add a talk, a deck, or a demo repo.

## Add a talk

Open `talks.json`, click the pencil icon, and paste this block on the line right after the first `[`:

```json
  {
    "event": "Event name 2027",
    "url": "https://event-website.com/",
    "start": "2027-05-01",
    "end": "2027-05-01",
    "location": "City, State, Country",
    "sessions": [
      {
        "title": "Session title",
        "slides": "https://docs.google.com/presentation/d/...",
        "repo": "https://github.com/amyabelsql/..."
      }
    ]
  },
```

Dates are year-month-day, and a one-day event uses the same date for `start` and `end`. The order of events in the file does not matter because the page sorts them and moves each one from Upcoming to Past the day after it ends.

`slides`, `repo`, and a session `url` are optional, so leave out any you don't have yet. JSON is picky about commas. Every line inside a `{ }` needs a comma after it except the last one, and the same goes for the blocks in a list. A missing or extra comma is almost always why the page says "Talks could not load right now."
