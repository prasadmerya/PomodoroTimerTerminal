# Pomodoro Timer for Embedded Linux (Raspberry Pi)

A terminal-based Pomodoro timer written in C for a Raspberry Pi 3 B+. It sounds a buzzer over GPIO when each work or break interval ends.

The [Pomodoro Technique](https://en.wikipedia.org/wiki/Pomodoro_Technique) splits work into focused intervals separated by short breaks. This project runs that cycle from the terminal and gives an audible alert, without needing a desktop environment.

## How it works

The application runs as **two concurrent Linux processes**:

| Process | Responsibility |
| --- | --- |
| Timer | Counts down the work and break intervals and shows progress in the terminal |
| Buzzer monitor | Watches the timer's state and drives the buzzer through a GPIO pin when an interval ends |

Splitting the timer from the hardware control keeps the countdown accurate while the buzzer is switched on and off.

## Hardware

- Raspberry Pi 3 B+ (other Raspberry Pi models with a 40-pin header should also work)
- 5V buzzer
- Jumper wires

### Wiring

| Buzzer pin | Raspberry Pi pin |
| --- | --- |
| + (positive) | GPIO pin set in `gpio.h` |
| − (negative) | GND |

The GPIO pin number is set in `gpio.h`. Change it there if you wire the buzzer to a different pin.

> **Note:** Raspberry Pi GPIO pins output 3.3V and can supply only a small current. If your buzzer is loud or draws more current, drive it through an NPN transistor (for example a 2N2222) with a base resistor instead of connecting it directly.

<!-- Add a photo or diagram of your wiring here, e.g. ![Wiring](docs/wiring.jpg) -->

## Project structure

```
.
├── CMakeLists.txt   # Build configuration
├── pomodoro.c       # Timer and buzzer-monitor processes
├── gpio.h           # GPIO pin configuration and helpers
└── README.md
```

## Prerequisites

- Raspberry Pi OS (or another Linux distribution) on the Raspberry Pi
- GCC
- CMake 3.x
- Make

Install the build tools on Raspberry Pi OS:

```bash
sudo apt update
sudo apt install build-essential cmake
```

## Build

```bash
git clone https://github.com/prasadmerya/PomodoroTimerTerminal.git
cd PomodoroTimerTerminal
cmake -S . -B build
cmake --build build
```

## Run

```bash
./build/POMODOROtimer
```

Accessing GPIO may need root privileges. If you get a permission error, run:

```bash
sudo ./build/POMODOROtimer
```

## Configuration

| Setting | Where to change it |
| --- | --- |
| Buzzer GPIO pin | `gpio.h` |

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
