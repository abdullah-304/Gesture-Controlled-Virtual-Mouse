# Gesture-Controlled Virtual Mouse

Control your computer with hand gestures using your webcam! This project uses MediaPipe for hand tracking and allows you to perform mouse operations, control system volume, brightness, and more - all without touching your keyboard or mouse.

## Features

- **Cursor Movement**: Move your cursor with hand gestures
- **Click Operations**: Left click, right click, and double click
- **Drag and Drop**: Click and drag functionality
- **Volume Control**: Adjust system volume with pinch gestures
- **Brightness Control**: Change screen brightness with hand movements
- **Scroll**: Vertical and horizontal scrolling

## Gesture Guide

| Gesture | Action |
|---------|--------|
| ✌️ V-Gesture (Index + Middle) | Activate cursor movement mode |
| ✊ Fist | Click and drag |
| 🖕 Middle Finger (after V) | Left click |
| ☝️ Index Finger (after V) | Right click |
| ✌️ Two Fingers Closed (after V) | Double click |
| 🤏 Pinch (Minor Hand) | Scroll vertically/horizontally |
| 🤏 Pinch (Major Hand) | Control brightness/volume |

## Prerequisites

- **Python 3.10** (Required for MediaPipe compatibility)
- **Webcam** (Built-in or external)
- **Windows OS** (for volume and brightness control features)

## Installation

### Step 1: Install Python 3.10

Download and install Python 3.10 from the official website:
- [Python 3.10.0 Download](https://www.python.org/downloads/release/python-3100/)
- ✅ **Important**: Check "Add Python to PATH" during installation

### Step 2: Clone or Download the Project

```bash
cd C:\Users\YourUsername\Desktop
git clone https://github.com/abdullah-304/Gesture-Controlled-Virtual-Mouse.git
cd Gesture-Controlled-Virtual-Mouse
```

### Step 3: Create Virtual Environment

```bash
py -3.10 -m venv venv
```

### Step 4: Activate Virtual Environment

```bash
venv\Scripts\activate
```

You should see `(venv)` at the start of your command prompt.

### Step 5: Install Dependencies

```bash
pip install opencv-python eel mediapipe pyautogui comtypes pycaw screen-brightness-control protobuf
```

### Step 6: Install Specific MediaPipe Version

```bash
pip uninstall mediapipe
pip install mediapipe==0.10.9
```

## Usage

### Running the Gesture Controller

1. **Activate the virtual environment** (if not already activated):
   ```bash
   venv\Scripts\activate
   ```

2. **Run the program**:
   ```bash
   python src/Gesture_Controller.py
   ```

3. **A window will open** showing your webcam feed with hand tracking landmarks

4. **Perform gestures** in front of your webcam to control your computer

5. **Press Enter** in the camera window to quit the application

### Tips for Best Performance

- Ensure good lighting for better hand detection
- Keep your hand clearly visible to the camera
- Avoid cluttered backgrounds
- Position yourself about 1-2 feet from the webcam
- Make gestures clearly and hold them for a moment

## Project Structure

```
Gesture-Controlled-Virtual-Mouse/
│
├── src/
│   ├── Gesture_Controller.py    # Main gesture recognition and control
│   └── app.py                    # Application entry point (if using Eel)
│
├── venv/                         # Virtual environment (created during setup)
├── requirements.txt              # Python dependencies
├── README.md                     # This file
└── .gitignore                    # Git ignore file
```

## Dependencies

- **opencv-python**: Computer vision and camera handling
- **mediapipe==0.10.9**: Hand tracking and landmark detection
- **pyautogui**: Mouse and keyboard control
- **eel**: GUI framework (if using web interface)
- **comtypes**: COM library for Windows
- **pycaw**: Audio control for Windows
- **screen-brightness-control**: Screen brightness adjustment
- **protobuf**: Protocol buffers for MediaPipe

## Troubleshooting

### Camera not opening
- Check if another application is using your webcam
- Try closing applications like Zoom, Teams, Skype, etc.
- Verify camera permissions in Windows Settings

### Import errors
- Make sure virtual environment is activated (`(venv)` should appear in terminal)
- Reinstall dependencies: `pip install -r requirements.txt`
- Verify Python version: `python --version` (should be 3.10.x)

### Gestures not recognized
- Ensure good lighting conditions
- Keep your hand clearly visible and centered in the frame
- Try moving closer or further from the camera
- Make gestures more deliberately and hold them longer

### MediaPipe errors
- Ensure you're using MediaPipe 0.10.9: `pip show mediapipe`
- If issues persist, try: `pip uninstall mediapipe && pip install mediapipe==0.10.9`

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Built with [MediaPipe](https://mediapipe.dev/) by Google
- Hand tracking powered by machine learning
- Inspired by touchless computing interfaces

## Contact

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Enjoy controlling your computer with just your hands! 👋**
**Designed by Muhammad Abdullah Waheed**