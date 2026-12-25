# JoyBridge

An experimental Windows app that combines a left and right Joy-Con into one virtual Xbox 360 controller. The two devices pair separately over Bluetooth. Games see the combined output through a virtual controller driver.

![Pair → Combine → Map](docs/workflow.svg)

## Run locally

Use Windows x64 with Python 3.12, Git and PowerShell. These commands follow the [gaming build](.github/workflows/gaming.yml). The first check uses a demo window and leaves driver installation disabled.

```powershell
git clone https://github.com/Sam4d/JoyBridge.git
cd JoyBridge
python -m venv .venv
$env:VGAMEPAD_SKIP_VIGEMBUS_INSTALL = "true"
.\.venv\Scripts\python -m pip install git+https://github.com/yannbouteiller/vgamepad.git@3f910aa8bbde49a576683db74ad5e4a0879f8a80 pillow==11.3.0
.\.venv\Scripts\python scripts/fetch_sdl.py
.\.venv\Scripts\python -m unittest discover -s gaming -v
.\.venv\Scripts\python gaming/app.py --screenshot
```

Look for `gaming-ui.png`. This verifies that the demo can open. The [input tests](gaming/test_gaming.py) cover stick ranges and neutral positions.

## Hardware limits

Real Xbox output depends on **ViGEmBus**, a retired driver. Physical pairing, disconnect recovery and in-game compatibility still need Windows hardware tests. Review the [setup and mapping guide](GUIDE.md) before using a device. Start the interactive app with `.\.venv\Scripts\python gaming/app.py`.

[Gaming app](gaming/app.py) · [Demo screenshot](docs/screenshots/pc-gaming-demo.png) · [Third-party notices](THIRD_PARTY.md)
