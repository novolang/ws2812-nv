# ws2812-nv

The WS2812 is an RGB LED with its own controller, made by Worldsemi.
Several of them chained on one data line form a strip of addressable
LEDs, sold as NeoPixels among other names.  This package drives one or
a chain of them from novo-lang, through a board's pulse channel.

The package is in the novo-lang tree at `orbit/ws2812-nv/` and is not
published.

## What it is

Each LED takes 24 bits from the head of its data line, keeps them, and
passes every later bit on to the next LED.  The 24 bits are three
colours of eight bits, green, then red, then blue, the high bit of each
first.  When the line has stayed low for the reset time, every LED
shows the colour it kept.  The WS2812B data sheet gives the order in
its "Composition of 24bit data" table.

A bit is a high pulse followed by a low pulse, 1.25 microseconds in
all, and the length of the high pulse is the bit.  The data sheet's
"Data transfer time" table gives each time to within 150 ns:

| Code | High | Low |
|---|---|---|
| 0 | 0.4 us | 0.85 us |
| 1 | 0.8 us | 0.45 us |
| reset | | above 50 us |

A pulse channel is a peripheral that plays such a train of timed
levels on one pin out of its own memory, so the processor does not
time each edge.  A board serves its channel through `hal.pulse`; on the
ESP32-C6-DevKitC-1 it is the chip's RMT.  The driver turns each bit
into one item of the channel, the high pulse and the low pulse, and
ends a frame with one item of two low pulses.

A strip is one value: its length, a colour per LED, and `show`, which
sends every colour in one frame.  The `AddressableLed` trait is that
value's interface, and `Ws2812` implements it.

## Install

```
novo pkg add ws2812-nv
```

A board names the strip in its `devices` block, the way
`orbit/bsp/espressif/esp32c6/esp32-c6-devkitc-1/src/bsp.nv` names the
board's one LED on GPIO8:

```novo norun:fragment
    devices
        rgb  Ws2812  from "ws2812-nv"  on pulse0  len 1
```

`len` is the number of LEDs on the line, at most 16.

## Example

The program sets the board's first LED red, then green, then blue, a
second each.

```novo norun:needs-pkg
@tier(embedded)
fn main() [hw]
    // The strip the board's devices block names `rgb`.
    var led = bsp.board.rgb()
    while true
        // Red, at a quarter of full brightness.
        let _r = led.set(0, 64, 0, 0)
        let _a = led.show()
        hal.timer.delay_ms(1000)
        let _g = led.set(0, 0, 64, 0)
        let _b = led.show()
        hal.timer.delay_ms(1000)
        let _c = led.set(0, 0, 0, 64)
        let _d = led.show()
        hal.timer.delay_ms(1000)
```

## What the package contains

| Module | What is in it |
|---|---|
| `addressable_led` | `AddressableLed`, the trait of a strip: `len`, `set`, `clear` and `show` |
| `ws2812` | `Ws2812`, the strip type with `attach`; the bit and reset items; `ws2812_send`, which sends a frame over any pulse channel |
| `pulse_tx` | an item's layout, `pulse_item` and its accessors; `PulseTx`, the trait of a pulse channel; `BoardPulse`, the board's channel through `hal.pulse` |

## How to choose an entry point

A program on a board reads the strip through `bsp.board.<name>()` and
the `AddressableLed` methods.  A test, or a program with a pulse
channel of its own, calls `ws2812.ws2812_send` with any implementation
of `PulseTx` and a frame of bytes in the part's order.

## The rules a user needs

1. `set` and `clear` change only the colours the strip value holds.
   Nothing reaches the LEDs until `show`.
2. `set` and `clear` write into the value, so the strip is kept in a
   `var`.  A strip obtained afresh from `bsp.board.<name>()` is black.
3. Every LED of the strip is sent on each `show`, in the order the LEDs
   sit on the line, and the LEDs change together at the reset that ends
   the frame.
4. `show` returns once the frame and its reset have gone out, so the
   LEDs show the new colours when it returns.
5. A colour is 0 to 255.  A larger value keeps its low eight bits.
6. A WS2812 has no register to read and no identity to report.  The
   data line runs one way, so a program cannot ask whether an LED is
   present.  A bench proves the driver by reading the pulse train back
   on the pin, with a receive channel wired to it, and by looking at the
   LED.

## Running on a microcontroller

Every module builds for a microcontroller with no heap allocator.  A
strip is a `@value` struct holding its frame in a fixed buffer of 48
bytes, and a frame is sent item by item into the board's channel, so
`show` allocates nothing.

## What is not included

- Strips longer than 16 LEDs.  The frame is a fixed buffer, and a board
  channel stages a bounded number of items; a longer strip would need a
  frame of its own size and a channel refilled while it plays.
- RGBW parts (SK6812 RGBW) and other colour orders.  Their frames are
  32 bits or in another order, which is a driver of its own.
- Brightness scaling and gamma correction.  A program scales its
  colours before `set`.

## Related packages

- devices-nv names the kinds of device a board carries, a thermometer,
  an accelerometer and the others, and the wiring record a board's
  device table hands a driver.
- embedded-hal-nv names the traits of a microcontroller's own
  peripherals and the board handles; `BoardGpio` is the one this
  driver's `attach` takes.

## Tests

`novo test tests` checks the frame on the host, over a double of the
pulse channel that records each item: the 24 items per LED, the bit
order green, red, blue with the high bit first, the order of the LEDs
on the line, the reset item, and the refusals of a frame the channel
cannot stage.  The expected items are the data sheet's codes.  The
driver is measured on a board: the ESP32-C6-DevKitC-1 package's
`tests/run.sh` runs `tests/ws2812_probe.nv`, which sends frames to the
board's LED and reads the pulses back through the RMT's receive
channel, and reads back the line coverage of this package's modules.

## Licence

Apache-2.0.
