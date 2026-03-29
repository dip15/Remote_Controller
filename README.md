# 🎮 ESP32 Universal Joystick Remote.

## 📌 Overview

This project is a **universal wireless joystick controller** built using the ESP32.

It was initially developed for drone control and later extended into a **flexible controller platform** capable of interfacing with custom ESP32/IoT systems using WiFi and Bluetooth.

---

## 🚀 Features

* ESP32 (WiFi + Bluetooth)
* ESP-NOW low-latency communication
* Dual analog joysticks (2-axis each)
* OLED display for real-time feedback
* Battery-powered (2×18650)
* Battery monitoring (ADC + voltage divider)
* Arming/Disarming safety switch
* Status LEDs

### 🆕 Advanced Features

* OTA (Over-the-Air) firmware upload via WiFi
* Firmware version display (OLED "About" section)
* Pressure touch input (ESP32 capacitive touch)
* Expandable for multiple control applications

---

## 🎯 Use Cases

* Drone controller
* Robotics control
* RC systems
* Custom ESP32-based wireless control systems

> Note: Receiver firmware must be adapted depending on the application.

---

[Project Page link](https://dipghodmare.vercel.app/projects/RemoteController.html)

---

## 🛠️ Hardware

* ESP32 Dev Module
* Analog Joysticks (PS4 type)
* OLED Display (I2C)
* LD1117 Voltage Regulator
* Battery voltage divider
* Protection diode

---

## 💻 Firmware

* Developed in Arduino IDE
* Uses ESP-NOW for communication
* OTA updates supported via WiFi
* EEPROM used for calibration storage

---

## ⚙️ Getting Started

1. Open `firmware/joystick_remote.ino`
2. Select ESP32 board
3. Install required libraries
4. Upload code
5. Follow calibration on OLED display

---

## 📄 License

MIT License
