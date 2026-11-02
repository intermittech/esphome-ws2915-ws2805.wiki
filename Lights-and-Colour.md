# Lights and colour

Every channel is a normal ESPHome output, so you use the stock light platforms on top: `rgbww` (RGBCCT),
`cwww` (CCT), `rgbw`, `rgb` or `monochromatic`. Everything below is stock ESPHome; this component only
provides the outputs.

| Feature | Option |
|---|---|
| RGB and white never on together | `color_interlock: true` on `rgbww`. Home Assistant then shows separate RGB and colour-temperature modes. |
| Cold + warm at constant total power | `constant_brightness: true` on `cwww` / `rgbww` |
| White colour temperatures | `cold_white_color_temperature` / `warm_white_color_temperature`, in `K` or `mireds` |
| Gamma | `gamma_correct` (default 2.8) |
| Fades, effects, restore | `default_transition_length`, `effects`, `restore_mode` |

## Warm and cold white order

The chips call the white channels W1 and W2. For RGBCCT, use W1 (CH4) = warm white and W2 (CH5) =
cold white. That is the order WLED uses for the WS2805 and for 5-channel PWM (RGB + WW + CW). For CCT
pairs on other channels, the examples also put warm on the lower channel.

```yaml
output:
  - { platform: ws2915, id: out_red,   channel: 1 }
  - { platform: ws2915, id: out_green, channel: 2 }
  - { platform: ws2915, id: out_blue,  channel: 3 }
  - { platform: ws2915, id: out_warm,  channel: 4 }
  - { platform: ws2915, id: out_cold,  channel: 5 }

light:
  - platform: rgbww
    name: RGBCCT
    red: out_red
    green: out_green
    blue: out_blue
    warm_white: out_warm
    cold_white: out_cold
    warm_white_color_temperature: 2700 K
    cold_white_color_temperature: 6500 K
    color_interlock: true
```

## 16-bit precision (WS2915)

ESPHome applies gamma with a 256-point table of 16-bit values and interpolates between them, so the output
keeps its full 16-bit resolution. The lowest slider step already gives level 1 of 65535.

## The low end on the WS2805 (8-bit)

The WS2805 has 256 levels, and level 1 is 0.39 % duty. With gamma 2.8, everything below about 10 % on the
slider (Home Assistant brightness 1–27 of 255) rounds to 0, so the light stays dark.

| `gamma_correct` | Dark at the bottom of the slider | Slider 25 % | Slider 50 % |
|---|---|---|---|
| 2.8 (default) | 1–10 % | level 5 | level 37 |
| 2.0 | 1–4 % | level 16 | level 64 |
| 1.0 (linear) | none | level 64 | level 128 |

The usual fix keeps gamma 2.8 and gives the outputs a floor of one level:

```yaml
output:
  - platform: ws2915
    id: out_red
    channel: 1
    min_power: 0.4%        # 1 of 255: dimmest step instead of dark
    zero_means_zero: true  # off stays off
```

`zero_means_zero: true` is needed. Without it, ESPHome also applies `min_power` when the light is off, and
the strip keeps glowing. If level 1 doesn't light your strip reliably, raise `min_power` to the lowest level
that does, divided by 255. You can find that level with the raw-level test below.

## Raw-level test

To find the lowest level that lights a strip, on any WS2805 / WS2915 board, write raw levels without a light in
between:

```yaml
number:
  - platform: template
    name: Raw CH1
    min_value: 0
    max_value: 255           # 65535 on a WS2915
    step: 1
    mode: box
    optimistic: true
    set_action:
      - lambda: id(d2a).set_raw(1, 0, (uint16_t) x);   # chip 1 (the first board), CH1 (channel index 0)
```

Turn the light off first. The raw value is replaced at the light's next update. `set_raw` also switches a
channel's power supply on when needed. A ready-made version for the QuinLED Dig2Analog-5ch-16b, with all five channels,
gain and header format, is [`quinled-dig2analog-5ch-16b-raw-levels.yaml`](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-raw-levels.yaml).
