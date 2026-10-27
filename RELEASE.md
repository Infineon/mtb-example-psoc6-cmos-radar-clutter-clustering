# Changelog for Code Example for using the clutter localization and clustering feature of XENSIV&trade; BGT60CUTRxx Radar Sensor

## Overview

This code example demonstrates the use of the clutter localization and clustering feature of the XENSIV&trade; BGT60CUTRxx Radar Sensor. It provides a framework for processing radar data to improve detection accuracy in cluttered environments.

## What's included?

- Source code for the clutter localization and clustering example application.
- Dependency to driver for the XENSIV&trade; BGT60CUTRxx Radar Sensor.

## What's Changed?

### 1.1.7

#### Add
- `RD_MAX_RANGE_M`, `RD_MAX_VELOCITY_MPS`, `RD_RX_ANTENNAS_MASK` and their `ULP_` counterparts in `presence_detection_localization.h` and its Japan variant, so the instrumental range, the unambiguous velocity and the active receive antennas are available to the application without recomputing them

#### Change
- Radar configurations regenerated with `ifx_smartar_hal` v2.4.7, which corrects the Doppler velocity grid and the burst repetition times of the range-Doppler and ultra-low-power sequences

#### Fixed
- ADC calibration no longer leaves `SEQ3_DONE` latched in `IR_STAT`; the sensor driver clears it through `IR_CLEAR` once calibration has completed

### 1.1.0 (public release)

#### Add
- JSON protocol module (`protocol.h`) for structured UART output; all startup messages and error prints now use `protocol_print_info` / `protocol_print_error`
- Host command handling: `get_info` command returns firmware version, sensor information, and active zone configuration
- `version.h` included for automatic firmware version extraction
- `protocol_set_app_info`, `protocol_set_sensor_info`, and `protocol_set_zone_config` calls after initialization

#### Change
- Radar configuration header renamed from `indoor_presence_localization.h` to `presence_detection_localization.h`
- Sensor initialized with explicit `power_mode` (`DEEP_SLEEP_MODE`) and `deep_sleep_after_calibration` (`true`) parameters
- `deep_sleep_after_calibration` controls whether the sensor enters power down immediately after ADC calibration
- `clutter_localization_init` now takes `&motion_detection` as its first argument
- `dbscan_eps` field renamed to `dbscan_eps_m` in clustering configuration
- Detection print condition updated: clustering results gated on `motion_detection.seq1_done && clustering.ulp_seq_done_flag`
- Protocol handler called on every loop iteration to process incoming host commands
- Default clutter localization threshold reduced from 20 to 10 for improved sensitivity
- Clutter period reduced from 300 to 150 ticks; deactivation counter reduced from 1000 to 500 ticks

### 1.0.0 (public release)

This is the initial release of the code example for using the clutter localization and clustering feature of the XENSIV&trade; BGT60CUTRxx Radar Sensor provided for ModusToolbox.

#### Add
- xensiv_bgt60cutrxx_board_init: Initializes the board, peripherals, and debug UART.
- variable to enable and disable ULP and RD algorithms separately

### 0.2.1 (internal release)

No functional changes have been made.

In this release, a memory consumption analysis script has been added to help developers understand the memory usage of the application. The README file has also been updated to include details about memory usage and how to use the analysis script.

#### Add
- Added memory consumption analysis script and updated README with memory usage details.

### 0.2.0 (internal release)

#### Fix
- E and H plane mix-up in printing clutter results

#### Change
- Improve clustering playback functionality
- Update documentation for better clarity

#### Remove
- common interface functions to print clutter reset and clutter set commands
- function parameter 'motion_detected' from print_presence

### 0.1.0 (internal release)

This is the initial release of the code example for using the clutter localization and clustering feature of the XENSIV&trade; BGT60CUTRxx Radar Sensor.

#### Add
- Initializes the board, peripherals, and debug UART.
- Configures GPIOs and the SPI interface for radar sensor communication.
- Initializes the radar sensor and sets up the interrupt handler for motion detection events.
- Sets up the clutter localization and clustering configuration.


#### Change

#### Fixed

#### Improved

## Supported software and tools

This version of the XENSIV&trade; BGT60CUTRxx 60GHz radar sensor code example was validated for compatibility with the following software and tools:

| Software and tools                        | Version |
| :---                                      | :----:  |
| ModusToolbox software environment        | 3.4.0   |
| GCC compiler                              | 10.3.1  |

Minimum required ModusToolbox&trade; software environment: v3.4

© Infineon Technologies AG, 2026.
