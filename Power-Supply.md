# Power supply and power-on delay

Put `power_supply:` on the outputs as in stock ESPHome. Each output can use a different supply (one per
board, or per channel group). The driver does the switching itself, without ESPHome's blocking
`enable_time` wait.

```yaml
power_supply:
  - id: psu_board1
    pin: GPIO13            # avoid GPIO12 on the ESP32 (boot strapping pin)
    enable_time: 0ms       # the driver waits instead, without blocking
    keep_on_time: 60s      # switching back on within this time needs no delay
  - id: psu_board2
    pin: GPIO14
    enable_time: 0ms
    keep_on_time: 60s

ws2915:
  power_on_delay: 1.5s     # boards need this long after power-on
  # power_supply: psu_board1   # optional default for outputs without their own

output:
  - platform: ws2915
    id: b1_red
    chip: 1
    channel: 1
    power_supply: psu_board1
  - platform: ws2915
    id: b2_red
    chip: 2
    channel: 1
    power_supply: psu_board2
```

## How it behaves

1. **Switch-on:** a supply is requested when the first of its channels goes above 0. If it was really off,
   its channels are sent as 0 for `power_on_delay`. Other boards on the line keep updating, and the main
   loop never blocks.
2. **Switch-off:** when all of a supply's channels are back at 0, the driver releases it. ESPHome switches it
   off after `keep_on_time`.
3. **No delay when already on:** a switch-on within `keep_on_time`, or while something else holds the
   supply, isn't delayed.
4. **After boot:**
   - Channels without a supply, powered together with the ESP, are held until `power_on_delay` after
     power-on.
   - A supply with `enable_on_boot` is held for `power_on_delay` from boot.
5. **Fade-in replay:** a light's transition runs on ESPHome's clock, so it can finish while its boards are
   still dark. Once all supplies of a light are ready, a fade-in that already finished is replayed from off.
   It uses the length that call actually had: `default_transition_length`, or the transition Home Assistant
   sent.
   - A transition still running at that moment is left alone; the rest of it is visible.
   - A light switched on without a transition just appears.
   - Lights running an effect are skipped.
   - At boot ESPHome restores lights without a transition, so they appear when the hold ends.

## Checking it

- `esphome config` warns when a supply used by the line still has an `enable_time` above 50 ms.
- At DEBUG log level you'll see `Power-on (group n): holding its channels at 0 for … ms`, then
  `Power ready (group n)` and `Replaying the … ms fade-in of '…'`.
- `id(d2a).is_power_ready()` is false while any channel is held.
- When testing, leave the light off longer than `keep_on_time`, so the supply really switches off.
