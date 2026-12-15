# AI-Based Pothole Detection System

## Description
This project detects potholes using a camera (USB / Iriun / DroidCam) with OpenCV and YOLO (Ultralytics). It highlights potholes in real-time, sends detection data to ThingSpeak cloud, and also sends signals to Arduino for hardware alerts.

## Features
- **Real-time pothole detection**
- **Dual Camera Support**: Works natively with USB cameras (Iriun) and WiFi cameras (DroidCam)
- **Cloud Integration**: Sends real-time tracking data to ThingSpeak cloud
- **Hardware Trigger**: Arduino alert system integration (triggers buzzer/LED)
- **Clear Visuals**: Bounding box highlighting with clean semi-transparent overlays

## Tech Stack
- **Python**: Core programming language
- **OpenCV**: Real-time camera feed and advanced image processing
- **Ultralytics YOLO**: State-of-the-art AI object detection framework
- **NumPy**: Fast matrix and array computations
- **ThingSpeak API**: IoT platform integration for data logging
- **Arduino (Serial Communication)**: Physical hardware alerts

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/SyedNaveedAhmed/Pothole-Detection.git
   cd Pathole_Detection
   ```

2. **Install requirements**:
   Ensure you have Python 3.10+ installed, then run:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python index.py
   ```
   *(Alternatively, run `python advanced_pothole_detection.py` for advanced feature sets.)*

## Usage
1. Connect your preferred camera (USB webcam, Iriun, or DroidCam via WiFi).
2. If using Arduino, ensure the correct COM port is configured inside the python script.
3. Run the program using the command above.
4. View the live detection feed directly on your screen. The system will automatically highlight any confirmed potholes.
5. Check your ThingSpeak dashboard for uploaded detection data.

## How it Works
1. **Camera captures frames**: The script continuously pulls the latest frames from the active camera source.
2. **YOLO detects potholes**: The frame is passed into our trained PyTorch YOLO model, checking for road defects.
3. **OpenCV displays bounding boxes**: Once confirmed across multiple frames to reduce flicker/noise, OpenCV instantly draws thick red bounding boxes to highlight the target area.
4. **Data sent to ThingSpeak**: A status change flag is safely transmitted to the cloud API without spamming data.
5. **Arduino triggered for alerts**: A rapid serial `P` character is fired over USB to the Arduino to physically alert the user.

## Hardware Used
- Standard USB Webcam or Smartphone Camera (Iriun / DroidCam)
- Arduino Uno/Nano (or compatible board)
- Alerting components: Buzzer / LED (connected to Arduino)

## Project Workflow
1. Initialize Camera Feed -> 2. AI Inference & Stability Checking -> 3. UI Overlay Rendering -> 4. Send API Webhook -> 5. Send Serial Alert -> 6. Repeat Frame Loop

## Future Improvements
- Train the YOLO model on a larger and more geographically diverse dataset.
- Support multiple simultaneous pothole tracking and counting.
- Implement a React-based web dashboard for advanced analytics.
- Integrate GPS modules for live-mapping detected potholes.

## Contributors
- Syed Naveed Ahmed

