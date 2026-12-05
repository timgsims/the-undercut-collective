# Tools tab: plan

A new **Tools** tab for The Undercut Collective that helps the league pick better
teams, working the way f1fantasytools.com (F1FT) does. This covers how it works and
where the data comes from, not the look and feel. Written 2026-10-31.

**Status and decisions (Tim, 2026-10-31):**
- The tab is for the whole league ("let's even the playing field"; Tim uses F1FT himself).
- **Built:** Hindsight and the Price predictor (`tools.py`), plus the data behind them
  (`player_gameday_stats`, `player_event_points`, `players.tla/active`). Hindsight matches
  F1FT's Austin result exactly (321 pts, same 7 picks, $131.8M). The predictor's odds come
  from recent form for now and land close to F1FT's (VER +0.24 vs +0.21, MCL +0.27 vs +0.28).
- **Built 2026-11-01:** the Team Calculator, on step A expected points (each asset's plain
  average over its last 12 races: backtested on rounds 5-18, longer windows beat shorter
  ones and weighting recent rounds made it worse; mean error 13.4 pts). "Price predictor"
  renamed **Budget builder** (Tim), sorted by xΔ$ with a 0.0 column at the floor/cap like
  F1FT; team colours on every pill.
- **Built 2026-11-01: the race simulation** (`sim_data.py`, `sim.py`, `sim_backtest.py`,
  `sim_overrides.json`). It now feeds the calculator's xPts and the budget builder's odds;
  the 12-race average is only the fallback. How it works is in `sim.py`'s docstring.
  - Scoring engine: rebuilds 391 of 396 real 2026 driver weekends exactly from Jolpica
    results (the 5 are no-time qualifyings missing from Jolpica).
  - Backtest, rounds 5-18, mean error per asset per round (12-race average: 13.33):
    before the weekend 12.86, after FP3 12.72, after qualifying 12.83. Slightly
    optimistic (+1.1 drivers, +2.1 constructors), well calibrated by level, and the
    10-90% range holds the real score 82-83% of the time. 2026 points are very noisy
    (retirements are -20): even knowing the real grid, a grid-slot average only gets
    drivers to 10.7, so there isn't much more to win on averages.
  - Mexico after FP3 vs F1FT: correlation 0.985, mean difference 2.9 pts; F1FT rates the
    top teams higher (MCL 56 vs 44, NOR 25 vs 16).
  - Hand inputs (grid penalties, pace tweaks) go in `sim_overrides.json`.
  - Runs from `run_pipeline.sh` every full run, for the Budget builder's round and the
    next one once that weekend is under way.
- **Built 2026-11-01 (evening):**
  - **Official starting grid:** after qualifying, `sim_data.py` pulls OpenF1's
    `starting_grid` (penalties applied; matched Austin's real grid for 21 of 22 cars),
    refetched each run until the race, and the sim uses it. OpenF1's race control
    messages don't carry most grid penalties (power-unit ones are FIA documents), so
    before qualifying, known penalties still go in `sim_overrides.json` by hand.
  - **Accuracy check:** `sim_accuracy.py [round]` scores our predictions at each stage
    (`sim_history`), the 12-race average and F1FT's (snapshots saved by hand on
    Sentinel in `~/f1ft-snapshots/<season>-<round>.json`, not in this public repo).
  - **Practice long runs:** built (`sim.long_run_adjust`, FP2 only, centred on the
    field) but switched off: every weight from 0.2 to 0.7 made the backtest worse.
- **Decided (Tim, 2026-11-01):** only add tools the dashboard doesn't already have. League
  ownership and chip usage exist already (Team Picks, Stats), so the next tool is Elite
  Data, shown against league ownership for differentials. Live Scoring and Statistics
  are covered by the dashboard.
- **Built 2026-11-01: Elite Data** (`elite.py`, Tools > Elite Data). After each lock, one
  public call stores the top 500's locked teams (`elite_teams`, keyed by feed position:
  tied players share a rank); then each one's DRS, Extra DRS and chip come from the
  opponent team call with Tim's cookie, at most 200 a pipeline run, 1.2 s apart, so a
  round is complete within a few hours. The view: pick %, DRS % (2x or 3x), league
  ownership and the difference, plus the top 500's chips. From Mexico 2026 on; earlier
  rounds would need ~9,000 calls.
