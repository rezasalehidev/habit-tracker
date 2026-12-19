# Habit Tracker

A mobile-first **habit tracker and streak dashboard** written in [Salam](https://salamlang.ir), using Salam's reactive Page Layout DSL and the built-in `shadcn` design system. The app compiles to a static single-page web app.

Check habits off for each day of the week, watch your streaks grow, and see how consistent you've been in a separate insights view.

## Highlights

- **Weekly check-ins (Sat–Fri):** Toggle any habit for any day with the day switcher. Each day shows a live completion progress bar.
- **Compact bitmask storage:** A habit's whole week is stored in a single integer (`days_mask`, 7 bits). Toggling is one XOR and a streak is a few bit tests, so there are no per-day records.
- **Streak calculation:** Streaks count consecutive completed days backwards from the selected day. The best streak across all habits is shown on the insights page.
- **Habit composer with validation:** Create habits with a name, a category (`Health`, `Code`, `Learning`, `Mindfulness`) and a goal. Names under 2 characters are rejected with an inline error, and an empty goal defaults to "Daily check-in".
- **Category filtering:** Narrow the main list to one category.
- **Insights page (`/insights`):** Weekly consistency percentage, best streak and per-category counts.
- **Light / dark theme:** A theme toggle lives in the header.
- **Client-side routing:** History-mode SPA with a custom 404 page.

## How the bitmask works

Each day of the week is one bit, with Saturday as bit 0 and Friday as bit 6:

| Day | Sat | Sun | Mon | Tue | Wed | Thu | Fri |
|-----|-----|-----|-----|-----|-----|-----|-----|
| Bit | 0   | 1   | 2   | 3   | 4   | 5   | 6   |

```
IsDayDone(mask, day) = (mask & (1 << day)) != 0
Toggle(mask, day)    = mask ^ (1 << day)
```

A mask of `127` (`0b1111111`) means every day is done. `CalcStreak` walks backwards from a day and stops at the first unchecked bit.

## Project structure

```
main.salam                  App shell: header + router outlet
salam.toml                  Package config (SPA, history router, shadcn design)
stores/
  habits.salam              State, Habit model, bitmask/streak logic, filtering, metrics
components/
  app_header.salam          Title, navigation, theme toggle
  day_switcher.salam        Day-of-week selector with progress bar
  habit_composer.salam      "Add habit" form with validation
  habit_card.salam          A single habit with its weekly check-ins
  category_filter.salam     Category filter chips
  insights_panel.salam      Consistency, streak and category stats
pages/
  index.salam               Daily tracker (route: /)
  insights.salam            Weekly insights (route: /insights)
  _404.salam                Not-found page
tests/
  habits_test.salam         Unit tests for the store logic
```

## Getting started

You need the [Salam](https://salamlang.ir) toolchain (`>= 0.7.6`).

```bash
# Run the unit tests
salam test

# Start a local dev server
salam serve

# Build the static web bundle (index.html / index.css / index.js)
salam build --platform=web
```

## Testing

`tests/habits_test.salam` covers the store logic:

- Seeding the sample habits and adding a new one
- Rejecting habit names that are too short
- Toggling days and recalculating streaks (including a broken streak)
- Daily completion percentages, category counts and filtering, and deleting a habit

## Deployment

`salam build --platform=web` produces a static bundle. Because the router uses history mode, the server must send every unknown path to `index.html`. The build writes an Apache `.htaccess` that does this. For other servers (nginx, Netlify, Vercel and so on), add the equivalent SPA fallback rule.

The generated `index.html`, `index.css`, `index.js` and `.htaccess` are build outputs and are git-ignored. Run the build to regenerate them.

## Tech

- **Language:** Salam
- **UI:** Salam Page Layout DSL, `shadcn` design system
- **Target:** Web (static SPA)
