# Virtual Keyboard Using Hand Gestures

A webcam-based virtual keyboard project that uses hand tracking to let a user interact with an on-screen keyboard through gestures.

## Overview

The application captures video from a webcam, detects hand landmarks, and uses hand movements to interact with a virtual keyboard. The project uses MediaPipe for hand tracking and OpenCV for camera capture and image processing.

## Features

- Hand tracking with MediaPipe
- On-screen virtual keyboard interface
- Text input through hand gestures
- Special-key support, including Space and Backspace
- Webcam-based interaction

## Technology

- Python 3
- OpenCV
- MediaPipe
- pynput

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/manmohanqqq/virtual-keyboard-using-hands-and-camera-.git
   cd virtual-keyboard-using-hands-and-camera-
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   If the repository does not contain a `requirements.txt` file, install the packages listed in the Technology section individually.

## Run

Run the project's main Python script:

```bash
python virtual_keyboard.py
```

If your main script has a different filename, replace `virtual_keyboard.py` with the actual filename.

Allow camera access, position your hand within the webcam view, and use the detected gestures to interact with the keyboard.

## Demo

A demo video or screenshots can be added here when available.

## Libraries and acknowledgements

- [MediaPipe](https://mediapipe.dev/)
- [OpenCV](https://opencv.org/)
- [pynput](https://pynput.readthedocs.io/)

## Contributing

Suggestions and improvements are welcome. Please open an issue to discuss a change before submitting a pull request.
