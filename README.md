# Hi, I’m Praniil Nagaraj

I study **computer science and math at Purdue**. My model for tracking astronaut recovery won **[first place](https://www.nasa.gov/hrp/winners-of-nasa-hrps-artemis-ii-data-methodology-challenge/)** in NASA’s Artemis II Human Research Data Methodology Challenge.

## [Try 30 projects in your browser →](https://pmn123.github.io/demo-lab/)

No setup or sign-in. [Replay a flight](https://pmn123.github.io/go-around-lab/) or [design a tactile chart](https://pmn123.github.io/demo-lab/raised/).

![A capsule orbits Earth, an open hand sweeps sideways, and a basketball arcs toward the rim.](art/trajectory.svg)

## Four astronauts, 302 biomarkers

I tested my [Python model](https://github.com/PMN123/artemis2-normative-modeling-n4) on seven time points from the public Inspiration4 dataset. Even if a reading rose for all four astronauts, my exact two-sided sign-flip test couldn’t give a *p*-value below 0.125. I [tracked each person’s changes](https://github.com/PMN123/artemis2-normative-modeling-n4/blob/main/outputs/VALIDATION_REPORT.md) from their own preflight baseline and pooled information across biomarkers to estimate variability.

## A swipe or a reach?

I built [HandsFree](https://github.com/PMN123/handsfree-office-v2) for people who find a mouse hard to use. A left swipe should take you back a page. Reaching across the keyboard shouldn’t.

Fingertips can slip out of frame, so I added knuckle tracking and optical flow. On the [same 124 swipes replayed at 15 fps](https://github.com/PMN123/handsfree-office-v2/blob/main/docs/VIDEO_TESTS.md), the revised detector got **105 right, up from 54**. Both ignored the same 174 of 175 control clips.

## Systems and tools

- **[Pass the Hat](https://github.com/PMN123/pass-the-hat)** saves each simulated payout batch before sending it. If the reply gets lost, [the retry reuses the request ID](https://github.com/PMN123/pass-the-hat/blob/a47dab78969130e426e4a66eb902a561f1dca297/src/passthehat/services/payouts.py#L247-L303).
- **[BoilerPlanner](https://github.com/PMN123/BoilerPlanner)** uses React and Python to show [which prerequisites would break](https://github.com/PMN123/BoilerPlanner/blob/main/docs/compare-terms.md) before you move a class to another semester.
- **[Trapdoor](https://github.com/PMN123/trapdoor)** is a Jac app I co-built at JacHacks to test regulatory rules. In the [simulator added after the event](https://pmn123.github.io/demo-lab/trapdoor/), you can catch double-counted overtime and replay the fix.
- **[Mac Room Audio](https://github.com/PMN123/mac-room-audio)** syncs laptop speakers. A [linear program](https://github.com/PMN123/mac-room-audio/blob/main/seat_timing.py) minimizes the worst timing gap across three seats.

## Team contributions

I added background workers to [BillClarity](https://github.com/UAgarwal7/BillClarity/commit/a4871c4ed7039c4e4cddbb06890a0e3f978b2d2e) to parse bills from an Amazon SQS queue. In [BoilerSpace](https://github.com/ltmerletti/BoilerSpace/pull/17), I added on-demand access to grades and released feedback, keeping both out of routine syncs.

<details>
<summary>More projects · audio, transcription and puzzles</summary>

- **The recorder quits mid-take.** A [BetterRecorder test](https://github.com/PMN123/betterrecorder/blob/5548726b7b30d6ac9ed67e4ba17cf1fd1d4db516/Support/tests/run.sh#L34-L41) forces the writer to exit, then checks what a fresh process can still read.
- **Who said “Amber”?** In [Turn Stitch](https://github.com/PMN123/turn-stitch), two speakers each overlap that word for 360 milliseconds. The app flags the tie for review.
- **Can you get both birds home in two moves?** [Play Rookery](https://pmn123.github.io/rookery/). Its hints [work backward from the solved board](https://github.com/PMN123/rookery/blob/81f22dde9de0a866a570e6021dc63a46ea23ccc1/engine.js#L58-L78).

</details>

---

**Down ten at the buzzer. Which buzzer?** Across [17,558 women’s college basketball games](https://github.com/PMN123/the-comeback-clock/blob/main/analysis/METHODS.md), teams down 10–12 points after the first quarter won **11.1%** of the time. After the third, **5.2%**. [Try another deficit in The Comeback Clock](https://pmn123.github.io/the-comeback-clock/).
