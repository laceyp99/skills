# Agent-run browser capture

Read when Phase 3 has an agent-run test and a browser control surface is available.

## Pick the browser

Prefer T3's preview tools (`preview_open`, `preview_act`, `preview_recording_start` / `preview_recording_stop`) when present. With T3's recording settings "Show mouse presses" and "Show key presses" on, recordings mark the agent's clicks with a ring at the cursor; key presses from agent input have not been observed to display, so treat keys as caption text. Otherwise use another connected browser control, such as Claude in Chrome, following its own skill. With no browser control, run the test as human-run.

Open a new tab in an incognito or test profile for the dev server or local build. Do not drive the user's tabs or signed-in sessions.

## Record one test per clip

1. Navigate and settle the page to the test's starting state before recording.
2. Start recording, perform only that test's steps, pause about 1 second on the result, then stop.
3. Keep clips under about 20 seconds. Split longer flows into separate tests.
4. Do not inject scripts or overlays into the page under test. Page state must come from the app.

## Make the evidence still

Recorded video can soften while the page is idle, so take the still from a sharp moment: a `preview_snapshot` with `save=true` at the result, or a frame pulled with ffmpeg (`ffmpeg -ss <seconds> -i clip.mp4 -frames:v 1 still.png`). Crop to the element the result is judged on and draw a red callout box around it, following html-communication's "What does it look like?" row. Keep the full frame only when overall layout is the point.

Save clips and stills under `artifacts/gauntlet/` with the test number in the filename.

## Present for confirmation

Render the still inline with a caption that names the test, the expected result, and the keys pressed (for example "typed `hello`, then `Ctrl+A`"). Link the clip by absolute path. Ask the user to confirm the observed result matches the expectation, or say what looks wrong. Record the clip, still, and the user's answer in `review.md`.

## Stop conditions

Stop and switch the test to human-run when the browser control fails twice on the same step, the target needs real credentials, payments, or messages to other people, or the behavior depends on hardware, audio, real assistive technology, or a judgment of feel. Report the switch and its reason in `review.md`.
