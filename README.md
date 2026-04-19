# Sign Language Detection

This project is a sign language detection system built with MediaPipe and TensorFlow/Keras.
It uses pose landmarks extracted from video frames to train an LSTM model that can recognize signed actions.

## Repo Contents

- `Ronit_Sign_Language_Detection.ipynb` - Main Jupyter notebook with data collection, preprocessing, model training, and live prediction.
- `MP_Data/` - Dataset folders for each sign action containing NumPy sequences.
- `action.h5` / `action.keras` - Saved Keras models for inference.
- `pose_landmarker_lite.task` - MediaPipe Pose Landmarker model file.
- `.gitignore` - Ignored files and folders.

## Supported Signs

The notebook is configured for the following signs:

- hello
- thanks
- iloveyou
- please
- sorry
- good
- bad
- yes
- no
- help

## Setup

1. Create and activate a Python virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies.

```bash
pip install mediapipe opencv-python tensorflow matplotlib scikit-learn
```

3. Download the MediaPipe task file if not already present.

```bash
curl -o pose_landmarker_lite.task https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task
```

## Usage

Open `Ronit_Sign_Language_Detection.ipynb` in Jupyter Notebook or JupyterLab and run the cells in order.

### Data Collection

Run the data collection section to capture sign sequences for each action. Ensure your camera is connected and authorized.

### Training

After collecting the dataset, run the preprocessing cell, build the model, and train it.

### Live Prediction

Run the live prediction cell to test the model using your camera.

## Notes

- The notebook may require updating depending on the installed MediaPipe version. The current code uses the MediaPipe Tasks API.
- If the camera opens but the action recognition does not work, make sure the trained model matches the actions list in the notebook and that the dataset has been collected for all listed signs.

## GitHub Repo

https://github.com/Ronit0042/sign-language.git
