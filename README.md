# Smart_Vehicle_Detection
Vision-Based Blind Curve Detection and Vehicle Identification System

📌 Project Overview

Blind curves are dangerous road sections where drivers cannot clearly see vehicles approaching from the opposite direction. This limited visibility can increase the risk of road accidents.

The Vision-Based Blind Curve Detection and Vehicle Identification System is a hardware-based road safety project developed to detect approaching vehicles and alert drivers before they enter a blind curve.

The system uses an Arduino UNO, two ultrasonic sensors, two OLED displays, two buzzers, and an ESP32-CAM module. It provides distance-based vehicle detection, visual indications, audio alerts, and live video monitoring through Wi-Fi.

🎯 Objectives

- To detect approaching vehicles on both sides of a blind curve.
- To alert drivers about vehicles approaching from the opposite direction.
- To provide visual and audio warnings.
- To enable live road monitoring using ESP32-CAM.
- To improve driver awareness and road safety.

🛠️ Hardware Components

Component| Quantity
Arduino UNO| 1
ESP32-CAM Module| 1
Ultrasonic Sensors (HC-SR04)| 2
OLED Displays| 2
Buzzers| 2
Power Supply| 1
Connecting Wires| As required

⚙️ Working Principle

1. Vehicle Detection: Two ultrasonic sensors are placed on opposite sides of the blind curve to detect approaching vehicles by measuring distance.

2. Data Processing: Arduino UNO receives the distance measurements from both ultrasonic sensors and processes the readings.

3. Display Indication: OLED displays show the detection status and indicate when a vehicle is approaching.

4. Audio Alert: Two buzzers provide warning sounds to alert drivers about approaching vehicles.

5. Live Video Monitoring: ESP32-CAM captures live road footage and makes it accessible through Wi-Fi on a mobile phone or laptop.

6. Safety Alert: The combined detection and alert system helps drivers become aware of vehicles approaching from the opposite direction.

🔄 System Methodology

- Ultrasonic sensors continuously monitor approaching vehicles.
- Distance measurements are sent to the Arduino UNO.
- Arduino processes the sensor data.
- OLED displays indicate vehicle detection status.
- Buzzers generate audio alerts.
- ESP32-CAM provides live video monitoring through Wi-Fi.

✨ Key Features

- Dual-side vehicle detection.
- Real-time distance measurement.
- Dual OLED display indication.
- Audio warning system.
- Live video monitoring using ESP32-CAM.
- Wi-Fi-based camera access.
- Hardware-based road safety solution.

🧪 Testing and Results

The developed prototype was tested under different conditions to verify its functionality.

- Both ultrasonic sensors were tested for vehicle detection.
- OLED displays successfully showed the detection status.
- Buzzers generated alerts during vehicle detection.
- ESP32-CAM provided live video monitoring through Wi-Fi.
- Hardware integration was completed and the prototype demonstrated its intended operation.

The testing results demonstrate the working of the developed blind curve detection and alert system.

🌍 Applications

- Blind curves on highways.
- Mountain and hilly roads.
- Roads with limited visibility.
- Narrow roads and sharp turns.
- Accident-prone road sections.

🚀 Future Scope

- AI-based vehicle identification and classification.
- Advanced image processing for vehicle recognition.
- Vehicle speed detection.
- GPS-based accident location monitoring.
- Mobile application integration.
- Wireless communication between multiple road safety systems.

💻 Software and Technologies Used

- Arduino IDE
- Embedded C / Arduino Programming
- ESP32-CAM Programming
- Wi-Fi Communication
- Embedded Systems
- IoT-Based Monitoring

📌 Conclusion

The Vision-Based Blind Curve Detection and Vehicle Identification System demonstrates how embedded systems and IoT technology can contribute to road safety.

By integrating ultrasonic sensors, Arduino UNO, OLED displays, buzzers, and ESP32-CAM, the prototype provides vehicle detection, visual and audio alerts, and live video monitoring.

This project offers a practical approach to improving driver awareness and reducing the risk of accidents at blind curves.

👩‍💻 Project Details

Project Title: Vision-Based Blind Curve Detection and Vehicle Identification System

Project Type: Mini Project

Domain: Embedded Systems and IoT

Institution: Dr. T. Thimmaiah Institute of Technology (TTIT)
---

Developed as an individual academic mini project.
