# AI Navigation Assistant for Visually Impaired Individuals

A webcam-based prototype that detects objects around a person and tells them, by voice, what is there, which side it is on and roughly how far away it is.

**Tools:** Python, YOLOv5, OpenCV, pyttsx3

## What it does
- Reads live video from a webcam and detects objects with a pretrained YOLOv5 model.
- For four object types (**person, chair, car, bottle**) it speaks a short message, for example "chair left, near".
- The message gives the object name, its direction (left, ahead or right) and its approximate distance (far, near or very close).
- Other objects are detected and drawn on screen, but not spoken.

## How it works
1. **Detection:** `detect.py` (from Ultralytics YOLOv5) finds objects in each camera frame.
2. **Filtering:** for each detected object, the code checks whether it is a person, chair, car or bottle.
3. **Direction:** the frame is split into three equal parts. An object whose centre is in the left third is "left", in the right third is "right", and otherwise "ahead".
4. **Distance:** estimated from the width of the object's bounding box. Wider than 300 pixels is "very close", wider than 150 is "near", and anything smaller is "far".
5. **Speech:** `audio_guidance.py` uses pyttsx3 to say the message. To avoid constant repeating, the same object type is announced at most once every 3 seconds.

## Limitations
- Distance is a rough guess from box size, not a measured distance, so it depends on the object's real size and the camera.
- Only four object types are announced.
- It is a prototype for learning and demonstration, not a tested safety device.
- Speech runs on the same thread as detection, so the video can pause briefly while it speaks.

## Run it
    cd yolov5
    pip install -r requirements.txt pyttsx3
    python detect.py --weights yolov5s.pt --source 0

`--source 0` uses the default webcam. The pretrained `yolov5s.pt` model downloads automatically on the first run.

## Project structure
- `yolov5/detect.py`: detection script, with the audio guidance call added.
- `yolov5/audio_guidance.py`: direction, distance and speech logic.
- `yolov5/data/`: dataset configuration files used by YOLOv5.

## Team
Built as a team minor project by Husna and Karan Kommireddy.

## Credit
Object detection uses [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5) (AGPL-3.0, licence included), with a pretrained model. The audio guidance is this project's addition.

## Demo
A phone and the person holding it, detected on the webcam with confidence scores.

![Object detection with bounding boxes](object-detection.jpg)

A bottle detected on the webcam. The program announces it by voice, for example "bottle ahead, near".

![Bottle detection](bottle-detection.jpg)
