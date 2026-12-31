# The Cycle Stability Score: measuring how cycles vary over time

*From the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von Thienen, chapter "The Cycle Stability Score: measuring how cycles vary over time". Rules of the book, CC BY 4.0, shortened for the Cycles IQ tools.*

## In short
With the Stability Score an assistant decides whether a cycle the engine found is still running, in step, now, and so whether it can carry a time projection. It also picks the dominant cycle.

## Terms
- **Stability Score:** a number between 0 and 1 for how steadily a cycle has kept its timing lately. The newest stretch counts most.
- **Ideal cycle:** a pure sine wave with the detected length and the average phase. The score compares the cycle as the market drew it with this wave.
- **Average phase:** the timing over all repetitions in the window.
- **Current phase:** the timing from the latest repetitions only.

## Rules
1. Before every time projection, read the cycle's Stability Score. A clean peak in the spectrum and a top Bartels score do not say that the cycle still runs today. *Why: the book, "Physics, not a weak algorithm" and "Real is not the same as steady".*
2. Use the Bartels score only as a filter up front. Decide about trust with the Stability Score. Without a match in the past data, do not use a cycle's projection. *Why: the book, "The Stability Dial".*
3. Dominant cycle: take the cycle ranked first, unless its Stability Score is below 0.4. Then take the next ranked cycle that holds steady, with 0.4 or more. *Why: the book, "How the score works".*
4. Project with the current phase. If the current and the average phase disagree a lot, treat it like a low Stability Score and do not trust that projection. *Why: the book, "Which phase to project with".*
5. Use a projection for its next turn only. After that turn, measure the cycle again. *Why: the book, "Real is not the same as steady" and "How the score works".*
6. Prefer cycles with high stability in every forecast. *Why: the book, "Summary".*

## Reading the numbers
- 0.5 and above: steady enough lately to support a time projection.
- 0.4 to 0.5: in between. Use the cycle with care and look for confirmation.
- Below 0.4: do not use this cycle for a time projection, whatever the spectrum says.
- In real markets the score never reaches 1. Values above 0.5 already show a very steady cycle.
- The score drops when the turns come early or late, when the length has drifted, or when the cycle disappears.

*Why: the book, "How the score works".*

## Warnings
- The score measures timing. Size hardly counts. It says how steady a cycle has been, and that is all. *Why: the book, "It is all about timing".*
- A score that rests on only four repetitions in the window is taken with care. A close match in the last two swings alone is not enough. *Why: the book, "Four cycles, four scores".*

## Read in the book
- "Three cycles, one spectrum"
- "Physics, not a weak algorithm"
- "Real is not the same as steady"
- "Where it started"
- "The Stability Dial"
- "How the score works"
- "Four cycles, four scores"
- "It is all about timing"
- "Which phase to project with"
