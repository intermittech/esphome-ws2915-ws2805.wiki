# Ultra mode (QuinLED Dig2Analog-Plus-5ch)

The QuinLED Dig2Analog-Plus-5ch has its own microcontroller. On a `ws2915:` line it works like a WS2805 or
WS2915 board (WS mode), and its board settings are sent with `ws2915.send_config` (see
[QuinLED boards](QuinLED-Boards#board-settings-in-ws-mode)).

In Ultra mode (the [QuinLED Ultra protocol](https://github.com/intermittech/quinled-ultra-protocol/wiki)) it works
as a co-processor of ESPHome instead: ESPHome sends **what** should happen (a light's target state with the transition
length, an effect step, a setting), and the board computes **how**, every millisecond, in 16 bit, in step with every
other board on the line.

The Ultra components (`ultra_line`, the `dig2analog_plus` light platform, `ultra_analog_strip`) and their
documentation are in [quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome):

- [Ultra mode](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Mode): lights, effects, board settings, line options, board firmware updates
- [Ultra strip effects](https://github.com/intermittech/quinled-ultra-esphome/wiki/Ultra-Strip): ESPHome's addressable effects across Ultra lights
- [Installation](https://github.com/intermittech/quinled-ultra-esphome/wiki/Installation), also with a `ws2915:` line in the same configuration

```yaml
external_components:
  - source: github://intermittech/quinled-ultra-esphome@main
    components: [ultra_line, dig2analog_plus]
```

## What Ultra mode adds over WS2805 / WS2915

| | WS2805 / WS2915 (`ws2915:`) | QuinLED Dig2Analog-Plus-5ch in Ultra mode |
|---|---|---|
| Resolution | 8 bit (WS2805) or 16 bit (WS2915) frames | 16 bit with an exact gamma curve on the board, no 8-bit stage |
| PWM | the chip's own: ~4 kHz (WS2805), ~2 kHz (WS2915) | 2.2-100 kHz, the channels staggered, spread spectrum |
| Transitions | ESPHome sends every step, as smooth as the frame rate (see [Refresh and timing](Refresh-and-Timing)) | the board recomputes every 1 ms, in step on every board |
| Effects | streamed from ESPHome, frame by frame | on ESPHome (pulse, strobe, flicker, random, candle, breathe, colour loop, sunrise, sunset); receiver fades interpolate the steps |
| Also | | stored power-on level, host configuration for a separate signal-loss level, dim to warm, board current sense and calibration (on the board: protection, limits, automatic dimming), firmware updates over the data line |

**Reporting back** (voltage, current, power, energy, temperature, to ESPHome and Home Assistant) is for Diff-Power
Ultra Receiver boards only
([Diff-Power telemetry](https://github.com/intermittech/quinled-ultra-esphome/wiki/Diff-Power-Telemetry)). The QuinLED
Dig2Analog-Plus-5ch's data line is one-way, in Ultra and in WS mode: it measures for itself and never reports back.

In WS mode the QuinLED Dig2Analog-Plus-5ch already has its own PWM (presets, stagger, dithering), a power-on scene
and the board current limit, set with config frames (`ws2915.send_config`). Ultra mode adds the rest.
