# FortniteAI
# FORTLAND AI

**A Fortnite competitive drop-planning and landing-analysis tool.**

FORTLAND AI helps players prepare drop strategies, compare landing spots, plan loot routes, estimate drop timing, and analyse Fortnite map captures.

## Features

- **Landing Planner:** Compare primary and backup landing spots against the Battle Bus route.
- **Drop Calculator:** Calculate estimated drop timing, angles and heights.
- **Guided Landing:** Follow an on-screen landing HUD with countdown and sound cues.
- **Lootpath Planner:** Organise chest routes by player and role.
- **Strategy Manager:** Save and load strategies locally using SQLite.
- **Training Mode:** Practise jump timing and review your error.
- **Live OBS Analysis:** Analyse screenshots to detect the map, bus route and player marker.
- **Map Editor:** Import maps, calibrate scale and manage map data.
- **Physics Calibration:** Improve calculations using observations from matches and recordings.

## Important

FORTLAND AI is an external analysis tool. It does not read or modify Fortnite process memory, inject code into the game, or automate gameplay.

Always review Epic Games and tournament rules before using third-party tools in competitive events.

## Requirements

- Windows 11
- Python 3.11 or newer
- OBS Studio (optional)

Built with Python, PySide6, OpenCV, NumPy and SQLite.

## Installation

1. Download `FORTLAND-AI-v9.zip` from this repository.
2. Extract the archive.
3. Open the extracted `FORTLAND-AI` folder.
4. Install Python 3.11 or newer.
5. Run `instalar.bat`.
6. Launch the application using `FORTLAND-AI.bat`.

### Run manually

```bat
py -3 -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m fortland_ai
```

## OBS Integration

FORTLAND AI supports OBS WebSocket integration.

1. Enable the WebSocket server in OBS.
2. Enter your host, port and password in Live OBS.
3. Connect and select your capture source.
4. Capture screenshots manually or automatically.
5. Review the detection results and apply the detected route or marker.

You can also load screenshots from files or paste them directly.

## Calibration

The application includes calibration tests for:

- Straight diving.
- Automatic glider deployment.
- Battle Bus route timing.

Repeat tests at least three times to improve measurement reliability.

## Data Accuracy

FORTLAND AI distinguishes between estimated, calibrated and confirmed values.

Map data and physics values should be verified before competitive use. Missing elevation data may cause the application to assume flat terrain.

## Tests

```bat
.venv\Scripts\python -m pytest
```

## Disclaimer

FORTLAND AI is an independent community project and is not affiliated with, endorsed by, or sponsored by Epic Games.

**FORTLAND AI — by Chux, with Chochi tweaks.**
