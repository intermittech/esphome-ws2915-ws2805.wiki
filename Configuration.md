# Configuration reference

One `ws2915:` block per data line, plus one `output:` per channel you use. Lights are stock ESPHome on top
of those outputs; see [Lights and colour](Lights-and-Colour). The QuinLED Dig2Analog-Plus-5ch in Ultra mode is
configured with `ultra_line:` and `dig2analog_plus` from [quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome).

## `ws2915:`

| Option | Default | |
|---|---|---|
| `id` | – | |
| `chip_type` | `ws2915` | `ws2915` (16-bit) or `ws2805` (8-bit) |
| `pin` | **required** | ESP output pin to the first chip's data input. `inverted: true` if the hardware has an odd number of inverters. |
| `num_chips` | **required** | Chips (boards) on the line, 1–1024 |
| `gain` | **required for ws2915** | 0–31, see [WS2915 gain and header](WS2915-Gain-and-Header). Rejected for `ws2805`. |
| `header_format` | `32bit` | ws2915 only: `32bit` or `26bit` |
| `refresh_interval` | `1s` (ws2805), `never` (ws2915) | Re-send the unchanged frame this often, see [Refresh and timing](Refresh-and-Timing) |
| `transition_refresh_rate` | one frame per main loop | Frame rate while values change, e.g. `200Hz` |
| `power_limit` | – | See [Power limiter](Power-Limiter) |
| `power_supply` | – | Default supply for outputs without their own, see [Power supply](Power-Supply) |
| `power_on_delay` | 0 | Time boards need after power-on, see [Power supply](Power-Supply) |
| `bit0_high` / `bit0_low` | 340 / 960 ns | See [Refresh and timing](Refresh-and-Timing) |
| `bit1_high` / `bit1_low` | 700 / 650 ns | |
| `reset_time` | 300 µs | > 280 µs, ≤ 800 µs |
| `rmt_symbols` | 192 (ESP32/S2/S3/P4), 96 (C3/C5/C6/H2) | RMT memory |
| `use_dma` | – | ESP32-S3/P4 only |

## Outputs (`platform: ws2915`)

| Option | |
|---|---|
| `id` | **required** |
| `channel` | **required**: `1`–`5` (board CH1–CH5), `ch1`–`ch5`, `red`/`green`/`blue`/`white1`/`white2` or `r`/`g`/`b`/`w1`/`w2`. Wire order is R, G, B, W1, W2. |
| `chip` | position on the line, counted like `num_chips`: `1` (the default) = the first chip / board after the controller; `0` is refused |
| `ws2915_id` | Which `ws2915:` line, if you have more than one |
| `power_supply` | Supply this channel needs. Switched by the driver without blocking, see [Power supply](Power-Supply). |
| `min_power`, `max_power`, `zero_means_zero`, `inverted` | Stock ESPHome output options |

## Per-channel maps

`gain`, `channel_current` and `max_channel_current` take one value for all channels, or a map. Map keys can
be any channel name above (`ch1`–`ch5`, `1`–`5`, `red`…`white2`, `r`…`w2`), plus `default:` for the
channels not listed:

```yaml
max_channel_current:
  default: 3A
  ch4: 5A
  ch5: 5A
```

## Lambda API

`id(d2a)` is the `ws2915:` block.

| Call | |
|---|---|
| `set_gain(ch, 0..31)`, `get_gain(ch)` | WS2915 gain for the whole line, `ch` 0–4 |
| `set_header_format(ws2915::HEADER_32BIT)` / `HEADER_26BIT` | WS2915 header format at runtime, see [WS2915 gain and header](WS2915-Gain-and-Header) |
| `set_raw(chip, ch, value)` | `chip` as in YAML (1 = the first), `ch` 0-4 (R, G, B, W1, W2): raw level (0–65535 on WS2915, 0–255 on WS2805), bypassing the light until its next update ([raw-level test](Lights-and-Colour#raw-level-test)) |
| `refresh()` | Re-send the frame now |
| `send_config(chip, command, value)` | Config frame for boards with a microcontroller (QuinLED Dig2Analog-Plus-5ch), `chip` as in YAML (1 = the first), `ws2915::ALL_CHIPS` (-1) = all; also the action `ws2915.send_config`, see [QuinLED boards](QuinLED-Boards#board-settings-in-ws-mode) |
| `get_current()`, `get_requested_current()`, `is_limiting()` | [Power limiter](Power-Limiter) status |
| `is_power_ready()` | False while a power-on delay holds channels at 0 |
| `get_num_chips()` | |
