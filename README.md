# 🏋️ AI Real-time Gym Coach

A real-time workout form checker and AI voice coach that runs in the browser. It watches you through your webcam, tracks your body pose, counts reps, checks your form, and speaks corrections out loud while you train.

Built with Streamlit, MediaPipe Pose Landmarker, and an LLM-powered voice coach.

---
## About the Project

Most home workouts go wrong not because of effort but because of form. This project turns any laptop webcam into a form-checking gym trainer.

The app streams your webcam frames through WebRTC, runs pose estimation on every frame, and feeds the resulting joint angles into per-exercise detector classes. Those detectors count reps with an angle-based state machine and flag form errors (shallow squats, sagging hips, swinging curls, arched back on presses, off-balance lunges). When a form issue is detected, the app sends the event to an LLM that generates a short, spoken coaching cue — converted to audio and auto-played in the browser.

Every completed set is saved to a local SQLite database, so you get a per-user workout history that persists across sessions.

---

## Features

- **Real-time pose tracking** — 33-point body landmark detection on the live webcam stream, with skeleton overlay drawn on the video.
- **5 supported exercises** — Squats, Push-ups, Biceps Curls (Dumbbell), Shoulder Press, Lunges.
- **Automatic rep counting** — joint-angle state machine (down/up thresholds) per exercise, with a landmark-visibility check so partial-body frames don't create false reps.
- **Per-exercise form analysis** — each exercise reports its own metrics:

  | Exercise | Metrics tracked |
  |---|---|
  | Squats | Knee angle, back angle, depth status |
  | Push-ups | Elbow angle, body alignment, hip position |
  | Biceps Curls | Elbow angle, shoulder stability, swing detection |
  | Shoulder Press | Elbow angle, arm extension, back arch |
  | Lunges | Front knee angle, torso angle, balance status |

