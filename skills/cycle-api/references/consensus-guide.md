# The Cycle Consensus Score: request, fields and reading

The Cycle Consensus Score sums the vote of the detected cycles into one reading from −100 to +100. It shows a window in
which a floor or a ceiling forms. It names no day of a turn and no price, and it does not say where price will be in
N days. How the book reads it is in `book/consensus-score.md` and `book/consensus-in-practice.md`.

---

## The endpoint

**POST** `/api/CycleConsensus/calculate` — the consensus score for your own close prices.

Every plan except Free. On Free the answer is `403` with `"group": "consensus"`: read the cycles' phases and the CRSI
instead, and tell the user that there is no score.

The body is an **object**, not a bare array:

```json
{
  "datapoints": [101.2, 101.9, 102.4, ...],
  "bartelsLimit": 10,
  "minCycleLength": 15,
  "maxCycleLength": 400,
  "savgolSmoothing": false,
  "includeCrsi": true
}
```

All fields except `datapoints` are optional (the values shown are the defaults). At least 101 closes,
oldest first. With a stored dataset, leave `datapoints` out and add `?datasetid=NAME` (plus `maxbars`,
`from`, `to` for the window); settings like `includeCrsi` can still go in the body.

Pipeline inside: CycleScanner (HP filter detrending) → stability scoring → dominant peak detection →
consensus → CRSI.

---

## Response Properties Reference

### Score Properties

| Property | Type | Range | Description |
|----------|------|-------|-------------|
| `combinedScore` | double | -100 to +100 | Final consensus score. Positive = bullish, negative = bearish. Cycles contribute ±80 max, CRSI ±20 max. |
| `bullishConsensus` | double | ≥ 0 | Weighted vote of the bullish side: the sum of quality × strength of the rising and bottoming cycles. A raw number, not a percentage; compare it with `bearishConsensus`. |
| `bearishConsensus` | double | ≥ 0 | Weighted vote of the bearish side: the sum of quality × strength of the falling and topping cycles. |
| `bullishCycleCount` | int | | Cycles in a bullish phase (rising + bottoming). |
| `bearishCycleCount` | int | | Cycles in a bearish phase (falling + topping). |
| `breadthFactor` | double | 0–1 | Cycles on the stronger side ÷ 5, at most 1. Information only: it does not change the score. |
| `combinedScoreReasoning` | string | | Step-by-step text of how the score was derived. Every number in it has the sign of `combinedScore` (example below). |
| `dominantPeakFinder` | string | | What became of the dominant-peak ranking that `rank` and `cycleQuality` rest on: `ranked`; `failed` (no answer this time: the cycles are ranked by strength instead, which can move the score; call once more); `skipped` (the ranking named none of the cycles: the cycles are ranked by strength). Left out when the scan behind it did not ask for the ranking. |

### The four phase arrays

| Property | Cycles that are … | Where they stand |
|----------|-------------------|------------------|
| `toppingCycles` | within one eighth of their length of the peak, before or after it | **At the turn**: the top is just ahead, here or just behind |
| `bottomingCycles` | within one eighth of their length of the trough, before or after it | **At the turn**: the low is just ahead, here or just behind |
| `fallingCycles` | past the peak, in the middle of the decline | **Past the turn**: the downward pressure is on |
| `risingCycles` | past the trough, in the middle of the rise | **Past the turn**: the upward pressure is on |

**The arrays follow the average phase.** A cycle is topping with an average phase score of +80 and above
(`Uptrend_ApproachingTop`, `TOP_Arrival`, `TOP_Departure`, `Downtrend_Starting`: the late rise, the peak and the early
fall), bottoming with −80 and below (`Downtrend_ApproachingBottom` to `Uptrend_Starting`), rising with +30 to +60
(`Uptrend_Neutral`) and falling with −30 to −60 (`Downtrend_Neutral`). The vote never uses the current phase.

**The gate.** Cycles with a `stabilityScore` below 0.4 do not vote. One exception: the scan found more than three cycles
and fewer than two of the strongest group reach 0.4. Then the three strongest vote all the same, and their `reason` says
"Selected as fallback". Say so when you report such a score.

The number of entries in each array is the count per phase. Each entry (`CycleContributionDto`):

| Field | Meaning |
|---|---|
| `cycleLength` | Cycle length in bars |
| `avgPhaseScore`, `avgPhaseStatus` | The average phase: the scanner's score (−100…+100) and phase string. Decides the array and the vote. |
| `currentPhaseScore`, `currentPhaseStatus` | The current phase, fitted to the recent bars: for reading and timing the cycle, not part of the vote. `null` / empty when the cycle has none. |
| `phaseScore` | The same number as `avgPhaseScore` (the older name, kept) |
| `strength` | The cycle's weight in the spectrum: a raw number, not a percentage; compare the cycles with each other |
| `stabilityScore` | 0–1, how steadily the cycle has kept its timing lately |
| `rank` | The Rank (1 = the peak that stands out most in the spectrum), 0 = unranked |
| `cycleQuality` | 0–1: 60% stability + 40% rank (rank 1 = 1.0, rank 2 = 0.8, … rank 5 = 0.2); the stability alone without a rank |
| `contribution` | `cycleQuality` × `strength`: what this cycle adds to `bullishConsensus` or `bearishConsensus` |
| `reason` | Text: why the cycle was selected, its quality and contribution, and both phases |
| `amplitude`, `phase`, `avgPhase`, `minBarNum`, `minBarNumCurrent` | The cycle's wave and phase data from the scanner (`phase` and `minBarNumCurrent`: current phase; `avgPhase` and `minBarNum`: average phase) |

