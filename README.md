# AI Virtual Painter - Hand Gesture Drawing with MediaPipe and OpenCV

**Course:** DAI 352 – Advanced Machine Learning Lab (Fall 2026/2027), Abdullah Al-Salem University
**Track:** A - AI Virtual Painter
**Team:**
| Name | Student ID |
|---|---|
| Rayan Alsousou | 2231171865 |
| Muhammed Mustafa | 2231171908 |

![UI preview](assets/ui_preview.png)

## Problem
 
Drawing on a screen usually needs a mouse, a pen or a touch screen. We wanted a way to draw without touching anything, using only a normal webcam. This can be useful in presentations or in class, where you want to point or draw on the screen from a distance.
 
## Approach
 
We used MediaPipe's hand landmark model, which finds 21 points on the hand in real time and runs on a normal laptop CPU. From these points we check which fingers are up, and each finger combination is a different action (draw, select, clear). We didn't need to train our own model because the landmarks are enough to recognize the gestures. OpenCV is used for the camera, drawing and combining the drawing with the camera image.
 
The project is based on the AI Virtual Painter tutorial by Murtaza's Workshop. We added:
 
- rectangle and circle tools
- undo and redo
- clear the screen by holding an open palm for about 1 second
- 5 colors and an eraser, with a toolbar drawn in code instead of images
- saving the drawing as an image
- smoothing for the fingertip so the lines are less shaky
- brush size control and an FPS / mode bar
- the tutorial used `mp.solutions`, which doesn't exist in new MediaPipe versions, so we rewrote the hand detector with the new HandLandmarker API
 
## How to use
 
| Gesture | Action |
|---|---|
| Index finger up | Draw |
| Index + middle up | Choose from the toolbar |
| Open palm (hold) | Clear |
| Fist | Stop drawing |
 
Keys: z undo, y redo, c clear, s save, + / - brush size, l show/hide landmarks, q quit
 
## Installation
 
1. Clone the repo
 
```
git clone https://github.com/0rioq/AI-Virtual-Painter.git
cd AI-Virtual-Painter
```
 
2. Install the libraries (we used OpenCV 5.1.0, MediaPipe 1.2.3, NumPy 2.4.6)
 
```
pip install -r requirements.txt
```
 
3. Open `AI_Virtual_Painter.ipynb` in Jupyter or VS Code and run all the cells. It needs a webcam, so it won't work on Google Colab.
 
The model file is in `models/hand_landmarker.task`. If it's missing, the notebook downloads it.
 
## Files
 
```
AI_Virtual_Painter.ipynb   code
models/                    hand landmark model
assets/                    screenshots and saved drawings
requirements.txt
README.md
```
 
## References
 
- Murtaza's Workshop, AI Virtual Painter | OpenCV Python | Computer Vision (YouTube)
- MediaPipe Hand Landmarker documentation
