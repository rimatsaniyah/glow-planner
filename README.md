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
The built-in 2027 layer has these parts:
- Lunar (Kongzili) dates, from the browser's Chinese calendar
- Solar terms, calculated from the sun's position
- Indonesian and Chinese observances. Islamic dates are estimates.
- Lucky, Ordinary and Unlucky ratings with favourable and unfavourable activities. These use the traditional Tong Shu "12 Day Officers" method.

**These are not the official Bank Sinarmas entries.** To use the official calendar, open **Backup & data → Import Fengshui JSON** and load a file in this format:
```json
{ "2027-01-05": { "status": "Lucky", "lunar": "十一月廿八", "term": "小寒",
                  "fav": ["Prayer"], "unfav": ["Moving"], "holidays": [] } }
```
Imported entries replace the computed ones. You can also add your own Fengshui note to any date in any year.

## Deploy to GitHub Pages
1. Push `index.html` to a GitHub repository. Keep it at the root of the repo.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set *Source* to **Deploy from a branch**.
4. Pick your branch (for example `main`) and the folder **/ (root)**, then click **Save**.
5. Wait about a minute, then open `https://<your-username>.github.io/<repo-name>/`.

To run it locally, open `index.html` in any modern browser.
