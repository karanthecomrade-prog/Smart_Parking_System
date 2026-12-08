# Smart Parking System using IoT

## Requirements
- Python 3
- Flask
- Requests
- PySerial
- OpenCV
- Arduino Uno
- IR sensors
- Servo motors
- Camera/webcam
- Plate Recognizer API token

## Installation
1. Install Python 3.
2. Extract the project ZIP.
3. Open a terminal in the project folder.
4. Install the required libraries:

```bash
pip install flask requests pyserial opencv-python
```

## How to Run
1. Connect the Arduino to your computer.
2. Check the Arduino COM port and update it in `serial_test.py` (default: `COM5`).
3. Configure your Plate Recognizer API token in the code.
4. Run the web application:

```bash
python app.py
```

5. Open `http://127.0.0.1:5000` in your browser.
6. To start the hardware serial program, open another terminal and run:

```bash
python serial_test.py
```

## Note
Make sure the required project files, including the `templates` folder, are present before running the application.
