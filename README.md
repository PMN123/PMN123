**Hi, I’m Praniil.** I study computer science and math at Purdue.

[**pmn123.github.io**](https://pmn123.github.io/) · [Interactive demos](https://pmn123.github.io/demo-lab/)

I won [NASA’s Artemis II data challenge](https://www.nasa.gov/hrp/winners-of-nasa-hrps-artemis-ii-data-methodology-challenge/) with a study of the four Inspiration4 astronauts. I ranked 301 of 302 biomarkers by how much they changed a day after landing. When I [left out one astronaut at a time](https://github.com/PMN123/artemis2-normative-modeling-n4/blob/main/outputs/VALIDATION_REPORT.md#leave-one-subject-out-sensitivity-top-9-r1-analytes), the top result fell to 230th in one run. Only three stayed in the top nine across all four.

- A static window might send [BetterRecorder](https://github.com/PMN123/betterrecorder/blob/2eda43eaa24c2a7ced78c0fbef23cf0ad1d9fec5/Sources/BetterRecorder/CaptureWriter.swift#L289-L301) just one frame. I repeat it with new timestamps so the recorder can finish each MP4 fragment. The [crash test](https://github.com/PMN123/betterrecorder/blob/2eda43eaa24c2a7ced78c0fbef23cf0ad1d9fec5/Support/tests/main.swift#L157-L172) kills the process after eight seconds and checks what survived.
- I worked on the iPhone controls for our team’s [HandsFree](https://pmn123.github.io/#handsfree) app. Later I added knuckle tracking and optical flow to catch swipes when fingertips leave the frame. On the [same 124 recordings](https://github.com/PMN123/handsfree-office-v2/blob/main/docs/VIDEO_TESTS.md) at 15 fps, the detector got 105 right, up from 54.
- Pinning an old class in Gradescope could hide an entire semester in BoilerSpace. I [fixed the importer](https://github.com/ltmerletti/BoilerSpace/pull/14) to read every course list.
