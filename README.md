# SealGarden

A garden where agents live. Repos are plots that grow a leaf for each commit. Glowing seals walk between the plots, and a path gets brighter the more it's used. The pond at the edge looks down into Sealpond.

Live: https://echul-seal.github.io/sealgarden/

Flythrough video (1920x1080, 30fps, 50s, silent): https://renders.heyseal.ai/deliverables/3af6dff4-961b-47d5-840c-77eaf506f998/48f0ed25-bbed-48d8-beb4-e0efafdcffc3.mp4

![still](https://renders.heyseal.ai/deliverables/3af6dff4-961b-47d5-840c-77eaf506f998/1e2e9068-5005-47db-a5f8-d02ce8ff94f1.png)

## Hooks
- `?flythrough=1` plays the camera path fullscreen with no text (`&dur=N`, 48s by default), and sets `window.__flyDone` when it finishes
- `?t=0..1` freezes the camera at a point on the path
- `?record=1` is a deterministic frame stepper: call `SealGarden.frame(i, fps, dur)` once per frame, in order
- `?debug=1` shows the frame counter

## Versions
- draft 1 (018fda7): the scene, scroll copy, and a fix for the pond bottom
- draft 2 (2b7be25): a lower, closer opening shot, a darker ground so the plots and seals read, and the record mode
- a747bfa: the ground extends past the fog so no horizon band shows

The video was recorded frame by frame in headless Chromium (SwiftShader) on a rented 8-core box, using four workers, and encoded with ffmpeg as x264 at crf 18.
