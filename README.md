# Let It Ride — in-profit and 33%+ trainers

**App:** https://jobsaboba.github.io/let-it-ride/

Today's card, race by race: every runner whose trainer is either **in
profit over the last 14 days** on
[Proform Racing's Trainers in Form](https://www.proformracing.com/trainers-in-form)
or has a **33%+ strike rate from at least 2 wins** on
[HorseRacing.net's Hot Trainers](https://www.horseracing.net/stats) —
and has at least one **runner today**.

- **Source of the yards** — Proform Racing / RaceMetrics' free
  "Trainers in Form" page: last 14 days, minimum 3 runs, wins, win %,
  placed, place %, £1 P/L (SP) and the Today column. **Plus**
  HorseRacing.net's Hot Trainers table: best strike rate from at least
  2 wins in the last 14 days. Any yard above 33% is included, which
  catches small stables Proform's top-40 table misses — e.g. Adam Nicol,
  2 wins from 6 (33.3%). The two lists are merged and de-duplicated.
- **Source of the entries** — [Sporting Life's ABC Guide](https://www.sportinglife.com/racing/abc-guide/today/trainers)
  for today: every entry those trainers have, with the morning price.
- **Every qualifying runner is imported** — all races, no field-size
  cut. If the yard is in profit or 33%+ and has a runner, that runner is
  on the list.
- **Date strip starts 6 Dec 2026** — today's tab is always there and one
  tab is added per day; every day from here on keeps its picks, prices
  and settled results.
- Results settle into the list through the afternoon — winners
  **green**, placed (2nd/3rd) **orange**, losers **red**, non-runners
  grey with no stake.
- **Rolling bank reset to £10.00 on 6 Dec 2026**: every horse is staked
  **1% of the day's opening bank**, win-only. Wins pay the full morning
  price, places and losers forfeit the stake, and the bank rolls into
  the next day — the same tally the 33% app uses.
- **Morning publish at 05:00**, with a 06:15 freshness pass because
  Proform refreshes its own trainer table around 06:07. Results then
  settle through the afternoon from the family's full-racing store —
  and straight from Sporting Life's per-race result pages whenever a
  store racecard missed its result (the morning card can time out and
  leave the store unsettled).
- If a source can't be reached, the cached page is used and the day is
  labelled; the app never silently empties a published day.

Installable PWA — white horse on racing green.

Icon: Material Design Icons `horse` (Apache License 2.0).
