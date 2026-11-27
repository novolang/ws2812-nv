# Changelog

## 0.1.0 — 2026-11-27

- The dependencies are `embedded-hal-nv >= 0.2.1, < 0.5.0` and `devices-nv >= 0.2.0, < 0.5.0`: the
  strip builds on every release of the two trait packages from the ones it was written
  against to 0.4.0, so a board that takes it beside a driver on 0.4 resolves one version of each.
- `Ws2812`, a strip of up to 16 WS2812 LEDs on a board's pulse channel,
  implementing `AddressableLed`; `ws2812_send` over any `PulseTx`.
- `AddressableLed` is a candidate for devices-nv, which names no trait
  for a strip of addressable LEDs as of this release.
- `PulseTx` and `BoardPulse` are candidates for embedded-hal-nv, which
  has no pulse channel trait or handle as of this release; the board's
  channel is reached through `hal.pulse`, added in novo 0.19.3.
