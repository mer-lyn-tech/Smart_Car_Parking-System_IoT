# 🚗 Smart Parking System

A Smart Parking System is an IoT-based solution that helps drivers find available parking spaces in real time while reducing traffic congestion and improving parking management. The system uses sensors to detect vehicle occupancy and updates the parking status through a cloud-connected application.

---

## 📌 Features

- Real-time parking slot monitoring
- Automatic vehicle detection
- Live parking availability updates
- User-friendly dashboard/mobile app
- Cloud data storage
- Notifications for available parking spaces
- Efficient parking management
- Reduced traffic congestion

---

## 🛠️ Technologies Used

### Hardware
- ESP32 / Arduino Uno
- Ultrasonic Sensors
- IR Sensors (Optional)
- LEDs (Red & Green)
- Servo Motor (Automatic Gate)
- Breadboard & Jumper Wires
- Power Supply

### Software
- Arduino IDE
- Flutter (Mobile App)
- Firebase Realtime Database / Firestore
- MQTT (Optional)
- Git & GitHub

---

## 📂 Project Structure

```
Smart-Parking-System/
│
├── Arduino/
│   ├── SmartParking.ino
│
├── Flutter_App/
│   ├── lib/
│   ├── assets/
│   └── pubspec.yaml
│
├── Images/
│
├── Documentation/
│
├── README.md
└── LICENSE
```

---

## ⚙️ Working

1. Ultrasonic sensors continuously monitor each parking slot.
2. The ESP32 reads sensor values.
3. Slot occupancy is determined based on sensor distance.
4. Parking status is uploaded to Firebase.
5. The Flutter application displays available and occupied slots in real time.
6. If implemented, the servo motor automatically opens the gate when access is granted.

---

## 📱 Mobile Application

The Flutter application provides:

- Live parking slot status
- Available parking count
- Occupied parking count
- Easy-to-use interface
- Real-time Firebase synchronization

---

## 🔄 System Workflow

```
Vehicle
   ↓
Ultrasonic Sensor
   ↓
ESP32
   ↓
Wi-Fi
   ↓
Firebase
   ↓
Flutter Application
   ↓
User
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/smart-parking-system.git
```

### Arduino

- Open the Arduino sketch.
- Install the ESP32 board package.
- Install required libraries.
- Upload the code to the ESP32.

### Firebase

- Create a Firebase project.
- Enable Firestore or Realtime Database.
- Update Firebase credentials in the Flutter app.

### Flutter

```bash
flutter pub get
flutter run
```

---

## 📊 Future Enhancements

- QR Code-based parking entry
- Number Plate Recognition (ANPR)
- Online parking reservation
- Payment gateway integration
- AI-based parking prediction
- Navigation to nearest available slot
- Parking analytics dashboard

---

## 🎯 Applications

- Shopping Malls
- Hospitals
- Airports
- Smart Cities
- Colleges
- Office Buildings
- Residential Apartments

---

## 📸 Screenshots

Add project screenshots here.

Example:

- Circuit Diagram
- Hardware Setup
- Flutter Dashboard
- Firebase Database

---

## 👨‍💻 Contributors

- Merlyn Antony
- Sneha Nixon
- Niveditha Ajay
- Kevin C Shaju

---

## 📄 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful, please give it a ⭐ on GitHub!
