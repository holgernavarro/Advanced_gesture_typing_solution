# Advanced Gesture Typing Solution

Control a keyboard or mouse with finger gestures. A MyoWare sensor measures muscle activity in the forearm. An Arduino Nano RP2040 Connect classifies the signal locally, then sends a gesture code over Bluetooth Low Energy (BLE). A Python desktop app turns that code into text, pointer movement or a click.

[Build guide and photos on Hackster](https://www.hackster.io/holgernavarro/advanced-gesture-typing-solution-1481dd) · [User manual](USER_MANUAL.md) · [License](LICENSE)

## What runs where?

| Component | Role |
| --- | --- |
| [Arduino firmware](Arduino/Main.ino) | Samples the EMG signal, runs the Edge Impulse classifier and advertises the BLE device as `Sensor-BLE`. |
| [Desktop app](GUI/GUI.py) | Scans for devices, connects to the board and maps incoming codes to actions using PyAutoGUI. |
| [Interface assets](GUI/) | Provides the icons loaded from the app's working directory. |

The computer needs the desktop app running to receive input. The board sends custom BLE notifications rather than acting as a standard Bluetooth keyboard.

## Prepare the board

1. Gather a Nano RP2040 Connect, a MyoWare muscle sensor, electrodes and leads. Consult the [user manual](USER_MANUAL.md) for placement and the Hackster guide for wiring. The sketch sets `analogPin` to `14`.
2. In Arduino IDE, install board support for the Nano RP2040 Connect and the ArduinoBLE library.
3. Follow the Hackster guide to export the Edge Impulse model as an **Arduino library**. Import the ZIP through **Sketch → Include Library → Add .ZIP Library**. The model is **not bundled** with this repository.
4. Open [Main.ino](Arduino/Main.ino) in Arduino IDE. Allow the IDE to create a matching sketch folder if prompted. Check that the generated header matches `Tesis_EMG_inferencing.h`, then select the board and port and upload.

If you retrain the model, check the class order before testing. The firmware reads six class scores by index and uses a threshold of 0.60. Changing the label order can change which action a gesture triggers.

## Run the desktop app

From the repository root, with Python 3 and Bluetooth available:

```sh
cd GUI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install bleak PySide6 pyautogui
python GUI.py
```

On Windows PowerShell, use `python` to create the environment and activate it with `.venv\Scripts\Activate.ps1`.

## Test a gesture

1. Click **Scan**, select **Sensor-BLE** and click **Connect**.
2. In keyboard mode, choose a character for the gesture you want to test. Focus a blank text editor and perform the gesture. The selected character should appear there.
3. Switch to mouse mode to test pointer movement and clicks.

If the board is missing, check Bluetooth permissions and rescan. If it connects but produces no input, check the app's permission to control the computer and compare the class scores in the serial monitor with the firmware threshold.
