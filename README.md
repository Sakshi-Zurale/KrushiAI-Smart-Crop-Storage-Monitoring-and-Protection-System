<div align="center">

# 🌾 KRUSHIAI
### Smart Crop Storage Monitoring & Protection System

**Protecting harvested crops through connected sensing and crop-specific storage monitoring.**

<p>
  <img src="https://img.shields.io/badge/Domain-Smart%20Agriculture-2E7D32?style=for-the-badge" alt="Smart Agriculture">
  <img src="https://img.shields.io/badge/IoT-ESP32-00979D?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="Frontend">
</p>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=19&pause=1000&color=2E7D32&center=true&vCenter=true&width=650&lines=Monitor+storage+conditions+in+real+time;Choose+crop-specific+safety+thresholds;Connect+ESP32+sensor+data+to+a+web+dashboard" alt="Project highlights">
</p>

</div>

---

## 🌱 Project Overview

**KrushiAI – Smart Crop Storage Monitoring & Protection System** is an IoT-oriented agricultural storage monitoring project. It combines an ESP32-based sensing workflow with a web dashboard to display storage conditions and compare readings against crop-specific reference thresholds.

A user selects the crop stored in the facility. The application loads the corresponding temperature, humidity and gas limits. The backend exposes these settings to the ESP32 and receives sensor readings, device-state information and the system status. The dashboard refreshes the displayed status periodically.

The current application code includes crop profiles for **14 crops**, a Node.js/Express API and a responsive browser dashboard.

## 🎯 Objectives

- Monitor temperature, humidity and MQ gas-sensor readings in a crop-storage environment.
- Provide crop-specific temperature, humidity and gas reference limits.
- Allow the user to select the stored crop through a web interface.
- Make the selected crop configuration available to the ESP32.
- Receive sensor readings and device-state information from the ESP32.
- Present current readings and system status in a single dashboard.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🌾 Crop selection | Select the crop currently stored in the facility. |
| 📋 Crop profiles | Predefined reference limits for 14 crops. |
| 🌡️ Temperature monitoring | Displays temperature readings received from the ESP32. |
| 💧 Humidity monitoring | Displays relative-humidity readings received from the ESP32. |
| 💨 Gas-level monitoring | Displays the MQ gas-sensor value. |
| 📡 ESP32 configuration API | Provides the selected crop and its thresholds to the ESP32. |
| 🔄 Live dashboard refresh | Requests the latest backend status every 2 seconds. |
| 🚦 System status | Displays the status string received from the backend. |
| 🖥️ Responsive interface | Dashboard layout adapts to smaller screens. |
| 🧾 Backend logs | Logs crop-selection requests, ESP32 configuration requests and received sensor data. |

## 🧰 Technology Stack

<table>
<tr><th>Layer</th><th>Technologies</th></tr>
<tr><td>Frontend</td><td>HTML5, CSS3, JavaScript</td></tr>
<tr><td>Backend</td><td>Node.js, Express.js</td></tr>
<tr><td>Communication</td><td>HTTP, REST-style JSON API</td></tr>
<tr><td>IoT controller</td><td>ESP32</td></tr>
<tr><td>Sensors identified in the application</td><td>DHT11, MQ Gas Sensor</td></tr>
<tr><td>Development tools</td><td>Visual Studio Code, npm, Web Browser</td></tr>
</table>

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["🌾 User selects stored crop"] --> B["🖥️ Web Dashboard"]
    B -->|"POST /api/select-crop"| C["⚙️ Node.js + Express Backend"]
    C --> D["📚 Crop Profiles"]
    D -->|"Crop-specific limits"| C
    C -->|"GET /api/esp32/config"| E["📡 ESP32"]
    F["🌡️ DHT11"] --> E
    G["💨 MQ Gas Sensor"] --> E
    E -->|"POST /api/sensor"| C
    C -->|"GET /api/status"| B
    B --> H["📊 Live Readings & System Status"]
