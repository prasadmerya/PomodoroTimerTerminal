# Pomodoro Timer for Embedded Linux
A terminal-based Pomodoro timer application designed to improve your productivity using the Pomodoro Technique. This project uses a Raspberry Pi 3 B+ and a 5V buzzer.

## Introduction
The Pomodoro Technique is a time management method developed by Francesco Cirillo in the late 1980s.
The technique uses a timer to break down work into intervals, traditionally 25 minutes in length, separated by short breaks.

## Getting Started

### Prerequisites

- Raspberry Pi 3 B+ (or similar model)
- 5V buzzer connected to GPIO17 (physical pin 11) and GND
- Linux OS (Raspberry Pi OS / Raspbian)
- GCC and CMake

### Build and run

1. Clone this repository to your Raspberry Pi.
```bash
git clone https://github.com/prasadmerya/PomodoroTimerTerminal.git
```
2. Navigate to the project directory.
```bash
cd PomodoroTimerTerminal
```
3. Build the project using CMake. The sources (`pomodoro.c`, `gpio.h`) are listed in `CMakeLists.txt`.
```bash
cmake -S . -B ./build
cd build
make
```
4. Run the Pomodoro application.
```bash
./POMODOROtimer
```

If a "Permission denied" error occurs, run the application with `sudo`:

```bash
sudo ./POMODOROtimer
```

## Configuration
GPIO pin configuration: the buzzer uses GPIO17 by default. To use a different pin, change every use of GPIO number 17 in `pomodoro.c`. The GPIO helper functions are in `gpio.h`.

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
