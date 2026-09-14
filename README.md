## 🧠 Human-Inspired Wearable Robotic Arm

Development of a multi-degree-of-freedom robotic arm prototype with ESP32-based wireless control and independent EEG/EMG signal acquisition.



## 📌 Overview

This project focuses on the development of a human-inspired, multi-degree-of-freedom robotic arm designed for assistive and human–robot interaction applications.

The current prototype integrates:
```
🦾 CAD-designed robotic arm
🖨️ 3D-printed ABS mechanical structure
⚙️ Seven-servo actuation system
📡 ESP32-based embedded control
🌐 Wireless web-based servo control
🔋 12V power distribution with voltage regulation
🧠 EEG signal acquisition
💪 EMG signal acquisition
```
The robotic arm and its actuation system were independently tested for controlled movement, while EEG and EMG signals were separately acquired and visualized using a BioAmp EXG setup.

## ⚙️ Implemented Systems
🦾 1. Robotic Arm Design

The robotic arm was designed using Fusion 360 based on human-arm-inspired kinematics.

The mechanical design includes:

Multiple articulated joints
Base rotation
Shoulder movement
Elbow/forearm articulation
Wrist movement
Gripper mechanism
Modular mechanical components


<img width="250" height="350" alt="image" src="https://github.com/user-attachments/assets/e1e9e2b3-e407-4e96-bc96-59f151ed1d04" />
<img width="250" height="350" alt="image" src="https://github.com/user-attachments/assets/8e9143e5-7cfb-4d10-a3be-e66e4da97672" />
<img width="450" height="350" alt="image" src="https://github.com/user-attachments/assets/b15c7a75-41ca-491b-8b63-6f6771d70d13" />



The arm structure was fabricated using 3D printing with ABS and developed up to the gripper stage.

⚙️ 2. Seven-Servo Actuation

Seven servo motors were integrated to provide controlled movement across the robotic arm.

Different torque-rated metal-gear servos were selected according to the requirements of individual joints.

The implemented system demonstrated:

Base rotation
Arm movement
Wrist positioning
Gripper movement
Coordinated multi-joint actuation

The servo system was tested to validate actuator response and coordinated movement.

📡 3. ESP32-Based Wireless Control

An ESP32 Dev Module serves as the central controller for the robotic arm.

The ESP32 operates in Wi-Fi Access Point mode and hosts a web-based control interface.

A mobile device can connect to the ESP32 and control individual servos through slider inputs.
```text
Mobile Device
      │
      │ Wi-Fi
      ▼
    ESP32
      │
      │ PWM
      ▼
Servo Motors
      │
      ▼
Robotic Arm
```

PWM signals are generated using the ESP32's LEDC functionality at a servo-compatible frequency of 50 Hz.

🔋 4. Power Distribution

A dual-voltage power architecture was implemented to accommodate the requirements of the servo motors and ESP32.

              12V DC Supply
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
    Servo Motors        LM2596 Buck
                              │
                              ▼
                             5V
                              │
                              ▼
                            ESP32
Components
12V DC power supply
High-torque servo power supply
LM2596 buck converter
5V regulated supply for ESP32
Common ground between control and actuation systems

The power architecture was tested for stable operation during servo actuation.

🧠 5. EEG Signal Acquisition

EEG signals were successfully acquired using a BioAmp EXG sensing setup and electrodes.

The acquired signals were visualized using Backyard Brains' Spike Recorder.

The observed EEG acquisition demonstrated rhythmic activity within the alpha-frequency range (8–13 Hz).

EEG Acquisition Pipeline
```text
Human
  │
  ▼
Electrodes
  │
  ▼
BioAmp EXG
  │
  ▼
EEG Signal
  │
  ▼
Spike Recorder
```

💪 6. EMG Signal Acquisition

EMG signals were successfully acquired using the BioAmp EXG setup.

The acquired waveform showed variations in amplitude associated with muscle activity and was visualized using Spike Recorder.

EMG Acquisition Pipeline
```text
Muscle
  │
  ▼
Electrodes
  │
  ▼
BioAmp EXG
  │
  ▼
EMG Signal
  │
  ▼
Spike Recorder
```
## 🛠️ Technologies & Tools
```
Category	Technology
Microcontroller	ESP32
Programming	Arduino IDE
CAD	Fusion 360
3D Printing	Ultimaker Cura
Structural Material	ABS
Bio-Signal Acquisition	BioAmp EXG
Signal Visualization	Backyard Brains Spike Recorder
Servo Control	PWM
Power Regulation	LM2596 Buck Converter
```

## 🔬 Development Workflow
Robotic Arm
```text
Mechanical Design
       ↓
   CAD Modeling
       ↓
  3D Printing
       ↓
Servo Integration
       ↓
 ESP32 Control
       ↓
Wireless Web Interface
       ↓
Arm Movement Validation
Bio-Signal Acquisition
EEG / EMG Electrodes
       ↓
   BioAmp EXG
       ↓
Signal Acquisition
       ↓
 Spike Recorder
       ↓
Signal Visualization
```

<img width="650" height="350" alt="Screenshot 2026-08-28 095246" src="https://github.com/user-attachments/assets/344a20bc-c051-48f5-b1a0-7ee8edd1ab33" />


The project follows a modular development approach, with the mechanical, actuation, embedded-control, and bio-signal acquisition systems developed and validated independently.

## 📊 Results

The current prototype successfully demonstrated:

✅ CAD development of the robotic arm
✅ 3D fabrication of the arm structure
✅ Seven-servo actuation
✅ Multi-joint robotic movement
✅ ESP32-based servo control
✅ Wireless web-based control
✅ PWM-based actuator control
✅ Stable power distribution
✅ EEG signal acquisition
✅ EMG signal acquisition
✅ EEG/EMG signal visualization

The robotic arm demonstrated controlled movement including base rotation, arm movement, and wrist positioning, while the ESP32 web interface enabled wireless control of individual servos.



## 📌 Current Scope

The current project consists of two independently developed and validated systems.

Robotic System
```text
ESP32
  ↓
PWM Control
  ↓
Seven Servo Motors
  ↓
Robotic Arm
Bio-Signal System
Electrodes
  ↓
BioAmp EXG
  ↓
EEG / EMG Acquisition
  ↓
Signal Visualization
```

Note: EEG/EMG signal processing and direct bio-signal-based control of the robotic arm are not implemented in the current version.
