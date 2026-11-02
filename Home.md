# esphome-ws2915-ws2805 wiki

ESPHome external component for the WorldSemi WS2915 (16-bit) and WS2805 (8-bit) 5-channel PWM
driver chips. It is made for the QuinLED Dig2Analog boards and works with any WS2915/WS2805 hardware.

## Getting started

- [QuinLED boards](QuinLED-Boards): the QuinLED dig2analog+ (released), the QuinLED Dig2Analog-5ch-8b / -16b (its successor) and the QuinLED Dig2Analog-Plus-5ch in WS mode. Covers which settings and examples to use.
- [Installation](Installation): adding the component to ESPHome, pinning a version, updates.
- [Configuration reference](Configuration): every option of `ws2915:` and its outputs, plus the lambda API.
- [Ultra mode](Ultra-Mode): what the QuinLED Dig2Analog-Plus-5ch adds as a co-processor (transitions, gamma and effects on the board). Its components are in [quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome).

## Topics

- [Lights and colour](Lights-and-Colour): RGBCCT, CCT and single-colour lights, colour interlock, colour temperature, gamma, warm/cold white order, the WS2805 low end, the raw-level test.
- [Refresh and timing](Refresh-and-Timing): refresh at rest and during transitions, frame times, bit timing, RMT memory.
- [Power limiter](Power-Limiter): limits per channel, per board and per power supply.
- [Power supply and power-on delay](Power-Supply): switching PSUs from ESPHome without blocking, and boards that need time after power-on.
- [WS2915 gain and header](WS2915-Gain-and-Header): the 16-bit chip's current setting and frame header.
- [Development](Development): tests, building and contributing.
