# Agent-run browser capture

Read when Phase 3 has an agent-run test and a browser control surface is available.

## Pick the browser

Prefer T3's preview tools (`preview_open`, `preview_act`, `preview_recording_start` / `preview_recording_stop`) when present. With T3's recording settings "Show mouse presses" and "Show key presses" on, recordings mark the agent's clicks with a blue ring at the cursor, which is hard to see on blue elements, and key presses from agent input have not been observed to display. Name every click and key press in the caption. Otherwise use another connected browser control, such as Claude in Chrome, following its own skill. With no browser control, run the test as human-run.

Open a new tab in an incognito or test profile for the dev server or local build. Do not drive the user's tabs or signed-in sessions.

## Record one test per clip

1. Bring the page to the test's starting state before recording. Reset between tests by navigation, such as `preview_navigate` to the same URL, not by running code in the page.
2. Start recording and perform only that test's steps.
3. At the result, take the evidence screenshot (`preview_snapshot` with `save=true`) before stopping the recording; this also holds the result on screen for about a second.
4. Keep clips under about 20 seconds. Split longer flows into separate tests.
5. Do not inject scripts or overlays into the page under test. Page state must come from the app.

## Make the evidence still

Recorded video can soften while the page is idle, so use the screenshot from step 3 rather than a video frame. If it is missing, pull a sharp frame with ffmpeg (`ffmpeg -ss <seconds> -i clip.mp4 -frames:v 1 still.png`). Crop to the element the result is judged on and draw a red callout box around it, following html-communication's "What does it look like?" row. Keep the full frame only when overall layout is the point.

Save clips and stills under `artifacts/gauntlet/` with the test number in the filename.

## Present for confirmation

Embed the still with a caption that names the test, the expected result, and every click and key press (for example "typed `hello`, pressed `Ctrl+A`, clicked Save"). Embed the clip directly under it with Markdown image syntax and its absolute path; T3 plays it inline. Link it only where embedding is unsupported. Ask the user to confirm the observed result matches the expectation, or say what looks wrong. Record the clip, still, and the user's answer in `review.md`.

## Stop conditions

Stop and switch the test to human-run when the browser control fails twice on the same step, the target needs real credentials, payments, or messages to other people, or the behavior depends on hardware, audio, real assistive technology, or a judgment of feel. Report the switch and its reason in `review.md`.
