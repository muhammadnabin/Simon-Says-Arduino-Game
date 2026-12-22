<div align="center">

# 🎮 Simon Says — Arduino Game

### Built by Nabin

A handheld Arduino Nano memory game with four colour buttons, matching LEDs, buzzer tones, three lives, and a rechargeable 18650 power system.

[![Platform](https://img.shields.io/badge/platform-Arduino%20Nano-00979D?style=flat-square)](https://www.arduino.cc/)
[![Language](https://img.shields.io/badge/language-Arduino%20C%2B%2B-00599C?style=flat-square)](./arduino_code/)
[![License: Custom Attribution](https://img.shields.io/badge/license-Custom%20Attribution-green?style=flat-square)](./LICENSE)
[![Release](https://img.shields.io/badge/release-Mark%201.0.0-brightgreen?style=flat-square)](./CHANGELOG.md)

<img src="./docs/Front_Side.jpg" alt="Simon Says Arduino game — front side" width="520">

**Four buttons. Four colours. One growing sequence. How long can you remember?**

</div>

---

## 📖 Overview

This project is a DIY recreation of the classic **Simon Says** memory game. The Arduino Nano plays a random sequence of lights and tones; the player repeats it with the four colour buttons. Every successful round adds one more step and makes the playback faster.

The build started on a breadboard and was later soldered onto a perforated/Vero board as a portable handheld unit. It was Muhammad Nabin's first Arduino game project.

## ✨ Features

- Four colour-coded push buttons — red, yellow, green, and blue
- Four matching game LEDs with individual buzzer tones
- Random sequence stored in a small custom linked-list implementation
- Sequence grows by one step after every correct round
- Playback speed increases as the score rises
- Three lives shown by three red LEDs
- Correct-answer, wrong-answer, start, and game-over light/sound feedback
- Score and game messages printed to the Arduino Serial Monitor at **9600 baud**
- Portable rechargeable build using an 18650 cell, TP4056 charging module, and MT3608 boost converter
- Build photos and an early circuit diagram included in [`docs/`](./docs/)

## 🕹️ How to Play

1. Power on the device. The game LEDs and life LEDs flash while the buzzer sounds.
2. Press any of the four colour buttons to start.
3. Watch the LED sequence and listen to the tones.
4. Repeat the sequence using the colour buttons.
5. A correct sequence scores one point, adds another random step, and increases the speed.
6. A wrong press costs one life and turns off one red life LED.
7. The game ends when all three lives are lost. The final score is printed to Serial Monitor, and the game returns to the start state.

## 🔌 Pin Map

The pin assignments below come directly from [`arduino_code/simon_says.ino`](./arduino_code/simon_says.ino).

| Game channel | LED pin | Button pin | Buzzer tone |
|---:|---:|---:|---:|
| 1 | D5 | D6 | 329 Hz |
| 2 | D4 | D7 | 440 Hz |
| 3 | D3 | D8 | 587 Hz |
| 4 | D2 | D9 | 784 Hz |

| Function | Arduino pin |
|---|---:|
| Life LED 1 | D10 |
| Life LED 2 | D11 |
| Life LED 3 | D12 |
| Buzzer | D13 |
| Random seed input | A0 (`analogRead(0)`) |

> The sketch defines the four channels by index rather than by colour name, so keep each button wired to the LED channel it is meant to represent.

## 🧩 Components

| Component | Purpose | Quantity |
|---|---|---:|
| Arduino Nano | Main controller | 1 |
| Colour LEDs — red, yellow, green, blue | Game sequence indicators | 4 |
| Red LEDs | Three-life indicator | 3 |
| Colour push buttons | Player input | 4 |
| Buzzer | Tone and feedback sounds | 1 |
| 330 Ω resistors | LED current limiting | As required |
| 470 Ω resistor | Buzzer current limiting | As required |
| 10 kΩ resistors | Button pull-downs | As required |
| 18650 Li-ion cell, 3.7 V | Portable power source | 1 |
| TP4056 module | Battery charging | 1 |
| MT3608 boost converter | Steps battery voltage up to 5 V | 1 |
| Perforated/Vero board | Permanent assembly | 1 |
| Wire, solder, and hot glue | Connections and insulation | As required |

## 🔋 Power System

The documented handheld build uses:

- **18650 Li-ion cell** — 3.7 V rechargeable power source
- **TP4056 module** — charging circuit; the module visible in the build photo uses a USB-C connector
- **MT3608 boost converter** — raises the battery voltage to the 5 V level used by the build

> ⚠️ **Battery safety:** Use a protected, undamaged 18650 cell and a correctly wired charging module. Check polarity and the MT3608 output voltage with a multimeter before connecting it to the Arduino. Never charge a damaged or swollen Li-ion cell.

## 💻 Uploading the Sketch

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Download or clone this repository.
3. Keep all four files in [`arduino_code/`](./arduino_code/) together:
   - `simon_says.ino`
   - `PeripheralsControl.ino`
   - `LinkedList.h`
   - `LinkedList.c`
4. Open `simon_says.ino` in Arduino IDE. If the IDE asks to place the sketch in a folder named `simon_says`, allow it and make sure the other three files are copied into that same sketch folder.
5. Select the Arduino Nano board and the correct serial port for your board.
6. Upload the sketch.
7. Optional: open Serial Monitor at **9600 baud** to see prompts, remaining lives, and score messages.

No external Arduino libraries are required by the sketch.

## 🗂️ Repository Structure

```text
Simon-Says-Arduino-Game/
├── arduino_code/
│   ├── simon_says.ino          # Main game logic
│   ├── PeripheralsControl.ino  # LED, button, and buzzer helpers
│   ├── LinkedList.h            # Sequence list declarations
│   └── LinkedList.c            # Sequence list implementation
├── docs/
│   ├── Back_Side.jpg           # Battery and power-module side
│   ├── BreadBoard.jpg          # Breadboard prototype
│   ├── Circuit_Diagram.png     # Early circuit diagram
│   ├── Front_Side.jpg          # Finished front side
│   └── VeroBoard.jpg           # Soldered board assembly
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## 🛠️ Build Gallery

### Breadboard prototype

![Breadboard prototype](./docs/BreadBoard.jpg)

### Early circuit diagram

![Early circuit diagram](./docs/Circuit_Diagram.png)

> This diagram is kept as part of the project's build history. It shows an earlier prototype layout and does not exactly match the final sketch, so use the **Pin Map** above when wiring the current code.

### Soldered board assembly

![Vero board assembly](./docs/VeroBoard.jpg)

### Finished front side

![Finished front side](./docs/Front_Side.jpg)

### Battery and power side

![Battery and power side](./docs/Back_Side.jpg)

## 📝 Project Notes

- This was Muhammad Nabin's first Arduino game project, built with limited components and basic tools.
- The current sketch implements four game buttons. It does not implement a separate music button.
- The sequence is stored in a dynamically allocated linked list, allowing it to keep growing during a game.
- The repository organization in Mark 1.0.0 does not claim a new hardware test; it documents the existing build and code accurately.

## 📜 Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the Mark 1.0.0 release notes and project history.

## ⚖️ License

This project is released under the custom [Built by Nabin Attribution Licence](./LICENSE).

Copyright © 2025–2026 Muhammad Nabin. You may use, copy, modify, and distribute the project, including commercially, but you must retain clear visible credit — **Built by Nabin**, original author **Muhammad Nabin** — and you must not claim the original work as your own or remove/obscure the credit and licence notices. Earlier copies lawfully obtained under the previous MIT License retain their MIT rights; the custom licence applies to this and future versions/distributions from this repository.

---

<div align="center">

### Built by Nabin

**Muhammad Nabin** · Electronics & Embedded Systems Enthusiast

[GitHub @muhammadnabin](https://github.com/muhammadnabin) · [muhammadnabin.dev@gmail.com](mailto:muhammadnabin.dev@gmail.com)

</div>
