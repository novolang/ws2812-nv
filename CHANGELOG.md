# Changelog

## 0.1.0 (unreleased)

- `Ws2812`, a strip of up to 16 WS2812 LEDs on a board's pulse channel,
  implementing `AddressableLed`; `ws2812_send` over any `PulseTx`.
- `AddressableLed` is a candidate for devices-nv, which names no trait
  for a strip of addressable LEDs as of this release.
- `PulseTx` and `BoardPulse` are candidates for embedded-hal-nv, which
  has no pulse channel trait or handle as of this release; the board's
  channel is reached through `hal.pulse`, new in novo 0.19.3.
