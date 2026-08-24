RPi to Breadboard for 3V3/GND/SPI Fan-out
| RPi pin | Jumper to breadboard |
|---|---|
| pin 1 (3V3) | **3V3 rail** (power rail) |
| pin 9 (GND) | **GND rail** |
| pin 19 (MOSI / GPIO10) | any terminal row, call it the **MOSI row**|
| pin 23 (SCLK / GPIO11) | another row, call it the **SCLK row** |


All Signal Routing
| Signal | RPi pin | Breadboard | NAND | e-paper | BME280 |
|---|---|---|---|---|---|
| 3V3 supply | pin 1 (jumper to board) | **3V3 rail** | 3.3V | VCC | VCC (red) |
| Ground | pin 9 (jumper to board) | **GND rail** | GND | GND | GND (black) |
| SPI MOSI | pin 19 (jumper to board) | **MOSI row** | DI (data in) | DIN | — |
| SPI SCLK | pin 23 (jumper to board) | **SCLK row** | CLK | CLK | — |
| SPI CE1 = NAND chip select | **pin 26, direct** (GPIO7) | — | CS | — | — |
| SPI MISO (NAND only — e-paper is write-only) | **pin 21, direct** (GPIO9) | — | DO (data out) | — | — |
| /WP, /HOLD | — | — | not wired — the board has 10k pull-ups (the "103" resistors) | — | — |
| SPI CE0 = e-paper chip select | **pin 24, direct** (GPIO8) | — | — | CS | — |
| Data/Command select | **pin 22, direct** (GPIO25) | — | — | DC | — |
| Panel reset | **pin 11, direct** (GPIO17) | — | — | RST | — |
| Busy status | **pin 18, direct** (GPIO24) | — | — | BUSY | — |
| I2C1 SDA | **pin 3, direct** (GPIO2) | — | — | — | SDA/MOSI (blue) |
| I2C1 SCL | **pin 5, direct** (GPIO3) | — | — | — | SCL/SCK (yellow) |
| I2C address select → 0x76 | — | GND rail | — | — | ADDR/MISO (orange) |
| CSB tied high → I2C mode | — | 3V3 rail | — | — | CS (green) |



<img width="2646" alt="image" src="https://github.com/user-attachments/assets/4d9b29f7-8c97-4ede-ae22-bb40dd1034e6" />

