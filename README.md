# ☁️ IoT Air Quality Monitor (ESP8266 + MQ-135 + ThingSpeak)

A comprehensive project utilizing an **ESP8266** microcontroller to read data from an **MQ-135** gas sensor and transmit the air quality readings wirelessly to the **ThingSpeak** cloud platform for real-time monitoring and visualization.



---

## ✨ Features

* **Real-Time Monitoring:** Continuous sampling of air quality data.
* **Cloud Integration:** Uses the **ThingSpeak** IoT platform for data storage and graphical visualization.
* **Wireless Connectivity:** Leverages the **ESP8266** (NodeMCU) for Wi-Fi capability.
* **Simple Sensor Interface:** Reads the raw analog output from the MQ-135 sensor.
* **Configurable Interval:** Data is published to the cloud at a defined interval (20 seconds by default).

---

## 🛠️ Components Required

| Component | Quantity | Notes |
| :--- | :---: | :--- |
| **NodeMCU** (ESP8266) | 1 | The main microcontroller with built-in Wi-Fi. |
| **MQ-135** Gas Sensor | 1 | Senses various harmful gases (NH3, NOx, Alcohol, Benzene, Smoke, CO2). |
| **Breadboard & Wires** | 1 Set | For prototyping and connections. |
| **Power Supply** | 1 | Micro-USB cable to power the NodeMCU. |

---

## 🔗 Wiring Diagram

The MQ-135 sensor connects to the NodeMCU via its analog pin.

| Component | MQ-135 Pin | ESP8266 Pin (NodeMCU) |
| :---: | :---: | :---: |
| **Analog Output** | AOUT | **A0** |
| **Power** | VCC | **3.3V** or **5V** |
| **Ground** | GND | **GND** |

**⚠️ Voltage Note:** The ESP8266's **A0** pin is typically limited to **3.3V (or 1.0V on older models)**. Ensure your sensor's output is safe for the specific NodeMCU board you are using, or use a voltage divider if necessary. The raw reading (0-1023) is used for proportional data transmission.



---

## ⚙️ Software Setup and Configuration

### 1. Arduino Libraries

Install the following libraries using the Arduino IDE Library Manager:

* **ESP8266WiFi** (Usually included with the board package).
* **ThingSpeak** by MathWorks.

### 2. ThingSpeak Setup

1.  Create an account on **ThingSpeak**.
2.  Create a **New Channel**.
3.  Name **Field 1** (e.g., "MQ-135 Raw Value").
4.  Navigate to the **API Keys** tab and retrieve your **Channel ID** and **Write API Key**.

### 3. Code Configuration

Update the placeholders in the provided Arduino sketch with your credentials:

```cpp
// Your Wi-Fi network details
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// Your ThingSpeak channel details
unsigned long myChannelNumber = 0;      // <--- REPLACE WITH YOUR CHANNEL ID
const char* myWriteAPIKey = "YOUR_WRITE_API_KEY"; // <--- REPLACE WITH YOUR WRITE API KEY
