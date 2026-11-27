<div align="center">

# 💡 EcoLight Maestro
### RTC-Based Adaptive Smart Street Lighting System with IoT Monitoring

**Smart lighting • Adaptive control • Live IoT telemetry**

![ARM7](https://img.shields.io/badge/ARM7-LPC2129-2563EB?style=for-the-badge)
![Embedded C](https://img.shields.io/badge/Embedded-C-00599C?style=for-the-badge&logo=c)
![ESP32](https://img.shields.io/badge/ESP32-WiFi-E7352C?style=for-the-badge&logo=espressif)
![MQTT](https://img.shields.io/badge/MQTT-HiveMQ-660066?style=for-the-badge)
![Proteus](https://img.shields.io/badge/Simulation-Proteus-16A34A?style=for-the-badge)
![Keil](https://img.shields.io/badge/IDE-Keil%20uVision-F59E0B?style=for-the-badge)

**4 lighting zones · 3 configurable thresholds · 4 brightness levels**

[Features](#-implemented-features) • [Architecture](#-system-architecture) • [Calibration](#-user-configurable-ldr-threshold-calibration) • [Demo](#-project-demonstration)

</div>

---

## 📖 Project Overview
EcoLight Maestro is an embedded street lighting prototype designed to reduce unnecessary lighting by combining RTC-based scheduling, ambient light measurement, adaptive brightness and zone-wise motion detection. A password-protected LCD and keypad interface enables local configuration. An ESP32 gateway extends the LPC2129 Proteus simulation to live mobile and laptop monitoring through HiveMQ MQTT.

## ✨ Implemented Features
| Feature | Description |
|---|---|
| RTC scheduling | Configurable ON and OFF times, date and time management |
| Automatic mode | Lighting decisions based on schedule and ambient light |
| Manual mode | Local manual lighting operation |
| Adaptive brightness | 0%, 30%, 60% and 100% brightness levels |
| Threshold editing | Configurable ADC thresholds T100, T60 and T30 |
| Four-zone lighting | Individual brightness status for Z1–Z4 |
| Motion detection | Zone-wise motion monitoring and adaptive lighting |
| Password protection | Password-based access to configuration menus |
| Change password | Local password modification through keypad |
| Status display (STS) | View operating status, faults, motion and lighting schedule |
| Fault monitoring | Fault status and alarm indication |
| Menu exit | Option 8 exits the applicable configuration menu |
| IoT monitoring | UART-to-MQTT telemetry via ESP32 and HiveMQ |

## 🏗️ System Architecture
```mermaid
flowchart TD
    LDR[LDR sensor] --> MCU[LPC2129 ARM7]
    RTC[RTC scheduling] --> MCU
    MOT[Zone motion inputs] --> MCU
    KEY[Keypad and external interrupt] --> MCU
    MCU --> LCD[LCD status and configuration]
    MCU --> LED[Four-zone LED brightness control]
    MCU --> ALARM[Fault and alarm indication]
    MCU --> UART[UART 9600 baud]
    UART --> COM[Proteus COMPIM and PC COM port]
    COM --> ESP[Physical ESP32 gateway]
    ESP -->|Wi-Fi and MQTT| BROKER[HiveMQ broker]
    BROKER --> MOBILE[Mobile MQTT client]
    BROKER --> PC[Laptop MQTT client]
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef core fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef output fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef network fill:#EDE9FE,stroke:#7C3AED,color:#3B0764
    class LDR,RTC,MOT,KEY input
    class MCU,ESP core
    class LCD,LED,ALARM output
    class UART,COM,BROKER,MOBILE,PC network
```

## ⚙️ Working Principle
1. Read ambient light through the LDR and ADC.
2. Read RTC date and time and evaluate the configured lighting schedule.
3. Determine brightness according to operating mode, thresholds and motion inputs.
4. Update the four lighting zones and LCD status.
5. Monitor fault and alarm conditions.
6. Allow authorized users to edit configuration through the keypad.
7. Transmit status lines through UART to the ESP32 gateway for MQTT publishing.

### Firmware flowchart
```mermaid
flowchart TD
    A([Start]) --> B[Initialize peripherals]
    B --> C[Read RTC, ADC and motion inputs]
    C --> D{Operating mode}
    D -->|AUTO| E[Evaluate schedule and thresholds]
    D -->|MANUAL| F[Apply manual settings]
    E --> G[Update zone brightness]
    F --> G
    G --> H[Monitor faults and alarm]
    H --> I[Update LCD and UART telemetry]
    I --> C
    classDef green fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef amber fill:#FEF3C7,stroke:#D97706,color:#78350F
    class A,B green
    class C,E,F,G,I blue
    class D,H amber
```

## 🔐 Local Configuration and Status Interface
| Function | Purpose |
|---|---|
| Password entry | Restrict access to settings |
| Password change | Update local access password |
| RTC editing | Set hour, minute, second, day, date, month and year |
| ON time | Configure street light activation time |
| OFF time | Configure street light deactivation time |
| Threshold setting | Edit ADC brightness thresholds |
| STS display | Inspect brightness, motion, faults and schedule |
| Exit (8) | Leave the applicable menu |

## 🎚️ User-Configurable LDR Threshold Calibration
The LPC2129 reads the LDR using its 10-bit ADC (0–1023). Three independently editable thresholds determine four base brightness levels during the active lighting schedule in AUTO mode.

| Threshold | Demonstrated setting | Input range |
|---|---:|---|
| T100 | 300 | 0–1023 |
| T60 | 600 | 0–1023 |
| T30 | 850 | 0–1023 |

| ADC region (illustrative) | Base brightness |
|---|---:|
| Below T100 | 100% |
| Between T100 and T60 | 60% |
| Between T60 and T30 | 30% |
| Above T30 | 0% |

Exact equality handling at threshold boundaries depends on the firmware comparisons. Motion and fault logic may affect the final zone outputs. The intended calibration order is T100 < T60 < T30; enforcement of this order has not been verified in source code.

### Brightness calibration figure

```mermaid
flowchart LR
    A[10-bit ADC] --> B{Threshold region}
    B -->|Below T100| C[100%]
    B -->|T100 to T60| D[60%]
    B -->|T60 to T30| E[30%]
    B -->|Above T30| F[0%]
    classDef bright fill:#FDE047,stroke:#A16207,color:#422006
    classDef medium fill:#FCD34D,stroke:#B45309,color:#422006
    classDef low fill:#FEF3C7,stroke:#D97706,color:#422006
    classDef off fill:#CBD5E1,stroke:#475569,color:#0F172A
    class C bright
    class D medium
    class E low
    class F off
```

### Calibration workflow
1. Enter the password-protected configuration menu using the keypad.
2. Select threshold calibration and view the existing values (`OLD T100:300`, `T60:600 T30:850`).
3. Enter T100, T60 and T30 individually using the LCD prompts and matrix keypad.
4. Observe `CAL UPDATED` after the calibration operation.
5. Return to normal operation and monitor ADC readings and brightness through STS, UART and MQTT.

This allows calibration without rebuilding the firmware. The Proteus I2C debugger shows EEPROM-bus transactions; persistence after a power cycle has not been independently verified.

### Demonstrated simulation results
| Test | Observed result |
|---|---|
| ADC = 341 | Display brightness 60% |
| ADC = 682 | Display brightness 30% |
| Threshold configuration | LCD displays `CAL UPDATED` |
| ON-time configuration | LCD displays `ON TIME SAVED` |
| Active schedule | ON 18:00, OFF 06:00, AUTO mode |
| Motion status | Z1=0, Z2=0, Z3=0, Z4=0 |
| Fault and alarm status | NO FAULT, IDLE |

The 682 ADC test is shown in the Proteus virtual terminal at simulated time 18:02:40 on 16/05/2026. These are prototype simulation observations, not measured field performance.

## 🧠 LPC2129 Peripherals and Interfaces
| Peripheral / interface | Application |
|---|---|
| GPIO | LED, keypad, LCD and digital input interfacing |
| ADC | LDR ambient light measurement |
| RTC | Date, time and lighting schedule |
| PWM / timers | Brightness control and timing |
| External interrupt (EINT0) | Menu activation and user interaction |
| UART | Serial telemetry to the ESP32 gateway |
| SPI / serial shift register | LED output expansion |
| I2C / EEPROM | Configuration storage interface |

## 📡 ESP32 and MQTT Integration
The ESP32 receives newline-delimited UART data at 9600 baud, trims whitespace, ignores empty messages and publishes each valid line to HiveMQ. The MQTT client checks connectivity and retries MQTT connections when disconnected.

| Parameter | Configuration |
|---|---|
| Wi-Fi mode | Station (WIFI_STA) |
| MQTT library | PubSubClient |
| Broker | broker.hivemq.com |
| TCP port | 1883 (unencrypted demonstration) |
| Topic | esp32/a7a9f4/streetlight |
| Publish QoS | 0 |
| Client ID | MAC-derived identifier |
| MQTT packet buffer | 1024 bytes |

### MQTT publish–subscribe flow
```mermaid
sequenceDiagram
    participant L as LPC2129
    participant E as ESP32
    participant H as HiveMQ
    participant M as Mobile
    participant P as Laptop
    M->>H: Subscribe to topic
    P->>H: Subscribe to topic
    L->>E: UART status line
    E->>H: MQTT PUBLISH
    H-->>M: Forward telemetry
    H-->>P: Forward telemetry
```

### Example telemetry
```text
========== ECOLIGHT STATUS ==========
TIME: 18:00:30
DATE: 16/05/2026
MODE: AUTO
ON TIME: 18:00
OFF TIME: 06:00
ADC: 341
THRESHOLDS: T100=300 T60=600 T30=850
DISPLAY B: 60%
ZONE BRIGHTNESS: Z1=60% Z2=60% Z3=60% Z4=60%
MOTION: Z1=0 Z2=0 Z3=0 Z4=0
FAULT: NO FAULT
ALARM: IDLE
```
The values above are example telemetry, not fixed operating settings. Mobile and laptop clients subscribe to the same topic using distinct client IDs. The custom HTML dashboard is a separate prototype pending live validation.

## 🛠️ Tools and Technologies
| Tool / technology | Purpose |
|---|---|
| Keil µVision | LPC2129 firmware development |
| Embedded C | ARM7 application and peripheral programming |
| Proteus | Circuit simulation and serial integration |
| COMPIM | Simulation-to-COM-port serial bridge |
| Virtual Terminal | Serial debugging in Proteus |
| I2C Debugger | Inspect I2C bus transactions in Proteus |
| Flash Magic | Physical LPC2129 programming tool |
| Arduino IDE / C++ | ESP32 gateway development |
| WiFi.h / PubSubClient.h | Network and MQTT communication |
| HiveMQ | MQTT broker and remote monitoring |
| Git / GitHub | Version control and project hosting |

## 📂 Project Structure
The existing repository uses a flat root layout. Files visible in the repository screenshots:
```text
EcoLight-Maestro/
├── .gitignore
├── README.md
├── Smart_Street_Light.sct
├── Smart_Street_Light.uvproj
├── Startup.s
├── Street_Light.sct
├── adc.c / adc.h
├── adc_defines.h
├── app.c / app.h
├── config.c / config.h
├── date_utils.c / date_utils.h
├── defines.h
├── delay.c / delay.h
├── eint.c / eint.h
├── fault.c / fault.h
├── kpm.c / kpm.h
├── kpm_defines.h
├── lcd.c / lcd.h
├── lcd_defines.h
├── led.c / led.h
├── main.c
├── motion.c / motion.h
├── pin_connect_block.c / pin_connect_block.h
├── pin_fun_defines.h
├── pwm.c / pwm.h
├── rtc.c / rtc.h
├── scheduler.c / scheduler.h
├── streetlight.c / streetlight.h
├── timer.c / timer.h
└── types.h
```
The ESP32 sketch, updated Proteus circuit and HTML dashboard are additional project assets; upload them separately if they are not yet in the repository.

## ▶️ How to Run
1. Open `Smart_Street_Light.uvproj` in Keil and build the updated LPC2129 firmware.
2. Load the generated HEX into the LPC2129 in Proteus.
3. Configure COMPIM for the ESP32 serial COM port and matching 9600 baud, 8N1 settings.
4. Upload the ESP32 MQTT gateway sketch using Arduino IDE with your own Wi-Fi credentials.
5. Close Arduino Serial Monitor before opening the same COM port in Proteus.
6. Run the simulation and connect MQTT clients to HiveMQ with unique client IDs.
7. Subscribe to `esp32/a7a9f4/streetlight` and observe live telemetry.

## 📸 Project Demonstration

Expand a category to view screenshots. Click a name or thumbnail to open the full-size image.

<details>
<summary><b>📁 Desktop MQTT Dashboard</b></summary>
<br>
<table>
<tr><th>Screenshot</th><th>Preview</th></tr>
<tr><td>ADC History</td><td><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a10d960f-0eda-4956-b947-1c2d21d055e9" />
</td></tr>

<tr><td>Street Light Zones</td><td><img width="1920" height="1080" alt="Screenshot (783)" src="https://github.com/user-attachments/assets/b5dac66a-4d4a-4710-b2e7-738390e8ad52" /></td></tr>

<tr><td>Live System Status</td><td><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/add6213d-d0d0-4940-b395-608a62545e57" /><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b80ec047-4dcb-4a6e-8456-513834057a4e" />

</td></tr>
</table>
</details>


<details>
<summary><b>📁 Mobile MQTT Monitoring</b></summary>
<br>
<table>
<tr>
<th>Screenshot</th>
<th>Preview</th>
</tr>
<tr>
<td>
<a href="https://github.com/user-attachments/assets/61332b94-6881-4190-a255-e95f2034e0c3">Mobile MQTT Live Data</a>
</td>
<td>
<a href="https://github.com/user-attachments/assets/61332b94-6881-4190-a255-e95f2034e0c3">
<img src="https://github.com/user-attachments/assets/61332b94-6881-4190-a255-e95f2034e0c3" width="150" alt="Mobile MQTT Live Data">
</a>
</td>
</tr>
</table>
</details>


<details>
<summary><b>📁 Threshold Configuration</b></summary>
<br>
<table>
<tr><th>Screenshot</th><th>Preview</th></tr>
<tr><td><a href="media/thresholds/threshold-old.jpg">Existing threshold values</a></td><td><a href="media/thresholds/threshold-old.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5bf2ecd9-7950-484c-bf5d-c8846c1b0dcd" />
</a></td></tr>
<tr><td><a href="media/thresholds/threshold-t100.jpg">T100 editing</a></td><td><a href="media/thresholds/threshold-t100.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f3fbc8d-e04b-4868-b57d-29c7a807f1e5" />
</a></td></tr>
<tr><td><a href="media/thresholds/threshold-t60.jpg">T60 editing</a></td><td><a href="media/thresholds/threshold-t60.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9fa1b7ec-eb67-4c0e-8fba-d0384e9e0215" />
</a></td></tr>
<tr><td><a href="media/thresholds/threshold-t30.jpg">T30 editing</a></td><td><a href="media/thresholds/threshold-t30.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ca651c73-5ba7-4be4-bccb-3c62934de10d" />
</a></td></tr>
<tr><td><a href="media/thresholds/calibration-updated.jpg">Calibration confirmation</a></td><td><a href="media/thresholds/calibration-updated.jpg"><img src="media/thresholds/calibration-updated.jpg" alt="Calibration confirmation" width="150"></a></td></tr>
</table>
</details>

<details>
<summary><b>📁 RTC and Scheduling</b></summary>
<br>
<table>
<tr><th>Screenshot</th><th>Preview</th></tr>
<tr><td><a href="media/scheduling/on-time-saved.jpg">ON time saved</a></td><td><a href="media/scheduling/on-time-saved.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e66ee05d-259d-43ff-a1d5-906469b69beb" />
</a></td></tr>
</table>
</details>

<details>
<summary><b>📁 Security and Status</b></summary>
<br>
<table>
<tr><th>Screenshot</th><th>Preview</th></tr>
<tr><td><a href="media/security/password-entry.jpg">Password entry</a></td><td><a href="media/security/password-entry.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/32448d1f-35ff-4fac-b4f9-898f8db3a4ce" />
</a></td></tr>
</table>
</details>

<details>
<summary><b>📁 Proteus Simulation</b></summary>
<br>
<table>
<tr><th>Screenshot</th><th>Preview</th></tr>
<tr><td><a href="media/simulation/circuit.jpg">Complete circuit</a></td><td><a href="media/simulation/circuit.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/47634ea4-a6bb-4c2b-9b19-89fc44b859f2" />
</a></td></tr>
<tr><td><a href="media/simulation/uart-status.jpg">UART status and ADC reading</a></td><td><a href="media/simulation/uart-status.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6cb08f44-8b8d-453d-8f0e-9e787cc160ef" />
</a></td></tr>
<tr><td><a href="media/simulation/i2c-debug.jpg">I2C debugger and status telemetry</a></td><td><a href="media/simulation/i2c-debug.jpg"><img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a58f16ce-4052-4cd4-b825-39baaeae6088" />
</a></td></tr>
</table>
</details>

## 🚀 Future Enhancements
- Authenticated MQTT with TLS encryption and private broker.
- Robust Wi-Fi reconnection and offline telemetry buffering.
- JSON telemetry and historical energy analytics.
- Remote control with authenticated MQTT commands.
- Solar-powered lighting and GSM-based fault notifications.
- Physical deployment and measured energy savings.

## 🎓 Learning Outcomes
ARM7 programming, modular Embedded C, GPIO, ADC, RTC, PWM, timers, interrupt handling, LCD and keypad interfacing, serial communication, sensor integration, ESP32 Wi-Fi, MQTT publish-subscribe communication, simulation-to-hardware integration and IoT monitoring.

---

## ✨ Creator
**Keerthana Tabjul**  
ARM7 • Embedded C • ESP32 • Firmware Development • Embedded Systems • IoT

[GitHub Repository](https://github.com/keerthanatabjul-hub/EcoLight-Maestro)

Turning ideas into embedded solutions through code and hardware.

⭐ If you found this project useful, consider giving it a star on GitHub!