**When the two phases disagree.** The current phase can already be one array further than the average one. Example
(S&P 500 daily, 1,200 bars to 2026-09-29): the 79-bar cycle is in `toppingCycles` with `avgPhaseScore` 95
(`Downtrend_Starting`, about 10 bars past its top) while `currentPhaseScore` is −30 (`Downtrend_Neutral`, about 12 bars
past it). Report it as "past its top and falling", not as "at its top": both readings are bearish and the score is the
same, but the turn is behind, not ahead. The entry's `reason` says so ("… the vote uses the average phase").

To see *which* cycle lengths vote on each side, collect `cycleLength` from `bottomingCycles` +
`risingCycles` (bullish) and `toppingCycles` + `fallingCycles` (bearish). That shows whether
short or long cycles carry the vote.

### CRSI Properties

| Property | Type | Description |
|----------|------|-------------|
| `crsiScore` | int | Raw CRSI score (−3 to +3). Drives the signal state and the score contribution. |
| `crsiSignal` | string | Named signal state, see below. |
| `crsiLength` | int | The length the consensus gives the CRSI: half the best-quality cycle on the stronger side (50 when that side has no cycle; 0 when the CRSI is not applied). `DSP/CRSI` takes a full cycle as `length`, so the consensus's CRSI is that route with `length = crsiLength`: its RSI runs over `crsiLength / 2` bars, its bands over `2 × crsiLength`. |
| `crsiSourceCycleLength` | int | The full cycle `crsiLength` was taken from (100 when the stronger side has no cycle; 0 when the CRSI is not applied). |
| `hasBullishDivergence`, `hasBearishDivergence` | bool | Price/CRSI divergence near the last bar (pilot: label only, no effect on the score). |

### CRSI Signal States

Signal states are named from the perspective of the **exhausting trend**. The progression Exhaustion → Fatigue → Exit describes the lifecycle of momentum breakdown.

| crsiScore | Signal State | Contribution | Meaning |
|-----------|-------------|-------------|---------|
| +1 | `BullExhaustion` | −6.7 | Overbought, momentum still rising — bull move approaching exhaustion |
| -1 | `BearExhaustion` | +6.7 | Oversold, momentum still falling — bear move approaching exhaustion |
| +2 | `BullFatigue` | −13.3 | Overbought, turning down — bull momentum fatiguing |
| -2 | `BearFatigue` | +13.3 | Oversold, turning up — bear momentum fatiguing |
| +3 | `BullExit` | −20.0 | Crossed below upper band — bull move exiting overbought |
| -3 | `BearExit` | +20.0 | Crossed above lower band — bear move exiting oversold |
| 0 | `Neutral` | 0 | Between bands — no overbought/oversold condition |

The contribution to `combinedScore` has the **opposite sign** of `crsiScore`: the overbought states (+) are bearish
pressure and lower the score, the oversold states (−) are bullish pressure and raise it.

**Divergence-confirmed variants** (price-CRSI divergence alongside Fatigue or Exit):
`BullFatigueReversalConfirmed`, `BearFatigueReversalConfirmed`, `BullExitReversalConfirmed`,
`BearExitReversalConfirmed`. Divergence affects the label only; the numeric contribution is unchanged.

> **See also:** `crsi-signals.md` explains how the API derives `crsiScore` and `crsiSignal` from the CRSI bands.

### Score Composition Formula

```
CycleScore  = Direction × Confidence × 100, capped at ±80      (positive = bullish)
CrsiContrib = −(crsiScore / 3) × 20
FinalScore  = CycleScore + CrsiContrib, clamped to ±100
```

- Cycles alone max out at **±80**; full conviction needs CRSI agreement.
- CRSI adds at most **±20**. It can only change the sign when the cycle score itself is within ±20.
- `combinedScoreReasoning` shows each step, every number in the sign of `combinedScore`:

```
Bullish: 2.4 | Bearish: 4.0
Cycles: -25.4 (bearish side ahead), capped +/-80: -25.4
CRSI (period 39, from 79-bar cycle):
  Score: 0 -- Neutral (between bands)
  Contribution: 0
Signal: Neutral
Final: -25.4 + (0) = -25.4, display: -25
Sign: positive = bullish, negative = bearish
```

### Stability and ranks inside the consensus

