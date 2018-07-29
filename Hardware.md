# Adafruit Feather M4

## Pin list

| ATSAMD51 pin | Arduino pin | Usage |
| ------------ | ----------- | ----- |
| PA00 | - | 32kHz xtal |
| PA01 | - | 32kHz xtal |
| PA02 | A0 / DAC0 | Backlight alt1 |
| PA03 | AREF  | +3V3 |
| PA04 | A4 | JoyX |
| PA05 | A1 / DAC1 | JoyY |
| PA06 | A5 |  Display D/C |
| PA07 | - | +3V3 |
| PA08 | - | QSPI_DATA[0] |
| PA09 | - | QSPI_DATA[1] |
| PA10 | - | QSPI_DATA[2] |
| PA11 | - | QSPI_DATA[3] |
| PA12 | SDA / PCCDEN1 (20) | Display CS |
| PA13 | SCL / PCCDEN2 (21) | Display RD |
| PA14 | D4 / PCCLK | Display WR |
| PA15 | - | NC |
| PA16 | D5 / PCCD0 | Display D0 |
| PA17 | SCK / PCCD1 (24) | Display D1 |
| PA18 | D6 / PCCD2 | Display D2 |
| PA19 | D9 /PCCD3 | Display D3 |
| PA20 | D10 / PCCD4 | Display D4 |
| PA21 | D11 / PCCD5 | Display D5 |
| PA22 | D12 / PCCD6 / CAN0_TX | Display D6 |
| PA23 | D13 / PCCD7 / CAN0_RX | RED LED / Display D7 |
| PA24 | D- | USB D- |
| PA25 | D+ | USB D+ |
| PA27 | - | NC |
| PA30 | - | SWCLK |
| PA31 | - | SWDIO |
| PB00 | - | NC |
| PB01 | - | V_DIV |
| PB02 | - | NC |
| PB03 | D8 | Neopixel |
| PB04 | - | NC |
| PB05 | - | NC |
| PB06 | - | NC |
| PB07 | - | NC |
| PB08 | A2 | Display RST |
| PB09 | A3 | Backlight PWM (alt2) |
| PB10 | - | QSPI_SCK |
| PB11 | - | QSPI_CS |
| PB12 | (CAN1_TX) | NC |
| PB13 | (CAN1_RX) | NC |
| PB14 | (CAN1_TX) | NC |
| PB15 | (CAN1_RX) | NC |
| PB16 | TX / D1 | Button A |
| PB17 | RX / D0 | Button B |
| PB22 | MISO (22) | Button X |
| PB23 | MOSI (23) | Button Y |
| PB15 | NC | NC |
| PB15 | NC | NC |

# Display

The display is a 2.8" TFT LCD with touchscreen (two variants exists, resistive and capacitive).

## Pin list

| Display pin | Usage | Connect to Arduino pin |
| ----------- | ----- | ---------------------- |
| Card detect | SD card detect | - |
| Card CS | SD card cap select | - |
| IM0 | Interface configuration pin 0 | - |
| IM1 | Interface configuration pin 1 | - |
| IM2 | Interface configuration pin 2 | - |
| IM3 | Interface configuration pin 3 | - |
| X- (SCL) | | |
| Y- (SDA) | | |
| X+ (IRQ) | | |
| Y+ (GND) | | |
| Lite | Backlight PWM | - |
| RST | Reset | - |
| D/C | SPI data/command | - |
| CS | SPI chip select | - |
| MOSI | SPI MOSI | - |
| MISO | SPI MISO | - |
| CLK | SPI clock | - |
| Vout 3.3V | 3.3V regulator output | - |
| Vin 3-5V | Power input | - |
| GND | GND | - |
| D7 | Data 7 | Display D7 |
| D6 | Data 6 | Display D6 |
| D5 | Data 5 | Display D5 |
| D4 | Data 4 | Display D4 |
| D3 | Data 3 | Display D3 |
| D2 | Data 2 | Display D2 |
| D1 | Data 1 | Display D1 |
| D0 | Data 0 | Display D0 |
| Y- | Resistive touch | - |
| X- | Resistive touch | - |
| Y+ | Resistive touch | - |
| X+ | Resistive touch | - |
| Backlite | Backlight PWM | (GPIO) / NC |
| RST | Reset | Display RST |
| RD | Read strobe | Display RD |
| WR | Write strobe | Display WR |
| C/D | Command/data | Display C/D |
| CS | Chip select | Display CS |
| Vin 3-5V | Power input | +3V3 |
| GND | GND | GND |