```

### Data flow

1. The user opens the dashboard and chooses a crop.
2. The frontend sends the crop key to `POST /api/select-crop`.
3. The backend validates the crop and loads its stored profile from `backend/crops.js`.
4. The ESP32 can request the active crop configuration from `GET /api/esp32/config`.
5. The ESP32 sends temperature, humidity, gas and device-state values to `POST /api/sensor`.
6. The dashboard requests `GET /api/status` every two seconds and updates the displayed values.

> **Integration note:** The ZIP contains the web application and backend source. The ESP32 firmware/sketch and physical wiring diagram were not present in the supplied archive, so they are not represented as included deliverables here.

## 🌾 Crop Profiles

The backend currently defines reference limits for these crops:

| Crop | Temperature (°C) | Humidity (%) | Maximum gas value |
|---|---:|---:|---:|
| Onion (Kanda) | 10–30 | 60–70 | 1053 |
| Soybean | 10–27 | 45–65 | 583 |
| Potato (Batata) | 4–10 | 85–95 | 1023 |
| Rice (Tandul) | 10–27 | 45–65 | 622 |
| Wheat (Gahu) | 10–27 | 45–65 | 635 |
| Maize (Maka) | 10–27 | 45–65 | 866 |
| Chana | 10–27 | 45–65 | 1068 |
| Tur | 10–27 | 45–65 | 1171 |
| Moong | 10–27 | 45–65 | 647 |
| Urad | 10–27 | 45–65 | 1068 |
| Masoor | 10–27 | 45–65 | 1058 |
| Jowar | 10–27 | 45–65 | 1709 |
| Bajra | 10–27 | 45–65 | 500 |
| Peanut (Bhuimug) | 10–27 | 45–65 | 500 |

*These are the values currently stored in the project's `backend/crops.js` file. Confirm and calibrate thresholds for the actual crop, storage conditions and sensor before operational use. The MQ gas values are sensor readings/limits as implemented in the project; the code does not identify them as calibrated gas concentration units.*

## 🔌 API Reference

The Express backend runs on port **3000**.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Serves the dashboard. |
| `GET` | `/api/crops` | Returns all crop profiles. |
| `POST` | `/api/select-crop` | Validates and selects a crop. |
| `GET` | `/api/status` | Returns selected crop, thresholds, sensor values, device states and status. |
| `GET` | `/api/esp32/config` | Returns the selected crop and its thresholds for ESP32 configuration. |
| `POST` | `/api/sensor` | Receives sensor values and device-state information from ESP32. |

### Example: Select a crop

**Request**

```http
POST /api/select-crop
Content-Type: application/json
```

```json
{
  "crop": "onion"
}
```

**Example response**

```json
{
  "success": true,
  "selectedCrop": "onion",
  "crop": {
    "name": "Onion (Kanda)",
    "temperature": { "min": 10, "max": 30 },
    "humidity": { "min": 60, "max": 70 },
    "gas": { "max": 1053 }
  }
}
```

### Example: Send sensor data

**Request**

```http
POST /api/sensor
Content-Type: application/json
```

```json
{
  "temperature": 24,
  "humidity": 58,
  "gas": 420,
  "status": "NORMAL",
  "fan": false,
  "relay": false,
  "greenLed": true,
  "redLed": false,
  "buzzer": false
}
```

The backend stores the received values in its in-memory system state and returns:

```json
{
  "success": true
}
```

## 🗂️ Project Structure

```text
Stroage_System/
│
├── backend/
│   ├── crops.js           # Crop profiles and reference thresholds
│   ├── server.js          # Express server and API endpoints
│   ├── package.json       # Backend dependencies and start script
│   └── package-lock.json
│
├── public/
│   ├── index.html         # Dashboard layout
│   ├── style.css          # Dashboard styling and responsive layout
│   └── script.js          # API calls and live dashboard updates
│
└── package.json           # Root project package metadata
```

## ⚙️ Installation & Setup

### Prerequisites

- Node.js and npm installed.
- Visual Studio Code or another code editor.
- ESP32 and the required sensors for hardware integration (if testing with physical hardware).

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the URL with your GitHub repository URL.

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Start the server

```bash
npm start
```

The server starts at:

```text
http://localhost:3000
```

### 4. Open the dashboard

Open this address in your browser:

```text
http://localhost:3000
```

Select a crop from the dropdown and click **Select Crop**. The dashboard will show its configured reference thresholds.

## 🧪 Testing the API

You can test the backend endpoints with Postman or `curl`.

**Get crop profiles**

```bash
curl http://localhost:3000/api/crops
```

**Get current status**

```bash
curl http://localhost:3000/api/status
```

**Get ESP32 configuration**

```bash
curl http://localhost:3000/api/esp32/config
```

**Send a sample sensor payload**

```bash
curl -X POST http://localhost:3000/api/sensor \
  -H "Content-Type: application/json" \
  -d "{\"temperature\":24,\"humidity\":58,\"gas\":420,\"status\":\"NORMAL\",\"fan\":false,\"relay\":false,\"greenLed\":true,\"redLed\":false,\"buzzer\":false}"
```

## 🧾 Sample Backend Logs

The backend prints diagnostic messages for important API activity. A typical log sequence can look like this:

```text
========================================
 KRUSHIAI STORAGE MONITORING
========================================
Server running on port 3000
Local: http://localhost:3000
ESP32 endpoint: /api/esp32/config
Sensor endpoint: /api/sensor
========================================

[API] Sending crop list

========================================
 CROP SELECTION REQUEST
========================================
Received: { crop: 'onion' }
Selected crop: onion
Thresholds: {
  "name": "Onion (Kanda)",
  "temperature": { "min": 10, "max": 30 },
  "humidity": { "min": 60, "max": 70 },
  "gas": { "max": 1053 }
}

========== ESP32 SENSOR DATA ==========
Temperature: 24
Humidity: 58
Gas: 420
Status: NORMAL
======================================
```

*Illustrative example based on the logging statements in `backend/server.js`; actual values depend on the requests and connected hardware.*

## 🛡️ Current Implementation Notes

- The backend keeps the selected crop, thresholds, latest sensor values and device states in memory. These values reset when the server restarts.
- The dashboard polls the status endpoint every two seconds.
- The `/api/sensor` endpoint receives device-state fields (`fan`, `relay`, `greenLed`, `redLed`, `buzzer`) along with sensor readings.
- The supplied backend does not include a database, user authentication, historical data storage or a dedicated actuator-control API.
- The project archive does not include the ESP32 firmware, so hardware-side request logic and wiring must be maintained separately.
- The dashboard's live readings depend on data being posted to the backend; without an ESP32 or test request, the displayed values remain at their initial values.

## 🚀 Future Scope

- Add persistent storage for sensor history and crop records.
- Introduce alert notifications for readings outside crop-specific limits.
- Add charts for temperature, humidity and gas trends.
- Add authenticated farmer/admin access.
- Add configurable crop thresholds and calibration settings.
- Expand hardware integration and document the ESP32 wiring and firmware.
- Add cloud deployment and remote monitoring.

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push the branch: `git push origin feature/your-feature`.
5. Open a Pull Request.

## 👩‍💻 Project

**KrushiAI – Smart Crop Storage Monitoring & Protection System**

Built as part of the KrushiAI smart agriculture initiative.

---

<div align="center">

### 🌾 Smarter Storage. Safer Harvests. Better Agriculture.

**Made with 💚 for Smart Agriculture**

</div>
