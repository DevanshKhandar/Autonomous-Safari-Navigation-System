# Autonomous Safari Navigation & Telemetry System (VorteX)

A distributed **multi-ESP32 autonomous ground rover**, custom **KiCad PCB**, onboard **ESP32-CAM vision node**, and real-time **Node.js + Socket.io telemetry backend** built for autonomous track navigation, wildlife marker detection, and automated RFID checkpoint reporting.

![Custom KiCad PCB Layout](PCB.jpeg)

---

## System Architecture

Instead of overloading a single microcontroller with blocking camera inference, HTTP sockets, and high-rate motor control, **VorteX** splits real-time control, sensor telemetry, and edge vision across three dedicated ESP32 nodes communicating with a central Socket.io telemetry server:

```text
┌─────────────────────────────────────┐
│ ESP32 #1: Navigation (esp32_nav.ino)│
│ • 5-ch weighted IR array [-2..+2]   │─── HTTP POST /api/telemetry (2 Hz) ──┐
│ • Closed-loop PD/PID steering       │                                      │
│ • TB6612FNG 5 kHz LEDC PWM drive    │                                      ▼
└─────────────────────────────────────┘                           ┌─────────────────────┐
                                                                  │   Backend Server    │
┌─────────────────────────────────────┐                           │     (server.js)     │
│ ESP32 #2: Telemetry Hub             │                           │ Express + Socket.io │
│ (esp32_telemetry.ino)               │─── /api/telemetry (1 Hz) ─▶ • Live trajectory   │
│ • Neo-6M GPS (TinyGPS++ UART2)      │─── /api/rfid (event) ────▶ • Detection log      │
│ • MFRC522 SPI RFID checkpoint       │                           │ • Auto run report   │
│ • Analog AQI sensor                 │                           └─────────────────────┘
└─────────────────────────────────────┘                                      ▲
                                                                             │
┌─────────────────────────────────────┐                                      │
│ ESP32-CAM: Vision (esp32_cam.ino)   │─── HTTP POST /api/detection ─────────┘
│ • Onboard HSV wildlife detection    │    (label, confidence, 8s debounce)
└─────────────────────────────────────┘
```

---

## Key Engineering Features

* **Closed-Loop PID Path Tracking (`esp32_nav.ino`):**
  * Samples a 5-channel IR sensor array on ADC pins (`36, 39, 34, 35, 32`) using spatial weights `{-2.0, -1.0, 0.0, +1.0, +2.0}` to compute continuous cross-track error.
  * Executes a tuned PD/PID steering loop (`Kp = 25.0, Kd = 18.0`) driving differential wheel speeds via a **TB6612FNG** dual H-bridge (`5 kHz`, 8-bit LEDC hardware PWM) while posting speed, track progress, and tracking error at `2 Hz`.
* **Multi-Sensor Telemetry & Automated RFID Checkpoints (`esp32_telemetry.ino`):**
  * Integrates **Neo-6M GPS** (`TinyGPS++` over `UART2` at 9600 baud), **MFRC522 RFID** over SPI (with 5-second cooldown debouncing), and analog air-quality (AQI) sensing.
  * Scanning the finish/checkpoint RFID tag triggers `/api/rfid`, automatically closing the mission log and generating a timestamped run summary without human intervention.
* **Onboard Edge Vision (`esp32_cam.ino`):**
  * Runs real-time HSV color-space segmentation on an **AI-Thinker ESP32-CAM** every 2 seconds to classify target wildlife markers (`lion`, `elephant`, `giraffe`, `rhinoceros`) with an 8-second per-class suppression window to prevent duplicate event spam.
* **Custom Hardware & Mechanical Design:**
  * Custom **KiCad** schematics and PCB layouts (`VorteX.kicad_sch`, `VorteX.kicad_pcb`, `VorteX_LineFollower.kicad_pcb`) validated with Electrical & Design Rule Checks (`ERC.jpeg`, `DRC.jpeg`).
  * Custom 3D-printed chassis assembly (`Assembly.stl`) and full Bill of Materials (`Bill of material vortex.pdf`).

---

## Repository Contents

| File / Path | Description |
| :--- | :--- |
| `esp32_nav.ino` | ESP32 #1 firmware: 5-sensor weighted PID line follower + TB6612FNG PWM control + 2 Hz Wi-Fi telemetry |
| `esp32_telemetry.ino` | ESP32 #2 firmware: TinyGPS++ UART2 GPS, MFRC522 SPI RFID checkpoint trigger, and AQI telemetry |
| `esp32_cam.ino` | AI-Thinker ESP32-CAM firmware: onboard HSV detection with duplicate suppression + `/api/detection` client |
| `standalone_auto_rover.ino` / `manual_rover.ino` | Standalone autonomous fallback and manual bring-up/testing sketches |
| `line_test_esp1.ino` / `line_test_esp2.ino` | Sensor threshold calibration and bench-testing utilities |
| `server.js` / `package.json` | Node.js + Express + Socket.io backend managing live telemetry streams, detections, and mission reports |
| `VorteX.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | Custom KiCad project, schematics, PCB layouts, and `DRC.jpeg` / `ERC.jpeg` verification reports |
| `Assembly.stl` / `Bill of material vortex.pdf` | 3D CAD mechanical rover assembly and hardware BOM |
| `submission video.mp4` | Hardware demonstration video of the rover in operation |

---

## Quick Start

### 1. Start the Real-Time Telemetry Server
```bash
npm install
node server.js
# Server listens on http://0.0.0.0:3000
```

### 2. Flash the ESP32 Nodes
1. Update `WIFI_SSID`, `WIFI_PASSWORD`, and `SERVER_IP` in `esp32_nav.ino`, `esp32_telemetry.ino`, and `esp32_cam.ino` to match your local network and host IP.
2. Calibrate `IR_THRESHOLD` on the track surface using `line_test_esp1.ino`, then flash:
   * `esp32_nav.ino` → Navigation ESP32 (`ESP32 Dev Module`)
   * `esp32_telemetry.ino` → Telemetry ESP32 (`ESP32 Dev Module`, requires `MFRC522` & `TinyGPSPlus` libraries)
   * `esp32_cam.ino` → AI-Thinker ESP32-CAM (`AI Thinker ESP32-CAM` board profile)

---

## Author

**Devansh Khandar**  
B.Tech in Electronics & Telecommunication (Honors in AI/ML), DJ Sanghvi College of Engineering  
[Portfolio](https://devanshkhandar-portfolio.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/devansh-khandar-9573a521a/)
