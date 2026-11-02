# Installation

Add the component to your ESPHome YAML:

```yaml
external_components:
  - source: github://intermittech/esphome-ws2915-ws2805@main
    components: [ws2915]
```

- **Pin a version:** replace `@main` with a tag or commit hash.
- **Updates:** ESPHome re-downloads the component at most once a day. Add `refresh: always` next to
  `components:` to fetch the latest on every build.
- **Requirements:** ESPHome 2026.x, an ESP32 with RMT (ESP-IDF ≥ 5.3, which ESPHome brings along).
  Tested on the ESP32 classic; see [Development](Development) for the status of other chips.

## Local copy

To work on the component, clone the repository and point ESPHome at the folder:

```yaml
external_components:
  - source:
      type: local
      path: ../components     # relative to your YAML file
    components: [ws2915]
```

## Not the addressable `ws2805` component

There is a separate ESPHome component for addressable WS2805 *LED strips* (component name `ws2805`). This
one drives WS2915/WS2805 chips as five independent PWM channels, for example on a QuinLED Dig2Analog board.
The two can be used in the same configuration.
