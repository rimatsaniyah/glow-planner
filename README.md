# Glow ✦

Glow is a warm, doodle-styled dashboard for your life, wellness and productivity. It works across years: switch between 2027, 2028 and any later year, and each year keeps its own data. Everything is in one static `index.html` (HTML, CSS and vanilla JS). There's no build step and no backend.

## What's inside
- **Home:** a self-reminder quotes card (shuffle, pin, add your own), an animated encouraging cat, a live clock with a greeting, and your vision mindmap with its moodboard. It also shows today's to-dos, today's habits, the day's almanac, upcoming events, your Wheel of Life and your 12 Week Year score.
- **Plan:** Daily, Weekly, Monthly and Year views all read one task list, keyed by `scheduledDate`. When you carry a task over, it moves to the new date. It keeps `carriedFromDate` and `carryOverCount`, so a "Carried from …" badge follows it into every view.
- **Habits:** a 30-day Glow Up tracker. On a phone you get day cards; on a wider screen you get a matrix with a sticky Day column. There's also a weekly check-in, goals, notes to self, and Tiny Habits with streaks.
- **Journal:** mood, one thing you're grateful for, and notes, with past entries. A prompt card game sends a prompt straight into the journal.
- **More:**
  - Inbox (GTD) and the Eisenhower Matrix
  - Wheel of Life (radar chart) and Start With Why
  - 12 Week Year
  - Vision and Moodboard
  - Countdowns, Birthdays and Bucket List
  - Hobby Spin Wheel with Book, Movie and custom lists
  - Profile, Years, and Backup (Export/Import JSON, sample data, reset)

## Data
Data is saved in `localStorage`:
- `glow_profile`: your profile
- `glow_settings`: settings and the list of years
- `glow_global`: things shared by every year (reminders, birthdays, hobby lists)
- `glow_data_[YEAR]`: everything that belongs to one year

Use **Export JSON** often. Browser storage belongs to one browser on one device.

## Fengshui layer
The **Bank Sinarmas Fengshui Calendar 2027** is built in for all 365 days. It was transcribed from the printed calendar and includes:
- each day's rating, using the bank's colours (red = Lucky Day, green = Ordinary Day, black = Unlucky Day)
- the lunar date, solar term or festival shown on each day, all in English
- favourable and unfavourable activities
- the holidays listed in the calendar's footnotes

Every lunar date in the transcription matches the lunar calendar Glow calculates for 2027, and all 24 solar terms match too.

Other years (2028 and later) still show lunar dates, solar terms and observances that Glow works out itself, but they have no built-in ratings. You can add your own Fengshui note to any date, or import day entries from **Backup & data → Import Fengshui JSON**:
```json
{ "2028-01-05": { "status": "Lucky", "fav": ["Prayer"], "unfav": ["Moving"], "holidays": [] } }
```

## Deploy to GitHub Pages
1. Push `index.html` to a GitHub repository. Keep it at the root of the repo.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set *Source* to **Deploy from a branch**.
4. Pick your branch (for example `main`) and the folder **/ (root)**, then click **Save**.
5. Wait about a minute, then open `https://<your-username>.github.io/<repo-name>/`.

To run it locally, open `index.html` in any modern browser.
