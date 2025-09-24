# Snake Game — Arduino OLED + Joystick

A retro-style **Snake Game** built with **Arduino**, displayed on a **128x64 OLED display**, and controlled using a **joystick module**.  
The game includes **sound effects, score tracking, timer, pause/resume, and background music** for an engaging experience.  

---

## 🎮 Features
- Works on Arduino Nano/Uno/compatible boards  
- Snake displayed on a **128x64 OLED (I2C)**  
- Controlled using a **joystick module (X, Y, SW)**  
- **Buzzer** for music and effects  
- Real-time **score and timer** display  
- **Pause / Resume** option  
- **Game Over screen** with score  

---

## 🛠️ Components Used
- Arduino Nano / Uno  
- OLED Display (128x64 I2C)  
- Joystick Module  
- Buzzer  
- Breadboard & Jumper Wires  
- Power Supply (USB or Battery)  

---

## ⚡ Circuit Connections
**OLED (I2C) → Arduino**  
- VCC → 5V  
- GND → GND  
- SDA → A4  
- SCL → A5  

**Joystick → Arduino**  
- VCC → 5V  
- GND → GND  
- VRx → A0  
- VRy → A1  
- SW → D2  

**Buzzer → Arduino**  
- Positive → D3  
- Negative → GND  

---

## ▶️ How to Run
1. Open `snake_game.ino` in Arduino IDE  
2. Install required libraries:  
   - `Adafruit_GFX`  
   - `Adafruit_SSD1306`  
3. Select the correct **Board** and **Port**  
4. Upload the code to your Arduino  
5. Use the joystick to play Snake on the OLED screen!  

---

## 🤝 Contribution
- Fork this repo and add new features (levels, highscore saving, new music, etc.)  
- Submit issues for bugs or improvements  
- Create pull requests with a clear explanation of changes  

---

## 📜 License
This project is licensed under the **MIT License**.  

---

## 📧 Contact
**Author:** Mohankumar M  

---

⚠️ *Part of this code was written with the help of AI.*
