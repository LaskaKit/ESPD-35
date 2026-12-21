### Version 3.3
- SD card detect connected to IO16 (solder jumper JP2, default closed, 10k pull-up)
- BMI270 INT1 connected to IO1
- BMI270 I2C address jumper (open 0x68 / short 0x69)
- Silkscreen fixes (BMI270 address, display CS/DC, I2S pins, GAIN and charge current labels)
#### Version 3.2
- uSup connectors moved outside by 100 mil
- Switch moved far from connectors
- SHT40 moved.
#### Version 3.1
- Power button replaced with switch
#### Version 3.0
- New µc ESP32-S3-N16R8
- IPS Display
- New side GPIO connector
- added Temperature and Humidity SHT40 sensor
- (optional) added Inertial Measurement Unit BMI270
- (optional) I2S DAC and amplifier MAX98357A
#### Version 2.3
- Auto ON jumper added
#### Version 2.0
- SD card change to VSPI | Změna SD karty na VSPI
- HSPI only for display | HSPI pouze pro displej
- Změna pinu AUTO_OFF na GPIO17
#### Version 1.0
- Initial | Počáteční