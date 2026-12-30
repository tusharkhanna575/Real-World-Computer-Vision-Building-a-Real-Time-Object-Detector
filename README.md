# A real-time object detector, opened up

Runs YOLOv8-nano with the decoding, overlap removal, accuracy metric and tracker written by hand.

![Accuracy against frames per second at six input sizes](assets/result.png)

## Results

- My NMS matches torchvision on 200 of 200 random cases
- 60.2 AP50 and 44.6 AP50-95 on COCO128. The model was trained on these images, so this checks the pipeline, not real-world accuracy
- Dropping from 640 to 512 pixels saves 28% of the time for 0.1 points
- The line counter got the right total for the wrong reason: it called a sleeping dog a teddy bear

## What is inside

- Letterboxing and output decoding
- Non-maximum suppression and average precision from scratch
- Object tracker and line counter
- Webcam function

## Run it

```bash
git clone https://github.com/tusharkhanna575/Real-World-Computer-Vision-Building-a-Real-Time-Object-Detector.git
cd Real-World-Computer-Vision-Building-a-Real-Time-Object-Detector
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Data and model weights download on the first run and are cached in `~/.cache/genai21`. The Ultralytics code and weights are AGPL-3.0.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `tracked.mp4` | Tracking demo |

## Data

COCO128 photos and YOLOv8n weights from Ultralytics.

## Limits

Frame rates depend on hardware. The test video is a camera sliding along still photos.

---

Day 12 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
