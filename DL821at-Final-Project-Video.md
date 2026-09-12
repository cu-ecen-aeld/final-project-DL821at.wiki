# Overview

This page provides an overview of my (DL821at) contribution to the AESD Final Project "TH Logger" — a desk temperature/humidity logger with a calendar-clock e-paper display on a Raspberry Pi 3B+. This is a solo project, so the video covers the full implementation.

# Video Outline

See <https://drive.google.com/file/d/1E09JeCAGDDx7QvfnyEdvrIpk6z6HOQ7H/view>

The video demonstrates:
* The integrated system: BME280 sensor on I2C, a 2.13" e-paper panel and a raw SPI NAND flash module sharing the SPI bus with separate chip selects
* Live demo: clock, temperature and humidity on the panel refreshed every 30 seconds, with the humidity reading on camera
* The CSV logger program appends one row every 30 seconds to the UBIFS data partition, with current timestamps set over NTP at boot
* Buildroot external tree layout: defconfig, devicetree overlays, application packages and init scripts
* The kernel storage chain: spi-nand driver, MTD, UBI and UBIFS, with the log surviving a reboot on camera

## Challenges

My challenges when implementing this project were:
* Bringing up the SPI NAND under the kernel spi-nand framework: writing the devicetree overlay required reading the base devicetree to understand which spidev node the overlay must disable and replace
* A minimal Buildroot image loads no kernel modules automatically: Wi-Fi, SPI and I2C all failed in the beginning until the module loading script at boot was ready

## Lessons Learned

The most important topics I learned from this project were:
* Devicetree overlays are the bridge between physical wiring and kernel drivers; the base devicetree explains what an overlay has to override
* Keep applications thin and let kernel subsystems do the heavy lifting: IIO for the sensor, spidev for the panel, UBI/UBIFS for flash management