- **Elite Data is feasible:** `feeds/leaderboard/public/global/list_1_0_1.json` is public
  and lists the global top 500 with each player's current team (pick % in one call).
  DRS % and chips need the opponent team call per player, ~500 calls once per round
  after lock, and the same call can backfill past rounds.

## 1. How F1FT works (researched 2026-10-31)

Everything on F1FT comes back to one table: an **expected points (xPts) and expected
price change (xΔ$) for each of the 22 drivers and 11 constructors**, for the coming
weekend. The tools are views over that table.

| F1FT tool | What it does | Needs |
|---|---|---|
| **Team Calculator** | Ranks every legal team (5 drivers + 2 constructors, under budget) by expected points, best DRS pick included. Starts from your current team, with transfer penalties. Chip toggles (X3 Extra DRS, LL Limitless, WC Wildcard, NN No Negative, AP Auto Pilot), include/exclude filters, max budget, and an option to count expected price changes as points. | xPts, xΔ$, prices |
| **Budget Builder** | For each asset: points last 2 races, xPts this race, the odds of each price change band (e.g. -0.3 / -0.1 / +0.1 / +0.3 for $18.5M+), and xΔ$. | the simulation's points distribution + the price rule |
| **Hindsight** | Team Calculator run on *actual* points of a past round: "the best team you could have had". | actual points (we already store them) |
| **Elite Data** | Pick %, DRS % and chip use of the global top 500, per round. | the top 500's teams |
| Statistics, Live Scoring, Season/Team/League Analyzer | Stats and live views. Mostly things our dashboard already does for the league. | — |

