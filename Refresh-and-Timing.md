# Refresh and timing

## Refresh rates

| Option | When | |
|---|---|---|
| `refresh_interval` | At rest | Re-sends the unchanged frame, e.g. `1s`. This recovers a board whose frame was corrupted by ESD or interference. Default `1s` on the WS2805 (tested: re-sending causes no flicker), `never` on the WS2915 (not yet confirmed on hardware; set `1s` to try it). |
| `transition_refresh_rate` | While values change (fades, effects) | `200Hz`, `200fps` or a frame interval like `5ms`. |

- **Default rate while changing:** ESPHome's main loop, so one frame every 16 ms (about 60 fps).
- **Faster than that:** the driver switches the main loop to high-frequency mode while values change, and for 250 ms after.
- **Upper limit:** the WS2915 scans at 2 kHz and the WS2805 at 4 kHz, so rates above ~500 Hz don't add anything.

## Frame time

A frame is a 32-bit header (WS2915 only), then 80 bits (WS2915) or 40 bits (WS2805) per chip, then a
300 µs reset. With the 1.35 µs worst-case bit:

| Chips | WS2915 | WS2805 |
|---|---|---|
| 1 | 451 µs | 354 µs |
| 10 | 1.42 ms | 0.84 ms |
| 50 | 5.7 ms | 3.0 ms |
| 100 | 11.1 ms | 5.7 ms |

`esphome config` warns when `transition_refresh_rate` asks for frames faster than the line can send them.

## Bit timing

| | T0H | T1H | T0L / T1L | Reset |
|---|---|---|---|---|
| Default | 340 ns | 700 ns | 960 / 650 ns | 300 µs |
| WS2915 datasheet (V1.5) | 220–380 ns | 520–1000 ns | 580–1000 ns | ≥ 280 µs |
| WS2805 datasheet | 220–380 ns | 580–1000 ns | 580–1000 ns | > 280 µs |

The defaults are inside both windows. Values outside them are allowed for testing, but `esphome config`
warns about them. Options: `bit0_high`, `bit0_low`, `bit1_high`, `bit1_low`, `reset_time`.

## RMT memory

`rmt_symbols` sets the RMT buffer size (default 192 on the ESP32 classic). A WS2915 frame for one chip is
113 symbols and fits completely, so Wi-Fi interrupts can't disturb it. Longer chains are refilled by
interrupt while sending. On the ESP32-S3 and ESP32-P4, `use_dma: true` avoids that.
