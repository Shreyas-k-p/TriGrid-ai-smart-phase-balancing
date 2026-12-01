# GRIDSENSE AI SCADA Dashboard

**Balancing the Grid, Empowering Renewable Energy.**

This is a modern industrial SCADA dashboard designed to monitor an ESP32-based Edge AI Smart Phase Balancing System. It connects directly via MQTT using WebSockets to provide real-time updates without any browser refreshing.

## Features

- **Realtime MQTT Connection**: Instantly updates via WebSockets.
- **Edge AI Phase Balancing**: Displays the optimal phase ("R" or "B") and the rationale behind the AI's decision.
- **Phase Monitor Gauges**: Animated circular gauges for Voltage and Current, along with Health Score bars.
- **Live Telemetry Charts**: Real-time scrolling charts for Voltage and Current using Recharts.
- **Relay & Load Shift Animations**: Visual Framer Motion animations when load shifting occurs between phases.
- **Bonus Features**: CSV Export, Screenshot capture, Alarm Toasts, and Event Logs.
- **Dark Industrial Theme**: Built with a sleek, neon-accented glassmorphism aesthetic.

## Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS v4
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Charts**: Recharts
- **MQTT Client**: MQTT.js

## Installation Guide

1. **Clone or Download the Project**:
   ```bash
   git clone https://github.com/Shreyas-k-p/TriGrid-ai-smart-phase-balancing.git
   cd TriGrid-ai-smart-phase-balancing
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Run the Development Server**:
   ```bash
   npm run dev
   ```

4. **Access the Dashboard**:
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Hardware (ESP32 Firmware)

The ESP32 firmware is in [`code.ino`](code.ino). The circuit diagram is in [`circuit.pdf`](circuit.pdf) and the project report is in [`TRIPHASE SMARTGRID.pdf`](TRIPHASE%20SMARTGRID.pdf).

### Pin Map

| Function | Phase / Channel | ESP32 GPIO |
|---|---|---|
| Voltage sensor | R | 34 |
| Voltage sensor | Y | 35 |
| Voltage sensor | B | 32 |
| Current sensor | R | 33 |
| Current sensor | Y | 25 |
| Current sensor | B | 26 |
| Relay board 1 | K1 / K2 / K3 | 23 / 18 / 19 |
| Relay board 2 | K1 / K2 / K3 | 4 / 5 / 13 |
| OLED (SSD1306, 128x64, I2C 0x3C) | SDA / SCL | 27 / 14 |

### Required Arduino Libraries

- Adafruit GFX Library
- Adafruit SSD1306

### Uploading

1. Open `code.ino` in the Arduino IDE.
2. Install the ESP32 board package and select your ESP32 board.
3. Install the libraries listed above from the Library Manager.
4. Upload, then open the Serial Monitor at **115200 baud** to view logs.

## MQTT Setup & Testing Instructions

The dashboard subscribes to the topic **`gridsense/live`** and expects one JSON message per update.

*(Note: Browsers cannot connect directly to TCP port 8883, so Secure WebSockets on port 8084 is used).*

### Testing with MQTTX

To test the dashboard using MQTTX, use the following settings:

1. **Create a Connection**:
   - **Host**: `wss://` + your broker address (the default broker is set in `src/components/MQTTProvider.tsx`)
   - **Port**: `8084`
   - **Path**: `/mqtt`
   - **SSL/TLS**: On
   - **Username / Password**: your broker credentials

2. **Publish a Test Message**:
   - **Topic**: `gridsense/live`
   - **Payload Type**: JSON
   - **Payload**:
     ```json
     {
       "time": "12:45:18",
       "date": "26-06-2026",
       "voltageR": 11.82,
       "voltageB": 10.43,
       "currentR": 1.22,
       "currentB": 0.95,
       "healthR": 7.92,
       "healthB": 6.80,
       "bestPhase": "R",
       "led1": "R",
       "led2": "R",
       "relayK1": true,
       "relayK2": false,
       "relayK3": false,
       "relayK4": true,
       "systemStatus": "Running",
       "switching": false,
       "lastShift": "B -> R"
     }
     ```

As soon as you hit "Publish", the Next.js dashboard will instantly react, animate the gauges, and update the live charts!
