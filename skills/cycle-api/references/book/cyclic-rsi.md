# When the RSI learned to keep the beat: the cyclic RSI

*From the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von Thienen, chapter "When the RSI learned to keep the beat: the cyclic RSI". Rules of the book, CC BY 4.0, shortened for the Cycles IQ tools.*

## In short
Set the cyclic RSI to a market's dominant cycle and read its line, bands and states as a confirmation of what the cycles announce.

## Terms
- **Cyclic RSI (cRSI):** an RSI over half the dominant cycle, smoothed without lag, with bands from its own recent range.
- **Bands:** the levels the line was above (upper) or below (lower) only 10 percent of the time over the last two cycles.
- **States:** Exhaustion, Fatigue and Exit, named Bull at a top and Bear at a bottom. Between the bands the state is neutral.

## Rules
1. Give the cyclic RSI one number: the length of the dominant cycle, one that has held steady lately. It sets the RSI length, the smoothing and the bands.
2. The cyclic RSI works on half the cycle. The original TradingView script takes the full length and halves it inside. Tools differ: check what the tool does with the number entered. The Cycles IQ route `DSP/CRSI` (the tool `cyclic_rsi`) takes the full length and halves it inside.
*Why: the book, "It plays in time" and "Try it yourself".*
3. Exhaustion warns, Fatigue hints, Exit speaks. Wait for the Exit. *Why: the book, "Hearing the phrase end".*
4. Look for a divergence: price makes a new high, the line does not. It is hard to calculate automatically: every hard rule is wrong somewhere. *Why: the book, "When melody and bass drift apart".*
5. Use it to confirm what the cycles announce. Measure the cycle again when it starts to drift. *Why: the book, "What it does not do".*

## Reading the numbers
- Exhaustion: the line is beyond its band. The move is tiring but not over.
- Fatigue: the line turns back while still beyond its band. On noisy data it can flip with Exhaustion from day to day.
- Exit: the line is back inside its band. This is the signal, strongest together with a divergence. It does not flicker, but it can come twice at one turn.
*Why: the book, "Hearing the phrase end".*
- The bands come closer in a quiet market and move apart in a loud one. Read the line against them, not against 70 and 30. *Why: the book, "Loud and soft".*

## Warnings
- It does not find more turns than a standard RSI, and a single signal is not much more accurate. It reaches the same turns with fewer signals and fewer repeats.
- It is only as good as the cycle it is given.
- It cannot tell when the next turn is due, only that a swing is getting tired.
- On very short cycles of ten or twenty bars, a plain RSI at half the cycle keeps up with it.
*Why: the book, "What it does not do".*

## Read in the book
- "Seven years of signals": the count against the RSI(14).
- "It keeps the beat without dragging": the smoothing.
- "Loud and soft": why the bands remember two cycles.
- "Hearing the phrase end": the states, also on two real markets.
- "When melody and bass drift apart": a real divergence.
- "It plays in time" and "Try it yourself": the one number the indicator takes.
- "What it does not do": its limits.
- "Hearing the music": the same recipe for any indicator.
