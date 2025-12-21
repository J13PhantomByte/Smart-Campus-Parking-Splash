# 🚗 Smart Campus Parking System (IoT-Based)

## 📌 Overview
**Smart Campus Parking System** is an IoT-based solution designed to improve parking management efficiency on campus.  
This project was developed using the **Design Thinking approach** to address common campus parking issues such as limited parking availability, traffic congestion, and inefficient manual monitoring.

The system provides **real-time parking slot availability**, automated barrier control, and visual information display to assist drivers in finding available parking spaces quickly and efficiently.

---

## 🎯 Problem Statement
Many campuses already use access cards or RFID systems, but parking areas still experience:
- Full parking lots with no clear information
- Traffic buildup at parking entrances
- Inefficient use of available parking slots

This project aims to solve these problems using **IoT technology** and **automation**.

---

## 💡 Solution
The proposed solution is an **IoT-based Smart Parking System** that:
- Detects vehicle entry and exit automatically
- Controls the parking barrier using a servo motor
- Displays real-time parking information on an LCD
- Monitors individual parking slots using IR sensors
- Helps reduce congestion and improve parking efficiency

---

## 🧠 Design Thinking Process
1. **Empathize**  
   Understanding student and staff difficulties when searching for parking spots.
2. **Define**  
   Parking is often full, but users lack real-time information.
3. **Ideate**  
   Develop an automated parking system with real-time monitoring.
4. **Prototype**  
   Build a hardware-based IoT prototype using Arduino and sensors.
5. **Test**  
   Simulate vehicle entry, exit, and slot occupancy detection.

---

## 🛠️ System Architecture
The system consists of:
- Arduino UNO as the main controller
- IR sensors to detect vehicles and parking slot occupancy
- Servo motor for automatic barrier control
- LCD display for real-time parking information

---

## 📦 Components Required
- Arduino UNO  
- 20×4 LCD Display  
- I2C Module for LCD  
- 2× IR Sensors (Entrance & Exit)  
- 6× IR Sensors (Parking Slots)  
- Mini Servo Motor SG-90  
- Power Source (220V)  
- Power Adapter (5V, 2A)

---

## 🔌 How It Works
1. Vehicle approaches the entrance → IR sensor detects the car.
2. Servo motor opens the barrier automatically.
3. Parking slot IR sensors detect occupied and available slots.
4. LCD displays available parking spaces in real-time.
5. Exit IR sensor detects vehicle leaving and updates availability.

---

## 🖥️ UI/UX Design (Figma)
The interface and system visualization were designed using Figma.

🔗 **Figma Design Link:**  
[https://figma.com/your-smart-parking-design-link](https://www.figma.com/design/7RUXmXc7L6wLmQdDr3tRp9/Smart-Campus-Parking-Splash?node-id=0-1&t=xjKbw16nGBdhDs6J-1)

---

## 🖼️ Project Preview

![screenshot|595](https://github.com/J13PhantomByte/Smart-Campus-Parking-Splash/blob/juan/PARKING.png)

---

## 🌐 Technology Stack
- **Hardware:** Arduino, IR Sensors, Servo Motor, LCD
- **Communication:** I2C
- **System Type:** Internet of Things (IoT)
- **Design Tool:** Figma

---

## 🚀 Future Improvements
- Mobile app integration
- Cloud-based data storage
- License plate recognition
- Dashboard monitoring system
- Integration with campus RFID systems

---

Smart Campus IoT Project  

---

## 📄 License
This project is developed for educational purposes.
