# Smart Video Doorbell: ESP32-P4 Hardware

A custom 4-layer PCB for a smart video doorbell, built around an ESP32-P4 module with an ESP32-C6 for Wi-Fi 6 / BLE. The board combines a camera interface, audio input and output, wired Ethernet, local storage, sensor inputs and door-lock outputs. Designed in Altium Designer.

<!-- Add after exporting a render: ![PCB 3D view](images/pcb-3d.png) -->

## Features

- **Video:** 2-lane MIPI CSI camera interface (24-pin FPC), on-board 1.8 V / 2.8 V rails and 24 MHz clock
- **Audio:** ES8311 codec, NS4150B class-D speaker amplifier, on-board microphone
- **Network:** 10/100 Ethernet (IP101GR, RMII) and Wi-Fi 6 / BLE through the ESP32-C6
- **Storage:** 4-bit SDMMC microSD with switched supply and ESD protection
- **Door I/O:** push button with LED drive, PIR, IR, magnetic and micro-switch inputs, two 12 V relay/solenoid outputs
- **Expansion:** SPI display header, I2C header, spare GPIOs, UART programming header

## System Block Diagram

```mermaid
flowchart LR
    CAM["Camera (MIPI CSI)"] --> P4["ESP32-P4 + ESP32-C6"]
    P4 <--> CODEC["ES8311 codec"]
    MIC["Microphone"] --> CODEC
    CODEC --> AMP["NS4150B amp"] --> SPK["Speaker"]
    P4 <--> PHY["IP101GR PHY"] <--> RJ["RJ45"]
    P4 <--> SD["microSD"]
    IN["Button and sensors"] --> P4
    P4 --> OUT["Relay / solenoid"]
    P4 --> LCD["SPI display"]
```

## Power Architecture

| Rail | Source | Supplies |
|---|---|---|
| 12 V | DC jack (reverse-polarity diode, TVS) | Relay / solenoid outputs |
| 5 V | TPS54331 buck | Speaker amplifier, IR sensor, 3.3 V stages |
| 3.3 V | MP1658 buck | ESP32-P4 module, Ethernet, digital I/O |
| 3.3 V (audio) | RT9193 LDO | Codec analog supply |
| 2.8 V / 1.8 V | ME6211 LDOs | Camera |

## PCB Design

- **Stack-up:** SIG / GND / PWR / SIG
- **High-speed routing:** controlled-impedance differential pairs for MIPI CSI and Ethernet
- **Mixed-signal:** separate analog ground with a single-point connection

## GPIO Map

| Function | GPIO |
|---|---|
| Ethernet RMII: TXD0, TXD1, TX_EN | 34, 35, 49 |
| Ethernet RMII: RXD0, RXD1, CRS_DV, REF_CLK | 29, 30, 28, 50 |
| Ethernet: MDC, MDIO, RESET | 31, 52, 51 |
| I2S: DSDIN, LRCK, ASDOUT, SCLK, MCLK | 9, 10, 11, 12, 13 |
| Speaker amplifier enable | 53 |
| Camera/codec I2C: SDA, SCL | 7, 8 |
| Camera reset (use open-drain, 1.8 V net) | 3 |
| microSD: D0 to D3, CLK, CMD | 39 to 42, 43, 44 |
| microSD power switch (active low) | 45 |
| SPI display: DC, SCK, SDA, RES, CS | 6, 20, 21, 22, 23 |
| Doorbell button, button LED | 54, 0 |
| PIR, IR, magnetic sensor, micro switch | 26, 48, 4, 5 |
| Relay / solenoid outputs | 46, 47 |
| External I2C: SDA, SCL | 32, 33 |
| UART0: TX, RX | 37, 38 |

## Programming

Connect a 3.3 V USB-UART adapter to header **J11**:

| J11 pin | Signal | Connect to |
|---|---|---|
| 1 | GPIO35 (BOOT) | GND to enter download mode |
| 2 | ESP_EN | Pulse low to reset |
| 3 | GND | Adapter GND |
| 4 | MCU RXD | Adapter TXD |
| 5 | MCU TXD | Adapter RXD |
| 6 | 3.3 V | Leave open when powered from 12 V |



## Author

Jahid Hasan
