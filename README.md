# Mini Oscilloscope

<p align="center">
  <img src="Mini-Oscilloscope.jpg" width="700">
</p>

<p align="center">
  A Computer-Based Digital Oscilloscope Project Based on STM32F103C8T6
</p>

## Project Overview

Mini Oscilloscope is an ongoing electronics and embedded systems project built around the STM32F103C8T6 microcontroller.

The main goal is to develop a compact digital oscilloscope capable of measuring signal frequency and period, acquiring analog signals, and displaying waveforms on a computer.

The project is being developed as a practical learning and engineering project, covering embedded C programming, signal measurement, UART communication, ADC, DMA, and PC-based visualization.

## Hardware Components

- STM32F103C8T6 (Blue Pill)
- Arduino UNO (Test Signal Generator)
- 16×2 Character LCD
- CP2102 USB-to-UART Converter
- Breadboard and electronic components

## Software and Development Tools

- IAR Embedded Workbench 9.60.3
- STM32CubeMX
- Embedded C / C++
- Python (GUI development)
- STM32 HAL and CMSIS Libraries

## Implemented Features

- Frequency measurement using STM32 timer input capture.
- Period measurement.
- LCD output for frequency and period.
- UART communication between STM32 and PC.
- Signal testing using an Arduino UNO.

## Measurement Test Results

The frequency measurement system has been tested with several input frequencies.

| Input Frequency | Status |
|---|---|
| 100 Hz | Tested |
| 500 Hz | Tested |
| 1 kHz | Tested |
| 5 kHz | Tested |
| 10 kHz | Tested |
| 50 kHz | Tested |

The measured results showed an error of approximately 0.5% or less during the reported tests.

## Project Architecture

The project consists of three main development sections:

1. **Signal Generation:** Arduino UNO generates test signals.
2. **Embedded Measurement:** STM32F103C8T6 measures signal frequency and period.
3. **PC Visualization:** A Python-based application is planned to receive and display waveform data.

## Development Roadmap

- [x] STM32 microcontroller setup
- [x] Timer input capture configuration
- [x] Frequency measurement
- [x] Period measurement
- [x] LCD display
- [x] UART communication test
- [x] Arduino signal generator
- [ ] ADC signal acquisition
- [ ] DMA-based sampling
- [ ] Python GUI development
- [ ] Real-time waveform visualization
- [ ] Custom PCB design

## Python GUI – Under Development

The Python-based graphical user interface is currently under development.

Planned features include:

- Serial communication with the STM32 microcontroller.
- Receiving ADC samples through UART.
- Real-time waveform visualization.

The Python source code will be published in a future update after development and testing are complete.

## Author

**Parsa Zarean**

Electronics Student at Abuzar Technical High School | PCB Design | STM32 | Altium Designer

GitHub: [@parsaza-46](https://github.com/parsaza-46)

---

*This project is actively under development. New features and improvements will be added progressively.*
