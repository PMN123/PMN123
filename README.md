# Hi, I’m Praniil

I study computer science and math at Purdue. I like statistics, accessible software and finding the smallest example that breaks my code.

In the [demo gallery](https://pmn123.github.io/demo-lab/), you can [design a tactile chart](https://pmn123.github.io/demo-lab/raised/) or [catch a bug in a simulated overtime rule](https://pmn123.github.io/demo-lab/trapdoor/).

![A capsule orbits Earth, an open hand sweeps sideways, and a basketball arcs toward the rim.](art/trajectory.svg)

## Four people, 302 biomarkers

My [model for tracking changes after spaceflight](https://github.com/PMN123/artemis2-normative-modeling-n4) won [first place](https://www.nasa.gov/hrp/winners-of-nasa-hrps-artemis-ii-data-methodology-challenge/) in NASA’s Artemis II Human Research Data Methodology Challenge.

I tested it on public data from the four Inspiration4 astronauts. Even if a measurement rose for all four, my exact two-sided sign-flip test couldn’t get below *p* = 0.125. I [tracked each person’s readings](https://github.com/PMN123/artemis2-normative-modeling-n4/blob/main/outputs/VALIDATION_REPORT.md) against their own preflight baseline.

## A swipe or a reach?

I built [HandsFree](https://github.com/PMN123/handsfree-office-v2) for people who find a mouse hard to use. Swiping left with an open hand should take you back a page. Reaching across the keyboard shouldn’t.

Fingertips can slip out of frame, so I started tracking all four knuckles together. On the [same 124 recorded swipes](https://github.com/PMN123/handsfree-office-v2/blob/main/docs/VIDEO_TESTS.md) replayed at 15 fps, the revised detector got **105 right, up from 54**.

## Down ten at the buzzer

Which buzzer? I checked [17,558 women’s college basketball games](https://github.com/PMN123/the-comeback-clock/blob/main/analysis/METHODS.md). Teams down 10–12 points after the first quarter won **11.1%** of the time. After the third, **5.2%**. [Try another deficit in The Comeback Clock](https://pmn123.github.io/the-comeback-clock/).

## Four edge cases

- **The payout timed out. Did the band get paid?** [Pass the Hat](https://github.com/PMN123/pass-the-hat) saves each simulated payout batch before sending it and [reuses the request ID](https://github.com/PMN123/pass-the-hat/blob/a47dab78969130e426e4a66eb902a561f1dca297/src/passthehat/services/payouts.py#L247-L303) on retry.
- **The recorder quits mid-take.** A [BetterRecorder test](https://github.com/PMN123/betterrecorder/blob/5548726b7b30d6ac9ed67e4ba17cf1fd1d4db516/Support/tests/run.sh#L34-L41) forces the writer to exit, then checks what a fresh process can still read.
- **Who said “Amber?”** In [Turn Stitch](https://github.com/PMN123/turn-stitch), two speakers each overlap that word for 360 milliseconds. The app flags the tie for review.
- **The speakers line up at my desk but echo at yours.** [Mac Room Audio](https://github.com/PMN123/mac-room-audio) turns laptops into speakers and uses [linear programming](https://github.com/PMN123/mac-room-audio/blob/main/seat_timing.py) to minimize the worst timing gap across three seats.

## Team projects

I added background workers to [BillClarity](https://github.com/UAgarwal7/BillClarity/commit/a4871c4ed7039c4e4cddbb06890a0e3f978b2d2e) to parse bills from an Amazon SQS queue. In [BoilerSpace](https://github.com/ltmerletti/BoilerSpace/pull/17), I added on-demand access to grades and released feedback, keeping both out of routine syncs.

---

Can you get both birds home in two moves? [Play Rookery](https://pmn123.github.io/rookery/). The hint button [works backward from the solved board](https://github.com/PMN123/rookery/blob/81f22dde9de0a866a570e6021dc63a46ea23ccc1/engine.js#L58-L78).
