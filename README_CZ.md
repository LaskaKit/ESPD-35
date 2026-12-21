![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch.jpg)

# ESPD-3.5" – vývojová deska s ESP32-S3 a 3,5" TFT dotykovým displejem

ESPD-3.5" spojuje modul ESP32-S3 s 3,5" TFT displejem (480 × 320 px, ILI9488) s kapacitním dotykem a širokými pozorovacími úhly. Hodí se jako základ pro dotyková ovládací rozhraní (HMI), meteostanice, měřicí přístroje a další chytrá zařízení. I když je to vývojový kit, je vhodný i do finálního produktu – deska má 4 montážní díry.

Na desce najdeš slot na microSD kartu, tři konektory μŠup (Qwiic, STEMMA QT) pro čidla a moduly, nabíjení Li-Pol akumulátoru, převodník USB-UART, akcelerometr s gyroskopem, čidlo teploty a vlhkosti a digitální audio zesilovač.

**Deska je dostupná na https://www.laskakit.cz/laskakit-espd-35-esp32-3-5-tft-ili9488-touch/**

![ESPD-3.5 strana se součástkami](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-2.jpg)

## Hardwarové revize

Popis platí pro revize **3.2** (aktuálně v prodeji) a **3.3**. Obě mají stejné přiřazení GPIO, takže všechny příklady fungují na obou. Revize 3.3 navíc přináší:

| | V3.2 | V3.3 |
|---|---|---|
| Detekce SD karty | nezapojeno | IO16 (pájecí propojka JP2, ve výchozím stavu spojená, pull-up 10 kΩ) |
| Přerušení BMI270 (INT1) | nezapojeno | IO1 |
| I²C adresa BMI270 | pevně 0x68 | propojka: rozpojeno 0x68 / spojeno 0x69 |

Revize 3.0 a starší jsou popsané ve [Version.md](Version.md), schémata všech revizí jsou ve složce [HW](HW).

## Specifikace

- **Mikrokontrolér:** ESP32-S3-WROOM-1-N16R8 (16 MB Flash, 8 MB PSRAM), Wi-Fi a Bluetooth LE
- **Displej:** 3,5" TFT ILI9488, 480 × 320 px, 65k barev, SPI
- **Dotyk:** kapacitní, řadič FT6236 na I²C (adresa 0x38)
- **Slot pro microSD:** SPI
- **Konektory μŠup:** 2× I²C, 1× SPI
- **Čidla na desce:** BMI270 (akcelerometr + gyroskop), SHT40 (teplota + vlhkost)
- **Audio:** MAX98357A, I²S zesilovač třídy D, mono, konektor na reproduktor 1,25 mm, 2 piny
- **Boční konektor:** 15 pinů – 11 volných GPIO, 3V3, VCC, 2× GND
- **Ovládání:** vypínač ON/OFF, tlačítko RESET
- **USB-UART:** CH9102F s automatickým resetem a nahráváním
- **Napájení:** USB-C 5 V, Li-Pol akumulátor 3,7 V (JST-PH 2.0), pin VCC max. 5,5 V
- **Nabíjení akumulátoru:** TP4054, 0,5 A (výchozí) / 0,8 A
- **Měření napětí akumulátoru:** dělič 1 MΩ + 1,3 MΩ (poměr 1,769) na IO9
- **Rozměry:** 99 × 55 × 11 mm

Na spodní straně desky je místo pro [580mAh Li-Pol akumulátor](https://www.laskakit.cz/geb-lipol-baterie-801454-580mah-3-7v-jst-ph-2-0/), aby nikde nepřekážel.

## GPIO

| Funkce | GPIO |
|---|---|
| Displej SPI – MOSI / MISO / CLK | 11 / 13 / 12 |
| Displej CS / DC | 48 / 47 |
| Podsvícení displeje (PWM) | 45 |
| Reset displeje a dotyku | EN (společný s resetem ESP32-S3) |
| Přerušení dotyku | 10 |
| I²C – SDA / SCL (μŠup, čidla, dotyk) | 42 / 2 |
| SPI – MOSI / MISO / CLK (μŠup SPI, microSD) | 38 / 21 / 14 |
| μŠup SPI CS | 46 |
| microSD CS | 17 |
| Detekce microSD karty (V3.3) | 16 |
| I²S – BCLK / LRCLK / DIN | 41 / 39 / 40 |
| Napětí akumulátoru (ADC) | 9 |
| BMI270 INT1 (V3.3) | 1 |
| Boční konektor | 3, 4, 5, 6, 7, 8, 15, 16, 18, 19, 20 |

U V3.3 je IO16 na bočním konektoru sdílený s detekcí SD karty. Pokud potřebuješ IO16 jako volný pin, přeruš spoj na propojce JP2.

**IO46 (μŠup SPI CS) je strapping pin.** Při nahrávání firmwaru musí být v log. 0. Pokud má modul připojený do μŠup SPI na CS pull-up, při nahrávání ho odpoj.

## I²C adresy

| Obvod | Adresa |
|---|---|
| BMI270 | 0x68 (V3.3: 0x69 se spojenou propojkou) |
| SHT40 | 0x44 |
| Dotyk FT6236 | 0x38 |

Pull-up rezistory I²C (4,7 kΩ) jsou na desce a odpojit nejdou, potřebují je obvody na desce.

## Pájecí propojky

| Propojka | Funkce |
|---|---|
| GAIN | zesílení zesilovače: rozpojeno 9 dB (výchozí), prostřední ploška na GND 12 dB, prostřední ploška na VDD 6 dB |
| CH_CURRENT | nabíjecí proud: 0,5 A (výchozí), 0,8 A po přepájení |
| PWR_LED | LED napájení, ve výchozím stavu spojená – přerušením spoje LED vypneš |
| BMI_ADDR (V3.3) | adresa BMI270: rozpojeno 0x68, spojeno 0x69 |
| JP2 (V3.3) | detekce SD karty na IO16, ve výchozím stavu spojená – přerušením uvolníš IO16 |

## Software

Ukázkové kódy najdeš ve složce [SW](SW), včetně popisu, jak nastavit knihovnu TFT_eSPI ([SW/README_CZ.md](SW/README_CZ.md)). Pro revize 3.x použij konfigurační soubor [Setup303_ILI9488_ESPD-3_5_v3.h](SW/Setup303_ILI9488_ESPD-3_5_v3.h).

Jak uložit obrázky a ikony na microSD kartu a zobrazit je na displeji: [návod](https://www.laskakit.cz/arduino-navody/jak-nahrat-fotku-ikonu-do-esp32-a-zobrazit-na-tft-displeji/).

## Krabička

Krabičku k vytištění na 3D tiskárně najdeš ve složce [3D](3D).

## Fotky

![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-1.jpg)
![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-4.jpg)
![ESPD-3.5](img/LaskaKit-espd-35-esp32-3-5-tft-ili9488-touch-3.jpg)
