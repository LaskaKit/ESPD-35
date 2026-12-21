![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch.jpg)

# ESPD-3.5" – ESP32-S3 development board with 3.5" TFT touch display

ESPD-3.5" combines an ESP32-S3 module with a 3.5" TFT display (480 × 320 px, ILI9488) with capacitive touch and wide viewing angles. It is a good base for touch interfaces (HMI), weather stations, measuring instruments and other smart devices. Although it is a development kit, it is also suitable for a final product – the board has 4 mounting holes.

On the board you will find a microSD card slot, three μŠup connectors (Qwiic, STEMMA QT) for sensors and modules, Li-Pol battery charging, a USB-UART converter, an accelerometer with gyroscope, a temperature and humidity sensor and a digital audio amplifier.

**You can buy ESPD-3.5" at https://www.laskakit.cz/laskakit-espd-35-esp32-3-5-tft-ili9488-touch/**

![ESPD-3.5 component side](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-2.jpg)

## Hardware revisions

This description applies to revisions **3.2** (currently sold) and **3.3**. Both use the same GPIO assignment, so all examples work on both. Revision 3.3 adds:

| | V3.2 | V3.3 |
|---|---|---|
| SD card detect | not connected | IO16 (solder jumper JP2, default closed, 10 kΩ pull-up) |
| BMI270 interrupt (INT1) | not connected | IO1 |
| BMI270 I²C address | fixed 0x68 | jumper: open 0x68 / short 0x69 |

Revisions 3.0 and older are described in [Version.md](Version.md), schematics of all revisions are in [HW](HW).

## Specification

- **Microcontroller:** ESP32-S3-WROOM-1-N16R8 (16 MB Flash, 8 MB PSRAM), Wi-Fi and Bluetooth LE
- **Display:** 3.5" TFT ILI9488, 480 × 320 px, 65k colors, SPI
- **Touch:** capacitive, FT6236 controller on I²C (address 0x38)
- **microSD slot:** SPI
- **μŠup connectors:** 2× I²C, 1× SPI
- **Sensors on board:** BMI270 (accelerometer + gyroscope), SHT40 (temperature + humidity)
- **Audio:** MAX98357A I²S class D amplifier, mono, speaker connector 1.25 mm 2-pin
- **Side connector:** 15 pins – 11 free GPIO, 3V3, VCC, 2× GND
- **Controls:** ON/OFF switch, RESET button
- **USB-UART:** CH9102F with automatic reset and upload
- **Power:** USB-C 5 V, Li-Pol battery 3.7 V (JST-PH 2.0), VCC pin max. 5.5 V
- **Battery charging:** TP4054, 0.5 A (default) / 0.8 A
- **Battery voltage measurement:** divider 1 MΩ + 1.3 MΩ (ratio 1.769) on IO9
- **Dimensions:** 99 × 55 × 11 mm

There is a place for a [580 mAh Li-Pol battery](https://www.laskakit.cz/geb-lipol-baterie-801454-580mah-3-7v-jst-ph-2-0/) on the back side of the board, so it does not get in the way.

## GPIO

| Function | GPIO |
|---|---|
| Display SPI – MOSI / MISO / CLK | 11 / 13 / 12 |
| Display CS / DC | 48 / 47 |
| Display backlight (PWM) | 45 |
| Display and touch reset | EN (common with ESP32-S3 reset) |
| Touch interrupt | 10 |
| I²C – SDA / SCL (μŠup, sensors, touch) | 42 / 2 |
| SPI – MOSI / MISO / CLK (μŠup SPI, microSD) | 38 / 21 / 14 |
| μŠup SPI CS | 46 |
| microSD CS | 17 |
| microSD card detect (V3.3) | 16 |
| I²S – BCLK / LRCLK / DIN | 41 / 39 / 40 |
| Battery voltage (ADC) | 9 |
| BMI270 INT1 (V3.3) | 1 |
| Side connector | 3, 4, 5, 6, 7, 8, 15, 16, 18, 19, 20 |

On V3.3, IO16 on the side connector is shared with SD card detect. If you need IO16 as a free pin, cut the trace on jumper JP2.

**IO46 (μŠup SPI CS) is a strapping pin.** It has to be LOW while the firmware is being uploaded. If a module connected to the μŠup SPI connector has a pull-up on CS, disconnect it during upload.

## I²C addresses

| Device | Address |
|---|---|
| BMI270 | 0x68 (V3.3: 0x69 with jumper shorted) |
| SHT40 | 0x44 |
| Touch FT6236 | 0x38 |

I²C pull-up resistors (4.7 kΩ) are on the board and cannot be disconnected, because the on-board devices need them.

## Solder jumpers

| Jumper | Function |
|---|---|
| GAIN | amplifier gain: open 9 dB (default), middle pad to GND 12 dB, middle pad to VDD 6 dB |
| CH_CURRENT | charging current: 0.5 A (default), 0.8 A after re-soldering |
| PWR_LED | power LED, default closed – cut the trace to disable the LED |
| BMI_ADDR (V3.3) | BMI270 address: open 0x68, shorted 0x69 |
| JP2 (V3.3) | SD card detect to IO16, default closed – cut to free IO16 |

## Software

We have prepared example codes in the [SW](SW) folder, including a description of how to set up the TFT_eSPI library ([SW/README.md](SW/README.md)). For revision 3.x use the configuration file [Setup303_ILI9488_ESPD-3_5_v3.h](SW/Setup303_ILI9488_ESPD-3_5_v3.h).

How to store images and icons on the microSD card and show them on the display: [guide (in Czech)](https://www.laskakit.cz/arduino-navody/jak-nahrat-fotku-ikonu-do-esp32-a-zobrazit-na-tft-displeji/).

## 3D printed case

A case for a 3D printer is in the [3D](3D) folder.

## Photos

![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-1.jpg)
![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-4.jpg)
![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-3.jpg)
