# AI Navigation Assistant for Visually Impaired Individuals
Detects objects through a webcam. For people, chairs, cars and bottles, it speaks the name, direction (left, ahead, right) and rough distance.

**Tools:** Python, YOLOv5, OpenCV, pyttsx3

## Run
    cd yolov5
    pip install -r requirements.txt pyttsx3
    python detect.py --weights yolov5s.pt --source 0

## How it works
`detect.py` finds objects and calls `audio_guidance.py`. Direction comes from the object's position in the frame. Distance is estimated from the width of its box, so it is approximate.

## Credit
Object detection uses [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) (AGPL-3.0, licence included), with a pretrained model. This project adds the audio guidance.

## Proof of working

### Object detection
A phone and the person holding it, detected on the webcam with confidence scores.

![Object detection with bounding boxes](proofs/object-detection.jpg)

### Live camera feed
The AI Navigation window showing the camera view in a classroom.

![Live camera feed in a classroom](proofs/live-camera-feed.png)

### Terminal output
Guidance messages printed while the program runs, giving object names and positions.

![Terminal output with guidance messages](proofs/terminal-output.png)
