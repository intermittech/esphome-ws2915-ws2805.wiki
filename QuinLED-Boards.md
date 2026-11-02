# QuinLED boards

The QuinLED Dig2Analog boards take a digital LED data signal and turn the data for one "pixel" into PWM
outputs for analog (dumb) 12–48 V LED strips, up to RGBCCT. They then pass the rest of the signal on, so
boards can be daisy-chained, each acting as one pixel. To this component, every board is one chip on the
line.

| | QuinLED dig2analog+ | QuinLED Dig2Analog-5ch-8b / -16b | QuinLED Dig2Analog-Plus-5ch (WS mode) |
|---|---|---|---|
| Status | Released: [product page](https://quinled.info/quinled-dig2analog-plus/); the Dig2Analog-5ch replaces it | In development | Rev 0.4 prototypes run firmware 0.7.2; hardware qualification is not finished: [board page](https://github.com/intermittech/quinled-ultra-firmware/wiki/Board-Dig2Analog-Plus-5ch) |
| Chip | WS2805 (8-bit) | -8b: WS2805 (8-bit), -16b: WS2915 (16-bit) | own microcontroller, emulates a WS2805 or WS2915 (it detects which) |
| `chip_type` | `ws2805` | `ws2805` / `ws2915` | `ws2805` or `ws2915` |
| PWM | 4 kHz | 4 kHz (WS2805), 2 kHz (WS2915) | its own, 2.2–100 kHz ([board settings](#board-settings-in-ws-mode)) |
| Channels | CH1–CH3 3 A, CH4–CH5 5 A | CH1–CH3 3 A, CH4–CH5 5 A | CH1–CH3 3 A, CH4–CH5 5 A; the board 8 A |

## Wiring to ESPHome

- **Data:** the ESP pin in `pin:` goes to the first board's Data-In. Each board's Data-Out goes to the next
  board's Data-In.
- **Chain length:** `num_chips:` is the number of boards on that data line. On an output, `chip: 1` (the default) is the
  first board, `chip: 2` the second, and so on, up to `num_chips`; `chip: 0` is refused.
- **Channels:** `channel: 1`–`5` are the board terminals CH1–CH5, in the order R, G, B, W1, W2. For RGBCCT,
  W1 (CH4) is warm white and W2 (CH5) cold white, the same order WLED uses (RGB + WW + CW).

## Recommended settings

```yaml
ws2915:
  id: d2a
  chip_type: ws2805          # QuinLED dig2analog+ and QuinLED Dig2Analog-5ch-8b
  # chip_type: ws2915        # QuinLED Dig2Analog-5ch-16b, then also:
  # gain: 31                 # see below
  pin: GPIO16
  num_chips: 1
  refresh_interval: 1s
  power_limit:
    channel_current:         # what your strips draw at 100 %
      default: 2A
      ch4: 4A
      ch5: 4A
    max_channel_current:     # QuinLED board ratings
      default: 3A
      ch4: 5A
      ch5: 5A
    max_chip_current: 5A     # per board: keep it below what the board's fuse allows
```

- **WS2915 gain (QuinLED Dig2Analog-5ch-16b):** the chip's outputs only switch the board's own output stage, so
  use `gain: 31`. See [WS2915 gain and header](WS2915-Gain-and-Header).
- **Low end on the WS2805:** add `min_power: 0.4%` and `zero_means_zero: true` to the outputs, so the lowest
  slider positions don't stay dark. See [Lights and colour](Lights-and-Colour).
- **Power limits:** see [Power limiter](Power-Limiter). For PSUs switched by ESPHome, see
  [Power supply](Power-Supply).

## Examples

The examples in the repository are written for the QuinLED Dig2Analog-5ch. The 8-bit (`-8b-`) ones also
fit the QuinLED dig2analog+ as they are: same chip and same channel ratings.

| File | |
|---|---|
| [`quinled-dig2analog-5ch-16b-rgbcct.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-rgbcct.yaml) | WS2915, one RGBCCT light with interlock, refresh, power limit, current sensor |
| [`quinled-dig2analog-5ch-16b-5x-white.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-5x-white.yaml) | WS2915, five single-colour lights |
| [`quinled-dig2analog-5ch-8b-rgbcct.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-8b-rgbcct.yaml) | WS2805, one RGBCCT light (also for the QuinLED dig2analog+) |
| [`quinled-dig2analog-5ch-8b-3boards-cct.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-8b-3boards-cct.yaml) | WS2805, three boards with 2 × CCT + 1 white each (also for the QuinLED dig2analog+) |
| [`quinled-dig2analog-5ch-16b-web-test.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-web-test.yaml) | WS2915, one slider per channel on the ESP32's own web page (no Home Assistant needed) |
| [`quinled-dig2analog-5ch-16b-raw-levels.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-raw-levels.yaml) | WS2915 raw-level test: raw levels, gain and header format at runtime ([raw-level test](Lights-and-Colour#raw-level-test)) |

## Board settings in WS mode

The QuinLED Dig2Analog-Plus-5ch has its own microcontroller. On a `ws2915:` line it behaves like a WS2805 or
WS2915 board (it detects which), and its board settings (PWM frequency, dithering, protocol, ...) can be sent as
**config frames**. The board blinks an acknowledge pattern on its status LED and its feedback channel (red by
default) and stores the setting, so it stays when another controller takes over. In WS2915 mode it ignores the
gain header (any `gain:` works). Its
Ultra mode (the board as a co-processor) has its own components: see [Ultra mode](Ultra-Mode) and
[quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome).

**Chain length:** in WS mode a data pin takes up to 10 Dig2Analog-Plus-5ch boards in a row. The boards pass the
signal on without re-timing it, so each one adds a little distortion. Longer chains usually work, but 10 is the guaranteed limit. For longer chains use [Ultra mode](Ultra-Mode): it takes up to 50 boards per pin, and the controller lowers
the line speed. A Dig2Analog-5ch board in between starts the count again: its WS2805 / WS2915 chips regenerate the
signal. Details: [chain length in WS mode](https://github.com/intermittech/quinled-ultra-firmware/wiki/WS-Modes-And-Config-Frames#chain-length-in-ws-mode).

```yaml
button:
  - platform: template
    name: Boards to 25 kHz
    on_press:
      - ws2915.send_config:
          id: d2a
          command: pwm_preset   # protocol, pwm_preset, dithering, dither_threshold, feedback_channel, stagger,
          value: 8              # dim_floor, signal_loss, identify, factory_reset, smoothing, gamma, min_pulse,
                                # scene, scene_fade, period_high, period_low, current_limit, current_calibrate
      - ws2915.send_config:
          id: d2a
          chip: 2               # only the second board (left out: every board on the line)
          command: protocol
          value: 0              # 0 auto, 1 WS2915, 2 WS2805, 3 Ultra
```

Each command goes out 4 times in the board's slot, then one normal frame; the outputs hold meanwhile. Every
command, its values and its default are in [WS modes and config frames](https://github.com/intermittech/quinled-ultra-firmware/wiki/WS-Modes-And-Config-Frames#config-frames) in
the firmware wiki. A command without a name here is sent by its number (`command: 20` = soft start, `21` = the
trips' retries, `22` = the retry interval). From a lambda: `id(d2a).send_config(chip, command, value)`.

**Power-on scene:** set the lights the way the board should come on after a power cut, then send `command: scene`,
`value: 1`. The board stores what it shows and from then on lights up with it ~30 ms after power-up, until the
controller's first frame (it fades over in 1 s; `scene_fade`, value × 100 ms). `value: 0` removes it (dark at
power-up, the default).

**Board current limit:** for boards with the current sense. The current is measured and used on the board and not reported back. `command: current_limit`, value × 50 mA
(`120` = 6 A, `0` = the board's rating of 8 A). The board holds its measured input current at that limit by
dimming all channels together. `command: current_calibrate` with `value: 0` measures each channel alone at 25, 50, 75
and 100 % (0.95 s, visible). Without `chip:` it runs on every board of the line at once. It lets the limit
follow colour changes at once and tells the board what is connected. `value: 5`-`100` measures at that duty only.
Boards without current sense answer with the NACK blink.

## Other hardware

Any WS2915 or WS2805 line works. If your LEDs hang directly on the chip outputs, the
WS2915 `gain` sets the LED current. The limits above are board-specific, so set your own.
