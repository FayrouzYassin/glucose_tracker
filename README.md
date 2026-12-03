# Non-Invasive Glucose Monitor (PPG) — ESP32 + MAX30102

A wireless, battery-powered prototype that estimates blood glucose **without a finger prick**. A finger is placed on an optical sensor, the signal is processed and passed to a machine-learning model, and the result is shown in a mobile app.

Built by students at Alexandria University.

> 🎥 **Project video:** https://youtu.be/mwEOXY9mrv4
> 🧪 **Try the recorder without hardware:** [[Live demo (simulated sensor)](https://FayrouzYassin.github.io/ppg-recorder-esp32/)](https://YOUR-USERNAME.github.io/ppg-recorder-esp32/)



## Why this project

Millions of people in Egypt live with diabetes, a condition that needs constant, often painful blood-glucose monitoring. Finger-prick tests are invasive, uncomfortable and add up over a lifetime. This project explores a painless alternative based on **photoplethysmography (PPG)**: shining light into the fingertip and measuring how much comes back.

> ⚠️ **Prototype, not a medical device.** The glucose model was trained on an open-source dataset and has **not** been clinically validated. Do not use any output of this project for diagnosis, medication or treatment decisions. People with diabetes should keep using approved glucometers and follow their doctor's advice.

## How it works

```
Finger → MAX30102 (red + IR LEDs) → ESP32 → pre-processing → feature extraction
                                                         → ML model → Flutter app
```

1. **Sensing:** the MAX30102 lights up its red and infrared LEDs and measures the light returned through the fingertip.
2. **ESP32:** reads the sensor at 400 Hz. The LED brightness was tuned by trial and error, because it makes or breaks the quality of the waveform.
3. **Processing:** the signal is pre-processed and multiple features are extracted.
4. **Machine learning:** the features go into a model that predicts the glucose level. It was trained on an open-source dataset.
5. **App:** the Flutter app displays the result, motivational messages, suggested meals based on the glucose level, and a history of past measurements.

## What is in this repository

| Part | In this repo? |
|------|---------------|
| ESP32 firmware: sensor reading, Wi-Fi hotspot, PPG recorder web page | ✅ |
| Live demo of the recorder page with simulated data | ✅ (`docs/`) |
| Hardware description, wiring and enclosure notes | ✅ (this README) |
| ML model and pre-processing | ➖ separate |
| Flutter app | ➖ separate |

The recorder in this repo is a **data-collection tool**: it plots the live red/IR signals, records a 30-second capture, and exports a labelled CSV. The finished device measures for about 16 seconds in the app; the recorder page captures 30-second windows for building datasets.

## Hardware

| Part | Purpose |
|------|---------|
| ESP32 dev board | Microcontroller: good processor, plenty of memory, built-in Wi-Fi |
| MAX30102 sensor | Red + IR LEDs and photodetector; the finger rests on it |
| LiPo battery | Makes the device wireless |
| LiPo charger (USB-C) with charging-status LED | Charges the battery |
| Boost converter | Steps the LiPo's 3.7 V up to 5 V for the ESP32 |
| Power switch | On / off |
| Perfboard | The breadboard prototype was moved onto a compact soldered board |

Power chain: **LiPo (3.7 V) → boost converter → 5 V → ESP32**.

<img width="392" height="392" alt="image" src="https://github.com/user-attachments/assets/4c021555-edb0-4ea7-b31e-6f234dadb62a" />


### Sensor wiring

| MAX30102 | ESP32 |
|----------|-------|
| VIN | 3V3 |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| INT | not connected (the sketch polls the sensor) |

The pins are set by `SDA_PIN` and `SCL_PIN` at the top of the sketch. I2C runs at 400 kHz.

### Sensor configuration

Set in `setup()` through the SparkFun library:

| Setting | Value |
|---------|-------|
| LED mode | Red + IR |
| LED power | `0x1F` (found by trial and error to give a good waveform) |
| Sample rate | 400 Hz |
| Pulse width | 411 µs |
| ADC range | 4096 nA |
| Sample averaging | 1 (none) |

### Enclosure

The case was modelled in **SolidWorks** to the exact measurements of the perfboard:

- Slot for the power switch
- Slot for the USB-C port of the LiPo charger, and a small hole for the charging-status LED
- A lid that fits tightly into the box, with an extruded cut so the lid clears the sensor
- A chamfer on the front so the fingertip sits as close to the sensor as possible

It was 3D printed on a DIY printer in **PLA** at a **0.2 mm layer height**. Print quality could be improved with a smaller layer height, at the cost of print time.


## Firmware and recorder page

The ESP32 creates its own Wi-Fi hotspot and serves the recorder web page, so no router or internet connection is needed.

**Features**
- Live red and IR waveforms in the browser (last 500 samples)
- 400 Hz sampling, 12,000 samples per 30-second recording
- Countdown timer, progress bar, Start / Stop / Discard controls
- Each recording is labelled with a reference glucose value you type in (for example from a glucometer)
- One-click CSV download, done entirely in the browser
- Captive portal: the page opens automatically on most phones after joining the Wi-Fi
- Warning when samples were lost before transfer (buffer overrun)

### Software setup

**Option A: PlatformIO (VS Code)**
1. Clone the repo and open the folder in VS Code with the PlatformIO extension.
2. Plug in the ESP32 and click **Upload** (the arrow in the bottom status bar).
3. Open the serial monitor at **115200 baud**.

`platformio.ini` points PlatformIO at the sketch and installs the sensor library.

**Option B: Arduino IDE**
1. Install the ESP32 board package (Boards Manager → "esp32" by Espressif).
2. Install **SparkFun MAX3010x Pulse and Proximity Sensor Library** from the Library Manager. It provides `MAX30105.h`, which also supports the MAX30102.
3. Open `PPG_Recorder_ESP32/PPG_Recorder_ESP32.ino`, select your board and port, and upload.

### Using the recorder

1. Power the ESP32. The serial monitor prints `Open Wi-Fi hotspot started.`
2. Join the Wi-Fi network **`PPG_Recorder`** (open network, no password).
3. Open **http://192.168.4.1** if the page doesn't appear automatically.
4. Rest a finger gently on the sensor and keep still until the waveform is clean.
5. Enter the reference glucose reading and press **Start 30-Second Recording**.
6. When it finishes, press **Download CSV**.

**CSV format**
```
sample_index,timestamp_iso,elapsed_seconds,red,ir,glucose_label
12,"2026-01-01T10:00:00.000Z",0.0000,70027,90025,"105 mg/dL"
...
```

### How the recorder works

```
MAX30102 --I2C--> ESP32 ring buffer (2048 samples) --HTTP /data--> browser --> graphs + CSV
                  Wi-Fi access point + DNS captive portal
```

- The ESP32 runs as an access point at `192.168.4.1` and answers every DNS query with its own address, so phones open the page automatically.
- Each sample is stored in a ring buffer with a running index.
- The browser polls `GET /data?after=<last index>` roughly every 50 ms. The reply is JSON: `{"first":…, "last":…, "gap":false, "samples":[[index, red, ir], …]}` with up to 250 samples per request.
- The browser owns the recording: it keeps the samples whose indices fall in the 12,000-sample window that starts when you press Start, so timing depends on sample numbers, not network timing.
- `gap: true` means the browser fell behind and the ESP32 overwrote samples before they were fetched; the page shows a warning.

## Limitations

- The model was trained on an open-source dataset, not on data from this sensor, and has not been clinically validated.
- Raw readings depend heavily on finger pressure, placement, ambient light and motion.
- The ring buffer holds 2,048 samples (about 5 seconds), so a slow connection or a backgrounded browser tab can cause gaps.
- The recorder's Wi-Fi network is open (no password); use it for local data collection only.

## Future work

- Collect real labelled data from hospitals and pharmacies to train and validate the model on this device's signals.
- Improve print quality of the enclosure with a smaller layer height.

## Team

- Nada Mostafa, Alexandria University
- Fayrouz Yassin, Alexandria University
