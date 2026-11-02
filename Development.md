# Development

## Layout

| Path | |
|---|---|
| `components/ws2915/` | The component: `__init__.py` (schema, codegen), `output.py`, `ws2915.h/.cpp` (driver), `ws2915_frame.h` (frame encoding and power limiter, no ESP-IDF dependency) |
| `examples/` | Board examples (QuinLED Dig2Analog-5ch) |
| `tests/` | Host test and schema tests |

## Tests

```bash
python tests/run_host_test.py        # frame / encoder / limiter, compiled with zig (pip install ziglang)
python tests/validate_configs.py     # schema cases via `esphome config` (optional name filters: ... send_config)
esphome compile examples/quinled-dig2analog-5ch-16b-rgbcct.yaml
```

- **Host test:** checks the header layout against WorldSemi's formula `R<<27|G<<22|B<<17|W1<<12|W2<<7` (and
  the 26-bit layout), and decodes the full bit stream back after sending it through random RMT chunk sizes,
  up to 1024 chips. It also checks the wire packing, and runs the power limiter on 2000 random chains.
  - With the [QuinLED Dig2Analog-Plus-5ch firmware](https://github.com/intermittech/quinled-ultra-firmware) next
    to the repository (`../quinled-ultra-firmware`, or `$ULTRA_FIRMWARE`), the board's config parser is compiled in, and `ws2915.send_config`'s frames must be accepted by
    it (both formats).
- **Ultra:** the Ultra components (`ultra_line`, `dig2analog_plus`, `ultra_analog_strip`) and their tests are in
  [quinled-ultra-esphome](https://github.com/intermittech/quinled-ultra-esphome).
- **Schema tests:** good and bad configurations, checked for the right errors and warnings.
- **Windows:** run `esphome compile` from PowerShell or cmd. The ESP-IDF installer refuses to run under Git
  Bash ("MSys/Mingw is not supported").

## Status

- **ESP32 classic:** compiles (ESP-IDF 5.5); host and schema tests pass.
- **Hardware:** on the WS2915, the header format and a re-send at rest (`refresh_interval`) are not yet confirmed
  on hardware. The WS2805 re-send is confirmed (no flicker).
- **ESP32-P4:** should work (RMT, `use_dma`) but hasn't been compiled yet.
- **ESP32-S31:** needs ESPHome support for the chip first. The driver only uses the generic ESP-IDF RMT API.
- **ESP32-C2 / C61:** not supported (no RMT).
- **Why not ESPHome's addressable lights:** they are 3–4 × 8-bit per pixel, which would throw away the
  16 bits and the fifth channel.

## License

GPL-3.0, the same as the ESPHome C++ core this component compiles into.
