# GestureLab · first prototype

This was my first browser experiment with webcam controls. Its pinch-to-draw interaction now lives in **[Kinetic Room](https://github.com/mosami10/Playlab)**. Choose Air ink there for pointer support, selectable colours, undo and PNG export.

## What works here

- Debug Tracking shows the landmarks detected by MediaPipe Holistic.
- Air Drawer starts a stroke when the thumb and index finger meet.
- Hand Connect draws lines between tracked hands.

The Particle Text and X-Ray Vision cards are placeholders in this early build. The [PRISM collection](https://github.com/mosami10/Playlab/tree/main/prism) includes a working Particle Text mode.

## Run this version

Run `python3 -m http.server 8080 --bind 127.0.0.1` in the repository root and visit [localhost:8080](http://localhost:8080/). Allow camera access and hold your hands in view. The original downloads the tracking library and models from the internet. Close the tab when finished to release the camera.

The [tracker](js/core/tracker.js) feeds a [mode manager](js/core/mode-manager.js). [Air Drawer](js/modes/air-draw-mode.js) stores each continuous pinch as a separate stroke.
