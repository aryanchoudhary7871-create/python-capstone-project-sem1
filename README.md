# BGMI Zone Rotation Predictor

A Streamlit prototype for exploring historical Erangel safe-zone transitions on an interactive map and comparing route choices from a current circle and squad position.

## What it does

- Displays an Erangel map with a movable safe-zone overlay, team marker, squad and movement controls.
- Compares the current zone with same-phase historical observations and returns the next circle from the nearest eligible match.
- Shows other matching examples and route alternatives inside the selected historical estimate.
- Includes source validation, map-coordinate registration, match-level held-out evaluation, and tests.

## Data and limitations

The detailed project README describes a small source dataset from six PUBG Erangel matches. It is not verified BGMI data, and the app does not use live match telemetry, the source repository’s synthetic rows, or its trained model. The documented source version has 24 observations and 13 valid consecutive transitions. The held-out evaluation covers only six matches, so its error metrics are descriptive and do not establish reliable performance.

The app assumes movement speeds and straight-line travel. It does not model terrain, roads, cover, or live opponents. Check the source data’s usage rights before redistributing or reusing it; the detailed README notes that its license is unclear.

## Run on Windows

Open the project folder:
`BGMI_Zone_Rotation_Predictor_Final/BGMI_Zone_Rotation_Predictor/`

1. Run `setup.bat` once.
2. Run `run.bat`; the app opens at `http://localhost:8501`.

To run checks from that folder:

```powershell
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe -m compileall -q app.py train_model.py map_coordinates.py tests
```

## Project documentation

- [Detailed application README](BGMI_Zone_Rotation_Predictor_Final/BGMI_Zone_Rotation_Predictor/README.md)
- [Troubleshooting guide](BGMI_Zone_Rotation_Predictor_Final/BGMI_Zone_Rotation_Predictor/TROUBLESHOOTING.md)
