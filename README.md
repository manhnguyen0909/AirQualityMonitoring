# 🏭 IoT SCADA System — Multi-Station Air Quality Monitoring

> Real-time air quality monitoring and control system for indoor environments, built with ESP32, MQTT, Web SCADA interface, Android app, and Machine Learning-based gas concentration prediction.

---

## 📌 Project Overview

This system monitors toxic gas concentrations (CO, H₂, NH₃) across multiple stations in real time, visualizes data on a web dashboard and Android application, triggers automatic alerts and actuator control (fan/LED), and predicts future gas levels using a Random Forest model.

The project was developed as a scientific research project (NCKH 2025) and achieved **3rd Place** in the Student Scientific Research Competition.

---

## 🏗️ System Architecture

```
[ESP32 Station 1 - Lab001]          [ESP32 Station 2 - A4002]
  MQ-7 (CO), MQ-8 (H₂), MQ-135 (NH₃)    Same sensor setup
  Kalman Filter → MQTT Publish             Kalman Filter → MQTT Publish
        │                                         │
        └──────────────┬──────────────────────────┘
                       ▼
            [HiveMQ Cloud Broker]  (TLS/SSL - port 8883)
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
  [Python Flask Server]      [PHP Web APIs]
  - MQTT Subscriber           - REST API (Auth, Sensors,
  - MySQL persistence           Alerts, Reports, Users)
  - Ngrok tunnel (Android)    - Hosted on Apache/localhost
  - ML Prediction API
          │
  ┌───────┴──────────┐
  ▼                  ▼
[Web SCADA]     [Android App]
 HTML/CSS/JS      Java + MQTT
 Dashboard,       Real-time charts,
 Monitoring,      Remote control,
 Control,         Data export
 Reports
```

---

## ✨ Key Features

- **Real-time multi-station monitoring** — simultaneous data from 2 ESP32 nodes via MQTT over TLS
- **Kalman Filter noise reduction** — applied on ESP32 before publishing sensor values
- **Auto/Manual control modes** — fan and LED actuators respond automatically to threshold breaches, or can be overridden remotely
- **Physical button support** — local hardware buttons on each station for manual override
- **Web SCADA dashboard** — live charts, monitoring pages per station, alert logs, data export to reports
- **Android app** — MQTT-connected app with real-time charts, device/user management, data export
- **ML-based prediction** — Random Forest model predicts gas concentrations for the next 3 hours (60 data points at 3-minute intervals), refreshed every minute
- **Role-based access control** — Admin / Operator roles via PHP API + JWT-like token auth
- **Alert system** — threshold-based alerts saved to DB and displayed in real-time on web and Android
- **Ngrok tunnel** — allows Android app to reach the local server from anywhere

---

## 🗂️ Repository Structure

