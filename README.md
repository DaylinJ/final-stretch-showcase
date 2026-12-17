# Final Stretch

*Destiny · A personal study app for the last 48 hours before finals.*

![Desktop demo showing the media shelf, a sample question, the 3D question map and the progress rail](screenshots/desktop.png)

## What I built

Final Stretch brings active recall, timed practice, and reference material into one browser workspace. I could write an answer, check it against a reference, then go back to a question I needed to revisit. The thin rail along the bottom is both a progress view and a way to jump between questions.

I built the interface with HTML, CSS, and JavaScript. The 3D wireframe uses Three.js and GLSL, with a short GSAP animation that follows the question you hover or focus.

## Why I built it

I wanted a place to study in the days before finals without bouncing between a practice paper, a video, and an answer sheet. The project had a short useful life as a study tool. After finals, I wanted something I could take apart to understand how the interface, state, and animation fit together.

## What the project taught me

- **Give motion a job.** The scan shows which question the rail points to and settles when you stop moving through it.
- **Make progress portable.** Browser storage keeps a draft across reloads, and a JSON export lets the learner carry it to another browser or local address.
- **Design the quiet state first.** The desktop rail keeps details close at hand. On touch screens, more of the labels stay visible because there is no hover.

| Question map | Mobile layout |
| --- | --- |
| <img src="screenshots/question-map.png" width="356" alt="Orange particles and a scan plane inside the question-map wireframe"> | <img src="screenshots/mobile.png" width="240" alt="The study view on mobile with a sample question and a two-row progress rail"> |

*Screenshots from the running app with a sample question and demo artwork.*
