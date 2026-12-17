<p align="center">
  <img src="Mini-Oscilloscope.jpg" width="700">
</p>
# Mini Oscilloscope (STM32F103C8T6)

An in-progress digital measurement project based on the STM32F103C8T6. The current firmware measures the frequency and period of an input signal using timer input capture and displays the results on a 16x2 character LCD. An Arduino UNO sketch is included to generate test signals.

## Repository contents

- `STM32_Firmware/` — STM32CubeMX configuration, IAR project, application source, LCD driver, STM32 HAL and CMSIS files.
- `Arduino_Signal_Generator/` — Arduino UNO test-signal generator sketch.

## Current status

- STM32 timer input-capture frequency measurement: implemented and tested on the author's hardware.
- Signal period measurement: implemented and tested on the author's hardware.
- 16x2 LCD output: implemented and tested on the author's hardware.
- Arduino UNO test-signal generator: source included.
- ADC/DMA waveform acquisition: under development; not presented as a completed feature in this release.
- Python GUI: under development; Python source is not included in this repository yet.

## Development environment

- MCU: STM32F103C8T6 (Blue Pill)
- IDE: IAR Embedded Workbench
- Configuration: STM32CubeMX
- Firmware language: C
- Test signal generator: Arduino UNO sketch (C/C++ via Arduino framework)

Open the IAR workspace at `STM32_Firmware/EWARM/Project.eww` or the project file `STM32_Firmware/EWARM/Oscop F103.ewp`. The project file's LCD source references have been adjusted to use the LCD driver included in this repository. A successful clean build on another computer has not yet been independently verified.

## Safety and usage

Use low-voltage, current-limited test signals within the STM32 input pin limits. Do not connect mains voltage or signals outside the MCU ratings directly to the board.

## Third-party components and licenses

The STM32 HAL and CMSIS files are third-party components from STMicroelectronics/Arm. Their original license and notice files are retained alongside the corresponding libraries. Check those notices before redistribution. The project-specific source code does not change the licenses of bundled third-party components.

## Project status

This repository documents an ongoing educational engineering project. Features are added as they are implemented and tested.
