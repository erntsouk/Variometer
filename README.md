# NX-VARIO

Arduino Nano paragliding vario with baro/IMU fusion. Based on the original NX-VARIO by [XONIX2004](https://www.thingiverse.com/XONIX2004).

![Wiring](docs/wiring.png)

## Demo

[▶ Watch the demo video (MP4)](docs/video/nx_vario_demo.mp4): the main screen and audio while the unit is moved up and down.

## Features

- **Fusion:** BMP180 + MPU6050, using a third-order complementary filter whose states are altitude, climb rate and accelerometer bias. The gain is selectable in the menu (Response). Response is about 50 ms.
- **Orientation:** the gravity vector is tracked with the gyro, and the accelerometer only corrects it when |a| is within 0.05 g of g0. This prevents false climb in turns.
- **Calibration:** 6-face accelerometer calibration (offset and scale per axis), stored in its own EEPROM block.
- **Audio:** Timer2 fast PWM on D3, with volume set by duty cycle.
  - Climb: pitch and beep rate follow the vario.
  - Sink: a continuous tone that drops with the sink rate.
  - Weak-lift buzzer: a continuous tone from the set value (−0.3 to 0.0 m/s, or OFF) up to the climb threshold. Pitch and volume both ramp up toward the climb tone.
- **Average:** 5–30 s, or OFF (live value).
- **Auto take-off and landing:** take-off at 10 m altitude change, or more than 0.5 m/s for 3 s. Audio is muted on the ground.
- **Settings:** stored in EEPROM, with a YES/NO save prompt when leaving the menu.

## Hardware

| Part | Pins |
|---|---|
| Arduino Nano (ATmega328P) | |
| BMP180, MPU6050, LCD1602 I2C | A4 SDA / A5 SCL |
| Passive buzzer | D3 (OC2B) |
| Buttons 1 / 2 / 3 | D4 / D5 / D6, 10K pull-down (pressed = HIGH) |
| LED green / red | D7 / D8 |

## Parts list

| Qty | Part | Notes |
|---|---|---|
| 1 | Arduino Nano V3 (ATmega328P) | Old or new bootloader |
| 1 | BMP180 module (GY-68) | Powered from 3.3 V |
| 1 | MPU6050 module (GY-521) | Powered from 5 V |
| 1 | LCD1602 I2C | Waveshare LCD1602 I2C, or standard 1602 + PCF8574 backpack (see Display) |
| 1 | Passive piezo buzzer | Driven directly from D3 |
| 3 | Tactile push button, 6×6 mm, 4-pin | With printed button caps (`case/`) |
| 3 | Resistor 10 kΩ | Button pull-downs |
| 1 | LED, green | Climb |
| 1 | LED, red | Sink |
| 2 | Resistor 220 Ω | LED series resistors |
| 1 | 9 V battery + clip | Into VIN |
| 1 | Latching power switch | In series with the battery + |
| — | Wire, case screws | |

### Display

The original NX-VARIO uses a standard 1602 LCD with a PCF8574 I2C backpack (0x27). This build uses a **Waveshare LCD1602 I2C** module instead (AiP31068L controller, 0x3E, no backlight control). Pick the firmware that matches your display:

- Waveshare LCD1602 I2C → `nx_vario/`
- Standard 1602 + PCF8574 backpack → `nx_vario_lcd_i2c/`

The case in `case/` is built around the original display.

## Libraries

`BMP180` (iarduino), `Bounce2`, `SBB_CLICK`, plus the display library:
- `nx_vario/` — Waveshare LCD1602 I2C (AiP31068L, 0x3E): `Waveshare_LCD1602`
- `nx_vario_lcd_i2c/` — standard 1602 + PCF8574 backpack (original NX-VARIO display, 0x27): `LiquidCrystal_I2C`

## Build notes

- Flash use is about 28.4 KB of 30 KB on the old bootloader, so there isn't much room left.
- Values marked `CAN BE CHANGED!!!` are the tuning parameters.
- Run the calibration (menu 11) once after assembly. Place the vario still on each face and press button 3.

## Menus

| | |
|---|---|
| <img src="docs/menus/01_sea_pressure.jpg" width="300"> | **1. Sea pres.** QNH in hPa. Altitude is recalculated live. |
| <img src="docs/menus/01_set_altitude.jpg" width="300"> | **1. Set alt.** Enter a known altitude and QNH is calculated from it. Toggle between QNH and altitude on the same page. |
| <img src="docs/menus/02_threshold_up.jpg" width="300"> | **2. Tr.hold UP.** Climb threshold (m/s). Climb beeps start above it. |
| <img src="docs/menus/03_threshold_down.jpg" width="300"> | **3. Tr.hold DN.** Sink threshold (m/s). The sink tone starts below it. |
| <img src="docs/menus/04_light.jpg" width="300"> | **4. Light.** Climb/sink LEDs on/off. |
| <img src="docs/menus/05_button_sound.jpg" width="300"> | **5. But. sound.** Button click on/off. |
| <img src="docs/menus/06_volume.jpg" width="300"> | **6. Volume.** OFF / LOW / MED / HIGH. |
| <img src="docs/menus/06_base_freq.jpg" width="300"> | **6. Base freq.** Base tone, 500–1200 Hz. |
| <img src="docs/menus/06_buzzer.jpg" width="300"> | **6. Buzzer.** Weak-lift buzzer start: −0.3 / −0.2 / −0.1 / 0.0 m/s or OFF. |
| <img src="docs/menus/07_response.jpg" width="300"> | **7. Resp.** Responsivness, from 1-5 ( 1 being the more responsive, 5 being the less |
| <img src="docs/menus/08_average.jpg" width="300"> | **8. Average.** Averaging window for the main-screen vario: 5 / 10 / 15 / 20 / 30 s or OFF. |
| <img src="docs/menus/09_auto_start.jpg" width="300"> | **9. Auto start.** Take-off detection. Audio is muted on the ground until take-off. |
| <img src="docs/menus/10_factory_reset.jpg" width="300"> | **10. Factory reset.** Restores default settings (calibration is kept). |
| <img src="docs/menus/11_calibration.jpg" width="300"> | **11. Cal.** 6-face accelerometer calibration. Dots fill in as each face is captured. |
| <img src="docs/menus/12_info.jpg" width="300"> | **12. Info.** Firmware version, temperature, loop time, free RAM, accelerometer and barometer status. |

## Files

- `nx_vario/` — firmware, Waveshare display.
- `nx_vario_lcd_i2c/` — same firmware, standard I2C 1602 display.
- `tools/mpu_test_v1/` — MPU6050 test sketch.
- `docs/wiring.png` — wiring diagram.
- `docs/menus/`, `docs/video/` — menu photos and demo video.
- `case/` — 3D-printable case (STL).

The commit history contains every version from the original sketch onward.

## Case

`case/` — NX-Vario case v1.2 by XONIX2004 ([thing:3321624](https://www.thingiverse.com/thing:3321624)), CC BY. Parts: top, bottom, battery cap, sensor cap, button caps. Print **without supports**. The battery can be swapped without opening the case.

The case is designed around the **standard 1602 LCD module (80 × 36 mm PCB) with a PCF8574 I2C backpack**, which is the display the original NX-VARIO uses. The window, PCB mounting and internal clearance are made for that module.

The Waveshare LCD1602 I2C used in this build is a different module, with a different PCB size, mounting and connector position. It does not drop into this case as is. Either:
- use the standard 1602 + backpack with `nx_vario_lcd_i2c/` and print the case unchanged, or
- adapt the top part (window and mounts) to the Waveshare module.

## License

- **Firmware, code and documentation:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). No commercial use.
- **Photos and video:** all rights reserved. Do not reuse.
- **Case:** CC BY by XONIX2004 (see `case/LICENSE.txt`).

See [LICENSE.md](LICENSE.md).

## Credits

The original NX-VARIO design, firmware and case are by **XONIX2004**: https://www.thingiverse.com/XONIX2004

Original build write-up: https://www.instructables.com/DIY-Arduino-Variometer-for-Paragliding/
