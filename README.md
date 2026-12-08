[README.md](https://github.com/user-attachments/files/36066737/README.md)
# My Movie Tracker

A personal web app for tracking movies seen in theaters and AMC A-List savings.

Open the live site, then add a free TMDB API key in Settings to enable runtime/poster
autofill and Letterboxd import. All data is stored locally in your browser, no account needed.

## Tabs

- **Home:** A-List savings, ticket value vs fees, cost per movie and per hour, this week's
  included movies, and insights. The arrows at the top step through months.
- **Movies:** every movie logged, with format, theater, A-List and Unseen Screening badges.
  Filter by theater, A-List, unseen or format.
- **Stats:** filter by All time, Year or Month. Shows movies watched (theater vs home), hours,
  average rating, A-List ticket value, average runtime, a chart by year, month or weekday,
  formats, theaters, studios, ratings, top rated, longest and shortest, and A24 films watched
  in that period.
- **A24:** all 212 A24 films (films only, no TV), with overall progress, a chart by release
  year, and All / To watch / Seen filters.
  - Ticking a film gives it today's watch date. Tap the date to change it.
  - "No date" keeps a film marked as seen without a date, so it counts toward the overall
    total but not toward any period on the Stats page.
  - A24 films logged in Movies are ticked automatically, dated from when they were logged.
- **Watchlist** and **Theaters:** movies to catch and your regular theaters (star favorites).
- **Settings** (top left button): A-List fee and start date, average ticket price, weekly
  limit, TMDB key, Letterboxd import, and backup export/import.

## Data

Everything is saved in the browser (`localStorage`, key `movieTracker_v2`), including A24
ticks (`a24`) and A24 watch dates (`a24Dates`). Use Settings > Export backup to keep a copy;
the backup includes the A24 data. The A24 film list itself is built into `index.html` from
A24_Films_and_Shows_Seen_Tracker.xlsx.

## Design

Dark theme: background #0A0A0D, cards #15151A, one amber accent #F5B547.
Fonts: Bricolage Grotesque (headings) and Inter (body), from Google Fonts. Line icons, no emoji.
