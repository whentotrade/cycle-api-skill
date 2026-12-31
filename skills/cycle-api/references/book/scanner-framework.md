# The Cycle Scanner in short: how a cycle is measured

*From the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von Thienen, chapter "The Cycle Scanner in short: how a cycle is measured". Rules of the book, CC BY 4.0, shortened for the Cycles IQ tools.*

## In short
This chapter tells where the scanner's values come from. With it an assistant sets the window correctly and treats every listed cycle as a claim to judge.

## Terms
- **Window:** the bars the scanner may see. Everything is computed from them alone.
- **Spectrum:** one amplitude per length, read by the Goertzel algorithm at every length from 30 to 400 days.
- **Length:** the bars from one crest to the next.
- **Phase:** where the wave stands today, measured from its last trough.
- **Amplitude:** the size of the swing in the units of the chart.

## Rules
1. End the window today. Never measure on data that already contains the turn to be predicted.
2. Start with about 1,200 bars: about three repetitions of the longest cycle to detect reliably, for cycles up to 400 bars. Add history only when the spectrum shows no clear peaks.

*Why: the book, "The window".*

3. Treat every peak of a spectrum as a claim. Judge each cycle by four values: the Bartels score, the Rank, the Stability Score and the strength. Each answers a different question. *Why: the book, "Test and rank".*
4. Use the current phase for a projection and the average phase, taken over the whole window, for a vote among cycles. *Why: the book, "The numbers on your screen".*

## Reading the numbers
- The Bartels score: a test of repetition, whether chance alone could have made the peak. Only peaks that pass the scanner's default gate reach the list. Its meaning and its limits are in the chapter "Before you trust a peak".
- The Rank: whether a peak stands out, sharp and on its own. Rank 1 is often not the strongest cycle, and the strongest cycle can carry no Rank.
- The Stability Score: whether the cycle has kept its beat lately.
- The strength: amplitude divided by length, the price movement per bar, on a scale of the scanner's own. A long cycle with a large amplitude can move price less per bar than a short one with a modest amplitude.

*Why: the book, "Test and rank".*

## Warnings
- More data is not always better: a long window averages length, phase and amplitude, and a projection needs the values of today. *Why: the book, "The window".*
- How straight the trend is drawn decides what counts as a cycle. A trend filter can also draw waves of its own. *Why: the book, "Taking the trend out".*
- A spectrum cannot say when a cycle was active. The fast Fourier transform answers only at a fixed grid of lengths set by the window. *Why: the book, "One length at a time".*

## Read in the book
- "Four questions to a chart": the order of the steps.
- "The window": why it ends today.
- "Taking the trend out": the filter's one setting.
- "One length at a time": why the Goertzel algorithm.
- "Test and rank": the gate and the judgments.
- "The numbers on your screen": what each value answers.
