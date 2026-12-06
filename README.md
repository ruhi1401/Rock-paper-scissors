# Hand Duel Live

A gesture-controlled Rock-Paper-Scissors game that runs entirely in your browser. Your webcam tracks your hand in real time, and a machine opponent that learns your habits plays against you.

Everything lives in one file, `hand-duel-live.html`. There is nothing to install or build.

## Screenshots

<img width="1600" height="792" alt="start-screen" src="https://github.com/user-attachments/assets/272884a1-4f7b-42e4-862a-86b9a0b7d880" />
<img width="1600" height="740" alt="paper-loss" src="https://github.com/user-attachments/assets/36946bfc-df54-4066-9271-e5f104ce3996" />
<img width="1600" height="722" alt="rock-tie" src="https://github.com/user-attachments/assets/0c8d41d1-c7f5-41af-a080-4960d7d9ed78" />
<img width="1600" height="765" alt="scissors-win" src="https://github.com/user-attachments/assets/95b2c3fd-b34c-44a6-a0b1-46c6cd324121" />



## Features

- **Live hand tracking** with MediaPipe Hand Landmarker, so no photos and no server calls
- **Gesture recognition** for rock (fist), paper (open hand) and scissors (index and middle fingers)
- **Adaptive opponent** that starts random, then learns which move you tend to follow each throw with and counters it
- **Countdown rounds** (3, 2, 1, Shoot!) with an optional auto-play mode
- **Live readout** on the camera feed showing the detected gesture and finger measurements
- **Private by design**: video is processed locally and never uploaded

## Quick start

1. Download or clone this repository.
2. Open `hand-duel-live.html` in a recent version of Chrome or Edge.
3. Click **Start camera** and allow camera access.
4. Click **Play a round**, then throw your gesture on "Shoot!".

If the browser blocks the camera when the file is opened directly, serve the folder locally instead:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/hand-duel-live.html`.

## How to play

| Gesture | Hand shape |
| --- | --- |
| Rock | Closed fist |
| Paper | Open hand, fingers spread or together |
| Scissors | Index and middle fingers extended, others folded |

Rock beats scissors, scissors beat paper, paper beats rock.

After "Shoot!", hold your gesture steady for a moment. The game watches your hand for up to about 1.8 seconds and uses the most consistent gesture it sees. If it cannot see a clear hand, the round is not counted and you can try again.

Tick **Keep playing automatically** to start a new round every couple of seconds. **Reset score** clears the score and the machine's memory of your habits.

## How it works

**Hand tracking.** The page loads `@mediapipe/tasks-vision` and the hand landmarker model, which return 21 landmarks per frame for your hand.

**Gesture classification.** For each of the four fingers, the distance from the fingertip to the wrist is divided by the hand size (wrist to the base of the middle finger). A finger counts as extended when that ratio is above 1.55. The thumb is ignored.

- Index and middle extended, ring and pinky folded: scissors
- Three or more fingers extended: paper
- Anything else: rock

**Opponent.** The machine keeps a table of which move you threw after each previous move. It predicts your most likely next move and plays the counter to it. It throws randomly for the first couple of rounds and 25% of the time after that, so it stays beatable.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Camera does not start | Allow camera access for the page, close other apps using the camera, or serve the file with `python3 -m http.server`. |
| "Could not start the camera" | The tracker loads from a CDN on first run, so check your internet connection. |
| Label says "No hand detected" | Keep your whole hand in frame about 50 to 70 cm from the camera, use brighter light, and avoid a cluttered background. |
| Gesture misread | Use the numbers in the on-screen label (index, middle, ring, pinky) to see what the tracker measures. A finger counts as extended above 1.55. Adjust the threshold in `classify()` if your hand or camera needs it. |

## Browser support

Works in current versions of Chrome and Edge. Other modern browsers may work but are untested. Camera access requires either `localhost` or a secure (`https`) page in most browsers.

## Tech

- Plain HTML, CSS and JavaScript (no build step)
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) (`@mediapipe/tasks-vision` 0.10.14, loaded from jsDelivr)
- Hand landmarker model loaded from Google's MediaPipe model storage

## Project structure

```
.
├── hand-duel-live.html   # the whole game
├── screenshots/          # images used in this README
└── README.md
```

## Customizing

- **Gesture threshold:** change `1.55` in `classify()`.
- **Opponent difficulty:** change the `0.25` random-move chance in `machineMove()`. Raise it for an easier opponent and lower it for a harder one.
- **Countdown speed:** change the `750` millisecond delay in the countdown loop inside `roundInner()`.

## License

Add a license of your choice, such as MIT, before publishing.
