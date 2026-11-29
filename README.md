Radhima OLED Animation | ESP32

A 128x64 monochrome OLED animation project powered by ESP32 and Arduino.

This project plays a 222-frame animation on an SSD1306 SPI OLED display using frame data stored in PROGMEM.

Features

- 128x64 monochrome OLED animation
- 222 animation frames
- ESP32 based
- Animation data stored in PROGMEM
- SPI display interface
- Frame-by-frame playback
- Arduino IDE compatible

Hardware Required

- ESP32 development board
- 128x64 SSD1306 SPI OLED display
- Jumper wires
- USB cable

Libraries Required

Install the following libraries through Arduino IDE Library Manager:

- Adafruit GFX Library
- Adafruit SSD1306

## Pin Connections

| OLED / SPI | ESP32 GPIO |
| --- | --- |
| SCK | 18 |
| MISO | 19 |
| MOSI | 23 |
| DC | 16 |
| RESET | 5 |
| CS | 17 |

Installation

1. Download or clone this repository.
2. Open "radhima.ino" in Arduino IDE.
3. Keep "animation.h" in the same sketch folder.
4. Install the required Adafruit libraries.
5. Select your ESP32 board.
6. Connect the OLED using the pin connections above.
7. Upload the sketch.

Repository Files

- "radhima.ino" — Main ESP32 animation playback program.
- "animation.h" — Animation frame data and animation structure.

Credits

Project by Harshal 

YouTube: https://youtube.com/@harshalzgaming

---

Keep Creating • Keep Learning • Keep Innovating
