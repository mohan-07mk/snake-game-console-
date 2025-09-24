Snake Game — Arduino OLED + Joystick

A simple Snake Game built using Arduino, displayed on a 128x64 OLED display, and controlled with a joystick module.

This project demonstrates how to create a retro game on embedded hardware using minimal components.

🎮 Features

Runs on Arduino Nano/Uno/ESP boards.

Displayed on a 128x64 I2C OLED screen.

Controlled with a joystick module.

Snake grows when eating food.

Score tracking system.

Game Over screen with restart option.

🛠️ Components Used

Arduino Nano / Uno / ESP32 (any compatible board)

OLED Display (128x64, I2C)

Joystick Module

Breadboard & Jumper Wires

Power Source (USB or Battery)

⚡ Circuit Connections

OLED (I2C) → Arduino

VCC → 5V

GND → GND

SDA → A4 (for Arduino Uno/Nano)

SCL → A5 (for Arduino Uno/Nano)

Joystick → Arduino

VCC → 5V

GND → GND

VRx → A0

VRy → A1

SW → D2 (Button press, optional)

▶️ How to Run

Open snake_game.ino in Arduino IDE.

Select the correct Board and Port.

Install required libraries:

Adafruit_GFX

Adafruit_SSD1306

Upload the code to your Arduino.

Connect joystick → Use it to control the snake on the OLED.

🤝 Contribution

Feel free to fork and improve the game (add sound, levels, speed, etc.).

Submit issues or pull requests with clear descriptions.

📜 License

This project is licensed under the MIT License — free to use, modify, and distribute.
