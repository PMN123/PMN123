# Hi, I’m Praniil

I study computer science and math at Purdue. I’m interested in quantitative research and accessible software.

![A capsule orbits Earth, an open hand sweeps sideways, and a basketball arcs toward the rim.](art/trajectory.svg)

## Four people, 302 biomarkers

My [model for tracking changes after spaceflight](https://github.com/PMN123/artemis2-normative-modeling-n4) won [first place](https://www.nasa.gov/hrp/winners-of-nasa-hrps-artemis-ii-data-methodology-challenge/) in NASA’s Artemis II Human Research Data Methodology Challenge.

I tested it on public data from the four Inspiration4 astronauts. Even if a measurement rose for all four, my exact two-sided sign-flip test couldn’t get below *p* = 0.125. I [tracked each person over time](https://github.com/PMN123/artemis2-normative-modeling-n4/blob/main/outputs/VALIDATION_REPORT.md) to see how close their readings came to their own preflight baseline.

## A swipe or a reach?

I built [HandsFree](https://github.com/PMN123/handsfree-office-v2) for people who find a mouse hard to use. Swiping left with an open hand should take you back a page. Reaching across the keyboard shouldn’t. One clue is whether your middle fingertip is above your wrist.

Fingertips can slip out of frame mid-swipe, so I added a tracker that follows all four knuckles together. On the [same 124 recorded swipes](https://github.com/PMN123/handsfree-office-v2/blob/main/docs/VIDEO_TESTS.md) replayed at 15 fps, the revised detector got **105 right, up from 54**.

## Down ten at the buzzer

Which buzzer? I checked [17,558 women’s college basketball games](https://github.com/PMN123/the-comeback-clock/blob/main/analysis/METHODS.md). Teams trailing by 10–12 points after the first quarter came back to win **11.1%** of the time. After the third, **5.2%**. [Try another deficit in The Comeback Clock](https://pmn123.github.io/the-comeback-clock/).

## One delay per speaker

[Mac Room Audio](https://github.com/PMN123/mac-room-audio) turns nearby laptops into speakers. Get the clicks to line up at my desk and they can sound out of sync at yours. I used [linear programming](https://github.com/PMN123/mac-room-audio/blob/main/seat_timing.py) to minimize the worst timing gap across three seats.