```
📦 Root
│
├── ESP32 Firmware/             # ESP32 Firmware (Arduino / C++)
│   ├── tram1_Lab/              # Station 1 — Lab001 (CO, H₂, NH₃)
│   │   └── tram1_Lab.ino
│   └── tram2_A4/               # Station 2 — A4002 (CO, H₂, NH₃)
│       └── tram2_A4.ino
│
├── Backend Server/             # Backend Server
│   ├── server_android_ngrok.py # Flask: MQTT subscriber + REST API + Ngrok
│   ├── server_machine_learning_du_doan.py  # Flask: ML prediction API
│   └── web_apis/               # PHP REST APIs
│       ├── config/             # DB connection config
│       ├── middleware/         # Auth middleware
│       ├── models/             # User, Role models
│       ├── routes/             # API endpoints (auth, sensors, alerts, reports...)
│       └── save_data/          # Data ingestion handlers
│
├── Frontend Web Scada/         # Web SCADA Frontend (HTML/CSS/JS)
│   ├── pages/                  # HTML pages
│   │   ├── login.html
│   │   ├── home.html
│   │   ├── giamsat1.html       # Monitoring — Station 1
│   │   ├── giamsat2.html       # Monitoring — Station 2
│   │   ├── dieukhien1.html     # Control — Station 1
│   │   ├── dieukhien2.html     # Control — Station 2
│   │   ├── alert.html          # Alert log
│   │   ├── report.html         # Data reports & export
│   │   ├── device.html         # Device management
│   │   └── quanlyuser.html     # User management
│   └── assets/
│       ├── css/                # Per-page stylesheets
│       └── js/                 # Per-page logic (MQTT, charts, API calls)
│
├── App Android/                # Android App (Java)
│   └── app/src/main/java/com/example/mqtt/
│       ├── LoginActivity.java
│       ├── MainActivity.java
│       ├── connectMQTT/        # MQTT client config & manager
│       ├── model/              # Data models (User, Device, SensorData...)
│       ├── network/            # Retrofit API client & service
│       └── ui/
│           ├── home/           # Home fragment
│           ├── dashboard/      # Sensor dashboard & charts
│           ├── control/        # Remote actuator control
│           ├── notifications/  # Alert notifications
│           └── manager/        # Account & device management, data export
│
├── .env.example                # Environment variable template
├── .gitignore
└── README.md
```

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| **Microcontroller** | ESP32 (Arduino framework, C++) |
| **Sensors** | MQ-7 (CO), MQ-8 (H₂), MQ-135 (NH₃) |
| **Signal Processing** | Kalman Filter (SimpleKalmanFilter library) |
| **Display** | I2C LCD 16x2 (LiquidCrystal_I2C) |
| **Message Broker** | HiveMQ Cloud (MQTT over TLS, port 8883) |
| **Backend API** | Python Flask + PHP (Apache) |
| **Database** | MySQL |
| **Machine Learning** | scikit-learn RandomForestRegressor |
| **Tunneling** | Ngrok (pyngrok) |
| **Frontend** | HTML, CSS, JavaScript (vanilla) |
| **Android** | Java, Retrofit, MQTT (Paho), MPAndroidChart |
| **Auth** | Token-based auth (PHP), Role-based access |

---

## ⚙️ ESP32 Firmware Details

Each station firmware (`tram1_Lab.ino`, `tram2_A4.ino`) implements:

- **WiFi + MQTT over TLS** connection with auto-reconnect logic
- **Hardware timer interrupt** (`hw_timer_t`) for periodic sensor reads (every 5–10 seconds)
- **ADC reading** from 3 MQ-series sensors on GPIO 32, 34, 35
- **Kalman filtering** on raw ADC values before unit conversion
- **Linear mapping** of ADC (0–4095) to PPM ranges per gas type
- **Threshold-based auto-actuation** — fan and LED activate when gas exceeds limit (Auto mode)
- **Manual mode** — actuators controlled remotely via MQTT from web/Android
- **Physical buttons** (GPIO 18, 19) with debounce for local hardware override
- **LCD display** showing live CO, H₂, NH₃ values in PPM
- **JSON payload** published to MQTT: `{"Lab001CO": x, "Lab001H2": y, "Lab001NH3": z}`

**MQTT Topics (Station 1 — Lab001):**

| Topic | Direction | Purpose |
|---|---|---|
| `Lab001/sensors/data` | Publish | Sensor readings (JSON) |
| `Lab001/fan/control` | Subscribe | Fan ON/OFF command |
| `Lab001/led/control` | Subscribe | LED ON/OFF command |
| `Lab001/fan/status` | Publish | Fan state feedback |
| `Lab001/led/status` | Publish | LED state feedback |
| `Lab001/mode/control` | Subscribe | Switch AUTO / MANUAL mode |

---

## 🖥️ Backend Server Details

### `server_android_ngrok.py` (Flask — Port 5000)

- Subscribes to MQTT topics from both stations using **Paho MQTT** (MQTTv5, TLS)
- Runs MQTT client in a **separate thread** alongside Flask
- Persists incoming sensor data to **MySQL** (`sensor_data` table)
- Exposes REST API for the Android app (tunneled via **Ngrok**)
- Endpoints: `/api/sensor/data`, `/api/mqtt/status`, `/api/users`, `/api/devices`, `/api/quanlyusers`

