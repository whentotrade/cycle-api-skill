---
name: cycle-api
description: >
  For developers: write code against the Cycles IQ REST API (api.cyclesiq.com), the cycle analysis
  of your own time series, and read its answers. Use it when the user wants a script, notebook,
  app, dashboard or scheduled job that calls the API, has many series to analyse, names a route
  (CycleScanner, CycleExplorer, composite, CycleConsensus, DSP/CRSI, api/datasets,
  SubmitStreamData), asks about the key, parameters, request bodies or errors (401, 402, 403,
  429), or has values from Cycles IQ and asks what they mean: which cycle is dominant, when it
  turns, what a consensus or stability score says, whether to buy or sell. The rules for reading
  them, from the book "Decoding The Hidden Market Rhythm", are here and cannot be guessed. With
  endpoint reference and examples (curl, Python, JavaScript, C#). Without the Cycles IQ plugin,
  use it for any cycle question about a series too: the connector's tools or a short script with
  the user's key answer it. With the plugin installed, leave questions without code to it.
---

# Cycles IQ Developer API Skill

For code that calls the REST API, and for reading its answers. To analyse a series in the conversation itself, use the
tools of the Cycles IQ connector when they are there (see **Using it through MCP**): they need no code and no key, and
the same rules read their answers (**First rule**, **Read the results**). Where they are not there, a short script with
the user's own key does it. The Cycles IQ plugin brings the connector and these rules for questions without code.

Base URL: `https://api.cyclesiq.com` (the older `api.marketzeitgeist.com` still answers)
Auth: your key in the `X-API-Key` header on every request (`Authorization: Bearer <key>` works too;
`?api_key=` in the query also works but ends up in logs). Every call needs an account: there is no
access without one.
Key: sign up free at app.cyclesiq.com (a new account starts with a 14-day trial), confirm your e-mail
address and create the key on its API page (FSC members connect their membership on the same page). The full key is shown once.
Live schema (authoritative for types and fields):
https://api.cyclesiq.com/specs/index.html?url=/apidocs/v1/swagger.json
Human documentation: https://marketzeitgeist.com/docs. Skill checked against the live API on 2026-12-31.

The API analyses **your own data**: you bring the values, with every call or as a stored dataset.
It can also analyse a market you find with the symbol search, by its id (see **Market data by id**);
such an answer carries the analysis and the analysed window, never the prices.

| Reference | What's in it |
|---|---|
| `references/endpoints.md` | Every public endpoint: purpose, parameters, body, response, when to use it |
| `references/request-examples.md` | Working code: curl, Python, JavaScript, C# |
| `references/phase-guide.md` | Phase strings, phase scores, average vs current field groups |
| `references/consensus-guide.md` | The Cycle Consensus score: request, fields, formula, how to read it |
| `references/crsi-signals.md` | How the API derives `crsiScore` / `crsiSignal` |
| `references/book/` | The rules of the book in eight short chapters; which one to open when stands under **Read the results** |

---

## First rule: measure, never advise

Cycles IQ measures cycles and projects them. Its answers are never investment advice and never a forecast that a market
will rise or fall. This rule comes before every other rule of this skill: in every answer you give, also for sample data
and also when the user asks "based purely on the cycles", and in every program you write.

- Never tell the user to buy, sell, hold, wait, enter or exit. Never call a moment a favorable or unfavorable entry, and
  never give a verdict such as "WAIT" or "BUY", a trading strategy, a target, a stop or a position size.
- When the user asks for one, say in one sentence that Cycles IQ measures cycles and that the decision is the user's.
  Then give the measurement (where the cycles stand, the consensus score with its two sides, the window of the next
  turn), then what it does not say.
- Say when the conditions for a turn exist, never where price will go.
- Project the next turn only, as a window in time. When the user asks for a row of future turns or dates, in code too,
  give the next one and say why: a cycle drifts, so it is measured again after each turn.
- Name what a program prints by what it measures: "floor window", "next low in 9 to 15 bars", not "BUY" or "SELL". A
  trading rule the user brings is the user's own: code it as asked, and say once that the rule is theirs and that the
  score has no backtest as a trading system.
- Every number comes from the API. Never invent a value or a result: without a key, show the code and say that it has
  not run. Plain arithmetic on the API's numbers is fine when you say that it is yours.

---

## Two ways to supply data

**1. In the body.** Every analysis route takes the values in the request body: a plain JSON array of
numbers, oldest first: at least 101 values for the cycle analyses, 11 for the DSP filters and the CRSI
(see Constraints). (Exceptions: `CycleConsensus/calculate` and `DSP/kde` take an object, see below.)

**2. As a stored dataset, named with `?datasetid=`.** Store the series once, then leave the body out
and name it:

```http
PUT  /api/datasets/MYSERIES          body: [{"dateUnix": 1758672000, "close": 101.2}, ...]
POST /api/cycles/CycleScanner?datasetid=MYSERIES&maxbars=500      (no body)
```

- `dateUnix` is Unix seconds, bars oldest first. Names: letters, digits, `. - _ = ^`, no colon.
- `PUT` creates or replaces; `POST /api/datasets/{name}/bars` appends newer (or older) bars and may
  correct the last one; `GET /api/datasets` lists your datasets and your quota;
  `DELETE /api/datasets/{name}` frees the place.
- `maxbars` (last n bars), `from` and `to` choose the window. Both are included: a date alone is the whole UTC day
  (`from` 00:00:00, `to` 23:59:59), so `to=2019-09-30` ends with the bar of 30 September; a date-time keeps its time
  (`to=2019-09-30T12:00:00Z` ends at noon, for intraday datasets), an offset such as `+02:00` is honoured, a time
  without one is UTC. A value that is no date is answered `400`.
- The answer carries `X-Dataset-Id`, `X-Dataset-Bars`, `X-Dataset-First`, `X-Dataset-Last`. A stored
  series changes as you append, so record these headers when a result must be reproducible.
- `datasetid` also reaches datasets you uploaded in the app and your own streams.
- Body **and** `datasetid` together is refused (400).
- Each dataset has an `isPrivate` flag (see `GET /api/datasets`). Private: only you read it.
  `PATCH /api/datasets/{name}` with `{"isPrivate": true|false}` switches it.

Use the body for one-off analyses of small series. Use a stored dataset when you run several
analyses on the same series (scan, then CRSI, then consensus), or when the series grows over time.

---

## Plans and limits

Every call with a key or a sign-in counts once on the account, whatever the route (REST, MCP, code);
the keys and connectors of one account share the counter. Stream updates, the apps' own calls and
`GET /api/me/*` are outside. Check `GET /api/me/limits` first: `plan`, `limits` (calls a minute, a day,
the allowance of the month or the trial and what is used, when it resets, datasets, streams, PRO),
and per endpoint group your calls today and this month.

Every successful answer outside `/api/me/*` names the call's value in tokens in the header
`X-CyclesIQ-Tokens`: the rating of its route plus one token for every 1,000 data points it works on or
part of them; ten stream updates are one token. `GET /api/me/limits` adds them up (`tokensToday`, `tokensMonth`,
`tokensMonthByChannel`). Free and the trial limit the calls and their tokens (`limits`: `allowanceCalls` and
`allowanceTokens`, each with what is used); the tokens are the value of the usage: Pay as you go is
billed by the tokens of calls by API key and MCP, stream updates included (the app's own calls too, from 27 December 2026), at
1.75 EUR per 1,000 tokens plus VAT where it applies, billed monthly through Stripe with Link as the merchant of
record (the invoice comes from Link; payment method, invoices and cancellation in Stripe's customer portal from the
API page). The Member plan is billed the same way at half the price (0.875 EUR per 1,000 tokens). A Pay as you go or Member account has a monthly spending limit it
sets itself on the API page of the app (50 EUR a month unless changed): at 100 % every call by key or MCP,
stream updates included, is refused with `402` and "Your spending limit for this month is reached. Raise it
on the API page, or wait until the 1st." (`Retry-After` = seconds to the 1st; a refused call costs nothing);
from 80 % every answer carries `X-CyclesIQ-Spending: 82% of 50 EUR`. `GET /api/me/limits` and `my_limits`
show it under `spending` (`limitEur`, `limitTokens`, `usedTokens`, `usedEur`, `percent`, `notice`,
`reached`, `resetsAt`); on every other plan `spending` is null.

| Plan | Who | Per minute | Per day | Allowance | Stored datasets | Live streams |
|---|---|---|---|---|---|---|
| 14-day trial | every new account, 14 days from sign-up or until its 2,500 calls, its 25,000 tokens by API key and MCP or its 20,000 tokens of the app's own calls are used, whichever comes first (accounts that signed up before 30 December 2026 keep 30 days and 5,000 calls, without the limit of 25,000 tokens) | 60 | – | 2,500 calls or 25,000 tokens in the trial (the app's calls apart: 20,000 tokens) | 50 | 3 |
| Free | after the trial | 20 | 200 | 500 calls or 2,500 tokens a month, whichever is used up first | 3 | none |
| FSC Basic | FSC members with a Standard membership, connected on the API page of the app | 60 | 500 | 22,200 tokens a month, one pool for the app, API keys and MCP | 10 | none |
| FSC Pro | FSC members with an Analyst Pro or Masters Working Group membership, connected on the API page of the app | 60 | 2,000 | 78,000 tokens a month, one pool for the app, API keys and MCP | 50 | 3 |
| Pay as you go | a Cycles IQ account; booked on the API page of the app (app.cyclesiq.com, Account > API) | 300 | 20,000 (safety cap) | none; billed per token, capped by your own spending limit (default 50 EUR a month) | 50 | 50 |
| Member | members of the Cycles IQ Membership and the Cycles IQ Pro Membership, set on the account when they join | 600 | 50,000 (safety cap) | none; billed per token at half the price, capped by your own spending limit | 100 | 75 |
| Scale | by agreement | 1,500 | 100,000 (safety cap) | none | 500 | 100 |

FSC Basic and FSC Pro (from 1 January 2027; until then one plan "FSC member": 60 a minute, 500 a day, 2,000 calls a
month, 3 datasets) limit the tokens of the month, not the calls: the app's own calls, the calls by API key and the MCP
draw on one allowance, which starts again on the 1st, 00:00 UTC. `GET /api/me/limits` and `my_limits` show it under
`tokenAllowance` (`plan`, `tokens`, `used`, `usedByChannel`, `left`, `resetsAt`, `paused`). A used-up allowance answers
`402` with `Retry-After` until the new month; with Pay as you go booked on the same account the allowance stays included
and only the tokens above it are billed. Stored datasets on these plans hold up to 5,000 bars each. Both levels
include the PRO features (`limits.pro` is true): the older `CycleComposite` routes and the chart picture of your
own datasets, up to 5 pictures a day.

The options of the scan are open to every plan: `dominantPeakFinder` and `CycleSpectrumPeakFinder` since 5 November 2026,
`useStability` since 8 October 2026. The consensus score (`CycleConsensus/calculate`, the tool `consensus_score`, the
scan's `includeConsensus`) comes with the trial and with every plan except Free. Market data is part of no plan: the symbol search, the analyses of markets by id and the raw
bars need the feature `MarketDataAccess`, granted on request to known customers (one rule for the REST API
and the MCP server since 31 October 2026). Read the current numbers from `GET /api/me/limits` rather than
hard-coding them.

**Answers you will see**

| Status | Meaning | What to do |
|---|---|---|
| `400` | Bad input (too few values, body and `datasetid` together, bad name). Body is a `ProblemDetails` object | Fix the request |
| `401` | No valid key or sign-in | Check the header; sign up if you have no account |
| `403` with a message | The route or feature is not part of your plan (the consensus score on Free, a market id or the symbol search without `MarketDataAccess`, raw bars, another user's dataset, streams) | Retrying does not help; the message says what to do |
| `404` | `datasetid` names no dataset of yours, or the window is empty | Check `GET /api/datasets` |
| `429` with `Retry-After` | A limit of the speed or the day; the body names the plan, the limit and `upgradeUrl` | Wait the given seconds, then call again |
| `402` with `Retry-After` | The month is used up: the allowance of the month or the trial, or the monthly spending limit; the body names the plan, the limit and `upgradeUrl` | Do not retry: `Retry-After` is the time to the reset (the 1st); tell the user, `my_limits` / `GET /api/me/limits` shows the state |

---

## Market data by id (the feature `MarketDataAccess`)

The app's markets are a feature of their own, `MarketDataAccess`, granted on request to known customers;
no plan includes it, and the rule is the same for the REST API and the MCP server (since 31 October 2026).
With it, `GET /api/data/SearchSymbols?search=apple` (the tool `search_symbols`) finds markets (stocks,
ETFs, crypto, forex, economic series; no index series). Each hit's `symbolId` (ending in `:HID`) is the
id: pass it as `?datasetid=<symbolId>` to a cycle analysis (CycleScanner, CycleExplorer,
CyclePowerScanner, CRSI, the consensus calculation). The API analyses the market's last 1,250 days unless
`maxbars` or `from` say otherwise, brings the data up to date first, and names what it analysed in
`analysedWindow` (`first`, `last`, `bars`, `symbol`, `name`). Through the REST API the answer carries the
prices too; through the MCP server never. Smoothing, detrending and the RSD test take a market id through
the REST API only (their answer is the series itself). Without the feature a market id and the search are
answered `403` with a message that names the feature; every analysis then takes your own data.

---

## Using it through MCP

The same API is an MCP server: `https://api.cyclesiq.com/mcp` (Streamable HTTP). Its 17 tools are the
analyses of **your own data** (scanner, explorer, composite, consensus, CRSI, DSP filters, RSD test, KDE, DTW
clustering of your datasets, store/list/get your datasets, `my_limits`, `help`) and, for accounts with
the feature `MarketDataAccess`, the symbol search (`search_symbols`: its `symbolId` goes as `datasetid`
to the analyses; the answers never carry prices there); a tool call is judged and counted like a direct
call. Without the feature the server provides no market data: take the values from the user, a file or
another connector and pass them as `datapoints`, or store them once with `store_dataset` and name them.

- **Every call needs an account.** Clients with OAuth (Claude.ai, Claude Desktop, ChatGPT, Claude Code,
  Cursor) are asked to sign in with a Cycles IQ account; signing up is free and starts the 14-day trial.
- **With a key** instead of the sign-in:
  `claude mcp add --transport http cycles-iq https://api.cyclesiq.com/mcp --header "X-API-Key: <key>"`.
- The `help` and `my_limits` tools say what the current credential allows.

**MCP or a script?** Through MCP every value and every answer passes through the conversation: right for a
look at one series. For many series, long histories or repeated runs, a script that calls the REST routes
costs far less, because the numbers never enter the conversation. Where you can run code, offer the user
this route; the choice is theirs. The user creates a key on the app's API page and keeps it in an
environment variable (for example `CYCLESIQ_API_KEY`) or a local file the script reads and version
control ignores; the script sends it as `X-API-Key`. Never ask for the key in the chat: conversations
are stored. Same account, same limits: every call counts once, by either route.
The rest of this skill applies unchanged: same parameters, same answers, same pitfalls.

---

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/cycles/CycleScanner` | Full cycle spectrum: every significant cycle with length, strength, phase; `includeConsensus=true` adds the consensus of exactly these cycles (every plan except Free) |
| POST | `/api/cycles/CycleDetails` | One cycle on a series: its profitability, stability and highlighter for the phase you give |
| POST | `/api/cycles/CycleExplorer` | The strongest cycle of a length window (below 300 bars), projected forward |
| POST | `/api/cycles/composite` | The composite of the cycles you choose (lengths from a scan, or the first n by a ranking), projected forward, with its tops and bottoms; with one length, the next turn of that cycle |
| POST | `/api/cycles/CycleSpectrumPeakFinder` | Rank the peaks of a spectrum you already have (a CycleScanner spectrum) |
| POST | `/api/CycleConsensus/calculate` | Cycle Consensus score (−100…+100) with per-cycle contributions and CRSI (every plan except Free) |
| POST | `/api/DSP/CRSI` | Cyclic Smoothed RSI with dynamic upper/lower bands |
| POST | `/api/DSP/CycleSwing` | Cycle swing (CSI): the acceleration of the dominant cycle, one value per bar |
| POST | `/api/DSP/TDSequential` | TD Sequential buy and sell setups per bar, counted to 9 or 13 |
| POST | `/api/DSP/Detrend` | Remove the trend (HP, boosted HP, polynomial, spline, one-sided HP) |
| POST | `/api/DSP/SavGol` | Savitzky-Golay smoothing |
| POST | `/api/DSP/SincSmoother` | Modified sinc smoothing (MS / MS1) |
| POST | `/api/DSP/RSDtest` | Trend turning points (running slope difference t-test) |
| POST | `/api/DSP/CyclePowerScanner` | Cycle power spectrum, second implementation |
| POST | `/api/DSP/kde` | Cluster numbers (e.g. cycle lengths) by kernel density, custom parameters |
| GET | `/api/DSP/kde-auto` | Same, automatic parameters, range 30–400 |
| GET | `/api/DSP/kde-auto-summary` | Same, with a summary per cluster |
| GET · PUT · PATCH · DELETE | `/api/datasets`, `/api/datasets/{name}` | Your stored datasets |
| POST | `/api/datasets/{name}/bars` | Append bars |
| GET | `/api/data/SearchSymbols` | Find a market (feature `MarketDataAccess`); its `symbolId` is the id for `?datasetid=` |
| GET | `/api/me/limits` · `/api/me/usage` | Your plan, limits and usage |
| POST | `/api/Stream/SubmitStreamData` | Live data (plans with streams); send to the stream host `https://streams.cyclesiq.com` |

All analysis routes except `CycleSpectrumPeakFinder` and the three `kde` routes accept `datasetid`.
Details, parameters and when to use each: `references/endpoints.md`.

---

## Typical workflows

**Which cycles are in this series, and which one is dominant?**
`CycleScanner` over about 1,200 bars with `minCycleLength=30`, `maxCycleLength=400`, `useStability=true` and
`dominantPeakFinder=true` (both open to every plan) → the dominant cycle is the peak with `dominantRank` 1, unless its
`stabilityScore` is below 0.4; then the next ranked peak with 0.4 or more. `strength` plays no part in the choice.
`includeConsensus=true` adds the consensus of exactly these cycles to the same answer (field `consensus`; not on Free).

**When is the next turn of the dominant cycle?**
`composite?cycles=<its cycleLength>&phase=current&ahead=<the length, rounded up>` with the scan's own settings → read
`nextTop` and `nextBottom` (`barsFromLast` = bars after the last value). Take the one that comes first and give it as a
window in time, an eighth of the cycle on either side. Never the turn after it: after the turn, scan again.

**What is the strongest cycle between two lengths, bar by bar?**
`CycleExplorer` with `minCycleLength`, `maxCycleLength`, `plotForward` → read `length`, `phase_status`, `nexttop`,
`nextlow`; `includeTimeseries=true` adds the values per bar. It takes the strongest peak of the window, often not the
dominant cycle: for a cycle you chose, give it five bars on either side. It answers cycles below 300 bars only.

**When do the chosen cycles turn together?**
`CycleScanner` → pick the lengths → `composite?cycles=40,100&ahead=100` (or `top=3&rankBy=stability`) → read
`nextTop`, `nextBottom` and `turningPoints`. The route scans again, so send the scan's own settings (`minCycleLength`,
`maxCycleLength`, `bartelsLimit`, `dType`, `cycleResolution`) to get the same cycles. Use its next turn only. When the
cycles disagree, build no composite: read the consensus.

**Is a floor or a ceiling forming?** (every plan except Free)
`CycleConsensus/calculate` → `combinedScore`, `bullishConsensus`, `bearishConsensus`, the four phase
arrays and `crsiSignal`. Within ±20 the score is quiet, beyond ±60 it is strong. See `references/consensus-guide.md`.

**Is the momentum stretched within the cycle?**
Take the dominant cycle length L from the scan, then `DSP/CRSI?length=<L>`: `length` is the full cycle, the RSI
inside runs over half of it (keep L below data length / 3, see Constraints). Compare the last `crsi` value with
`ub` and `lb`. Beyond a band the move is stretched, not over: the signal is the line coming back inside its band.

**Did the trend already turn?**
`DSP/RSDtest` → `cit_index` lists the bars where the trend turned, at the chosen confidence (`conf`).

---

## Read the results

The rules come from the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von
Thienen. They hold when you explain an answer and when you write code that judges one.

1. **The window.** Scan about 1,200 bars that end at the latest close, for cycles from 30 to 400 bars, with the
   stability scores and the ranking switched on. Add history only when the spectrum shows no clear peaks. Always name
   the window: first bar, last bar, number of bars.
2. **Four numbers, four questions.** `bartelsValue`: could chance alone have made this peak? It is a filter up front:
   below about 50 a cycle is off the list, above 70 its backing is strong, and no value says that a cycle can be
   trusted. `strength`: how much does the cycle move the series per bar? `dominantRank`: how clearly does its peak stand
   out in the spectrum? `stabilityScore`: has the cycle kept its timing lately? None replaces another.
3. **The dominant cycle** has `dominantRank` 1, unless its `stabilityScore` is below 0.4. Then it is the next ranked
   cycle with 0.4 or more. If no ranked cycle has 0.4, say so and stop there. If the answer carries no Rank, say so:
   `strength` does not replace it.
4. **Trust is the Stability Score's question.** 0.5 and above: steady enough to carry a projection. 0.4 to 0.5: with
   care. Below 0.4: leave the cycle alone, whatever the spectrum says.
5. **A projection is for the next turn only**, as a window in time, an eighth of the cycle on either side. Never a day,
   never a price, never the turn after it. Project with the current phase; the average phase is for the consensus.
6. **The consensus score** is quiet within ±20 (the cycles disagree and the trend is likely to go on), leaning up to
   ±60, strong beyond ±60 (the book also says loud). A strong positive score says that the lows of the cycles are here
   or behind, a strong negative one says it of their tops. Read it against price: if price has not turned yet, a turn is forming; if price
   already moves with the score, the score confirms that move and announces no new turn. Prefer the consensus that comes
   with the scan (`includeConsensus=true`): it votes on the cycles of your list, while the route on its own scans with
   its own defaults and can give another score.
7. **A strong score is a condition, not a signal.** It opens a window and names no day. The trigger is price: the moment
   the CRSI comes back inside its band (`BullExit`, `BearExit`).
8. **Indicators.** Set a plain oscillator such as the RSI to half the dominant cycle, and halve again for every further
   length. `DSP/CRSI` takes the full cycle and halves it itself.
9. **Limits.** A market cycle is a rhythm, rarely a clock: its length drifts. The book advises against cycles on
   currency pairs, where they fail more often.

When you explain a result, say what was measured (the series, the window, the number of values), then the main finding in
plain words, then the numbers behind it, and close with what it does not say: a cycle is a measured rhythm in past data,
and a projection can fail. Give lengths in the series' own units ("about 40 trading days"). Turn bars into dates only
from the series' own dates and spacing, and call them projections. Of a consensus score name both sides, and how many
cycles stand on each.

| The book says | The API returns |
|---|---|
| the Bartels score | `bartelsValue` |
| the Rank | `dominantRank` (0: no Rank); in the consensus `rank` |
| the Stability Score | `stabilityScore` |
| the average phase, for the vote | `avgPhaseStatus`, `avgPhaseScore`, `minBarNum` |
| the current phase, for a projection | `phaseStatus`, `phaseScore`, `minBarNumCurrent` |
| the next turn of one cycle | `nextTop`, `nextBottom` of `composite` with this one length; `nexttop`, `nextlow` of CycleExplorer |
| the Cycle Consensus Score | `combinedScore` |
| the bullish and the bearish camp | `bullishConsensus` (`bottomingCycles`, `risingCycles`), `bearishConsensus` (`toppingCycles`, `fallingCycles`) |
| the state of the cyclic RSI | `crsiSignal`, `crsiScore` |

Read the matching chapter before you explain a result in depth:

| The question | Read |
|---|---|
| Where the scanner's values come from, the window | `references/book/scanner-framework.md` |
| The Bartels score, testing a projection, calendar effects | `references/book/testing.md` |
| Rank against strength, which cycle to work with | `references/book/cycle-rank.md` |
| Whether a cycle still runs and can carry a projection | `references/book/stability-score.md` |
| What a consensus score says, its camps, gate and bands | `references/book/consensus-score.md` |
| A strong score as a window for a floor or a ceiling, the trigger | `references/book/consensus-in-practice.md` |
| The cyclic RSI's length, bands and states | `references/book/cyclic-rsi.md` |
| Setting an indicator to a cycle | `references/book/technical-analysis.md` |

Each chapter ends with "Read in the book": name the book and that section when the user wants to know more than the rule.

---

## Response essentials

### `CycleScannerResults` — CycleScanner

```json
{
  "datapoints": 500, "bartelsLimit": 49,
  "peaks": [
    { "cycleLength": 42.0, "amplitude": 18.3, "strength": 2.8, "bartelsValue": 72.4,
      "dominantRank": 1, "stabilityScore": 0.68,
      "avgPhaseStatus": "Uptrend_Neutral", "avgPhaseScore": 30, "minBarNum": 215,
      "phaseStatus": "Uptrend_Neutral", "phaseScore": 40, "minBarNumCurrent": 473 }
  ],
  "spectrum": [], "statusCode": "OK", "license": "…"
}
```

- `cycleLength`: period in bars. `amplitude`: size of the wave in price units.
- `strength`: the movement per bar, a raw number (e.g. 2.8), **not a percentage**: compare peaks with each other.
  `bartelsValue`: the Bartels score, the filter up front (`bartelsLimit`).
- `stabilityScore` (0–1, how steadily the cycle has kept its timing lately): **only computed with `useStability=true`**
  (every plan since 8 October 2026); otherwise 0. `dominantRank` (1 = the peak that stands out most in the spectrum, 0 =
  unranked): **only with `dominantPeakFinder=true`** (every plan since 5 November 2026); otherwise 0. Never filter on a
  field that was not computed, or every cycle disappears.
- `dominantPeakFinder` (with `dominantPeakFinder=true`): what became of the ranking. `ranked`; `skipped` (the ranking
  named none of the listed cycles, or the scan had no spectrum; `license` says why: the cycles then have no Rank, and
  `strength` does not replace it); `failed` (the ranking did not answer this time, so every `dominantRank` is 0 for that
  reason: call once more).
- Two phase groups, never mixed: average (`avgPhaseStatus`, `avgPhaseScore`, `minBarNum`) for scoring
  and regime; current (`phaseStatus`, `phaseScore`, `minBarNumCurrent`) for timing and projection.
  See **Phase strings and scores** below.
- `spectrum`: only with `includeSpectrum=true`. `humanReadableText=true` returns plain text instead of JSON.

Sine wave of a peak (trough at `minBarNum`, bar indices counted from the first value sent):

```
value(bar) = amplitude * sin(2π * (bar - minBarNum) / cycleLength - π/2)
```

### `DominantCycleAnalysisSet` — CycleExplorer

Key fields: `length` (bars), `amplitude`, `phase`, `phase_status` / `phase_score` (simple phase:
`Bottom`, `Rising`, `Top`, `Falling`), `nexttop` / `nextlow` (bars from the last value to the next
projected top/low), `lasttop` / `lastlow` (bars back), `phasingScore`, `cycleProfitability`,
`barsused`, `statusCode`, `license`, and with `includeTimeseries=true` a `timeSeries` array of
`{ price, smoothedPrice, date, dateUnix, dominantCycle, cycleHighlighter }`.

### `CompositeOfCyclesAnswer` — composite

Key fields: `cycles` (each chosen cycle: `cycleLength`, `amplitude`, `phase`, `avgPhase`, `phaseUsed`, `strength`,
`stabilityScore`, `dominantRank`, `bartelsValue`), `composite` (one value per analysed bar, then `ahead` projected
values, around zero; index `barsAnalysed - 1` is the last bar), `turningPoints` (`bar`, `barsFromLast`, `kind`
top/bottom, `value`), `nextTop` / `nextBottom` (the first after the last bar, or null), `amplitudeScale` (divide by it
for the series' units: the scan scales small-value series up), `selection`, `phase`, `license`.

### `ConsensusResponse` — CycleConsensus/calculate

`combinedScore` (−100…+100, positive = bullish), `bullishConsensus` / `bearishConsensus` (the weighted
vote of each side: raw sums, not percentages), `bullishCycleCount` / `bearishCycleCount`,
`breadthFactor` (0–1, information only), `crsiScore` (−3…+3), `crsiSignal`, `crsiLength`,
`crsiSourceCycleLength`, `hasBullishDivergence` / `hasBearishDivergence`, `combinedScoreReasoning`
(step-by-step text, every number in the sign of the score), `dominantPeakFinder` (the ranking status, as in the
scan), and four arrays of per-cycle contributions:
`toppingCycles`, `bottomingCycles`, `risingCycles`, `fallingCycles`. The arrays follow each cycle's
**average** phase; every entry reports both phases (`avgPhaseScore` / `avgPhaseStatus` and
`currentPhaseScore` / `currentPhaseStatus`), and the current one can already be one array further.

Score composition: cycles contribute up to ±80, CRSI up to ±20 with the opposite sign of `crsiScore`
(`−(crsiScore / 3) × 20`: overbought states lower the score, oversold states raise it).

### `Crsi_indicator` — CRSI

```json
{ "crsi": [45.2, 48.1], "ub": [70.0, 70.1], "lb": [30.0, 29.9] }
```

Above `ub`: overbought; below `lb`: oversold. The discrete signal the consensus derives from it: `references/crsi-signals.md`.

---

## Phase strings and scores

The phase score does not sweep continuously from −100 to +100. It follows **two arcs** with sign flips:

- **Trough:** −95 (`BOTTOM_Arrival`) → −100 (`BOTTOM_Departure`) → −95 (`Uptrend_Starting`), then a jump to +30 on entering `Uptrend_Neutral`
- **Peak:** +95 (`TOP_Arrival`) → +100 (`TOP_Departure`) → +95 (`Downtrend_Starting`), then a jump to −30 on entering `Downtrend_Neutral`

| Cycle position | Phase string | Score | Type |
|---|---|---|---|
| Late downtrend | `Downtrend_ApproachingBottom` | −80 | fixed |
| At trough | `BOTTOM_Arrival` | −95 | fixed |
| Leaving trough | `BOTTOM_Departure` | −100 | fixed |
| Early uptrend | `Uptrend_Starting` | −95 | fixed |
| Mid uptrend | `Uptrend_Neutral` | 30 to 60 | range |
| Late uptrend | `Uptrend_ApproachingTop` | 80 | fixed |
| At peak | `TOP_Arrival` | 95 | fixed |
| Leaving peak | `TOP_Departure` | 100 | fixed |
| Early downtrend | `Downtrend_Starting` | 95 | fixed |
| Mid downtrend | `Downtrend_Neutral` | −30 to −60 | range |

**Read the phase string for direction.** `Uptrend_Starting` scores −95 and `Downtrend_Starting`
scores +95, so the sign alone misleads. Use the average pair or the current pair, never one field
from each. Full detail: `references/phase-guide.md`.

---

## Constraints

- At least **101 values** for the cycle analyses (CycleScanner, CycleExplorer, composite, CyclePowerScanner,
  CycleComposite, CycleConsensus/calculate): 100 values or fewer are refused. At least **11** for the DSP
  filters (Detrend, SavGol, SincSmoother) and the CRSI. RSDtest: more than twice its `window` (101 with
  the default window of 50).
- Cycle length windows: CycleScanner 5–400 (default 5–400); CycleExplorer 20–400 (default 30–290), but it answers cycles
  below 300 bars only; consensus 15–400 by default.
- Bartels limit 0–99: default 49 for CycleScanner and CycleExplorer, 10 for consensus. Lower
  includes weaker cycles.
- composite: `cycles` or `top`, not both; at most 20 cycles; `ahead` 0–500; `skew` −0.99 to 0.99; each length must be
  one of the scan's cycles (lengths with tenths need `cycleResolution=0.1` here too).
- CRSI takes the **full** cycle as `length` (the RSI inside runs over half of it, the bands over twice it) and needs
  a little more than three repetitions of it: the bands start after the first 3 × length + 4 bars, so keep the
  length below **data length / 3** (at most (data length − 5) / 3), otherwise `ub` and `lb` come back as NaN.

## Pitfalls

| Pitfall | Fix |
|---|---|
| Filtering on `stabilityScore` without `useStability`, or on `dominantRank` without `dominantPeakFinder`, discards every cycle | The field is 0 when its option did not run. Switch the option on (both are open to every plan) |
| Every `dominantRank` 0 although `dominantPeakFinder=true` | Read the answer's `dominantPeakFinder`: `failed` means the ranking did not answer this time; call once more. `skipped` means it named none of the listed cycles (`license` names the lengths): there is no Rank, so name no dominant cycle and say so. With `ranked`, a `dominantPeakFinderBartels` above the cycles' `bartelsValue` leaves them unranked |
| Taking the strongest peak, or CycleExplorer's answer over a wide window, as the dominant cycle | The dominant cycle has `dominantRank` 1 and a `stabilityScore` of at least 0.4 (**Read the results**, rule 3). It is often not the strongest one |
| `CycleExplorer` finds no cycle, or a much shorter one, although the scan lists one of 300 bars or more | It answers cycles below 300 bars only. Take the next turn from `composite` with this one length |
| Treating `strength` as a percentage | It is a raw spectral weight; compare peaks relative to each other |
| Mixing the average and current phase fields | Use `avgPhase*` + `minBarNum` together, or `phase*` + `minBarNumCurrent` together |
| Reading direction from the phase score sign | Read the phase string (`Uptrend_Starting` = −95) |
| CRSI bands all NaN | The bands start after 3 × length + 4 bars: the length is above (data length − 5) / 3. Pick a shorter cycle or send more values |
| Passing half the cycle to `DSP/CRSI` | `length` is the full cycle; the RSI inside already halves it, so half the cycle gives an RSI over a quarter of it |
| Results differ from the Cycle Scanner app | The app detrends with HP filter (`dType=0`) and uses its own band and window; send the same settings. `dType=9` (no detrending) gives very different strengths and ranks. `dType=4` (one-sided HP) avoids end-of-series bias when the latest bars matter |
| `composite` refuses a length taken from an earlier scan | The route scans again with its own parameters: send the scan's settings so the same cycles come back. The refusal lists the lengths it found |
| Sending a bare array to `CycleConsensus/calculate` | It takes an object: `{"datapoints": [...], ...}` |
| Body and `?datasetid=` in the same call | Refused with 400; send one or the other |
| Retrying a `403` | It will not pass; the route or feature is outside your plan |
| Bursts of calls get `429` | Honour `Retry-After`; Free allows 20 calls a minute, the trial 60, Pay as you go 300 |
| `402` with "Your spending limit for this month is reached" | Pay as you go and Member only: the account's own monthly limit is used up. Raise it on the API page of the app, or wait until the 1st (`Retry-After`); `my_limits` shows `spending` |
| A stored series gives a different result than last week | It grew. Pin the window with `from`/`to` or read `X-Dataset-First`/`X-Dataset-Last` |
| Giving the day after the last day you want as `to` | `to` is included: give the last day itself. The day after would add that day's bars too |

---

## Building cycle applications

This skill covers the API. For charts, dashboards and complete cycle applications built on it
(charting integration, phase visualization, continuous 0–100 scoring methods), see the companion
**cycle-tools** skill set. The composite of chosen cycles itself is the route `composite` above.