**Where the xPts come from (F1FT's "rhter" simulation):** each driver gets a
qualifying pace (Qpace: weighted past qualifying results plus FP1/FP2/FP3 times), a
race pace (Rpace: Qpace plus how hard it is to overtake at that track, made worse by
grid penalties), a DNF chance and a fastest-lap chance, plus judgement calls (team
orders, known penalties, wet weather). It samples a weekend ~10,000 times (each
driver's pace from a normal distribution, DNFs at random), **scores every run with the
F1 Fantasy rules**, and averages the results. It's re-run after each practice session
("Mexico. Post-FP2."). The odds in Budget Builder are just the share of runs in which
an asset scores enough for each price band.

## 2. Data we can get (all checked from Sentinel, 2026-10-31)

| Source | What | Status |
|---|---|---|
| F1 Fantasy `feeds/drivers/{round}_en.json` (already fetched) | Price, previous price, points per session, pick % and DRS %, season totals per scoring type (`AdditionalStats`), `NoNegativePoints` | in use |
| F1 Fantasy `feeds/popup/playerstats_{id}.json` (**new**) | **Every past round's points broken down by scoring item**, for drivers (race and qualifying position, positions gained, overtakes, fastest lap, Driver of the Day, not classified...) and constructors (both drivers Q2/Q3, fastest pit stop, ...), plus the price before and after each round. No login needed. | works, the main training data |
| F1 Fantasy `feeds/schedule/raceday_en.json` | Session times, deadlines, lock state, budget cap, transfers allowed | works |
| F1 Fantasy `feeds/limits/constraints.json` | Current gameday, deadline, max team value | works |
| Our DB | Every league manager's team, budget, free transfers and chips left, per round | in use |
| **OpenF1** (`api.openf1.org`, free, no key) | **Every practice/qualifying/race lap**, sector times, speed traps, tyre stints and compounds, pit stops, weather, race control (penalties). Mexico FP2 was there within hours. | works, ~1 s per call |
| **Jolpica** (Ergast replacement, already used for the calendar) | Results, qualifying, grids, DNFs, pit stops for every season back to 1950: track history and overtaking difficulty | works |
| Global top 500 teams | F1 Fantasy's public leaderboard + the opponent team endpoint we already use | not checked; maybe ~500 calls a round |

Things the data **doesn't** give us: weather forecasts (Open-Meteo would, free),
grid penalties announced before practice (race control in OpenF1 only once a session runs),
and betting odds (skip).

**F1's price rule, worked out from our 2026 history:** a price changes after each race
based on the asset's **average points per $M over the last 3 races it took part in**
(this one included), against its current price: under 0.6 / 0.6–0.9 / 0.9–1.2 / 1.2+
gives -0.3 / -0.1 / +0.1 / +0.3 for $18.5M and up, and -0.6 / -0.2 / +0.2 / +0.6
under. Prices stay between $3.0M and $34.0M, and an asset that didn't race doesn't
move. That matches 605 of 608 changes so far (`tools.price_change`).

## 3. What we'd build

Same split as F1FT: **a model that makes the xPts/xΔ$ table on Sentinel, and tools
in the page that use it.** The site stays static on GitHub Pages: the table is baked
into the page as JSON, and all the calculating happens in the browser (enumerating
every team is ~1.45 million combinations, well under a second in JS).

### Tools, in build order

1. **Hindsight** (first, because it needs no predictions): best possible team for
   any past round from real points, and "your team vs the best team", for each league
   manager. It checks the optimiser (team rules, DRS, chips, budget, price changes)
   against real scores before any prediction rides on it.
2. **Price predictor** (our Budget Builder): price-change bands and odds per asset,
   from the price rule plus the model's points distribution. "What do I need to score
   to rise", and what each manager's budget will be after the race.
3. **Team Calculator**: best teams by expected points, starting from a chosen
   manager's real current team (we know everyone's team, bank and free transfers,
   which F1FT can't do without a login), transfer penalty counted, chip toggles,
   include/exclude, max budget, and xΔ$ as points if wanted.
4. **League extras** (ours, not on F1FT): who in the league owns what, differentials
   ("an asset nobody else here has"), chips each manager has left, and a running
   score of how the model's predictions did against what actually happened.
5. Later, maybe: **Elite Data** from the global top 500, if fetching their teams turns
   out to be cheap and allowed.

### The prediction model, in steps

- **Step A, baseline (weeks before the sim is ready):** xPts from recent form,
  weighted toward the last few rounds, split by scoring item using the playerstats
  breakdown, plus each driver's history at that track from Jolpica. Simple, but it
  lets the tools ship and gives the sim a benchmark to beat.
- **Step B, simulation (like rhter):** Qpace from past qualifying + this weekend's
  practice (OpenF1: best laps on the softs, long-run averages from stints); Rpace from
  Qpace plus a per-track overtaking factor (from Jolpica: positions gained in past races
  there); DNF rate per driver/team; fastest lap from race pace. Run ~10,000 weekends,
  score each with the full F1 Fantasy rules (positions, positions gained/lost,
  overtakes, fastest lap, DOTD, DNF, constructor qualifying bonuses, pit stops, sprint
  weekends), and keep the averages and the spread.
- **Refresh:** after FP1, FP2, FP3/sprint qualifying and qualifying, from the existing
  15-minute pipeline. The weekend window already starts 1 hour before FP1; a pre-weekend
  run (Thursday) needs a small change to the timer gate.
- **Check it before launch:** re-run the 2026 season round by round using only what
  was known at the time, and compare with real points. The goal is clearly better than
  "last 3 races' average". Keep scoring it every weekend after launch.

### Where it fits in the code

- `tools_data.py`: fetches playerstats, OpenF1 and Jolpica into new tables
  (`player_event_points`, `session_laps`, `track_history`), cached so each weekend
  only fetches what's new.
- `tools_model.py`: baseline, then the simulation; writes a `predictions` table
  (round, made after which session, asset, xPts, spread, xΔ$, band odds).
- `build_dashboard.py`: new Tools tab; reads `predictions` and the league tables,
  and writes the JS calculator.
- Sentinel has no numpy. Pure Python is fast enough for ~10,000 weekends × 22 drivers
  (seconds), or numpy in a venv under the project; no root changes either way.
- Covered by the off-site backup already (`~/f1-fantasy` is in it).

## 4. Rough size

| Piece | Effort |
|---|---|
| Data fetchers + tables (playerstats, OpenF1, Jolpica) | 1 session |
| Hindsight + optimiser in JS | 1 session |
| Price rule (finish tier B) + predictor | 1 session |
| Baseline model + Team Calculator | 1–2 sessions |
| Simulation model + backtest | 2–3 sessions, the bulk of the work |
| League extras | 1 session |

Steps 1–3 are useful on their own and could be live within a couple of race weekends.
There are 5 rounds left this season (Mexico, Brazil, Las Vegas, Qatar, Abu Dhabi), so the
simulation is realistically a 2027 thing, with 2026 as its training and test data.

## 5. Questions for Tim

1. The tab is visible to the whole league, so everyone gets the same edge. Fine, or
   should Tools be Tim-only (e.g. a separate page behind Cloudflare Access)?
2. Start with Hindsight + the price predictor this season, and the simulation for
   2027? Or go straight for the full model?
3. Is Elite Data (what the global top 500 pick) worth the extra fetching?
4. Anything F1FT does that you rely on that isn't covered here?

- **2026-11-02: Simulation menu** in the Team Calculator, like F1FT: every stage the
  simulation saved for the round (`sim_history`, now with `xnn`), shown as "Brazil – very
  early" (before practice, past races only), "– post FP1/FP2/FP3", "– post qualifying",
  latest selected, plus the 12-race average. A stage keeps its last run once the next starts.

- **2026-11-02: track history tested, left off.** F1FT plans the same ("track-similarity
  weighting"). `sim.py` now has `aff_weight` (each team's qualifying at this circuit in
  past seasons, against its form around then) and `sim_weight` (more weight on recent
  rounds at circuits whose team order moved the same way). Backtest R5-18, before the weekend:
  current 12.81; affinity 0.5 12.86, 1.0 12.94-13.00; similar tracks 1.0 12.79 (noise, and
  worse after FP3), 3.0 12.85. 2026's new cars make older seasons a poor guide.
  **Retest early 2027**, when 2026 is the previous season under the same rules.

- **2026-11-05: checked against F1FT's Brazil Early, sim left unchanged.** Tim's team: F1FT 259.4, ours
  217.3, nearly all at the front. Ours is calibrated: on R5-19 pre-weekend, actual on predicted has slope
  1.01; non-sprint driver total actual 219, ours ~230 (R20 232); F1FT's Mexico total was 247 (one race).
  Per-driver misses (VER -8.7, ANT -7.2, RUS +9.6) don't persist: first vs second half correlation 0.07
  drivers, -0.13 constructors. No gain from: race-craft rating (places beaten vs grid slot), correcting
  to recent points, drv_prior, drv_decay, car_decay, dnf_prior (all within 0.03 of 12.74). Don't retune
  to match F1FT without several weekends of their numbers against results.

- **2026-11-06: recent-weighted reliability tested, not kept.** R5-19, season-long vs each older round
  counting 5-30% less: pre-weekend 12.73 vs 12.74-12.84, post FP3 12.66 vs 12.64-12.72, post quali
  12.70 vs 12.68-12.73. Within noise at best, worse at 0.7.

- **2026-11-07: sim fitted to F1FT (Tim: he trusts it, get closer).** Fitted to their full lists, Mexico
  post-FP3 and Brazil post-FP2 (`~/f1ft-snapshots/`). New: `fp_driver` 0.5 (half of practice pace from the
  driver, not the team), `pace_mult` 1.25, `sd_mult` 0.5, `dnf_mult` 0.8, `pit_add` 2; `fp_weight` 0.25,
  `drv_prior` 0.75. Average gap to F1FT per asset: Mexico 2.55 to 1.91, Brazil 4.07 to 2.86. Fit on one race,
  tested on the other: 2.55 to 2.22, 4.07 to 3.57. Cost on R5-19 backtest: pre 12.73 to 12.89, post FP3 12.66 to
  12.75, post quali 12.70 to 12.68. Price odds still match (xD gap 0.03). Still low on NOR, VER, MCL.
  Superseded the same day, see the next entry.
- **2026-11-07: sim refit to real results (Tim: don't mimic F1FT, be the best).** Replaces the F1FT fit.
  Goal is now real scores at every stage, R3-19, on squared error, as average miss rewards a typical weekend
  rather than expected points. Settings: `car_decay` 0.5, `drv_prior` 1.5, `gap_cap` 4, `dnf_prior` 20,
  `fp_driver` 0.25, `pace_mult` 1.0, `sd_mult` 0.6, `dnf_mult` 0.65, `ot_mult` 0.6, `pit_add` 0.
  Squared error, avg of pre/FP3/quali: old 17.31, F1FT fit 17.28, new 16.56 (fitted on these races, so flattering).
  Trained on one half, tested on the other: R12-19 old 18.00, fit 17.91, unseen 17.51; R3-11 old 16.67, fit 16.71,
  unseen 15.84. Bias per asset: old +1.3, fit +2.8, new +0.45. Correlation post FP3: .740, .752, .768.
  Gap to F1FT goes up: Mexico 3.61, Brazil 4.48 (we now sit ~3 pts per asset below them).
  Real retirements 17.6%, sim base rate 21%, so a true rate needs `dnf_mult` ~0.8. Lower still scored better,
  as team records are noisy; don't push it (search went to 0.3 = ~6%, not credible, nor `ot_mult` 0.3). Sim
  overtakes are probably too high: unchecked. Team-pick test not rerun for these settings: over 8 races it's noise.
  Next: repeat after Abu Dhabi and in 2027; settings came from 17 races of one rule set.
- **2026-11-08: grid penalties found by Claude (Tim).** The sim could take penalties before qualifying, but only
  from a file edited by hand. Now `penalty_watch.py` searches the news daily in race week (every 3 h in the last
  48 h before the lock) and the Tools tab lists them at the top. Test, Las Vegas very early on R1-19 data: VER
  to the back 22.7 -> 31.4 xPts, HAM 10-place drop 24.5 -> 28.9 (places gained). Brazil, real grid against
  qualifying order: VER 17.5 -> 21.4, HAM 16.5 -> 17.9. Check after Brazil whether back-of-grid cars actually
  scored that much; `ot_mult` 0.6 is the main lever if not.
- **2026-11-20: grid-drop check after Brazil (Tim).** Drivers starting 4+ places behind their qualifying spot
  (R5-20, 19 cases, quali stage so the real grid is known) scored ~10 pts more than the sim said: they made
  ~10 overtakes against a field average of ~5, about 0.6 more per place gained, where the sim used 0.25.
  `ot_mult` wasn't the lever (it scales everyone). Now `ot_gain` 0.6 and `slot` 0.03 (was 0.06): those drivers
  are ~5 pts low instead of ~10, and the R5-20 backtest improves at every stage (pre 12.58 -> 12.51, fp3
  12.45 -> 12.43, quali 12.27 -> 12.11; 10-90% range 76 -> 78%). Script: the check is easy to redo with a
  copy of `sim_backtest.actuals` and `sim.simulate(..., "quali")` over rounds with grid drops.

**2026-12-06: drivers' own retirement rate.** Tim noticed Stroll retired from 15 of 22 races while the sim gave
him his team's ~42%. `sim.py` now blends each driver's last 30 race starts (across seasons) with his team's
rate, shrunk by 40 starts (`dnf_drv_prior`, `dnf_drv_n`, `driver_dnf()`). On 2024-26 it predicts who retires
slightly better (Brier 0.1081 -> 0.1074, log loss 0.3732 -> 0.3701); the points backtest R3-22 is level or
slightly better (pre 10.77 -> 10.74, FP3 10.65 -> 10.57 mean miss). Using only this season, smaller priors
or a driver-vs-team ratio all did worse: retirements are mostly luck. Retest after a few 2027 rounds, when
drivers have changed teams.
