# Power limiter

You describe what is connected, then add any of three limits, all in amps. All settings apply to every chip
on the line.
Leave `power_limit:` out to disable it.

```yaml
ws2915:
  power_limit:
    # What the strips draw per channel at 100 % duty.
    channel_current:
      default: 2A
      ch4: 4A
      ch5: 4A
    # 1. Per channel: the most one channel may carry
    #    (QuinLED dig2analog+ / Dig2Analog-5ch / Dig2Analog-Plus-5ch: CH1-CH3 3 A, CH4-CH5 5 A).
    max_channel_current:
      default: 3A
      ch4: 5A
      ch5: 5A
    # 2. Per board, e.g. below its fuse.
    max_chip_current: 5A
    # 3. Whole line, e.g. the power supply.
    max_current: 10A
```

`channel_current` must cover all five channels: one value, a map, or `default:` plus overrides. A channel
left out of `max_channel_current` has no limit.

## What each limit dims

The limits are applied in the order above. They work the same for RGBCCT, 2 × CCT or 5 × white.

| Limit | When exceeded |
|---|---|
| `max_channel_current` | Only that channel is held at its limit. Other channels, and so other lights on the same board, are untouched. A 6 A strip on a 5 A channel never goes above 83 %. |
| `max_chip_current` | That board is dimmed evenly, so its colour mix is kept. |
| `max_current` | Every board on the line is dimmed evenly. |

`esphome config` reports each channel whose strip draws more than its limit at 100 %, and the resulting
maximum.

- **Channel limit on an RGBCCT light:** if a red strip is held at its limit while green and blue are not,
  strongly mixed colours shift slightly at the very top. If that matters, rely on `max_chip_current`, which dims
  evenly.
- **It's an estimate:** the current is `channel_current × duty` summed over the channels. It's a model, not
  a measurement. It is computed after gamma, so it follows the real duty.
- **Targets are kept:** limits are applied when the frame is sent. The light's own values stay untouched,
  so it returns to full when the load drops.

## Status in Home Assistant

```yaml
sensor:
  - platform: template
    name: LED current (estimated)
    unit_of_measurement: A
    device_class: current
    state_class: measurement
    accuracy_decimals: 2
    update_interval: 5s
    lambda: return id(d2a).get_current();

binary_sensor:
  - platform: template
    name: Power limit active
    lambda: return id(d2a).is_limiting();
```

`get_requested_current()` gives what the lights ask for, before limiting.
