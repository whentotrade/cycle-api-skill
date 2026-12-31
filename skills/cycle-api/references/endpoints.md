# Cycles IQ API — Endpoint Reference

Base URL: `https://api.cyclesiq.com` · Auth: `X-API-Key: <key>` header on every call (every call needs an account).
Checked against the live Swagger document on 2026-09-30. For exact types the live schema is
authoritative: https://api.cyclesiq.com/specs/index.html?url=/apidocs/v1/swagger.json

## Contents

1. [Supplying data: body or `datasetid`](#1-supplying-data-body-or-datasetid)
2. [CycleScanner](#2-cyclescanner)
3. [CycleExplorer](#3-cycleexplorer)
4. [CycleSpectrumPeakFinder](#4-cyclespectrumpeakfinder)
5. [CycleConsensus/calculate](#5-cycleconsensuscalculate)
6. [CRSI](#6-crsi)
7. [Detrend](#7-detrend)
8. [SavGol](#8-savgol)
9. [SincSmoother](#9-sincsmoother)
10. [RSDtest](#10-rsdtest)
11. [CyclePowerScanner](#11-cyclepowerscanner)
12. [KDE clustering](#12-kde-clustering)
13. [Datasets](#13-datasets)
14. [Limits and usage](#14-limits-and-usage)
15. [SubmitStreamData](#15-submitstreamdata-streaming-tiers)
16. [Status codes](#16-status-codes)
17. [SearchSymbols and market ids](#17-searchsymbols-and-market-ids)
18. [CycleDetails](#18-cycledetails)
19. [CycleSwing](#19-cycleswing)
20. [TDSequential](#20-tdsequential)
21. [composite](#21-composite)

---

## 1. Supplying data: body or `datasetid`

Every route in sections 2, 3 and 5–11 takes its series in one of two ways:

- **Body:** a JSON array of numbers, oldest first: at least 101 values for sections 2, 3, 5 and 11, at
  least 11 for sections 6 to 9, more than twice the `window` for section 10 (101 with the default)
  (`CycleConsensus/calculate`: an object with `datapoints`, see section 5).
- **`?datasetid=NAME`:** the name of one of your own datasets (stored with `PUT /api/datasets/{name}`,
  uploaded in the app, or one of your streams). Leave the body out.

Window parameters, only with `datasetid`:

| Param | Type | Meaning |
|---|---|---|
| `maxbars` | int | Only the last n bars |
| `from` | string | Start of the window, **included**: the bar at this moment or the first one after it. A date alone is 00:00:00 UTC of that day; a time keeps its time, an offset (`+02:00`) is honoured, a time without one is UTC |
| `to` | string | End of the window, **included**: the bar at this moment or the last one before it. A date alone is 23:59:59 UTC of that day, so `to=2019-09-30` ends with the bar of 30 September; a time keeps its time (`to=2019-09-30T12:00:00Z` ends at noon, for intraday datasets), an offset is honoured, a time without one is UTC. A value that is no date: `400` |

With `datasetid` the answer carries four headers: `X-Dataset-Id`, `X-Dataset-Bars`,
`X-Dataset-First`, `X-Dataset-Last`. Body and `datasetid` together: `400`. Unknown dataset or empty
window: `404`.

---

## 2. CycleScanner

**POST** `/api/cycles/CycleScanner`

The full cycle spectrum of a series: every cycle that passes the Bartels significance test, with
length, amplitude, strength and phase.

**Use it when** you want to know which cycles are present, compare them, or pick the dominant ones
for projection, CRSI tuning or a composite.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `minCycleLength` | int | `5` | Shortest cycle to scan (min 5) |
| `maxCycleLength` | int | `400` | Longest cycle to scan (max 400) |
| `bartelsLimit` | int | `49` | Minimum Bartels score for a cycle to be listed (0–99) |
| `dType` | int | `0` | Detrending before the scan: 0 HP filter, 1 boosted HP, 2 spline, 3 polynomial, 4 one-sided HP (Kalman), 9 none |
| `epf` | bool | `false` | Endpoint flattening |
| `savgolSmoothing` | bool | `false` | Savitzky-Golay smoothing before the scan |
| `savgolSmoothingSpectrum` | bool | `false` | Smooth the spectrum after the scan |
| `sortByStrength` | bool | `true` | Sort peaks by strength (`false`: by amplitude) |
| `cycleResolution` | number | `1.0` | Spectrum step: `1.0` or `0.1` |
| `amplitudeMulti` | number | `1.0` | Multiplier for series with very small values (e.g. forex) |
| `useStability` | bool | `false` | Stability score per cycle, 0–1 (every plan since 8 October 2026) |
| `dominantPeakFinder` | bool | `false` | Rank peaks by the shape of the spectrum (every plan since 5 November 2026) |
| `dominantPeakFinderBartels` | int | `0` | With `dominantPeakFinder`: a rank only for a cycle whose `bartelsValue` reaches this (the Cycle Scanner app uses its setting, 10); 0 = every cycle the finder names |
| `includeSpectrum` | bool | `false` | Return the full spectrum array |
| `humanReadableText` | bool | `false` | Return plain text instead of JSON |
| `includeConsensus` | bool | `false` | Add `consensus`: the Cycle Consensus (the answer of `CycleConsensus/calculate`) of exactly the cycles returned, their stability scores and ranks included. Ask for `useStability` too, or the consensus weighs stability scores of 0 (`license` says so). Not with `humanReadableText`. Every plan except Free: there the scan answers without it, and `license` says so. Rated 3 + 10 tokens |

**Answer: `CycleScannerResults`**

| Field | Meaning |
|---|---|
| `peaks` | The cycles found (`CycleData`, below) |
| `datapoints` | Number of values analysed |
| `bartelsLimit`, `range`, `sortedBy`, `cycleStart`, `cycleEnd`, `cycleResolution`, `usedAmplitudeMulti` | Settings used |
| `spectrum` | Spectrum amplitudes (with `includeSpectrum=true`) |
| `peaksString` | Short text summary of the peaks |
| `statusCode` | `OK` for a result. A failed analysis (too few values, no cycle) comes with HTTP 400 and the reason here |
| `license` | Notes on a ranking that named none of the listed cycles ("Dominant PeakFinder skipped: the ranking named …"), a ranking that did not answer, a consensus without stability scores, or a plan without the consensus score |
| `dominantPeakFinder` | With `dominantPeakFinder=true`: what became of the ranking. `ranked`; `skipped` (the ranking named none of the listed cycles, or the scan had no spectrum; `license` says why: the cycles then have no Rank, and `strength` does not replace it); `failed` (the ranking did not answer this time, every `dominantRank` is 0 for that reason: call once more). Left out otherwise |
| `consensus` | With `includeConsensus=true`: the `ConsensusResponse` of these cycles (section 5); left out otherwise, and on Free (`license` says so) |

**`CycleData` (one peak)**

| Field | Meaning |
|---|---|
| `cycleLength` | Period in bars |
| `amplitude` | Size of the wave in the units of your values |
| `strength` | How much the cycle moves the series per bar: a raw number, **not a percentage**. Compare peaks with each other |
| `bartelsValue` | The Bartels score, a filter up front: it filters out what chance alone could have made. It does not say that a cycle can be trusted |
| `dominantRank` | The Rank: 1 = the peak that stands out most in the spectrum, 0 = unranked. Needs `dominantPeakFinder`, otherwise 0 (the answer's `dominantPeakFinder` says why) |
| `stabilityScore` | 0–1, how steadily the cycle has kept its timing lately. Needs `useStability` (every plan), otherwise 0 |
| `avgPhaseStatus`, `avgPhaseScore`, `avgPhase`, `minBarNum` | Average phase group: phase fitted across all repetitions. `minBarNum` = bar index of a trough |
| `phaseStatus`, `phaseScore`, `phase`, `minBarNumCurrent` | Current phase group: phase fitted to the recent bars only |
| `cyclesBack`, `avgPhaseTotalBars` | How much history the phase fit used |
| `enabled`, `plot` | Display flags used by the app |

Never mix the two phase groups; see `phase-guide.md`.

**Reading it:** the dominant cycle has `dominantRank` 1, unless its `stabilityScore` is below 0.4; then it is the next
ranked cycle with 0.4 or more. `strength` plays no part in the choice. If the answer carries no Rank, name no dominant
cycle and say so. Never filter on a field whose option did not run (it is 0).

---

## 3. CycleExplorer

**POST** `/api/cycles/CycleExplorer`

The strongest cycle within a length window, with its current phase and a forward projection. Cycles of 300 bars and more
are not answered, whatever `maxCycleLength` says.

**Use it when** you want one cycle with its simple phase and, on request, its values bar by bar. The route takes the
strongest peak of the window by itself: for a cycle you chose from a scan, give it five bars on either side. For the next
turn of a chosen cycle of any length use `composite` with this one length (section 21).

| Param | Type | Default | Meaning |
|---|---|---|---|
| `minCycleLength` | int | `30` | Shortest cycle to consider (min 20) |
| `maxCycleLength` | int | `290` | Longest cycle to consider (max 400; cycles of 300 bars and more are not answered) |
| `bartelsLimit` | int | `49` | Minimum Bartels score (0–99) |
| `plotForward` | int | `100` | Bars to project the cycle into the future |
| `dynamicInSampleMethod` | bool | `false` | In-sample range based on the cycle length |
| `savgolSmoothing` | bool | `false` | Savitzky-Golay smoothing before the analysis |
| `includeTimeseries` | bool | `false` | Add bar-by-bar values (`timeSeries`) |

**Answer: `DominantCycleAnalysisSet`**

| Field | Meaning |
|---|---|
| `length`, `amplitude` | The strongest cycle of the window |
| `phase_status`, `phase_score` | Simple phase: `Bottom`, `Rising`, `Top`, `Falling` (see `phase-guide.md` §5) |
| `phase`, `minbaroffset` | Phase position and offset of the cycle low |
| `nexttop`, `nextlow` | Bars from the last value to the next projected top / low. Use the one that comes first, as a window: an eighth of the length on either side |
| `lasttop`, `lastlow` | Bars back to the last top / low |
| `phasingScore`, `cycleProfitability` | Quality scores of the detected cycle (higher is better) |
| `barsused`, `barsAvailable`, `analysisStartDate`, `analysisEndDate`, `currentPrice` | Window and last value |
| `timeSeries` | With `includeTimeseries=true`: `{ price, smoothedPrice, date, dateUnix, dominantCycle, cycleHighlighter }` per bar |
| `statusCode`, `license` | `OK` for a result, and notes on skipped steps. A failed analysis comes with HTTP 400 and the reason in `statusCode`: 100 values or fewer, or no cycle between the lengths at the Bartels limit (widen the range or lower the limit). The same object, zeros elsewhere; a failed call costs no tokens |

The answer also has `stabilityScore`, `bullishConsensus`, `bearishConsensus`, `combinedScore` and
`usedDominantRank`; treat them as informational (they depend on the stability and ranking steps).

---

## 4. CycleSpectrumPeakFinder

**POST** `/api/cycles/CycleSpectrumPeakFinder`

Ranks the peaks of a spectrum you already have by their visual shape. Every plan since 5 November 2026.
Takes no `datasetid`.

**Use it when** you ran `CycleScanner` with `includeSpectrum=true` and want the dominant peaks judged
the way an analyst reads a spectrum plot.

Body (`FindPeaksSend`):

```json
{ "spectrum": [0.1, 0.4, 1.2, ...], "cycleStart": 5, "cycleEnd": 400, "cycleResolution": 1.0 }
```

Send a CycleScanner spectrum with its own `cycleStart`, `cycleEnd` and `cycleResolution`: the scanner's steps 1.0,
0.99, 0.1 or 0.01, an axis within 0 to 400, at least 101 points and at most the axis' points, no NaN or Infinity.
Anything else is refused with HTTP 400 and the reason, and so is a spectrum without dominant peaks.

Answer (`PeaksFinderResults`): `cyclingScore`, `cyclingRating`, `peaks_dominant` (the dominant cycle
lengths), `peaks` (all peaks, as positions in the spectrum padded with zeros below `cycleStart`).

---

## 5. CycleConsensus/calculate

**POST** `/api/CycleConsensus/calculate`

Every plan except Free. On Free the answer is `403` with `"group": "consensus"`: read the cycles' phases and the CRSI
instead, and tell the user that there is no score.

One score from −100 to +100 that says on which side the weight of the cycles stands (minus: the topping and the falling
cycles; plus: the bottoming and the rising ones), with the CRSI as a term.

**Use it when** you want to know whether a floor or a ceiling is forming. Within ±20 the score is quiet, beyond ±60 it is
strong; read it against price. Full interpretation: `consensus-guide.md`.

Body (`ConsensusRequest`), **an object, not a bare array**:

| Field | Type | Default | Meaning |
|---|---|---|---|
| `datapoints` | number[] | — | Closes, oldest first, at least 101 (the consensus scans with CycleScanner, which refuses 100). Leave out when you use `?datasetid=` |
| `bartelsLimit` | int | `10` | Minimum Bartels score |
| `minCycleLength` | int | `15` | Shortest cycle |
| `maxCycleLength` | int | `400` | Longest cycle (max 400) |
| `savgolSmoothing` | bool | `false` | Smoothing before the scan |
| `includeCrsi` | bool | `true` | Add the CRSI term to the score |

Pipeline inside: CycleScanner (HP filter detrending) → stability scoring → dominant peak detection →
consensus → CRSI.

Answer (`ConsensusResponse`): `combinedScore`, `bullishConsensus`, `bearishConsensus`,
`bullishCycleCount`, `bearishCycleCount`, `breadthFactor`, `crsiScore`, `crsiSignal`, `crsiLength`,
`crsiSourceCycleLength`, `hasBullishDivergence`, `hasBearishDivergence`, `combinedScoreReasoning`,
`dominantPeakFinder`, and four arrays of `CycleContributionDto`: `toppingCycles`, `bottomingCycles`,
`risingCycles`, `fallingCycles`. Field meanings: `consensus-guide.md`.

With `?datasetid=`, `maxbars`, `from` and `to` choose the window (section 1); the answer is the consensus at the
last bar of the window, so a walk-forward test moves `to` one bar at a time.

---

## 6. CRSI

**POST** `/api/DSP/CRSI`

Cyclic Smoothed RSI: an RSI tuned to a cycle, with dynamic upper and lower bands.

**Use it when** you want to know whether momentum within the current cycle is stretched
(overbought/oversold) or turning.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `length` | int | `30` | The **full** length of the dominant cycle in bars, not the RSI period: the RSI inside runs over half of it (rounded down), the bands over twice it |

Answer (`Crsi_indicator`): `{ "crsi": [...], "ub": [...], "lb": [...] }`, one value per input bar.
CRSI above `ub` = overbought, below `lb` = oversold. Beyond a band the move is stretched, not over; the signal is the
line coming back inside its band (the Exit states in `crsi-signals.md`).

Pass the cycle itself: half the cycle gives an RSI over a quarter of it. The CRSI inside the Cycle Consensus is
this route with `length = crsiLength`, which is half its source cycle (`consensus-guide.md`).

The bands start after the first 3 × length + 4 bars, a little more than three repetitions of the cycle. With a
longer length `ub` and `lb` are all NaN while `crsi` stays valid. Example: with 583 values the longest cycle with
bands is 192 bars, and its bands cover only the last 3 bars.

---

## 7. Detrend

**POST** `/api/DSP/Detrend`

Separates trend and cycle. Returns the cyclic component (default) or the trend.

**Use it when** you want to see or chart the cycles without the trend, or feed a detrended series
into your own analysis.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `dtype` | int | `0` | 0 HP filter, 1 boosted HP, 2 polynomial fit, 3 cubic spline, 4 one-sided HP (Kalman), 9 none |
| `lbda` | int | `0` | HP lambda (0 = automatic) |
| `ret` | bool | `false` | `false`: cyclic component, `true`: trend component |

Answer: number array, same length as the input.

Note: the live schema numbers the Detrend types 2 = polynomial, 3 = spline, while CycleScanner's
`dType` lists 2 = spline, 3 = polynomial. If you depend on 2 or 3, check both results.

---

## 8. SavGol

**POST** `/api/DSP/SavGol`

Savitzky-Golay smoothing.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `sidelength` | int | `16` | Half window; window = 2 × sidelength + 1 |
| `degree` | int | `4` | Polynomial degree |

Answer: smoothed number array, same length as the input.

---

## 9. SincSmoother

**POST** `/api/DSP/SincSmoother`

Smoothing with a modified sinc kernel (Schmid & Diebold); less ringing than Savitzky-Golay.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `m` | int | `16` | Kernel half-width |
| `degree` | int | `4` | Degree |
| `isMS1` | bool | `false` | `true`: MS1 variant, `false`: MS |

Answer: smoothed number array.

---

## 10. RSDtest

**POST** `/api/DSP/RSDtest`

Running slope difference t-test: finds the bars where the trend turned (change in trend, CIT).

**Use it when** you want dated trend turns in the past, e.g. to check how well cycle tops and lows
lined up with real turns.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `window` | int | `50` | Bars before and after each test point |
| `conf` | int | `80` | Confidence level in %: 68, 80, 90 or 95 |
| `denoise` | bool | `true` | Denoise before testing |
| `border` | bool | `false` | Include the series borders |
| `ftrend` | bool | `false` | Return the final trend slope |
| `ret_type` | int | `3` | 1 full, 2 CIT indices only, 3 CIT indices + result series |

Answer (`RSD_Series`): `cit_index` (bar indices of trend turns), `cit_confidence_level`,
`final_trend_slope`, `final_trend_cit_distance`, `values` (per bar: `x`, `y`, `y2`, `ts`, `cit`,
`cit_type`, `confidence_level`), `yin`, `yout`, `ts`.

---

## 11. CyclePowerScanner

**POST** `/api/DSP/CyclePowerScanner`

A second spectrum implementation. Same idea as CycleScanner, fewer options (no detrending choice,
no ranking or stability steps). Answers with a JSON string in the shape of `CycleScannerResults`; parse it.

Params: `minCycleLength` (default 5), `maxCycleLength` (400), `bartelsLimit` (49), `amplitudeMulti`,
`cycleResolution`, `savgolSmoothing`, `savgolSmoothingSpectrum`, `sortByStrength`,
`includeSpectrum`, `humanReadableText`.

Prefer CycleScanner unless you are comparing the two.

---

## 12. KDE clustering

Groups numbers that lie close together, typically cycle lengths from several scans (e.g. 42, 43, 41
and 84, 85 form two clusters). No `datasetid`.

**Use it when** you scanned several series or windows and want the cycle lengths that recur.

- **POST** `/api/DSP/kde` with body `{ "values": [42.0, 43.5, 84.0, 41.0, 85.5], "gridSize": null, "minDensityDrop": null }`
  → `number[][]`, one array per cluster.
- **GET** `/api/DSP/kde-auto?values=42,43,84,41,85` → `number[][]`, automatic settings, range 30–400.
- **GET** `/api/DSP/kde-auto-summary?values=42,43,84,41,85` → per cluster
  `{ median, count, center, values, distinctValues }`.

---

## 13. Datasets

Your own stored series, for use with `?datasetid=`.

| Method | Path | Does |
|---|---|---|
| GET | `/api/datasets` | List your datasets and your quota |
| GET | `/api/datasets/{name}` | One dataset with its bars; optional `from` and `to` (both included; a date alone is the whole UTC day, a date-time keeps its time) and `maxbars` |
| PUT | `/api/datasets/{name}` | Create or replace. Body: `[{ "dateUnix": 1758672000, "close": 101.2 }, ...]` |
| POST | `/api/datasets/{name}/bars` | Append bars (same body). Bars before the first or after the last are added; the last bar may be corrected |
| PATCH | `/api/datasets/{name}` | Body `{ "isPrivate": true }` or `false`. Private: only you read it |
| DELETE | `/api/datasets/{name}` | Delete; frees the place when it was stored with a key |

- `dateUnix` in seconds, bars oldest first.
- Names: letters, digits, `. - _ = ^`; no colon. A name you already used is replaced by `PUT`.
- `GET /api/datasets` answer (`DatasetList`): `tier`, `storedWithKey`, `maxDatasets`,
  `maxBarsPerDataset`, `datasets`. Each dataset (`DatasetInfo`): `name`, `type`, `storedWithKey`,
  `bars`, `firstBar`, `lastBar`, `lastUpdate`, `isPrivate`.
- The quota (`maxDatasets`) counts datasets stored with a key: Free 3, FSC Basic 10, FSC Pro, the trial and Pay as you go 50, Scale 500.

---

## 14. Limits and usage

- **GET** `/api/me/limits` → `tier`, `plan` (14-day trial, or 30-day trial for an account from before 30 December 2026, Free, FSC Basic, FSC Pro, Pay as you go, Member, Scale),
  `limits` (`perMinute`, `perDay`, `usedToday`, `allowance`, `allowanceCalls`, `allowanceUsed`,
  `allowanceResetsAt`, `pro`, `datasets`, `barsPerDataset`, `streams`, `uploads`, `counting`;
  on Free and in the trial also `allowanceTokens` and `allowanceTokensUsed`), and per
  endpoint group `included` (false = not in your plan: streams, uploads), `reason`, and your calls
  `today` and this `month`. Totals: `totalToday`, `totalMonth`. `trial` says when a trial ends, its calls
  (`calls`, `used`, `callsUsedUp`) and the budget of the app's own calls (`tokens`, `tokensUsed`, `tokensUsedUp`).
  Every call counts once, whatever the route; the numbers lag live counters by about a minute.
  Tokens, the value of the calls: `tokensToday`, `tokensMonth`, `tokensMonthByChannel` (`app`, `key`,
  `mcp`, ...), per group `tokensToday` and `tokensMonth`, and `tokenRule` (what a token is). What reaches the
  bill: `tokensBilledMonth`, of it `appTokensBilledMonth`, and `appTokenRate` (the share of the price the app's own
  calls are billed at; 0 = not billed) with `appTokensFrom` (the first billed day). On Pay as you go and Member
  `spending`: `limitEur`, `limitTokens`, `usedTokens`, `usedEur`, `percent`, `notice` (from 80 %),
  `reached`, `resetsAt`, `text`; null on other plans (the spending limit, set on the API page of the app). Every
  successful answer outside `/api/me/*` names its own tokens in the header `X-CyclesIQ-Tokens`. Free
  and the trial limit the calls and their tokens, whichever is used up first.
- **GET** `/api/me/usage?days=31` (max 92) → `usedThisMonth`, `quotaMonthly`, `byGroup`,
  `byChannel`, and `days` (`day`, `calls`, `byGroup`).

Call `/api/me/limits` once at the start of a session to see what the key can do.

---

## 15. SubmitStreamData *(plans with streams)*

**POST** `https://streams.cyclesiq.com/api/Stream/SubmitStreamData`

The stream route has its own host, `streams.cyclesiq.com`, since October 2026: point webhooks and feeders there. The
other hosts of the API still accept pushes for now; their answers say where to send, and a host that no longer accepts
the route answers `410` with the address.

Pushes live bars into a stream dataset. Only for plans with streams (the trial 3, Pay as you go 50,
Scale 100; FSC Pro 3, FSC Basic none); others get `403`. A stream is a dataset you keep appending to; analyse it with `?datasetid=<streamid>`.

```json
{
  "streamid": "NT-BTCUSD-1M",
  "symbolname": "BTCUSD",
  "messagetype": "upsert",
  "dates": ["2020-10-08T14:05:00", "2020-10-08T14:10:00"],
  "values": [1189.55, 1180.10]
}
```

- `messagetype`: `history` (create and seed with past bars, once), `create` (create empty, once),
  `upsert` (add bars; always send the current and the previous bar).
- Dates `yyyy-MM-ddTHH:mm:ss`; `dates` and `values` of equal length.
- Each allowed stream has 300 updates a day (one every five minutes). Over budget: `429` with the
  time to wait. Do not stream intra-bar ticks.
- The number of streams depends on the plan or membership; a stream beyond it is refused.
- A push with no key, an unknown key or an expired licence answers `401` with a JSON body: `reason` (`no_key`,
  `key_unknown`, `licence_expired`, `key_refused`, `token_invalid`), `message`, `licenceEnded` (date or null), `renew`
  (the API page), `send` (the stream host's route), `docs`, and `notice` when the push went to another host than the
  stream host. Webhooks ignore answers, so read your alert log: a licence that ended keeps the alert firing in vain
  until you delete it or renew.
- Stream submissions never count toward the plan's calls.

For a one-off upload without live updates use `PUT /api/datasets/{name}` instead.

---

## 16. Status codes

| Status | Meaning |
|---|---|
| `200` / `201` | OK |
| `202` | Documented for CycleScanner, CyclePowerScanner and PeakFinder; the body is a text message, read it |
| `400` | Bad input; body is `ProblemDetails` (`title`, `status`, `detail`) |
| `401` | No valid key or sign-in |
| `403` + message | Route or feature not in your plan; retrying does not help |
| `404` | Dataset not found or empty window |
| `429` + `Retry-After` | A limit of the plan: the speed or the day. JSON body with `message`, `tier`, `plan`, `limit`, `upgradeUrl`; `Retry-After` = seconds until the counter allows calls again |
| `402` + `Retry-After` | The month is used up: the allowance of the month or the trial, or the monthly spending limit. Same JSON body; `Retry-After` = seconds until the reset. Retrying does not help before then |

---

## 17. SearchSymbols and market ids

**GET** `/api/data/SearchSymbols?search=<ticker or name>&limit=20`

Needs the feature `MarketDataAccess` (granted on request to known customers; no plan includes it; one
rule for the REST API and the MCP server since 31 October 2026, where the tool is `search_symbols`).
Finds markets by ticker or name (stocks, ETFs, crypto, forex, economic series; index series are not
offered). Each hit: `symbol`, `symbolId` (the market's id, ending in `:HID`), `shortName`, `exchange`,
`currency`, `type`. Pass the `symbolId` as `?datasetid=` to a cycle analysis (CycleScanner,
CycleExplorer, CyclePowerScanner, CRSI, the consensus calculation): the API brings the market up to
date, analyses its last 1,250 days unless `maxbars` or `from` say otherwise (`maxbars=1200` is the book's starting
window), and names the window in the
answer's `analysedWindow` (`datasetId`, `first`, `last`, `bars`, `symbol`, `name`). Through the REST API
the answer carries the price fields; through the MCP server never. The raw bars are the same feature, as
are market ids on the routes whose answer is the series itself (Detrend, SavGol, SincSmoother, RSDtest;
REST only). Without the feature: `403` with a message that names it.

---
## 18. CycleDetails

**POST** `/api/cycles/CycleDetails?cycleLength=&amplitude=&phase=`

The details of one cycle on a series, for the phase you give: its trading profitability (the share of profitable
trades when its tops and lows, timed from the phase, are traded back through the series), its stability score (the
correlation of its wave with the cycle highlighter over its last iterations) and the cycle highlighter itself (one
value per bar, a band around zero). What the Cycle Scanner app shows in the details box of a cycle.

**Use it when** you want the details of one cycle of a scan: how stable it is and how it reads on the chart. The
profitability counts the past and is no advice.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `cycleLength` | number | — | The peak's `cycleLength`, at least 5 |
| `amplitude` | number | `1.0` | The peak's `amplitude`, positive (only its sign matters to the stability) |
| `phase` | number | `0` | The peak's `phase` (current phase) or `avgPhase` (average phase), radians, −2π to 2π |

Body: the series the cycle was scanned on (at least as many values as the cycle length, and at least 11; positive
values for the profitability). `?datasetid=` names one of your stored datasets; a market dataset only with the feature
`MarketDataAccess`, since the highlighter follows the series.

Answer (`CycleDetails`): `cycleLength`, `amplitude`, `phase` as given; `profitability` (0–1; 0 for fewer than 50 values);
`stabilityScore` (0–1; on `avgPhase` it equals the scanner's `stabilityScore`); `cycleHighlighter` (one value per bar).
Refused with 400 and the reason: too few values, NaN or Infinity, a cycle length below 5, an amplitude that is not
positive, a phase outside −2π to 2π, or no measure (a series flat over the cycle's last iterations, or values too
large). Rated 3 tokens plus the data points.

---

## 19. CycleSwing

**POST** `/api/DSP/CycleSwing`

The cycle swing indicator (CSI): the acceleration of the dominant cycle, the difference of a fast and a slow cycle
thrust over a rolling window of 50 bars, in the units of the series. The momentum overlay of the Cycle Scanner app's
chart.

**Use it when** you want the cycle momentum per bar next to the price.

Body: the series, at least 50 values (the window). `?datasetid=` names one of your stored datasets; a market dataset
only with the feature `MarketDataAccess` (the swing is a filter of the series in its own units).

Answer (`CycleSwingIndicator`): `{ "window": 50, "cycleSwing": [null, …, values] }`, one entry per bar, `null` for the
first 49 bars. Refused with 400 and the reason: fewer than 50 values, NaN or Infinity, values that overflow the
indicator. Rated 2 tokens plus the data points.

---

## 20. TDSequential

**POST** `/api/DSP/TDSequential?counting=9`

The TD Sequential setups of a series: a bar extends the buy setup when its close is below the close four bars back,
and the sell setup when it is above; a count resets to zero the moment its condition fails, and the bar after a
completed setup starts at 1 again when its condition holds. The exhaustion-point markers of the Cycle Scanner app's
chart.

**Use it when** you want the exhaustion counts per bar (9 or 13).

| Param | Type | Default | Meaning |
|---|---|---|---|
| `counting` | int | `9` | The count that completes a setup: 9 or 13 as a rule (2 to 100) |

Body: the series, at least 11 values. `?datasetid=` names one of your stored datasets or a market dataset by its id
(booleans and counts: an analysis, no feature needed).

Answer (`SequentialSetupSeries`): `buySignals`, `sellSignals` (true on the bar a setup completed), `counts` (the running
count per bar, negative while the sell setup leads, 0 where nothing counts), `lastCount` (the count on the last bar),
`lastIndex` (its index). Refused with 400 and the reason: 10 values or fewer, NaN or Infinity, a counting outside 2
to 100. Rated 2 tokens plus the data points.

---

## 21. composite

**POST** `/api/cycles/composite`

The composite of the cycles you choose, as the Cycle Scanner and the Cycle Analyzer draw it: the route scans the series
with the scanner's settings, takes the cycles you name (or the first n by a ranking) and adds up one wave per cycle,
`amplitude × sin(phase − (barsAnalysed − i) × 2π / cycleLength)`, over the analysed bars and `ahead` bars further.

**Use it when** you want the next turn of one chosen cycle (`cycles=<its length>&phase=current&ahead=<its length>`), or
the combined swing of several cycles and when it turns next. Use the next turn only, as a window. When the cycles
disagree, read the consensus instead of a composite.

| Param | Type | Default | Meaning |
|---|---|---|---|
| `cycles` | string | — | The lengths to add up, from a scan's answer: `81,188`. Give `cycles` or `top`, not both |
| `top` | int | `0` | Instead: the first n cycles of the scan by `rankBy` (1–20) |
| `rankBy` | string | `strength` | With `top`: `strength`, `stability`, `rank` (runs the dominant-peak finder), `amplitude`, `bartels` |
| `ahead` | int | `100` | Bars to project past the last bar (0–500; the Cycle Scanner page projects 150) |
| `phase` | string | `average` | The phase of each wave: `average` (the apps' default) or `current` (the recent bars; the book projects with it) |
| `skew` | number | `0` | Bends each wave (−0.99 to 0.99; 0 = the plain sine) |
| `triangle` | bool | `false` | Triangle waves instead of sines (only with `skew=0`) |
| `includeWaves` | bool | `false` | Add each cycle's own wave (at most 200,000 values in all) |
| scan settings | | | `minCycleLength`, `maxCycleLength`, `bartelsLimit`, `cycleResolution`, `dType`, `epf`, `savgolSmoothing`, `savgolSmoothingSpectrum`, `sortByStrength`, `amplitudeMulti`, `dominantPeakFinderBartels`: as for CycleScanner; send the scan's own values to get the same cycles |

Body: the series (at least 101 values), or `?datasetid=` with `maxbars`, `from` and `to` as for every analysis.

Answer (`CompositeOfCyclesAnswer`): `selection` (what was chosen), `barsAnalysed`, `ahead`, `phase`; `cycles` (each with
`requested`, `cycleLength`, `amplitude`, `phase`, `avgPhase`, `phaseUsed`, `bartelsValue`, `strength`, `stabilityScore`,
`dominantRank`, and with `includeWaves` its `wave`); `composite` (`barsAnalysed + ahead` values around zero; index
`barsAnalysed − 1` is the last bar); `turningPoints` (every top and bottom: `bar`, `barsFromLast` (0 = the last bar,
negative in the past), `kind`, `value`); `nextTop`, `nextBottom` (the first after the last bar, or null when the projection
reaches none); `amplitudeScale` (your `amplitudeMulti` times the scanner's own factor for small-value series: divide by
it for the series' units); `license`. Refused with 400 and the reason: `cycles` and `top` both or neither, a length that
is not among the scan's cycles (the message lists them), the scanner's own refusals (100 values or fewer, NaN or
Infinity). Rated like a scan. Every plan; through MCP it is the tool `cycle_composite`, which returns the last 300
analysed bars plus the projection unless `lastbars` says otherwise.

The older `CycleComposite` route (PRO level) picks its own cycles; this route takes yours.
