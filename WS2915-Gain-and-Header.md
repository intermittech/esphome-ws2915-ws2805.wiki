# WS2915 gain and header

The WS2915 (16-bit) starts every frame with a header that carries a 5-bit gain per channel (R, G, B, W1,
W2). Every chip on the line receives the same header, so the gain is the same for the whole line. The
WS2805 has no header; `gain` and `header_format` are rejected for it.

## Gain

Gain sets the chip's sink current: code 0 = 0 mA (the output never sinks), 31 ≈ 30 mA (RGB) and
61 mA (white).

- **QuinLED Dig2Analog-5ch-16b:** the chip's outputs only switch the board's own output stage, not the LEDs. Use
  `gain: 31`.
- **QuinLED Dig2Analog-Plus-5ch (WS2915 mode):** the board ignores the gain; any value works.
- **LEDs on the chip outputs directly:** gain is the LED current, so set it to what the LEDs need.

```yaml
ws2915:
  chip_type: ws2915
  gain: 31                     # all channels
  # gain: {default: 31, w2: 20}   # or per channel
```

`id(d2a).set_gain(ch, value)` changes it at runtime (`ch` 0–4).

## Header format

The datasheet versions disagree on the header:

| `header_format` | Source | Layout |
|---|---|---|
| `32bit` (default) | Datasheet V1.3 / V1.5, WorldSemi's configurator | R5 G5 B5 W1-5 W2-5, then 7 check bits `0` |
| `26bit` | Datasheet V1.1 | R5 G5 B5 W1-5 W2-5, then 1 check bit `1` |

With the wrong format, all data is shifted by 6 bits and the levels look scrambled. Which format current
chips use is not yet confirmed on hardware. The
[raw-level test](https://github.com/intermittech/esphome-ws2915-ws2805/blob/main/examples/quinled-dig2analog-5ch-16b-raw-levels.yaml)
has a selector for it.
`id(d2a).set_header_format(ws2915::HEADER_26BIT)` switches it at runtime.