The consensus route runs stability scoring and dominant peak detection in every call, so `stabilityScore`
and `rank` in the phase arrays are filled. Since 8 October 2026 CycleScanner scores the stability for every plan
too (`useStability=true`); its `includeConsensus=true` option answers the consensus of exactly the cycles it
returns, with their stability scores and, with `dominantPeakFinder` (every plan since 5 November 2026), their ranks: the same `ConsensusResponse`
as this route, in the field `consensus` of the scan's answer. If `stabilityScore` or `rank` come back as 0, the
option that fills them did not run: the cycles then carry no Stability Score or no Rank. Say so; `strength` does not
replace them. If `dominantPeakFinder` says `failed`, the
ranking did not answer this time and the cycles were ranked by strength instead: call once more.

### App UI parity (Cycle Scanner gauge)

The Cycle Consensus gauge in the Cycle Scanner app runs the **same pipeline with CRSI integration
enabled** (`includeCrsi=true`). The app has no setting to switch the CRSI term off; its `crsi=true`
URL parameter only toggles the CRSI chart panel. The app falls back to the pure cycle consensus only
when CRSI cannot be computed: fewer than about 50 bars, or a CRSI length above (data length − 5) / 3
(NaN bands).

**If app gauge and API score differ,** the cause is almost always different scan inputs: the app uses
the scanner's band, Bartels limit, detrending and window, while `calculate` uses the body's settings
(defaults: Bartels 10, band 15–400) on exactly the values you send.

### App gauge vs. API score (verified 2026-08-24)

The Cycle Scanner app's "Cycle Consensus Index" gauge computes the same two-phase score: pure cycle consensus first, then a best-effort `ApplyCrsiScore` on top. Three cases silently fall back to the pure cycle consensus (series ≤ 50 bars, CRSI bands not computable, any exception in the CRSI step). Two further differences can move the number relative to an API call on "the same" data:

1. **Inputs and window.** The gauge scores the scanner's peak list under the UI's current settings (band, Bartels, dType, maxbars). Note the app loads `maxbars` up to today and then cuts at `inSampleTimeEnd`, so the in-sample window is shorter than an API series truncated at the cutoff (e.g. 1138 vs. 1150 bars).
2. **CRSI source-cycle derivation.** App and API can derive the CRSI length from different cycles. Verified example (silver, in-sample cut 2026-08-05, band 15–400, Bartels 10): the API derived CRSI from the 341-bar cycle (`crsiLength` 170), which sat below the lower band turning up — BearFatigue, contribution +13.3, score 93. The app derived CRSI length 77, which contributed nothing, so the gauge showed 80: exactly the pure cycle consensus. Same engine, same formula, different CRSI source cycle.

When gauge and API disagree, check in this order: in-sample bar count, scanner parameters, then the CRSI length the app shows (the "cRSI: n" chart label) against `crsiSourceCycleLength`/`crsiLength` in the API response. A gauge equal to the API's `includeCrsi=false` value means the app's CRSI step did not contribute.

---

## How to read the score

| `combinedScore` | Reading |
|---|---|
| within ±20 | Quiet: the cycles disagree, and the trend is likely to go on. |
| ±20 to ±60 | Leaning to the rising side (+) or the falling side (−). |
| beyond ±60 | Strong: the lows (+) or the tops (−) of the cycles are here or behind. Read it against price. |

**The two sides.** The bearish side holds the topping and the falling cycles, the bullish side the bottoming and the
rising ones. A cycle joins the bearish side an eighth of its length before its top and stays there through its decline.
It joins the bullish side an eighth of its length before its low and stays there through its rise.

**A strong score, read against price.** A strong negative score says that the tops of the cycles are here or behind,
and a strong positive score says the same of their lows. If price has not turned yet, a turn is forming. If price is
already moving with the score, the score confirms that move and announces no new turn.

**A window, not a day.** A strong score opens a window in which a ceiling (−) or a floor (+) forms. Expect no turn when
a market first enters that window. The score is a condition. The trigger is price: the moment the CRSI comes back inside
its band (`BullExit`, `BearExit`).

**Both sides.** `bullishConsensus` and `bearishConsensus` say more than their net. One side loaded and the other empty
is the clearest reading. When both carry weight, the cycles disagree. When both are quiet, the trend is likely to go on.
When one side builds while the other fades, the cycles are rolling over.

**The arrays.** Only falling cycles and none topping: the tops are behind, the decline is under way, and no new top is
announced. Only topping cycles: they are at their tops and none has moved into its decline yet. The same holds for
rising and bottoming cycles on the other side.

---

## Rules for use

1. A strong score is a condition for a turn. It is never the turn itself and never an instruction.
2. Read it against price, as above.
3. The score does not predict returns over a fixed horizon, and it has no backtest as a trading system.
4. The same route takes a weekly dataset. A daily score is more reliable when the weekly score agrees.
5. It is not a method on its own. Give no advice on buying, selling, position size, stops or price targets from it.
