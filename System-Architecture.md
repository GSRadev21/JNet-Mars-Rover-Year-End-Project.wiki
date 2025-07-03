# 🧠 System Architecture

The Mars Rover project combines embedded IoT systems with Java-based software to enable secure, remote, and intelligent robotic control.

---

## 🔌 Hardware Architecture

### Components:

* **ESP32 Microcontroller** – Central control unit for sensors and motors
* **Ultrasonic Sensor (HC-SR04)** – Measures distance for obstacle detection
* **DHT11 Sensor** – Reads temperature and humidity
* **Camera Module** – Provides live visual feed (external IP camera or ESP32-CAM)
* **L298N Motor Driver** – Controls two DC motors for wheel movement
* **4x Servo Motors** – Control the robotic arm (rotate, grip, lift, deploy)

### Wiring Overview:

* Each sensor and motor is connected to specific GPIO pins on the ESP32
* Power supply is provided via battery or USB (regulated to 5V and 3.3V)

---

## 🖥️ Software Architecture

### High-Level Stack:

* **ESP32 Firmware** – Arduino-based C++ code for sensor reading and movement control
* **Java Swing GUI** – Desktop interface for manual control and data visualization
* **Spring Boot Backend** – Handles REST API calls, database access, and routing commands to the ESP32
* **Azure SQL Database** – Manages authentication for sensitive features (e.g., robotic arm access)

### Communication Flow:

```mermaid
sequenceDiagram
    participant User
    participant GUI
    participant API
    participant ESP32
    participant DB

    User->>GUI: Login & send command
    GUI->>API: HTTP GET /api/control
    API->>DB: Verify credentials
    DB-->>API: Authorized
    API->>ESP32: HTTP Request
    ESP32-->>API: Action complete
    API-->>GUI: Success/Response
```

### Data Flow:

* Sensor data (temperature, humidity, distance) is read by ESP32 and can be periodically sent to a web service (or local log)
* Manual control commands (drive, arm movement) are triggered via REST calls

---

## 🧩 Modular Design

* `esp32-firmware/`: C++ Arduino code for sensors and motors
* `gui/`: Java Swing GUI for user interaction
* `backend/`: Spring Boot server that exposes REST endpoints

This modular approach ensures flexibility and easy maintenance.
