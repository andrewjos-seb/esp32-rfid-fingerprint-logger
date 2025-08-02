# 🌊 Flood Detection System using ESP32 & Blynk

An IoT-based flood detection and alert system using **ESP32**, **Blynk**, and **water sensors**. This system provides real-time water level monitoring, instant mobile alerts, and an audible alarm using a buzzer.

---

## 📌 Features

- 🌐 Wi-Fi-enabled flood monitoring using ESP32
- 📲 Instant alert via **Blynk mobile app**
- 🔔 Buzzer alarm when water is detected
- 🛑 Manual reset button to stop the buzzer
- 📊 Real-time status of two water sensors (V1 and V2 on Blynk)

---

## 🧰 Hardware Components

| Component           | Quantity |
|--------------------|----------|
| ESP32 Dev Board     | 1        |
| Water Level Sensors | 2        |
| Buzzer              | 1        |
| Push Button         | 1        |
| Jumper Wires        | As needed |
| Breadboard (optional) | 1      |

---

## 🖥️ Pin Configuration

| Component        | ESP32 GPIO |
|------------------|------------|
| Water Sensor 1   | GPIO 12    |
| Water Sensor 2   | GPIO 13    |
| Reset Button     | GPIO 19    |
| Buzzer           | GPIO 25    |

---

## 📲 Blynk Setup

1. Create a Blynk account and a new template.
2. Use:
   - **Virtual Pin V1** for Sensor 1
   - **Virtual Pin V2** for Sensor 2
3. Add a **Notification Event** named `flood_detected`
4. Get your **Auth Token** from the template and paste it in `secrets.h`

---

## 🔐 secrets.h File (Add Separately)

Create a file named `secrets.h` in your project folder:

```cpp
#define WIFI_SSID "YourWiFiName"
#define WIFI_PASS "YourWiFiPassword"
#define BLYNK_AUTH "YourBlynkAuthToken"
