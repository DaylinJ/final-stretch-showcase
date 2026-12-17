# Final Stretch

**Destiny · A local-first study workspace with a 3D question map.**

I built Final Stretch for my coursework so I could work through a question, check the source, and pick up where I left off in one place. The app combines active recall, timed practice, and a reference library for video and PDFs.

![Final Stretch desktop workspace with a media shelf, sample question, wireframe question map, and progress rail](screenshots/desktop.png)

*Running application with a sample question and demo artwork.*

## Design

I wanted the question and the answer field to hold the screen. An earlier version gave every question a boxed tile and a permanent label. At a 1440 × 790 desktop viewport, I cut the footer from 114 px to 58 px. The result is a thin, navigable scale. The current question stays marked, and hover or keyboard focus brings up the detail. The narrow layout keeps more labels visible for touch.

The orange scan is part of that navigation. When a question is previewed, the wireframe turns and the scan lights up the corresponding point in the volume. It settles once the change is shown.

<details>
<summary>Watch the question map scan</summary>
<br>
<img src="screenshots/question-scan.gif" width="356" alt="An orange scan crosses a wireframe volume and illuminates the selected question among the particles">
<br>
<sub>Frames captured from the app’s WebGL renderer.</sub>
</details>

| Question map | Mobile layout |
| --- | --- |
| <img src="screenshots/question-map.png" width="356" alt="Close-up of the orange scan and particle filaments inside the wireframe question map"> | <img src="screenshots/mobile.png" width="240" alt="Mobile study view with a sample question and a two-row progress rail"> |

## Implementation

- **Rendering.** Three.js buffer geometry holds the question points and particle filaments. GLSL uniforms carry the selected question and scan phase. A GSAP timeline updates those values and redraws the scene during the transition. A static canvas covers reduced motion and WebGL fallback.
- **Study state.** JavaScript modules separate drafts, recall ratings, and mock exam state from the UI. The browser keeps progress in localStorage. JSON backups are validated and previewed before import, so a browser or origin change can be tested without touching the original record.
- **Local delivery.** The Node.js and esbuild workflow packages the app with local assets. The development server supports byte ranges for seeking in lecture videos. The baseline passed 23 study-engine tests. Browser checks covered draft recovery, backup transfer across origins, and media seeking.

## How I worked

I used Codex for implementation and iteration, with Impeccable as a design reference. My focus was defining what the workspace should do and editing it down after seeing it in use. The GitHub CLI and GitHub Actions supported versioned checkpoints and source checks. The app runs locally and this repository documents the design with demo content.

Final Stretch is also a parallel design experiment for [Academic OS](https://github.com/DaylinJ/academic-os-case-study), my broader coursework planning project. Here I could explore the study session itself, especially how much progress information belongs in view while someone is trying to answer a question. That’s the part I want to carry forward.

The sparse markings and monochrome surfaces take cues from Shawn Lukas’s [Blocks](https://blocks.shawnlukas.com/). [Festina](https://festina.vc/) was a reference for pairing a restrained layout with a single 3D focal point.
