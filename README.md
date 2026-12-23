<div align="center">

# Mr. Scrooge V6

### A forex bot that put strategies on trial with real money. In the end, none of them beat the spread.

![status](https://img.shields.io/badge/status-SHUT_DOWN_2026--12--23-808a94) &nbsp; ![result](https://img.shields.io/badge/real_money-−%242%2C070-f85149) &nbsp; ![license](https://img.shields.io/badge/license-Apache--2.0-808a94) &nbsp; [![tests](https://github.com/BrockStar3540/mr-scrooge-v6/actions/workflows/tests.yml/badge.svg)](https://github.com/BrockStar3540/mr-scrooge-v6/actions/workflows/tests.yml)

</div>

> ## 🛑 This project is shut down
>
> **We turned Mr. Scrooge off for good on December 23, 2026.** We tried everything we could think of, we gave it time, and at the end of the day we could not beat the market or the spread.
>
> The bot is stopped and nothing here is maintained. The code, every trade, every bug and every failed idea stay public, because an honest losing record is worth more than another screenshot of a winning week. **Please don't run this with real money.**

## The final numbers

| | |
|---|---|
| **Real money put in** (net, Feb 21 to Jul 28, 2026) | $2,796.36 |
| **Left at the last broker reading** (Dec 19, 2026, no trades open) | $726.22 |
| **Real money lost** | **−$2,070.14 (−74%)** |
| Real trades closed | 1,739 (524 before V6, 1,215 on V6) |
| V6 win rate | **78.2%** (950 wins, 265 losses), and it still lost |
| Practice money lost first (V1 to V6) | $100,000 → $18,422, with a low of $15,598 |

[![the live account](livelog/equity.svg)](livelog/trades.csv)

**V6 on real money, month by month** (realized P/L; the account started at $2,500 on July 29)

| Month | Trades | Win rate | Realized |
|---|---:|---:|---:|
| Jul (3 days) | 79 | 70% | −$200.58 |
| Aug | 304 | 84% | −$213.04 |
| Sep | 364 | 79% | −$776.85 |
| Oct | 366 | 74% | −$180.48 |
| Nov | 84 | 79% | −$273.13 |
| Dec | 18 | 83% | −$3.45 |
| **Total** | **1,215** | **78.2%** | **−$1,647.53** |

Overnight financing and small adjustments took about another $126, which brings the V6 stake from $2,500 to $726.22. The $296.36 lost before V6 makes up the rest. December looks calm only because the bot was betting much less: size was cut to 4% per trade on November 7 and few setups were still allowed to trade. V6 never had a winning month.

Every trade is in [`livelog/trades.csv`](livelog/trades.csv), and the raw broker exports are in [`livelog/detail/`](livelog/detail/).

## What it cost besides money

- **Time.** 312 days, from the first design conversation on February 14, 2026 to the shutdown on December 23.
- **Work.** Six versions. About 1,200 working commits, plus some 5,500 automatic ones from V6's hourly record-keeping. 66 test files and 146 numbered entries in the [Book of Bugs](docs/BOOK_OF_BUGS.md).
- **Ideas.** 40 strategy families and 1,869 setups scored, plus the machine-learning models, exit designs, time filters and position grids listed under [what we falsified](#what-we-falsified).
- **Energy.** Hundreds of hours and millions of paid AI-coding tokens, by one person with no fund or company behind it. We never kept a full bill for those hours, tokens and servers, so the $2,070 is the trading loss only. The real cost was higher.

## Why we think we could never really win

**1. We could tell when price would move, and how far, but never which way.** We kept arriving at the same finding, version after version. Our indicators carried real information about how much the market would move. On direction, for the pairs we traded and the data we had, they were a coin flip.

**2. The spread was bigger than the edge.** By OANDA's own estimate we paid **$2,181 in spread** on 3,214 real-money fills through October 28. Our entire loss to that date was **$1,739**. Before the spread the bot was close to break-even, maybe slightly ahead. After costs it was a steady loser. Our cleanest test said the same: Sharpe 1.26 before costs, 0.03 after.

**3. The win rate fooled us.** Winning 78% of the time feels like winning. But the average win was **$3.71** and the average loss was **$19.51**, so we needed to win **84%** just to break even. We were selling insurance too cheaply: many small premiums, then a claim that ate them all.

**4. The losses came together.** When the market moved hard against one position it usually moved against several. In the 1,170-trade study, the ten worst days added up to more than the whole net loss.

**5. Fixing the exits could not fix the entries.** We tried tight stops, wide stops, ratchets, time limits, fixed targets and add-on grids. Replayed on our real trades, the best version still lost about 950 pips. An exit only changes the shape of the result. It cannot add an edge that the entry doesn't have.

**6. Our simulator was kinder than the market.** It overstated real fills by about 2.9 pips a trade. Setup by setup, its scores had almost nothing to do with real results (correlation 0.07).

**7. Search long enough and luck looks like skill.** With 1,869 setups on trial, some will look great by chance. Even our 100-trade practice test (+10.54%, 90 wins) turned out to be a good stretch, not proof. Real money started the same day the test ended, and lost.

By the end, the bot's own rules agreed with us. They only let a setup keep a full seat if its real trades earned it, and on the last day **no setup had one**: 3 were on small probation and 1,866 were benched or retired.

**What this doesn't prove.** It doesn't prove nobody can beat forex. It shows that we couldn't, with price-based signals, at retail spreads, with a small account. The last experiment, the [bad-day gate](docs/LIVE_TEST_BAD_DAY_GATE.md), never reached the 150 trades it needed: 35 trades closed after it went live, for −$13.27. It ends undecided.

## If you're building one of these

- Work out the spread first. If your edge before costs isn't several times the spread, stop there.
- Ignore win rate on its own. Multiply it by the size of the wins and the losses.
- Judge only on real broker fills, and distrust any simulator that hasn't been checked against them.
- Count every idea you tried, not just the one that worked.
- 100 good trades is not proof.

---

# How it worked

*The rest of this page describes the bot as it stood when it was running. It is kept for reference, so "live" below means "until December 23, 2026".*

| | |
|---|---|
| **Account** | OANDA, real money from 2026-07-29 with a $2,500 stake. |
| **Book** | 18 pairs × 3 sessions (Asia, London, New York). 1,869 setups at the end: 1,789 shadows, 77 retired, 3 PROBE, 0 ACTIVE. |
| **Entries** | A seat traded only when its setup fired: explicit, mechanical conditions on standard indicators. No setup, no trade. |
| **Exit** | Server-side stop of 40 / 50 / 60 pips, sized to the session's typical swing. Two-phase ratchet: at +5 it locked +4, then every +2 it stepped up to lock peak −2. No take-profit. |
| **Poppers** | Each parent hung a grid of same-direction add-on trades at 25 / 35 / 45 / 55 pips adverse, each with its own 60-pip stop and the same ratchet. |
| **Risk** | 4% of balance in margin per trade from 2026-11-07 (20% for full seats before that). Max 8 open trades, max 4 per currency direction. |

## How a setup keeps its seat

**The standard, used from 2026-10-21.** The earlier governor promoted and demoted on simulated results. The simulation didn't match real trading:
- Across the 75 setups with both simulated and real cycles, the correlation between them was **0.07**.
- The two agreed on whether a setup made money **37 times out of 75**.
- The simulation never showed the deep losing cycles that cost real money.

So seats are now judged **only on their own broker fills**. The yardstick is the profile of the five best live setups:

| Top-5 live profile (real fills) | |
|---|---|
| win rate | 85–96% |
| pips per cycle | +7 to +15 |
| profit factor | 2.7 or better |
| worst cycle | no deeper than one stop (−60p) |
| losses | 1.5 or fewer per 10 cycles |

A **cycle** is a parent plus the poppers its grid fired, scored as one unit in broker net pips. Every hour, each seat is scored on its last 20 cycles:

| | rule |
|---|---|
| **Stay** (judged at 10+ cycles) | ≥ 80% wins, ≥ +3 pips/cycle, profit factor ≥ 1.5, no cycle worse than −90p |
| **Graduate** PROBE → ACTIVE (10+ cycles) | ≥ 85% wins, ≥ +5 pips/cycle, profit factor ≥ 2.5, worst cycle ≥ −65p (the top-5 profile) |
| **Tripwire** | any cycle worse than −90p demotes at once, at any sample size |
| **Probe limit** | a PROBE that reaches 20 cycles without the standard goes back to shadow |
| **Auditions** | up to 3 shadows at a time audition as 0.20× PROBEs. The simulator only orders the queue, and a setup's own past real fills veto it. |
| **Three strikes** | every demotion is a permanent strike, and the third retires the setup to DISABLED |

**Why cycles, not days.** A top setup fires 2–3 cycles a week, so ten days is only 3–4 cycles. One normal stop in 4 cycles would fail a genuine 90% setup about a third of the time. Twenty cycles at an 80% floor misjudges it about 4% of the time. The great ones still lose; the standard scores how often, how much, and what they net.

Code: [`ops/standard.py`](ops/standard.py) (scoring), [`ops/governor.py`](ops/governor.py) (runs hourly at :35Z). Each decision is written to the governor ledger with its numbers, and machine-written seat changes are committed to this repo hourly at :20.

## How we got here

![The tape: practice-account balance from $100k through the $15,598 low](docs/images/account_tape.svg)

- **The tuition, V1 to V4 (Mar–Jul 2026).** A $100,000 practice account fell to **$15,598, −84%**. Five versions of increasingly careful research couldn't out-predict the market: entry features predicted *when* and *how far* price moves, never *which way* (0 of 144 feature×cell combinations carried direction). The complete raw broker export, 11,564 transactions, is public in [the archive](https://github.com/BrockStar3540/mr-scrooge-archive) under `proof-of-tape/`.
- **V5 and V6, the measurement turn.** Broker fills became the only truth. Wide stops replaced a survivorship-biased tight-stop dial-in, and every strategy became a shadow that had to earn a seat.
- **The 100-trade practice test (2026-07-16 → 07-29).** $16,665 → $18,421, **+10.54%, 90 wins / 10 losses**, pre-registered endpoint ([protocol](docs/FORWARD_TEST_PROTOCOL.md), [report](docs/FORWARD_TEST_100_REPORT.md), [tape](forward-test-100/)). As registered, the same code went live with $2,500.
- **Live (07-29 →).** An autonomous governor promoted and demoted on simulated evidence, and the live account drew down; the record above shows every trade. On 10-12 the book was cut to its proven seats. On 10-21 the simulator lost its vote: the seats became every setup at **85%+ cycle wins with positive pips over 5+ real cycles**, plus three practice-test winners that had never traded live, and the broker-truth standard took over. On 10-28 the ratchet was tightened to lock +4 at +5 (parents and poppers; poppers had never actually had the early lock) and the reaper went from 24 hours to 4: we're back to dialing in the exit ([6.31.0](CHANGELOG.md)).

Every version, the edge hunt and the wide-stop turn: [History V1→V6](docs/SCROOGE_HISTORY.md). Every defect and dead end, on purpose: [Book of Bugs](docs/BOOK_OF_BUGS.md) (B-001 → B-146).

## What we falsified

On retail OANDA majors, no price-*prediction* edge cleared cost ([paper](docs/papers/PAPER_edge_hunt_falsifications_2026-07-14.md)). Where later findings overturned our own numbers, the errata ship inside the archived originals.

| edge family | verdict |
|---|---|
| M5 scalping | edge ≈ its own transaction cost |
| Single-pair daily trend | a coin flip |
| Diversified retail TSM | real, but net Sharpe −0.22 on our venue |
| Symmetric straddle | you always own the loser |
| Tight-stop-and-reverse | the "asymmetry" was realized direction |
| Tight stop dialed to winners' MAE | survivorship-biased, so we moved to the wide-stop book |
| Wide-stop book (pre-registered walk-forward) | gross Sharpe 1.26, **net 0.03**: the edge equals the toll ([paper](docs/papers/PAPER_h6_walkforward_2026-07-16.md)) |
| Popper grids (10 rounds) | the gross harvest is real; the toll is bigger in simulation ([paper](docs/papers/PAPER_party_package_scale_in_2026-07-19.md)) |
| Simulator-scored promotion | per-setup correlation with real fills 0.07; replaced by the broker-truth standard (2026-10-21) |
| The old evidence bar, deflated | median deflated Sharpe 0.00: its selection measured the search ([issue #9](https://github.com/BrockStar3540/mr-scrooge-v6/issues/9), [registry](research/registry/README.md)) |
| Skip the bad days (Thu/Fri/event days), exempt the families that hold up | the pattern shows in the record but is not distinguishable from random day-skipping (about 5%); exemptions picked in advance did worse out of sample. **Ran live as a pre-registered experiment and ended undecided at 35 trades** ([test](docs/LIVE_TEST_BAD_DAY_GATE.md)) |
| Tighter stops (×0.3 to ×0.75, or a flat 3 to 10 pips) | replay of 1,170 real entries: −1,745 to −2,335 pips against −1,380 for the live stops ([theory](docs/papers/PAPER_insurance_seller_theory_2026-11-13.md)) |

## The theory, and the last test

**V6 is an insurance seller.** 78% of trades win, but the average win is +8.7 pips and the average loss is −40.4, so break-even needs a **82.3%** win rate: the book is about **4.3 points short**. The losses cluster (the ten worst days are 108% of the net loss), so the only ways to win are a direction signal worth about +4.3 points of win rate, or fewer and smaller claims. Tighter stops and fixed targets lose in replay; the 24-hour reaper helped. [Read the theory and every lever we tested.](docs/papers/PAPER_insurance_seller_theory_2026-11-13.md)

**From 2026-11-13: the bad-day gate** skipped new entries on FX trading Thursdays, Fridays and listed event days, except four families that held up on those days. Pass/fail was frozen before the first gate-era trade: keep it only if the kept trades are positive and beat random day-skipping (p < 0.05) over 150 trades or 12 weeks. [The live test](docs/LIVE_TEST_BAD_DAY_GATE.md) and its [scorer](research/tools/gate_test.py). Also registered, and never finished: the [entry-filter forward test](docs/FORWARD_TEST_FILTERS_2026-11-10.md), six rules registered on 2026-11-10.

## Red for hours, not days

The stops are wide and there is no take-profit, so a trade can sit red until its move develops, the ratchet engages, and it exits green. The stale-red reaper, which cut any trade still red after a set number of hours (72, then 24 from 10-01, then 4 from 10-28), was switched off on 2026-11-01: the full-record replay ranked the 4-hour setting worst in pips, and the record shows the reaper closing trades that would have ratcheted green. It went back on at 24 hours, any red, on 2026-11-07. Replaying all 1,170 live entries on minute bid/ask prices, a 24-hour reaper lost about 430 pips less than no reaper and was ahead in both halves of the record, though the later half alone is not statistically distinguishable from no change. No exit rule tested turned the entries profitable; the best one still lost about 950 pips. The winners are many and small, the losers rare and large. That is why the standard scores loss size and loss frequency, not win rate alone.

## The dashboard

A local control panel (`127.0.0.1:8084`; set `DASHBOARD_HOST` to [bind elsewhere](docs/DASHBOARD.md)). It shows the live account and open trades, the cell book with every setup's status and broker record, live exit tuning, popper switches, the trading pause, and `/signals`: a manual-trading watch page that grades its own calls against forward price.

![The SHADOW tab](docs/images/dashboard-shadow.png)

## Read the research

| | |
|---|---|
| 📖 **[Strategy Book](docs/STRATEGY_BOOK.md)** | all 40 strategy families: what each trades, the indicators it reads, what the backtesting said, and how it did with real money |
| 🧠 **[The theory](docs/papers/PAPER_insurance_seller_theory_2026-11-13.md)** | why the book loses and what would make it win, with every lever tested on the live tape |
| 🧪 **[Live test](docs/LIVE_TEST_BAD_DAY_GATE.md)** | the bad-day gate, its pre-registered pass/fail rule, and the entry-filter forward test |
| 🧭 **[Research Program](docs/RESEARCH_PROGRAM.md)** | the falsification method and open dockets |
| 🤖 **[Governor](docs/GOVERNOR.md)** | the promote/demote machinery, the rails, the ledger, the switches |
| 🧮 **[Hypothesis registry](research/registry/README.md)** | every setup ever scored and every decision, frozen at shutdown, plus the [deflated Sharpe / PBO test](research/deflation/PREREGISTRATION.md) |
| 📜 **[History V1→V6](docs/SCROOGE_HISTORY.md)** | every version, the edge-hunt arc, the survivorship turn |
| 🗃️ **Code history V1–V5** | full git history of every retired version, secret-redacted: [V1+V2](https://github.com/BrockStar3540/mr-scrooge-v1) · [V3](https://github.com/BrockStar3540/mr-scrooge-v3-archive) · [V4](https://github.com/BrockStar3540/mr-scrooge-v4-archive) · [V5](https://github.com/BrockStar3540/mr-scrooge-v5-archive) |
| 🐛 **[Book of Bugs](docs/BOOK_OF_BUGS.md)** | B-001 → B-146 |
| 📄 **[Papers](docs/papers/)** | the full paper index |
| 🔬 **[Research & data index](research/README.md)** | corpora, retired modules, the strategy graveyard |
| 📦 **[The Archive](https://github.com/BrockStar3540/mr-scrooge-archive)** | papers, session notes, backtests with errata, and `proof-of-tape/`; corpora are [release downloads](https://github.com/BrockStar3540/mr-scrooge-archive/releases/tag/research-corpora-2026-07-29). |
| ⚙️ **[Setup](docs/SETUP.md)** | install from zero on an OANDA **practice** account |
| 🤝 **[Contributing](CONTRIBUTING.md)** | closed: the project is no longer maintained |

## ☕ Support this work

Built in the open over hundreds of hours and millions of paid AI-coding tokens, with no fund or company behind it, just one person putting the whole thing out there, losses and all. If it taught you something, [buy me a coffee](https://buymeacoffee.com/BrockStar3540).

[![Buy Me a Coffee](https://img.shields.io/badge/☕_Buy_me_a_coffee-BrockStar3540-ffdd00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/BrockStar3540)

---

> ⚠️ **This bot lost real money and is no longer maintained. Not financial advice. Leveraged forex can lose more than your deposit. If you run this, the outcomes are yours.**

## Development

Development ended on 2026-12-23. There will be no V7, no fixes and no support. You are welcome to fork it under the Apache-2.0 license; the notes below are for anyone who does.

**The pipe guard (required for contributors), once per clone:**

```
git config core.hooksPath ops/hooks
python3 -m venv --system-site-packages .venv-test
.venv-test/bin/pip install -r requirements-dev.txt
```

Every `git push` runs the full suite twice (fixed and randomised order, matching CI) plus a secrets sweep, and blocks on any failure. Pushes that touch only `livelog/` or `README.md` skip the suite but keep the sweep. `git push --no-verify` bypasses it, deliberately and visibly ([B-111](docs/BOOK_OF_BUGS.md), [B-118](docs/BOOK_OF_BUGS.md), [B-123](docs/BOOK_OF_BUGS.md)).
