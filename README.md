# PMSA003 Connector Adapter Board

## Overview

This project  contains the hardware design files for a **PMSA003 connector adapter board**.

The adapter allows the PMSA003 particulate matter sensor to be connected using either:

* **1.27 mm IDC connector (10-pin)**
* **2.54 mm IDC connector (10-pin)**

This makes it easy to prototype, test, and integrate the PMSA003 sensor with development boards and custom hardware without modifying the sensor cable.

## Features

* Supports PMSA003 sensor interface
* Dual connector options:

  * 1.27 mm IDC (10-pin)
  * 2.54 mm IDC (10-pin)
* Simple pass-through PCB
* Easy cable connection and replacement
* Compact PCB design

## Bill of Materials (BOM)

| Designator | Part Number       | Description                    |
| ---------- | ----------------- | ------------------------------ |
| U1         | ZX-IDC2.54-2-5PZZ | 2.54 mm IDC Connector (2x5-pin)  |
| U2         | FH1.27-01-05PZS   | 1.27 mm IDC Connector (2x5-pin)  |
| CN1        | XHB-5A            | 2.54 mm JST-XH 5-pin Connector |

## Pin Mapping

| PMSA003             | Connector |
| ------------------- | --------- |
| VCC                 | VCC       |
| GND                 | GND       |
| TX                  | TX        |
| RX                  | RX        |
| SET/RESET (if used) | SET/RESET |

> Verify the pin orientation before connecting the sensor.

## Files attached

* PCB schematic
* Gerber files
* BOM

## Applications

* PMSA003 air quality sensor evaluation
* Embedded system development
* ESP32/Arduino projects
