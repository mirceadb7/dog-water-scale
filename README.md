# Dog Water Scale

Smart water bowl for my dog. A 3D-printed enclosure hides an M5Stack load cell under the bowl. ESPHome sends the water weight to Home Assistant and lights an LED on the enclosure: blue when there is water, red when the bowl is empty.

- Water weight in grams, updated every second
- `Bowl Empty` sensor for Home Assistant notifications
- Red / blue LED on the enclosure, no app needed
- One-tap **Tare** from Home Assistant
- Survives power cuts: the empty-bowl reference is stored in the ESP32's flash, not in the scale unit

**3D model, print profiles and assembly guide:** [MakerWorld](https://makerworld.com/en/models/3804481-smart-dog-cat-water-bowl-scale-ha-parametric). The model is parametric: click **Customize** there to fit your own bowl.

## Hardware

| Qty | Part | Notes |
|---|---|---|
| 1 | [M5Stack AtomS3 Lite](https://docs.m5stack.com/en/core/AtomS3-Lite) (SKU C124) | ESP32-S3FN8 controller |
| 1 | [M5Stack Unit Mini Scales](https://docs.m5stack.com/en/unit/Unit_Mini_Scales) (SKU U177) | 5 kg load cell + HX711 + STM32F030, I2C `0x26`. Comes with a 20 cm Grove cable and 4 × M3 nuts |
| 1 | RGB LED module, common cathode, pins `GND / R / G / B` | I used a [CJMCU module from Optimus Digital](https://www.optimusdigital.ro/ro/optoelectronice-altele/4430-modul-led-rgb-cjmcu.html); any common-cathode RGB module works. Only R and B are used |
| 3 | Dupont jumper wires, male–female | LED module → AtomS3 Lite bottom header. No soldering |
| 1 | USB-C cable + 5 V USB power supply | |
| 2 | Small zip ties | Hold the USB cable in place |
| 1 | Water bowl with a rim | Rim 100–204 mm. Use **Customize** on MakerWorld to size the enclosure to your bowl |

**Unit Mini Scales only.** The 20 kg Unit Scales (U108) answers on the same I2C address but uses a different register map, so this config won't work with it.

**LED resistors.** If your RGB module has no current-limiting resistors on its PCB, add them in series: about 180 Ω on R and 100 Ω on B (3.3 V GPIO).

**Max load.** 5 kg for plate + bowl + water.

## Wiring

| From | To AtomS3 Lite |
|---|---|
| Unit Mini Scales (Grove cable) | Grove port: G2 = SDA, G1 = SCL |
| LED `GND` | `GND` |
| LED `R` | `G8` |
| LED `B` | `G7` |
| LED `G` | not connected |

The AtomS3 Lite is powered over USB-C. The scale unit gets 5 V through the Grove cable.

## LED

| LED | Meaning |
|---|---|
| Blue | Water in the bowl |
| Red | Bowl empty (below threshold), or bowl lifted off the scale |
| Off | Not calibrated yet, or no reading yet after boot |

The bowl counts as **empty** below *Empty Threshold* (default 30 g, adjustable 10–500 g from Home Assistant). It switches back to **water** only above threshold + 30 g, so the LED doesn't flicker around the limit.

## Installation

1. Copy `dog-water-scale.yaml` into your ESPHome config folder. Want it named after your dog? Change `name` and `friendly_name`; the entity IDs follow the friendly name.
2. Add the keys from `secrets.yaml.example` to your `secrets.yaml`. Generate the API key with `openssl rand -base64 32`.
3. Flash the first time over USB-C. If the AtomS3 Lite isn't detected, hold its reset button for about 2 s until the green LED lights up, then release it: it is now in download mode. Later updates go over Wi-Fi.
4. Add the device in Home Assistant: Settings → Devices & services → ESPHome.

If Wi-Fi fails, the device opens its own access point, `Dog-Water-Scale-Fallback`, with a captive portal.

Use a current ESPHome; the config is validated and compiled with ESPHome 2026.11.3. If an older version rejects `channel_colors`, replace it with `rgb_order: GRB`. ESPHome also warns that an OTA password costs flash and recommends OTA encryption: the warning is harmless.

## First use

1. Put the **empty** bowl on the plate.
2. Wait a few seconds, then press **Tare** in Home Assistant. The LED turns red, and **Device Status** switches to `OK` within 10 seconds.
3. Fill the bowl. The LED turns blue and **Water Weight** shows the water in grams.

You only do this once; the reference survives reboots and power cuts. After pressing **Tare**, leave the device powered for at least 10 seconds: the reference is written to flash every 10 s. Press **Tare** again only if you change the bowl. The AtomS3 Lite's own button does the same thing, but it's inside the enclosure.

## Home Assistant entities

Entity IDs assume the default `friendly_name: "Dog Water Scale"`.

| Entity | What it is |
|---|---|
| `sensor.dog_water_scale_water_weight` | Water in the bowl, in whole grams: median of 5 readings, updated every second |
| `binary_sensor.dog_water_scale_bowl_empty` | `on` when the bowl is empty (device class `problem`) |
| `number.dog_water_scale_empty_threshold` | Empty threshold: 10–500 g, default 30 g, kept across reboots |
| `button.dog_water_scale_tare` | Saves the current reading as the empty bowl |
| `sensor.dog_water_scale_device_status` | `OK` or an error, see below (diagnostic) |
| `sensor.dog_water_scale_wifi_signal` | Wi-Fi signal (diagnostic) |
| `light.dog_water_scale_status_led` | The AtomS3 Lite's built-in RGB LED; not used by the logic |
| `button.dog_water_scale_restart` | Restarts the device |

### Device Status

Updated every 10 seconds.

| Status | Meaning | Fix |
|---|---|---|
| `OK` | Calibrated and reading | — |
| `Not calibrated - put the empty bowl on and press Tare` | No empty-bowl reference yet | Put the empty bowl on, press **Tare** |
| `I2C error - check the Grove cable` | The scale unit doesn't answer | Check the Grove cable |
| `Error - invalid GAP in scale unit` | The unit's calibration factor (register `0x40`) reads 0 | Recalibrate the unit, see the M5Stack docs |

### Good to know

- **Lifting the bowl** makes Water Weight negative, because the bowl's own weight is missing, and turns the LED red, like an empty bowl.
- **If the scale unit stops answering,** Water Weight keeps its last value and Device Status shows the I2C error.
- **Water Weight is rounded to whole grams,** so Home Assistant records a new value only when the weight really changes.

## How it works

The Unit Mini Scales has its own STM32 with a built-in tare, but that offset is volatile: a power cut resets it, and any tare built on the weight register (`0x10`) is wrong after an outage. This config doesn't use the unit's tare or weight at all:

1. Every second it reads the **raw ADC** (register `0x00`, int32).
2. Once after boot, it reads the unit's calibration factor **GAP** (register `0x40`, float, ADC counts per gram).
3. **Tare** stores the empty bowl's raw ADC in the ESP32's NVS (`empty_bowl_adc`).
4. `water = (empty_bowl_adc − adc) / GAP`, followed by a median filter over 5 readings and rounding to whole grams.
5. The first valid reading after boot sets the LED and `Bowl Empty` straight away. After that, the state changes only across the 30 g hysteresis.

Register addresses and data types match M5Stack's official [M5Unit-Miniscale](https://github.com/m5stack/M5Unit-Miniscale) library.

## Notification example

```yaml
alias: Dog water bowl empty
triggers:
  - trigger: state
    entity_id: binary_sensor.dog_water_scale_bowl_empty
    to: "on"
    for: "00:02:00"
actions:
  - action: notify.mobile_app_your_phone # replace with your notifier
    data:
      message: "The water bowl is empty"
mode: single
```

The 2-minute delay ignores short events, like lifting the bowl to refill it.

## Enclosure

The enclosure is parametric. On [MakerWorld](https://makerworld.com/en/models/3804481-smart-dog-cat-water-bowl-scale-ha-parametric), click **Customize**, enter three measurements of your bowl (rim diameter, height to the top of the rim, rim lip height) and download a housing and platform that fit it. Supported rims are 100–204 mm; the limits keep platform + bowl + water under the load cell's 5 kg.

- The Unit Mini Scales presses onto 4 pins in the housing floor, and the platform plugs onto the top of the scale unit with 4 more pins.
- The bowl stands on the platform with a 3 mm air gap under its rim, so a full bowl never rests on the housing and always weighs correctly.
- The AtomS3 Lite sits in a corner holder and the LED module behind a window in the wall. The USB-C cable runs in a groove under the base.

The Fusion source (`.f3d`) is on MakerWorld too, for changes beyond the Customize parameters. Mine is printed in Bambu ABS-GF; the print profiles, measuring guide and assembly steps are on the MakerWorld page.

## License

Code: MIT, see [LICENSE](LICENSE). The 3D model's license is on its [MakerWorld page](https://makerworld.com/en/models/3804481-smart-dog-cat-water-bowl-scale-ha-parametric).
