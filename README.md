# 🎨 AI Virtual Painter — Hand‑Gesture Drawing with MediaPipe & OpenCV

**Course:** DAI 352 – Advanced Machine Learning Lab (Fall 2026/2027), Abdullah Al‑Salem University
**Track:** A — AI Virtual Painter
**Team:**
| Name | Student ID |
|---|---|
| Rayan Alsousou | 2231171865 |
| Muhammed Mustafa | 2231171908 |

![UI preview](assets/ui_preview.png)

## The problem
Drawing on a whiteboard or screen normally needs a mouse, stylus or touch screen. In classrooms,
presentations or hygienic settings (no shared devices), a **touch‑free** way to draw and annotate is useful.
We use a normal webcam and a hand‑landmark ML model, so it needs **no special hardware**: just raise a finger and draw in the air.

## Why this CV approach
- **MediaPipe Hand Landmarker** gives 21 3D hand keypoints in real time on a CPU. It's a two‑stage pipeline: a palm detector finds a bounding box, then a landmark regression model predicts the keypoints, with tracking between frames.
- With keypoints we can recognise gestures with **simple, explainable rules** (which fingers are up) instead of training a separate gesture classifier.
- **OpenCV + NumPy** handle the camera, drawing, and mask‑based blending of the canvas onto the video.

## Features
Based on Murtaza's Workshop *AI Virtual Painter* tutorial. We added:
- ✅ Updated to the **MediaPipe Tasks API** (the tutorial's `mp.solutions` API is removed in new MediaPipe)
- ✅ **5 colors + eraser**, toolbar drawn in code
- ✅ **Rectangle & circle** shape tools with live preview
- ✅ **Undo / Redo** (toolbar + keys), and a clear can be undone too
- ✅ **Open‑palm clear gesture** with a hold timer
- ✅ **Save drawing** as PNG to `assets/drawings/`
- ✅ Fingertip **smoothing (EMA)**, adjustable brush size, FPS / mode bar
- ✅ Thumb detection that works for **left and right hands**
- ✅ Edge cases: no camera, hand leaving the frame, drawing under the toolbar, one press per button hover

## Gestures & keys
| Gesture | Action |
|---|---|
| ☝️ Index finger | Draw |
| ✌️ Index + middle | Select from the toolbar |
| 🖐️ Open palm (hold ~1 s) | Clear canvas |
| ✊ Fist / no hand | Stop drawing (places the shape) |

Keys: `z` undo · `y` redo · `c` clear · `s` save · `+`/`-` brush size · `l` show/hide landmarks · `q`/Esc quit

## Installation & running
1. Install Python 3.10 or newer (tested with OpenCV 5.1.0, MediaPipe 1.2.3, NumPy 2.4.6) and clone the repo:
   ```bash
   git clone https://github.com/0rioq/ai-virtual-painter.git
   cd ai-virtual-painter
   ```
2. (Recommended) Create a virtual environment:
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook **locally** (it needs your webcam, so Colab won't work):
   ```bash
   jupyter notebook AI_Virtual_Painter.ipynb
   ```
5. Run all cells. The hand model downloads to `models/` the first time. A window opens; press `q` to quit.

## Repository structure
```
ai-virtual-painter/
├── AI_Virtual_Painter.ipynb   # all source code, commented, with explanations
├── models/                    # hand_landmarker.task (MediaPipe model weights)
├── assets/                    # screenshots / demo recordings
│   └── drawings/              # drawings saved from the app
├── requirements.txt
└── README.md
```

## Reference
Murtaza's Workshop: *AI Virtual Painter | OpenCV Python | Computer Vision* (YouTube) · MediaPipe Hand Landmarker documentation.
