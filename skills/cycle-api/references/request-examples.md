# Request Examples

Base URL `https://api.cyclesiq.com`. Every example sends the key in the `X-API-Key` header.
Values are closes, oldest first: at least 101 for the cycle analyses, 11 for the DSP filters and the CRSI.

Contents: [curl](#curl) · [Python](#python) · [JavaScript](#javascript) · [C#](#c)

---

## curl

```bash
KEY=YOUR_KEY
API=https://api.cyclesiq.com

# What can this key do?
curl -H "X-API-Key: $KEY" $API/api/me/limits

# 1. Scan a series sent in the body (about 1,200 values): cycles from 30 to 400 bars, with stability scores and ranks
curl -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
     -X POST "$API/api/cycles/CycleScanner?minCycleLength=30&maxCycleLength=400&useStability=true&dominantPeakFinder=true" \
     -d "[101.2, 101.9, 102.4, 101.7, ...]"

# 2. Store it once ...
curl -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
     -X PUT $API/api/datasets/MYSERIES \
     -d '[{"dateUnix": 1758672000, "close": 101.2}, {"dateUnix": 1758758400, "close": 101.9}]'

# ... then analyse it by name (no body); -i shows the X-Dataset-* headers
curl -i -H "X-API-Key: $KEY" -X POST \
     "$API/api/cycles/CycleScanner?datasetid=MYSERIES&maxbars=1200&minCycleLength=30&maxCycleLength=400&useStability=true&dominantPeakFinder=true"

# The next turn of the dominant cycle: the peak with dominantRank 1 and a stabilityScore of 0.4 or more, here 81 bars.
# nextTop / nextBottom: take the one that comes first, as a window of an eighth of the cycle on either side
curl -H "X-API-Key: $KEY" -X POST \
     "$API/api/cycles/composite?datasetid=MYSERIES&maxbars=1200&minCycleLength=30&maxCycleLength=400&cycles=81&phase=current&ahead=81"

# The strongest cycle between two lengths, with its values bar by bar (cycles below 300 bars)
curl -H "X-API-Key: $KEY" -X POST \
     "$API/api/cycles/CycleExplorer?datasetid=MYSERIES&maxbars=1200&minCycleLength=76&maxCycleLength=86&plotForward=50&includeTimeseries=true"

# Append new bars later
curl -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
     -X POST $API/api/datasets/MYSERIES/bars -d '[{"dateUnix": 1758844800, "close": 102.4}]'

# 3. Consensus: the body is an object (or use ?datasetid= and send {})
curl -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
     -X POST "$API/api/CycleConsensus/calculate?datasetid=MYSERIES" -d '{"includeCrsi": true}'

# 4. CRSI tuned to a 60-bar cycle (length = the full cycle; the RSI inside runs over 30 bars)
curl -H "X-API-Key: $KEY" -X POST "$API/api/DSP/CRSI?datasetid=MYSERIES&length=60"

# 5. The composite of two cycles from the scan, 100 bars ahead (or top=3&rankBy=stability)
curl -H "X-API-Key: $KEY" -X POST "$API/api/cycles/composite?datasetid=MYSERIES&cycles=81,188&ahead=100"
```

---

## Python

```python
import math
import time
import requests

API = "https://api.cyclesiq.com"
S = requests.Session()
S.headers["X-API-Key"] = "YOUR_KEY"


def call(method, path, **kw):
    """One request; waits and retries on a rate limit, stops on a used-up month.

    A rate limit (the second, the minute, the day) is 429 with Retry-After and is waited out.
    A used-up month (the allowance, the spending limit) is 402: raise_for_status stops there.
    """
    for attempt in range(5):
        r = S.request(method, API + path, timeout=60, **kw)
        if r.status_code != 429:
            r.raise_for_status()
            return r
        wait = float(r.headers.get("Retry-After", "1"))
        if wait > 60:
            raise RuntimeError(f"Monthly cap or long block, retry after {wait:.0f}s: {r.text}")
        time.sleep(wait * (1 + attempt))
    raise RuntimeError("Still rate limited after 5 attempts")


closes = [...]      # your values, oldest first
dates = [...]       # Unix seconds, same length

# What can this key do?
limits = call("GET", "/api/me/limits").json()
print(limits["tier"], [g["group"] for g in limits["groups"] if g["included"]])

# 1. Scan with the values in the body (about 1,200 bars): cycles from 30 to 400 bars, with stability scores and ranks
SCAN = {"minCycleLength": 30, "maxCycleLength": 400}
scan = call("POST", "/api/cycles/CycleScanner",
            params={**SCAN, "useStability": "true", "dominantPeakFinder": "true"}, json=closes).json()

# The dominant cycle: ranked 1, unless its stability score is below 0.4; then the next ranked cycle with 0.4 or more.
# If there is none, say so: the strength does not replace the rank.
ranked = sorted((p for p in scan["peaks"] if p["dominantRank"] > 0), key=lambda p: p["dominantRank"])
dominant = next((p for p in ranked if p["stabilityScore"] >= 0.4), None)
if dominant is None:
    raise SystemExit(f"No ranked cycle with a stability score of 0.4 or more (ranking: {scan['dominantPeakFinder']})")
length = dominant["cycleLength"]
print(length, dominant["stabilityScore"], dominant["phaseStatus"])

# 2. Store once, analyse several times by name
bars = [{"dateUnix": d, "close": c} for d, c in zip(dates, closes)]
call("PUT", "/api/datasets/MYSERIES", json=bars)

# 3. Its next turn: the composite of this one cycle, with the current phase and the settings of the scan.
#    A window in time, an eighth of the cycle on either side, not a day
r = call("POST", "/api/cycles/composite",
         params={**SCAN, "datasetid": "MYSERIES", "cycles": length, "phase": "current", "ahead": math.ceil(length)})
data = {h: r.headers.get(h) for h in ("X-Dataset-Bars", "X-Dataset-First", "X-Dataset-Last")}
turn = min((t for t in (r.json()["nextTop"], r.json()["nextBottom"]) if t), key=lambda t: t["barsFromLast"])
margin = round(length / 8)
print(f"next {turn['kind']} in {max(0, turn['barsFromLast'] - margin)} to {turn['barsFromLast'] + margin} bars", data)

# 4. Consensus (object body; with datasetid the datapoints come from the dataset). Or add includeConsensus=true to
#    the scan: then exactly its cycles vote. Quiet within 20, strong beyond 60; not on the Free plan
consensus = call("POST", "/api/CycleConsensus/calculate",
                 params={"datasetid": "MYSERIES"}, json={"includeCrsi": True}).json()
print(consensus["combinedScore"], consensus["crsiSignal"])
print(consensus["combinedScoreReasoning"])

# 5. CRSI tuned to the dominant cycle: length is the full cycle (the RSI inside runs over half of it);
#    the bands start after 3 x length + 4 bars, so cap it below data length / 3
cycle = min(length, (len(closes) - 5) / 3)
crsi = call("POST", "/api/DSP/CRSI",
            params={"datasetid": "MYSERIES", "length": int(cycle)}).json()
last = crsi["crsi"][-1]
state = "overbought" if last > crsi["ub"][-1] else "oversold" if last < crsi["lb"][-1] else "inside bands"
print(round(last, 1), state)

# 6. The composite of the three most stable cycles, and its next turns
comp = call("POST", "/api/cycles/composite",
            params={"datasetid": "MYSERIES", "top": 3, "rankBy": "stability", "ahead": 100}).json()
print([c["cycleLength"] for c in comp["cycles"]], comp["nextTop"], comp["nextBottom"])
```

---

## JavaScript

```javascript
const API = "https://api.cyclesiq.com";
const KEY = "YOUR_KEY";

async function call(method, path, { params, body } = {}) {
  const url = new URL(API + path);
  for (const [k, v] of Object.entries(params ?? {})) url.searchParams.set(k, v);
  for (let attempt = 0; attempt < 5; attempt++) {
    const res = await fetch(url, {
      method,
      headers: { "X-API-Key": KEY, "Content-Type": "application/json" },
      body: body === undefined ? undefined : JSON.stringify(body),
    });
    if (res.status !== 429) {
      if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
      return res;
    }
    // 429 + Retry-After is a rate limit (second, minute, day); a used-up month is 402 and throws above.
    const wait = Number(res.headers.get("Retry-After") ?? 1);
    if (wait > 60) throw new Error(`Monthly cap or long block (${wait}s): ${await res.text()}`);
    await new Promise(r => setTimeout(r, wait * 1000 * (1 + attempt)));
  }
  throw new Error("Still rate limited after 5 attempts");
}

const closes = [/* oldest first, at least 101 */];
const dates = [/* Unix seconds */];

// 1. Scan with the values in the body (about 1,200 bars): cycles from 30 to 400 bars, with stability scores and ranks
const SCAN = { minCycleLength: 30, maxCycleLength: 400 };
const scan = await (await call("POST", "/api/cycles/CycleScanner", {
  params: { ...SCAN, useStability: true, dominantPeakFinder: true }, body: closes,
})).json();

// The dominant cycle: ranked 1, unless its stability score is below 0.4; then the next ranked cycle with 0.4 or more.
// If there is none, say so: the strength does not replace the rank.
const dominant = scan.peaks.filter(p => p.dominantRank > 0)
  .sort((a, b) => a.dominantRank - b.dominantRank).find(p => p.stabilityScore >= 0.4);
if (!dominant) throw new Error(`No ranked cycle with a stability score of 0.4 or more (ranking: ${scan.dominantPeakFinder})`);

// 2. Store once, analyse by name
await call("PUT", "/api/datasets/MYSERIES", {
  body: dates.map((d, i) => ({ dateUnix: d, close: closes[i] })),
});

// 3. Its next turn: the composite of this one cycle, with the current phase and the settings of the scan.
//    A window in time, an eighth of the cycle on either side, not a day
const res = await call("POST", "/api/cycles/composite", {
  params: { ...SCAN, datasetid: "MYSERIES", cycles: dominant.cycleLength, phase: "current", ahead: Math.ceil(dominant.cycleLength) },
});
const { nextTop, nextBottom } = await res.json();
const turn = [nextTop, nextBottom].filter(Boolean).sort((a, b) => a.barsFromLast - b.barsFromLast)[0];
const margin = Math.round(dominant.cycleLength / 8);
console.log(dominant.cycleLength, `next ${turn.kind} in ${Math.max(0, turn.barsFromLast - margin)} to ${turn.barsFromLast + margin} bars`,
  res.headers.get("X-Dataset-Last"));

// 4. Consensus: quiet within 20, strong beyond 60; not on the Free plan
const consensus = await (await call("POST", "/api/CycleConsensus/calculate", {
  params: { datasetid: "MYSERIES" }, body: { includeCrsi: true },
})).json();
console.log(consensus.combinedScore, consensus.crsiSignal);
```

Browsers: the API sends `Access-Control-Allow-Origin: *`, so `fetch` works from a web page. Never
ship your key in public front-end code; call the API from your server instead.

---

## C#

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text.Json;

var http = new HttpClient { BaseAddress = new Uri("https://api.cyclesiq.com") };
http.DefaultRequestHeaders.Add("X-API-Key", "YOUR_KEY");

async Task<HttpResponseMessage> Send(Func<HttpRequestMessage> make)
{
    for (var attempt = 0; attempt < 5; attempt++)
    {
        var res = await http.SendAsync(make());
        if (res.StatusCode != HttpStatusCode.TooManyRequests)
        {
            res.EnsureSuccessStatusCode();
            return res;
        }
        // 429 + Retry-After is a rate limit (second, minute, day); a used-up month is 402 and throws above.
        var wait = res.Headers.RetryAfter?.Delta ?? TimeSpan.FromSeconds(1);
        if (wait > TimeSpan.FromSeconds(60))
            throw new InvalidOperationException($"Monthly cap or long block ({wait}): " + await res.Content.ReadAsStringAsync());
        await Task.Delay(wait * (1 + attempt));
    }
    throw new InvalidOperationException("Still rate limited after 5 attempts");
}

double[] closes = /* oldest first, at least 101 */ [];
long[] dates = /* Unix seconds */ [];

// 1. Scan with the values in the body (about 1,200 bars): cycles from 30 to 400 bars, with stability scores and ranks
const string Scan = "minCycleLength=30&maxCycleLength=400";
var scanRes = await Send(() => new HttpRequestMessage(HttpMethod.Post,
    $"/api/cycles/CycleScanner?{Scan}&useStability=true&dominantPeakFinder=true") { Content = JsonContent.Create(closes) });
using var scan = JsonDocument.Parse(await scanRes.Content.ReadAsStringAsync());

// The dominant cycle: ranked 1, unless its stability score is below 0.4; then the next ranked cycle with 0.4 or more.
// If there is none, say so: the strength does not replace the rank.
var dominant = scan.RootElement.GetProperty("peaks").EnumerateArray()
    .Where(p => p.GetProperty("dominantRank").GetDouble() > 0)
    .OrderBy(p => p.GetProperty("dominantRank").GetDouble())
    .FirstOrDefault(p => p.GetProperty("stabilityScore").GetDouble() >= 0.4);
if (dominant.ValueKind == JsonValueKind.Undefined)
    throw new InvalidOperationException("No ranked cycle with a stability score of 0.4 or more");
var length = dominant.GetProperty("cycleLength").GetDouble();

// 2. Store once, analyse by name
var bars = dates.Zip(closes, (d, c) => new { dateUnix = d, close = c });
await Send(() => new HttpRequestMessage(HttpMethod.Put, "/api/datasets/MYSERIES") { Content = JsonContent.Create(bars) });

// 3. Its next turn: the composite of this one cycle, with the current phase and the settings of the scan.
//    A window in time, an eighth of the cycle on either side, not a day
var turnPath = FormattableString.Invariant(
    $"/api/cycles/composite?{Scan}&datasetid=MYSERIES&cycles={length}&phase=current&ahead={Math.Ceiling(length)}");
var turnRes = await Send(() => new HttpRequestMessage(HttpMethod.Post, turnPath));
using var composite = JsonDocument.Parse(await turnRes.Content.ReadAsStringAsync());
var turn = new[] { "nextTop", "nextBottom" }.Select(k => composite.RootElement.GetProperty(k))
    .Where(t => t.ValueKind == JsonValueKind.Object).MinBy(t => t.GetProperty("barsFromLast").GetInt32());
var (next, margin) = (turn.GetProperty("barsFromLast").GetInt32(), (int)Math.Round(length / 8));
Console.WriteLine($"{length} bars: next {turn.GetProperty("kind")} in {Math.Max(0, next - margin)} to {next + margin} bars, " +
    $"last bar {turnRes.Headers.GetValues("X-Dataset-Last").First()}");

// 4. Consensus: object body; quiet within 20, strong beyond 60; not on the Free plan
var cRes = await Send(() => new HttpRequestMessage(HttpMethod.Post,
    "/api/CycleConsensus/calculate?datasetid=MYSERIES") { Content = JsonContent.Create(new { includeCrsi = true }) });
using var consensus = JsonDocument.Parse(await cRes.Content.ReadAsStringAsync());
Console.WriteLine(consensus.RootElement.GetProperty("combinedScore").GetDouble());
```
