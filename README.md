# For-SIS-DK

# School Sharp-Object Detector

Watches a camera. When a knife-type object is **confirmed**, it saves a **30-second clip with audio** (10 s before + 20 s after the detection), a snapshot with the object boxed, and a line in `recordings/events.csv`. It runs entirely on your own computer: nothing is uploaded, and there is no website.

## 1. What you need

- A computer that stays on near the camera (Windows, macOS or Linux). An NVIDIA GPU is strongly recommended; CPU-only works but is slow.
- A camera: a USB webcam, or an IP/CCTV camera that provides an RTSP link.
- A microphone for audio (a USB webcam’s built-in mic works). Audio comes from a microphone on the computer, not from an RTSP stream.
- Python 3.10–3.12 and ffmpeg (ffmpeg merges video and audio into one MP4).

## 2. Install (once)

1. Install Python from python.org (on Windows, tick “Add Python to PATH”).
2. Install ffmpeg:
   - Windows: `winget install Gyan.FFmpeg`
   - macOS: `brew install ffmpeg`
   - Linux: `sudo apt install ffmpeg libportaudio2`
3. Put `sharp_detector.py` and `requirements.txt` in one folder, open a terminal there, and run:

```
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

4. The first run needs internet once, to download the model file.

## 3. Run

```
python sharp_detector.py --show
```

Opens a live preview with boxes and confidence numbers. Use this first to check the camera view and tune settings. Press `q` to quit.

```
python sharp_detector.py                                         # normal mode (USB webcam, no window)
python sharp_detector.py --source "rtsp://user:pass@192.168.1.20:554/stream1"   # IP camera
python sharp_detector.py --source 1                              # second USB camera
python sharp_detector.py --list-audio                            # list microphones
python sharp_detector.py --audio-device 2                        # choose microphone number 2
python sharp_detector.py --targets knife,scissors                # also alert on scissors
```

## 4. Test it safely

Do **not** bring a real knife to campus for testing. Hold a photo of a knife (phone screen or printout) 1–2 m from the camera. With `--show` you should see a box. After about a second the terminal prints `ALERT`, and about 20 seconds later the clip appears in `recordings/`.

## 5. What gets saved

In the `recordings/` folder, for each event:

- `2026-12-08_14-03-22_knife.mp4` – the 30-second clip with audio
- `2026-12-08_14-03-22_knife.jpg` – snapshot with the detection boxed
- `events.csv` – time, object, confidence and file name of every event

A person should review each alert. Copy real incident clips somewhere safe; follow your school’s retention policy for the rest.

## 6. Settings

Edit the block at the top of `sharp_detector.py`:

| Setting | Meaning | Default |
|---|---|---|
| `PRE_SECONDS` / `POST_SECONDS` | Footage before / after the detection (total clip length) | 10 / 20 |
| `CONF` (or `--conf`) | Minimum confidence of one detection | 0.50 |
| `CONFIRM_HITS` / `CONFIRM_WINDOW` | Must be seen in this many of the last N analysed frames | 3 of 5 |
| `COOLDOWN` | Seconds before another clip can be saved | 60 |
| `IMGSZ` | Analysis size (lower = faster, higher = finds smaller objects) | 960 |

## 7. Getting precise results

No detector, including commercial ones, is 100% accurate. Expect some misses and some false alarms. This is how to push precision up:

1. **Built in:** a confidence threshold, multi-frame confirmation (a single flickering frame never triggers an alert), high-resolution analysis, and class filtering.
2. **Tune on your own cameras.** Run with `--show` for several days at the real locations. Too many false alarms: raise `--conf` (try 0.65) or `CONFIRM_HITS` to 4. Missed objects: lower `--conf` or improve the camera view.
3. **Train a custom model (the biggest improvement).** The default model is a general-purpose one with a “knife” class, so it is only decent. Collect and label images of knives, box cutters and similar objects (public datasets exist, for example on Roboflow Universe; check each licence). Add many “hard negatives” from your own cameras: pens, rulers, cutlery, phones, scissors. Then:

```
yolo detect train data=knives.yaml model=yolo11s.pt imgsz=960 epochs=100
yolo detect val model=runs/detect/train/weights/best.pt data=knives.yaml
python sharp_detector.py --model runs/detect/train/weights/best.pt --targets knife
```

   Check the precision and recall numbers on footage from your own cameras before relying on it.
4. **Camera placement:** 1080p or better, good lighting, entrances and hallways at 2–4 m, and a clear view of hands. Avoid cafeterias, kitchens, art rooms and labs, where knives and scissors are normal.

## 8. Troubleshooting

- **No camera:** try `--source 1`, close other apps using the camera, or check the RTSP link in VLC first.
- **No audio:** run `--list-audio` and pass the right `--audio-device`. On Linux install `libportaudio2`.
- **Audio and video in separate files:** ffmpeg is missing; install it.
- **Too slow:** use a GPU, set `IMGSZ = 640`, or use `--model yolo11n.pt`.

## 9. Privacy and legal

Recording students and **audio** is regulated (wiretapping or eavesdropping laws, student-privacy and data-protection rules). Before using it, get approval from administration and legal counsel, post notices where required, restrict who can open `recordings/`, and set a retention period. This tool supports your safety plan; it does not replace it.
