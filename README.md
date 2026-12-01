# NX-VARIO

Arduino Nano paragliding vario with baro/IMU fusion. Based on the original NX-VARIO by [XONIX2004](https://www.thingiverse.com/XONIX2004).

![Wiring](docs/wiring.png)

## Demo

[▶ Watch the demo video (MP4)](docs/video/nx_vario_demo.mp4): the main screen and audio while the unit is moved up and down.

## Features

- **Fusion:** BMP180 + MPU6050, using a third-order complementary filter whose states are altitude, climb rate and accelerometer bias. The crossover is set in the menu (Response); it drops to 0.6× when not circling (calmer straight or still) and returns to full when circling. Response is about 50 ms. A single bad pressure reading is limited to ±3 m.
- **Orientation:** the gravity vector is tracked with the gyro. The accelerometer only corrects it when |a| is within 0.05 g of g0 **and** the unit is not circling (rotation about up < 0.1 rad/s). This prevents bank-induced tilt errors in turbulent thermals. MPU6050 low-pass at 10 Hz.
- **Calibration:** 6-face accelerometer calibration (offset and scale per axis), stored in its own EEPROM block. Needed once per sensor.
- **Zero tracking:** gyro zero and g0 are measured at power-on as soon as the unit is still (waits up to ~6 s). After ~3 s lying still with flat altitude, they are re-measured automatically if they have drifted, so a bumped start or temperature drift no longer needs a manual Cal.
- **Screen arrows:** climb/sink arrows follow the live vario every loop. They switch on beyond ±0.1 m/s and off inside ±0.05 m/s.
- **Audio:** Timer2 fast PWM on D3, with volume set by duty cycle.
  - Climb: XC Tracer-style tone table. Cycle 600 ms at 0 m/s down to 320 ms at 6 m/s, duty 50 → 75 %, loudness ×1 → ×2 from 3 m/s (capped at HIGH). Pitch = base + 250 Hz per m/s.
  - No nervous beeps: a beep cycle is never cut, the first beep needs two detections in a row, and beeping continues down to 0.05 m/s below the threshold.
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

| Qty | Part |
|---|---|
| 1 | Arduino Nano V3 (ATmega328P) |
| 1 | BMP180 module (GY-68) |
| 1 | MPU6050 module (GY-521) |
| 1 | LCD1602 I2C |
| 1 | Passive piezo buzzer |
| 3 | Tactile push button, 6×6 mm, 4-pin |
| 3 | Resistor 10 kΩ |
| 1 | LED, green |
| 1 | LED, red |
| 2 | Resistor 220 Ω |
| 1 | 9 V battery + clip |
| 1 | Latching power switch |
| — | Wire, case screws |

## Display

The original NX-VARIO uses a standard 1602 LCD with a PCF8574 I2C backpack (0x27). This build uses a **Waveshare LCD1602 I2C** module instead (AiP31068L controller, 0x3E, no backlight control). Pick the firmware that matches your display:

- Waveshare LCD1602 I2C → `nx_vario/`
- Standard 1602 + PCF8574 backpack → `nx_vario_lcd_i2c/` (built-in driver, no LCD library; set `LCD_ADDR` to 0x3F if your backpack uses that address)

The case in `case/` is built around the original display.

## Libraries

`BMP180` (iarduino), `Bounce2`, `SBB_CLICK`, plus the display library:
- `nx_vario/` — Waveshare LCD1602 I2C (AiP31068L, 0x3E): `Waveshare_LCD1602`
- `nx_vario_lcd_i2c/` — standard 1602 + PCF8574 backpack (original NX-VARIO display, 0x27): none, the driver is built in. It sends the same I2C bytes as `LiquidCrystal_I2C` and is ~0.5 KB smaller.

## Build notes

- Flash use on the Nano (30,720 bytes max): `nx_vario/` 30,622 bytes (99%), `nx_vario_lcd_i2c/` 30,262 bytes (98%). There is almost no room left.
- Values marked `CAN BE CHANGED!!!` are the tuning parameters.
- Run the calibration (menu 11) once after assembly. Place the vario still on each face and press button 3. Info (menu 12) shows `Accel OK cal` when a calibration is loaded.

## Changelog

- **v41:** more threshold choices: climb 0.1–0.7 m/s in 0.1 steps (added 0.2 and 0.3), sink −0.3 to −1.3 m/s (added −0.3). If a climb threshold above 0.1 was saved, set it again after the update.
- **v40:** zero tracking (power-on waits for stillness; gyro zero and g0 re-measured after ~3 s still if they drifted); arrows updated every loop with hysteresis, fixing a stale arrow; fixed settings being reset when Average was saved as OFF. `nx_vario_lcd_i2c/` now uses a built-in LCD driver instead of `LiquidCrystal_I2C`.
- **v39:** XC Tracer-style beep table (slower in weak lift, longer and louder in strong lift); no nervous beeps (full beep cycles, 0.05 m/s hysteresis, double check before the first beep); turn-aware tilt correction; calmer filter when not circling.
- **v38:** screen at 5 Hz, MPU6050 10 Hz low-pass, pressure-glitch guard, fixed stuck tone above 3.7 m/s, LED fix.
- Older versions: see the commit history.

## Menus

| | |
|---|---|
| <img src="docs/menus/01_sea_pressure.jpg" width="300"> | **1. Sea pres.** QNH in hPa. Altitude is recalculated live. |
| <img src="docs/menus/01_set_altitude.jpg" width="300"> | **1. Set alt.** Enter a known altitude and QNH is calculated from it. Toggle between QNH and altitude on the same page. |
| <img src="docs/menus/02_threshold_up.jpg" width="300"> | **2. Tr.hold UP.** Climb threshold: 0.1 / 0.2 / 0.3 / 0.4 / 0.5 / 0.6 / 0.7 m/s. Climb beeps start above it. |
| <img src="docs/menus/03_threshold_down.jpg" width="300"> | **3. Tr.hold DN.** Sink threshold: −0.3 / −0.5 / −0.7 / −0.9 / −1.1 / −1.3 m/s. The sink tone starts below it. |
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
- `nx_vario_lcd_i2c/` — same firmware, standard 1602 + PCF8574 display (built-in driver).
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
