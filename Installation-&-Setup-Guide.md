# 🛠 Installation & Setup Guide

This guide helps you set up both the hardware and software components of the Mars Rover system.

---

## 🧩 Hardware Setup

### 1. Required Components:

* ESP32 Development Board
* DHT11 Sensor
* Ultrasonic Sensor (HC-SR04)
* L298N Motor Driver
* 4x Servo Motors
* Camera Module (e.g., ESP32-CAM)
* Power Supply (Battery or USB)

### 2. Wiring Diagram:

* Connect motors to L298N driver
* L298N to ESP32 GPIOs for IN1-IN4 and ENA/ENB
* DHT11 to 3.3V, GND, and a GPIO (e.g., D4)
* Ultrasonic TRIG and ECHO to GPIOs (e.g., D5 & D18)
* Servos to PWM GPIOs (e.g., D13–D16)

> 💡 Use a breadboard and resistors for safety and testing

---

## 💾 Software Setup

### 1. ESP32 Firmware

* Install [[Arduino IDE](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software)
* Install ESP32 board support via Boards Manager
* Install required libraries:

  * `DHT.h`, `Servo.h`, `WiFi.h`, `HTTPClient.h`
* Upload firmware from `esp32-firmware/` directory

### 2. Java IDE

* Install [IntelliJ IDEA](https://www.jetbrains.com/idea/)

### 3. Spring Boot Backend

```bash
git clone https://github.com/GSRadev21/mars-rover-backend.git
cd mars-rover-backend
./mvnw spring-boot:run
```

* Edit `application.properties` with your ESP32 IP and Azure SQL credentials

### 4. Java Swing GUI

* Open project in IntelliJ IDEA or Eclipse
* Compile and run `Main.java`
* Enter credentials to log in (stored in Azure SQL)

---

## 🔗 Network Configuration

* ESP32 connects to local Wi-Fi using SSID and password defined in firmware
* Spring Boot app must be on same network (or port forwarding enabled)

---

## ✅ Final Checks

* Ensure all components are powered
* ESP32 serial monitor shows successful Wi-Fi connection
* Backend log shows `Connected to Azure SQL`
* GUI loads successfully and can trigger commands