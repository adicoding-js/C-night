# C-Night

![PCB RENDER](image-1.png)
![Schematic](<Screenshot 2026-10-28 161236.png>)

C-night is a handheld tactical type gadget built with an ESP32-S3. It has a live camera feed, a thermal sensor, a laser pointer, and IR night vision all in one gadget.

## What it does

- Live camera feed 
- Thermal sensor reads object temperature, shown as a HUD overlay
- Laser 
- IR LED for night vision
- HUD color cycle button (red / green / white)
- Shutter button (currently just beeps, no photo save yet)

# What does the firmware does:
- The live camera feed from the OV3660 sensor is rendered directly to an ILI9341 display, then a non-contact thermal output from the MLX90614 overlaid on screen, a laser pointer and IR LED array is also added for night vision which can be on or off, and a HUD color cycle for the on-screen crosshair and text. Button inputs handle all four toggles plus a shutter trigger, which currently only sounds a buzzer since photo/video saving isn’t implemented yet (it would be implemented in v2 of this build with more features!).

## Hardware parts

- ESP32-S3-DevKitC-1
- OV3660 camera module
- MLX90614 thermal sensor
- ILI9341 TFT display
- Laser diode + IR LEDs
- 4x push buttons, buzzer


## BOM

| Part | Specs | Source | Price (US$) | Qty | Link |
|---|---|---|---:|---:|---|
| ESP32-S3-DevKitC-1 | N16R8, 16 MB flash + 8 MB PSRAM | Compoden | 12.65 | 1 | [Espressif ESP32-S3-DevKitC-1 N16R8](https://compoden.com/products/esp32-s3-devkitc-1-n16r8-development-board) |
| OV3660 camera module | 3 MP, 120° lens, 24-pin 0.5 mm FPC, 75 mm cable | Probots | 10.81 | 1 | [OV3660 3 MP camera module](https://probots.co.in/ov3660-3mp-camera-module-120-degree-24pin-75mm-esp32.html) |
| MLX90614 module | GY-906, non-contact IR thermometer, I²C | FlyRobo | 8.09 | 1 | [FlyRobo GY-906 MLX90614](https://www.flyrobo.in/gy-906-mlx90614-infrared-contactless-temperature-sensor) |
| ILI9341 TFT | 2.8 in, SPI, 240×320, resistive touch | Robogears | 7.34 | 1 | [Robogears 2.8 in SPI touch screen](https://www.robogears.in/shop/controllers-systems-56/280750-2-8-spi-touch-screen-module-240x320-2796) |
| Laser diode module | 650 nm, 5 mW, 5 V, dot | Robu | 0.19 | 1 | [Robu 650 nm laser module](https://robu.in/product/650nm-6mm-5v-dc-5mw-mini-laser-dot-diode-module/) |
| IR emitter LEDs | 5 mm, 940 nm transmitter | SRK Electronics | 0.065 each | 6 | [SRK 5 mm IR transmitter LED](https://srkelectronics.in/product/5mm-ir-led-infrared-transmitter/) |
| AO3400 MOSFET | N-channel, SOT-23, 30 V | Robu | 0.03 | 1 | [Robu AO3400-HXY](https://robu.in/product/ao3400-hxy-mosfet-30v-5-8a-30m%CF%8910v5-8a-1-4w-700mv-1-n-channel-sot-23-mosfets-rohs/) |
| S8050 transistor | NPN, TO-92, 25 V / 500 mA | Robu | 0.02 each | 2 | [Robu S8050 TO-92](https://robu.in/product/s8050-slkorslkormicro-elec-25v-625mw-8550a1v-500ma-npn-to-92-3-bipolar-bjt-rohs/) |
| Buzzer | 5 V active, PCB mount | Probots | 0.22 | 1 | [Probots 5 V active buzzer](https://probots.co.in/buzzer-pcb-mountable.html) |
| Tactile buttons | 12×12×8 mm, 4-pin momentary, through-hole | Robocraze | 0.15 per pack of 5 | 1 pack (use 4) | [Robocraze tactile button pack](https://robocraze.com/products/tactile-12x12x8mm-4-pin-push-button-switch-pack-of-5) |
| Slide switch | SPDT, PCB mounted (PCB reference SW1) | N/A  | — | 1 | This is excluded as i coudln't find a decent priced seprate switch |
| Resistors | Assorted 1/4 W metal-film kit | Robu | 1.40 per kit | 1 kit | [Robu 100-piece resistor assortment](https://robu.in/product/100pcs-1-4w-metal-film-resistors-assortment-for-diy-electronic-projects-and-experiments/) |
| Capacitors | 30-value ceramic kit + 12-value electrolytic kit | Robu | 3.33 for both kits | 1 each | [Ceramic kit](https://robu.in/product/ceramic-capacitor-assorted-kit-30-kinds-from-2pf-0-1uf/) · [Electrolytic kit](https://robu.in/product/aluminum-electrolytic-12-kinds-0-22%CE%BCf-470%CE%BCf-capacitor-assorted-kit/) |
| **Total** | **Priced items above** |  | **44.69** |  | **This excluedes shipping,TP4056 charger,regulator,battery slide switch, camera connector/breakout as i couldn't find those as loose items selling seprately (i have tp4056)** |