### `server_machine_learning_du_doan.py` (Flask — Port 3000)

- Fetches historical sensor data from PHP API every minute via **APScheduler**
- Trains a **RandomForestRegressor** (100 trees, max depth 10) per sensor ID
- Features: hour, minute, day-of-week extracted from timestamps
- Predicts 60 future data points at 3-minute intervals (~3 hours ahead)
- Results cached in memory and served at `GET /predict`

### `web_apis/` (PHP on Apache)

RESTful PHP API with the following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/routes/auth.php` | POST | Login, returns token + role |
| `/routes/sensor_data.php` | GET | All sensor readings |
| `/routes/getHome.php` | GET | Latest reading per sensor |
| `/routes/getAlert.php` | GET | Alert history |
| `/routes/saveAlert.php` | POST | Save new alert |
| `/routes/realtime_alerts.php` | GET | Polling-based real-time alerts |
| `/routes/getReport.php` | GET | Report data with date filter |
| `/routes/getThreshold.php` | GET/PUT | Read/update alert thresholds |
| `/routes/getUsers.php` | GET | User list |
| `/routes/giamsat1.php` | GET | Latest data for Station 1 |
| `/routes/giamsat2.php` | GET | Latest data for Station 2 |
| `/save_data/save_data1.php` | POST | Save incoming sensor data |

---

## 📱 Android App Details

- **Login** with email/password via REST API; role-based UI rendering
- **Home**: live sensor summary cards with status indicators
- **Dashboard**: real-time line charts per gas type using MPAndroidChart
- **Control**: toggle fan/LED per station via MQTT publish; shows live device status
- **Notifications**: alert list with timestamp and gas type
- **Manager**: CRUD for devices and user accounts; export sensor data to CSV/Excel

---

## 🤖 Machine Learning Prediction

The ML server trains a **Random Forest** model on historical sensor data:

```
Input features:  hour, minute, day_of_week
Output:          predicted gas concentration (PPM)
Training:        80/20 train-test split, StandardScaler normalization
Prediction:      60 points × 3-minute intervals = 3-hour forecast
Schedule:        Retrained every 1 minute with fresh data
Sensors:         Lab001CO, Lab001H2, Lab001NH3, A4002CO, A4002H2, A4002NH3
```

---

## 🚀 Getting Started

### ESP32 Firmware

1. Install Arduino IDE + ESP32 board support
2. Install libraries: `PubSubClient`, `LiquidCrystal_I2C`, `SimpleKalmanFilter`
3. Copy `.env.example` → fill in WiFi & MQTT credentials in the `.ino` file
4. Flash to ESP32 (`ESP32 Firmware/tram1_Lab/` or `tram2_A4/`)

### Backend (Python)

```bash
pip install flask flask-mysqldb flask-cors paho-mqtt pyngrok apscheduler scikit-learn pandas numpy bcrypt

# Run MQTT bridge + REST API
python "Backend Server/server_android_ngrok.py"

# Run ML prediction server
python "Backend Server/server_machine_learning_du_doan.py"
```

### Web Frontend

Host `Frontend Web Scada/` with Apache or any static server. Update API base URL in JS files.

### PHP APIs

Deploy `Backend Server/web_apis/` to an Apache server with PHP and MySQL. Update `config/database.php` with your DB credentials.

---


## 📊 Results

- Successfully monitored 2 simultaneous stations with <10s data latency
- ML prediction model provides 3-hour gas trend forecast refreshed every minute
- System tested in laboratory (Lab001) and classroom (A4002) environments
- **3rd Place — Student Scientific Research Competition 2025**, University of Transport and Communications

---

## 👤 Author

**Nguyen Van Manh**  
Control Engineering & Automation — University of Transport and Communications (UTC)  
📧 manhnguyen090903@gmail.com  
🔗 [github.com/manhnguyen0909](https://github.com/manhnguyen0909)