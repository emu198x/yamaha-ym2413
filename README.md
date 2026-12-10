# yamaha-ym2413

The Yamaha YM2413 (OPLL) FM synthesis chip and Konami's VRC7 sound core, as a
Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-yamaha-ym2413`](https://github.com/emu198x/yamaha-ym2413/tree/main/crates/emu198x-yamaha-ym2413) | [crates.io](https://crates.io/crates/emu198x-yamaha-ym2413) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The MSX's MSX-MUSIC and FM-PAC and the Master
System's FM Sound Unit use it. The NES VRC7 is its other target, and
Play198x's VGM playback is a planned consumer.

## What it models

The crate models the chip's synthesis pipeline:

- **Channels:** nine channels of two-operator FM, or six channels plus five
  rhythm voices (bass drum, snare, tom, top cymbal and high hat).
- **Instruments:** 15 in ROM and one user-defined instrument.
- **Voice controls:** key scaling, the AM and vibrato LFOs, modulator
  feedback, half-wave rectification and the envelope types.
- **Output:** the melody (`mo`) and rhythm (`ro`) pins.

The chip divides its input clock by four and works on 18 operator slots as a
pipeline. The crate steps that pipeline one internal clock at a time, so
register writes land on the slot the silicon would land them on, and the
output pins change when the silicon's do.

The crate follows Nuked-OPLL 1.0.2 by Nuke.YKT, at commit `1269cf5a`. It
re-expresses that model in Rust and does not bind to it.

It covers two variants: the YM2413, and the VRC7 (the DS1001 core on Konami's
Famicom mapper), which has six channels, rhythm wired on inside, its own
instrument ROM and only the melody pin. The source does not distinguish
revisions of either chip, and I have not checked whether any revision
behaves differently.

## Using it

```rust
use emu198x_yamaha_ym2413::{Variant, Ym2413};

let mut chip = Ym2413::new(Variant::Ym2413);
chip.write(0, 0x30); // port 0: register address
chip.write(1, 0x10); // port 1: data
for _ in 0..72 {
    chip.tick(); // one input clock
}
let samples = chip.take_samples(); // one [mo, ro] pair per 72 input clocks
```

The [API documentation](https://docs.rs/emu198x-yamaha-ym2413) is on docs.rs.

## How it is checked

Each row is a group of tests in the
[`tests/`](https://github.com/emu198x/yamaha-ym2413/tree/main/crates/emu198x-yamaha-ym2413/tests)
directory or in
[`src/tests.rs`](https://github.com/emu198x/yamaha-ym2413/blob/main/crates/emu198x-yamaha-ym2413/src/tests.rs).
Nuked-OPLL is an implementation, reverse-engineered from die shots. It is not
a measurement of hardware.

| Area | Checked against |
|---|---|
| Every ROM instrument, the user instrument, rhythm mode, envelopes and their types, key scaling, the LFOs, feedback, rectification, the test register and register-write timing, on both variants | Nuked-OPLL at commit `1269cf5a`, melody and rhythm pins clock for clock |
| The instrument ROMs, the bus interface and the sample cadence | The formulas the ROMs encode, in unit tests that the Nuked-OPLL comparison does not cover |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Ayamaha-ym2413),
where this chip's issues carry the `chip:yamaha-ym2413` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Everything the Nuked-OPLL comparison cannot show.** The tests demand
  Nuked-OPLL's output. Where Nuked-OPLL differs from a real chip, so does
  this crate, and I have no recording from a real chip to find out.

## Not modelled

- **The board's mixing of the two pins.** On a real board the melody and
  rhythm pins are mixed with resistors that differ by board. The YM2413
  application note weights the rhythm pin about twice the melody. The crate
  does not mix them: the host decides.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the chip variant and the machine or board,
include the register sequence, and say what real hardware does and how you
know: a datasheet page, a recording, or a test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/yamaha-ym2413/blob/main/crates/emu198x-yamaha-ym2413/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
