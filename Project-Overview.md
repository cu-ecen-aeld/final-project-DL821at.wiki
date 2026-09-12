# Overview

This project builds a desk TH (temperature and humidity) logger using a Raspberry Pi 3B+. The TH readings are shown on a 2.13 inch e-paper panel, along with the date, weekday and time.
A BME280 sensor samples temperature and humidity every 30 seconds, and each sample is appended to a CSV file stored on an SPI NAND flash.
The NAND chip (Winbond W25N01GV, 1Gbit) is managed by the kernel MTD subsystem with a UBIFS filesystem.
All log writes go to the UBIFS data partition on the NAND, so nothing is written to the root filesystem during normal operation.

Motivation: an e-paper display keeps its image with no power.
The choice of Raw NAND is intentional. With raw NAND and UBIFS, the Linux kernel itself must handle bad blocks and wear leveling, so I can see and work hands-on with these mechanisms directly. On an SD card, a controller inside the card does all of this and I don't get to control it. 

Block diagram:

```mermaid
flowchart LR
  BME280[BME280 temp and humidity sensor] -- I2C1 --> RPI[Raspberry Pi 3B+]
  RPI -- SPI0 CE0 --> EPD[Waveshare 2.13 inch e-paper display]
  RPI -- SPI0 CE1 --> NAND[W25N01GV SPI NAND 1Gbit]
  SD[SD card: boot plus rootfs] --- RPI
```

# Target Build System

Buildroot.

# Hardware Platform

Raspberry Pi 3B+, which is on the supported hardware list. I will source all hardware myself. No boards borrowed from the department.

Peripherals:
- Waveshare 2.13 inch e-paper HAT (SPI)
- Winbond W25N01GV SPI NAND flash breakout board
- BME280 temperature and humidity sensor module (I2C)

# Open Source Projects Used

- Waveshare e-paper example code, used as a reference for the display driver: https://github.com/waveshareteam/e-Paper
- Waveshare 2.13inch e-Paper HAT wiki, used for wiring and panel documentation: https://www.waveshare.com/wiki/2.13inch_e-Paper_HAT_Manual
- Solomon Systech SSD1680 datasheet, used for the controller command set and refresh behavior
- 5x7 font glyph table from the classic public 5x7 LCD font (as distributed in Adafruit-GFX-Library glcdfont.c)

Other than the above, only standard Buildroot packages are used.

# Previously Discussed Content

I plan to reuse the Buildroot workflow from previous assignments: build scripts, defconfig handling and the rootfs overlay.
I do not plan to reuse aesdsocket or aesdchar.

# New Content

Discussed in class but not covered in previous assignments:
- Read-only root filesystem with a separate writable data partition. Future work: the writable UBIFS data partition is in place, but I left the rootfs writable so the SSH host keys persist across reboots. On a read-only rootfs the keys would sit in tmpfs and be regenerated on every boot.
- Device tree changes to enable peripherals (SPI chip selects, I2C)

Not yet discussed in class:
- SPI NAND flash support through the kernel MTD subsystem and UBIFS
- The IIO subsystem for reading the BME280 sensor
- A userspace SPI (spidev) application driving the e-paper panel, including partial refresh handling

# Shared Material

N/A

# Source Code Organization

The Buildroot configuration is hosted in this repository.
The display and logging application code is hosted in this same repository and built as a Buildroot external package.
No additional repositories are needed for project content.

# Schedule Page

See the [Schedule](https://github.com/cu-ecen-aeld/final-project-DL821at/wiki/Schedule) page.

Wiring tables and photo: see the [Hardware Wiring](https://github.com/cu-ecen-aeld/final-project-DL821at/wiki/Hardware%E2%80%90Wiring) page.

Project board, grouped by sprint: https://github.com/users/DL821at/projects/1/views/1?groupedBy%5BcolumnId%5D=382616186

# Student Video Demos

* [DL821at Final Project Video](DL821at-Final-Project-Video)