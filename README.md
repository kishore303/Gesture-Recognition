# Gesture Recognition

A real-time hand gesture recognition system using MediaPipe and OpenCV that detects and classifies hand gestures from a webcam feed.

## Overview

Gesture Recognition is a computer vision application that uses Google's MediaPipe library to detect hand landmarks and classify various hand gestures. The system processes video feed from a webcam in real-time, identifies hand positions, and recognizes specific gesture patterns.

## Features

- **Real-time Hand Detection**: Detects hand landmarks using MediaPipe's Hand Landmarker
- **Gesture Classification**: Recognizes four distinct gestures:
  - `STOP` - All five fingers up
  - `LAND` - No fingers up (closed fist)
  - `FOLLOW` - Only thumb up
  - `UNKNOWN` - Other finger combinations
- **Visual Feedback**: Displays hand landmarks and detected gestures on the video stream
- **Efficient Processing**: Optimized for real-time performance with single-hand detection

## Requirements

- Python 3.7+
- OpenCV (`cv2`)
- MediaPipe
- Webcam or video source

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Gesture_Recognition.git
   cd Gesture_Recognition
   ```

2. **Install dependencies**:
   ```bash
   pip install opencv-python mediapipe
   ```

3. **Download the Model**:
   Download the `hand_landmarker.task` model file from [MediaPipe Models](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) and place it in the project directory.

## Usage

Run the application:

```bash
python gesture_recognition.py
```

The application will open a window showing the webcam feed with:
- Green circles marking detected hand landmarks
- A label displaying the recognized gesture
- Real-time video processing

**Controls:**
- Press `ESC` to exit the application

## How It Works

### Gesture Detection Process

1. **Video Capture**: Reads frames from the default webcam
2. **Hand Landmark Detection**: Uses MediaPipe Hand Landmarker to identify 21 hand landmarks
3. **Finger State Analysis**: The `fingers_up()` function analyzes landmark positions:
   - **Thumb**: Compares x-coordinates (right = up)
   - **Index**: Compares y-coordinates with hand base (top = up)
   - **Middle**: Compares y-coordinates with hand base (top = up)
   - **Ring**: Compares y-coordinates with hand base (top = up)
   - **Pinky**: Compares y-coordinates with hand base (top = up)
4. **Gesture Classification**: The `classify()` function maps finger states to gesture labels
5. **Visualization**: Displays landmarks and gesture label on the frame

### Gesture Logic

| Gesture | Finger Pattern | Classification |
|---------|----------------|-----------------|
| STOP | All 5 fingers up | Recognized |
| LAND | 0 fingers up | Recognized |
| FOLLOW | Only thumb up | Recognized |
| UNKNOWN | Other patterns | Unrecognized patterns |

## Configuration

### Model Path
Modify the `model_path` variable to use a different hand landmarker model:
```python
model_path = 'path/to/hand_landmarker.task'
```

### Number of Hands
To detect multiple hands, change `num_hands` in the options:
```python
options = vision.HandLandmarkerOptions(base_options=base_options, num_hands=2)
```

### Camera Source
To use a different camera, modify the video capture source:
```python
cap = cv2.VideoCapture(0)  # 0 for default camera, or file path for video
```

## Project Structure

```
Gesture_Recognition/
├── gesture_recognition.py      # Main application script
├── hand_landmarker.task        # MediaPipe hand model (download separately)
└── README.md                   # Project documentation
```

## Technical Details

- **Hand Landmark Coordinates**: MediaPipe provides 21 landmarks per hand with normalized coordinates (0-1)
- **Performance**: Achieves real-time processing on modern hardware
- **Accuracy**: Highly accurate gesture recognition in well-lit environments

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "No camera found" | Check camera permissions and device connectivity |
| "hand_landmarker.task not found" | Download the model file from MediaPipe Models |
| Low gesture recognition accuracy | Ensure proper lighting and clear hand visibility |
| Slow performance | Use a lower resolution or reduce model complexity |

## Future Enhancements

- [ ] Support for multiple hand gestures
- [ ] Gesture recording and custom training
- [ ] Hand tracking and motion analysis
- [ ] Integration with external applications
- [ ] Performance optimization for edge devices
- [ ] Hand gesture history and logging

## Dependencies

- **OpenCV**: Image processing and video capture
- **MediaPipe**: Hand landmark detection and tracking
- **Python Standard Library**: Core functionality

## License

This project is open source and available under the MIT License. See the LICENSE file for details.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## References

- [MediaPipe Hand Landmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)
- [OpenCV Documentation](https://docs.opencv.org/)
- [MediaPipe Documentation](https://developers.google.com/mediapipe)

## Author

**Your Name / Organization**

For questions or support, please open an issue on the repository.

---

**Last Updated**: May 2026