- **Proactive AI voice coach** — an LLM turns detected events and form issues into 10–15 word spoken cues. Fires on workout start, set completion, workout completion, lost pose, and ongoing form errors (throttled to once every 5 seconds so it doesn't talk over itself).
- **Set and rep planning** — choose exercise, number of sets, and reps per set before starting; live progress shown in the sidebar.
- **Workout history** — sets, reps and time per exercise stored in SQLite and displayed as an aggregated table per user per day.
- **Username-based sessions** — simple login wall that creates or fetches a user record.
- **Custom dark UI** — custom CSS, embedded font, and styles injected into the WebRTC iframe.

---

## Tech Stack

**Core**
- **Python** — application language
- **Streamlit** — web UI, session state, layout
- **streamlit-webrtc** — live webcam streaming into the Python backend over WebRTC

**Computer Vision**
- **MediaPipe Tasks — Pose Landmarker** (`pose_landmarker_full.task`) — 33-point 3D body landmark detection, run in `VIDEO` mode with detection, presence, and tracking confidence all set to `0.7`
- **OpenCV** (`opencv-python-headless`) — frame flipping, colour conversion, skeleton and text overlays
- **NumPy** — frame array handling

**AI Coaching**
- **Groq API** running **Llama 3.3 70B Versatile** — generates the coaching cues from a system prompt that defines the coach persona, input event format, and per-scenario response style. Keeps the last 10 turns as context, `temperature=0.4`.
- **gTTS (Google Text-to-Speech)** — converts the cue to MP3 in memory, auto-played through a hidden Streamlit audio element

**Data**
- **SQLite** — `users` and `exercises` tables, created on startup
- **Pandas** — groups workout history by exercise and date for display

---

## Project Structure

```
AI-Real-time-Gym-Coach/
│
├── main.py                     # Streamlit entry point — UI, sidebar, workout loop, history
├── early_main.py               # Earlier single-file prototype (kept for reference)
├── requirements.txt
│
├── .streamlit/
│   └── config.toml             # Dark theme settings
│
├── core/
│   └── base_exercise.py        # Abstract BaseExercise — angle math, landmark helpers
│
├── detectors/                  # One detector per exercise, each extends BaseExercise
│   ├── squat.py
│   ├── pushup.py
│   ├── biceps_curl.py
│   ├── shoulder_press.py
│   └── lunges.py
│
├── ml_models/
│   └── pose_landmarker_full.task   # MediaPipe pose model
│
├── services/
│   ├── auth/login_wall.py              # Username gate
│   ├── coaching/llm.py                 # Groq client wrapper + prompt handling
│   ├── coaching/tts.py                 # gTTS wrapper
│   ├── coaching/voice_pipeline.py      # Maps metrics → form issue → LLM → audio
│   ├── config/workout_config.py        # Exercise list, pose connections, metric fields, system prompt
│   ├── persistence/exercise_repository.py  # SQLite schema and queries
│   ├── state/session_defaults.py       # Streamlit session state defaults
│   ├── tracking/metrics.py             # Syncs detector output → session state → DB → voice events
│   ├── ui/style_loader.py              # CSS and font injection
│   └── vision/exercise_video_processor.py  # WebRTC frame processor, pose detection, overlays
│
└── static/
    ├── style.css
    └── AdobeClean.otf
```

---

## How It Works

```
Webcam → WebRTC stream → VideoProcessorClass.recv()
   → MediaPipe Pose Landmarker → 33 landmarks
   → Exercise detector (angle calculation + state machine)
   → metrics { reps, angles, form status }
        ├── drawn as overlay on the returned video frame
        └── synced into Streamlit session state
              ├── sidebar metrics + progress
              ├── SQLite (on set completion)
              └── VoicePipeline → form issue → Groq LLM → gTTS → autoplayed audio
```

Rep counting example (squats): the knee angle is calculated from the hip–knee–ankle points on whichever leg is more visible. Dropping below 100° sets the stage to `down`; returning above 160° while in `down` sets the stage to `up` and increments the rep count. The back angle (shoulder–hip–knee) is checked separately to flag excessive forward lean.

---

## Getting Started

### Prerequisites

- Python 3.10–3.12
- A webcam
- A **Groq API key** — free at [console.groq.com](https://console.groq.com)

### 1. Clone the repository

```bash
git clone https://github.com/mahima032004/AI-Real-time-Gym-Coach.git
cd AI-Real-time-Gym-Coach
```

### 2. Create a virtual environment

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add your Groq API key

Create `.streamlit/secrets.toml`:

```toml
GROQ_API_KEY = "your_groq_api_key_here"
```

Or set it as an environment variable:

```bash
# macOS / Linux
export GROQ_API_KEY="your_groq_api_key_here"

# Windows (PowerShell)
$env:GROQ_API_KEY="your_groq_api_key_here"
```

Both files are already git-ignored. The app checks the environment variable first, then Streamlit secrets.

### 5. Run the app

```bash
streamlit run main.py
```

Open `http://localhost:8501`, allow camera access when prompted, enter a username, set your workout plan in the sidebar, and hit **Start Workout**.

---

## Usage Tips

- Stand far enough back that your **full body is in frame** — the detectors skip frames where key landmarks fall below 70% visibility.
- Face the camera side-on for squats and lunges, and side-on for push-ups, so the working joints stay visible.
- Good, even lighting improves landmark stability noticeably.
- The coach speaks at most once every 5 seconds during a set, so let it finish before expecting the next cue.

---

## Configuration

| What to change | Where |
|---|---|
| Add or rename exercises | `services/config/workout_config.py` → `EXERCISE_OPTIONS`, `METRICS_FIELDS` |
| Coach personality and cue style | `services/config/workout_config.py` → `PROMPT` |
| LLM model or temperature | `services/coaching/llm.py` |
| Rep thresholds and visibility cutoffs | the relevant file in `detectors/` |
| Voice cue frequency | `services/coaching/voice_pipeline.py` → the 5-second throttle |
| Theme colours | `.streamlit/config.toml` |

### Adding a new exercise

1. Create `detectors/your_exercise.py` with a class extending `BaseExercise`, implementing `process(landmarks)` and `reset()`.
2. Return a metrics dict containing `reps` plus whatever angles and status strings you want to show.
3. Register the class in the `_detectors` dict in `services/vision/exercise_video_processor.py`.
4. Add the exercise name to `EXERCISE_OPTIONS` and its fields to `METRICS_FIELDS`.
5. Add a sidebar metrics block in `main.py` and a form-issue rule in `voice_pipeline.py`.

---

## Roadmap

- [ ] Rep tempo and time-under-tension tracking
- [ ] Charts and streaks in the workout history view
- [ ] More exercises (deadlifts, planks, rows)
- [ ] Session summary at the end of a workout
- [ ] Deployment guide for Streamlit Community Cloud (with a TURN server for WebRTC)

---

## Known Limitations

- Pose estimation is 2D-projected, so heavy occlusion or an off-angle camera will affect accuracy.
- Best results with a single person in frame.
- Coaching cues need internet access for both the Groq API and gTTS.
- WebRTC may need a TURN server when deployed behind restrictive networks; the app currently uses a public Google STUN server only.

---

## Contributing

Issues and pull requests are welcome. For larger changes, open an issue first to discuss what you'd like to change.

---

## Author

**Mahima**
GitHub: [@mahima032004](https://github.com/mahima032004)

---

## Acknowledgements

- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) for the Pose Landmarker model
- [Streamlit](https://streamlit.io/) and [streamlit-webrtc](https://github.com/whitphx/streamlit-webrtc)
- [Groq](https://groq.com/) for fast Llama inference
