# lock-client

Runs on the lock itself: reads a code typed on a Wiegand keypad, checks it
against the same TOTP secret `totp-server` uses, and drives the physical bolt.
The lock never talks to the server, or to anything else — it is offline by
design.

This is a two-crate Cargo workspace:

| Crate | What it is |
| --- | --- |
| [`core/`](core) | Hardware-independent decision logic: Wiegand frame decoding, PIN buffering, TOTP verification, the lock's state machine. No `esp-hal`, no hardware — plain `#![no_std]` (with `std` available under `cfg(test)`), fully covered by `cargo test`. |
| [`firmware/`](firmware) | The actual `no_std` binary for the **ESP32-C6-DevKitC-1**. Wires `core`'s logic to real GPIO interrupts, a monotonic timer, and a relay output. |

Splitting it this way means the part that actually decides "is this code
correct" is tested the same way `totp-server`'s equivalent logic is — with
`cargo test`, on a normal machine — rather than only by flashing real hardware
and trying codes by hand.

## Building

```bash
# core: ordinary host crate, this is what `cargo test` runs against
cargo build --manifest-path ./Cargo.toml     # builds `core` (the workspace default member)
cargo test  --manifest-path ./Cargo.toml

# firmware: must be run from within firmware/, not via --manifest-path — Cargo
# resolves .cargo/config.toml (which sets the target and a required linker
# flag) relative to the working directory, not the manifest path.
rustup target add riscv32imac-unknown-none-elf
cd firmware
cargo build --release
```

The workspace has one shared `target/` directory at its root
(`lock-client/target/`, not `lock-client/firmware/target/`), since Cargo
workspaces share one build output directory — the firmware ELF lands at
`lock-client/target/riscv32imac-unknown-none-elf/release/lock-client-firmware`
regardless of which member directory you build from.

### Flashing and debugging

`firmware/.cargo/config.toml` sets `cargo run --release` (from `firmware/`) to
flash and start the firmware via [`probe-rs`](https://probe.rs):

```bash
cargo install probe-rs-tools --locked   # ships `probe-rs`, `cargo-flash`, `cargo-embed`
cd firmware
cargo run --release
```

This uses the ESP32-C6-DevKitC-1's **built-in USB-JTAG interface** — the same
USB port used for the console — so no separate debug probe hardware is
needed. `probe-rs-espressif` (pulled in automatically; confirmed by its
presence in `cargo install`'s build output) uses `espflash`'s own IDF
image-building code internally, so it generates and flashes the bootloader
and partition table itself, the same as `espflash flash` does — there's no
separate merge/image-build step to run first.

**Linux setup, one time:** `probe-rs` talks to the USB-JTAG interface
directly (not through a serial device node), which needs udev rules:

```bash
curl -fsSL https://probe.rs/files/69-probe-rs.rules -o /tmp/69-probe-rs.rules
sudo cp /tmp/69-probe-rs.rules /etc/udev/rules.d/
sudo udevadm control --reload && sudo udevadm trigger
```

The rule grants access via `plugdev` group membership or (on a modern
systemd-logind desktop) automatically to the active seat user. Confirm with
`probe-rs list` — it should show the board without `sudo`.

**Debugging** (breakpoints, stepping, register/memory inspection) goes
through the same JTAG connection:

```bash
probe-rs debug --chip esp32c6 ../target/riscv32imac-unknown-none-elf/release/lock-client-firmware  # built-in CLI debugger
probe-rs gdb --chip esp32c6   # starts a GDB server; connect with e.g. riscv32-esp-elf-gdb
```

**The console (`esp_println` output) is a separate connection either way,**
probe-rs or not: ESP32 RISC-V chips have no RTT hardware (that's a Cortex-M/
CoreSight feature), so `esp_println` writes to the USB-JTAG interface's plain
serial side, not something `probe-rs attach` (RTT-only) can read. Open it
with any serial terminal, same as before:

```bash
espflash monitor --port /dev/ttyACM0    # or picocom, minicom, screen, ...
```

Flashing works over plain serial too, without probe-rs or a JTAG connection
at all — install with `cargo install espflash --locked`:

```bash
espflash flash --port /dev/ttyACM0 ../target/riscv32imac-unknown-none-elf/release/lock-client-firmware
espflash monitor --port /dev/ttyACM0
```

`espflash` is also what `firmware/sim` uses to build the merged flash image
the emulator boots from — that usage is unrelated to real hardware and
unaffected by whichever tool you flash a real board with.

**Confirmed on a real ESP32-C6-DevKitC-1** (rev v0.2, 8 MB flash): `espflash
flash` over the board's UART port boots it to `lock-client ready` and it
stays stable with nothing on GPIO2/3/10. Separately, over the board's other
USB port (its native USB-JTAG), `probe-rs list` sees the probe once the udev
rules below are installed, `cargo run --release` flashes and starts the
firmware in just over a second, and reading the GPIO output register
directly over JTAG (`probe-rs read --chip esp32c6 b32 0x60091004 1`) shows
`0x00000000` — bit 10 low, confirming **the relay is actually off (bolt
locked) at boot**, not just "the code says it should be." See the "Known
limitations" section below for what that does and doesn't cover (notably:
no Wiegand signal has touched the board — that needs a real keypad or
signal generator on GPIO2/3, which no register read can substitute for).

The two things below are worth knowing if `espflash` ever mysteriously
refuses to flash this firmware, since they're properties of the `esp-hal`/
`espflash` toolchain rather than of either chip specifically:

- **`esp_bootloader_esp_idf::esp_app_desc!()` is required.** Without it,
  `espflash flash` refuses with a missing-app-descriptor error — the
  bootloader validates this before accepting an image. It's a one-line macro
  call in `main.rs`; `cargo build` doesn't check for it, only the flash tool
  does. (`probe-rs`'s IDF loader checks for the same descriptor.)
- **An outdated `espflash` can fail the flash step with an opaque error**
  (`No such file or directory`, no further detail) even after connecting to
  the board successfully. If flashing fails like that, `cargo install
  espflash --locked` to get current, first.

**Toolchain note:** `esp-hal` and its companion crates
(`esp-backtrace`/`esp-println`/`esp-bootloader-esp-idf`) track their latest
releases — no version pins. That wasn't always true: while the toolchain here
was rustc 1.89, several of these needed pinning to older releases because
newer ones required rustc 1.95. If `cargo build` in `firmware/` ever starts
complaining about the installed rustc being too old for a dependency, either
`rustup update` or pin the offending crates back down — check with `cargo
build` first, since which crates are affected shifts as the ecosystem moves.

## How it fits together

```
Wiegand D0/D1 pulses (GPIO interrupt, µs-scale timing)
        │
        ▼
firmware::wiegand_capture   — accumulates bits, detects message-gap timeout
        │  (a completed bit sequence)
        ▼
core::wiegand::decode_frame — turns bits into Digit/Cancel/Enter/Card/Unrecognized
        │
        ▼
core::lock::LockController  — buffers digits (core::pin_entry), checks the
        │                       completed code against core::totp
        ▼
firmware::actuator::BoltActuator — drives the GPIO feeding the relay
```

`LockController` never touches hardware directly: it takes a `Clock` (wall
clock, Unix seconds) and an `Actuator` (unlock/lock) as trait objects, which
is what makes it testable with fakes in `core`'s test suite instead of only
observable by flashing a real board.

### Hardware smoke tests

`firmware/tests/smoke.rs` is a self-contained `#![no_std]` test binary using
[embedded-test](https://docs.rs/embedded-test): `probe-rs` flashes it over
JTAG, resets the board, runs each `#[test]` fn in turn, and reports pass/fail
back to `cargo test` — the same experience as host unit tests, just executed
on real silicon. Needs a board connected over its native USB-JTAG (same setup
as above):

```bash
cd firmware
cargo test --release
```

What it checks, each time: the relay comes up low (bolt locked) the instant
it's configured (the same fact a one-off `probe-rs read` confirmed by hand —
see above — now checked on every run); `core`'s Wiegand decoding and the
RFC 6238 TOTP vector, cross-compiled for `riscv32imac` and actually executed
here, not just on the host; and the full `LockController` decision driving a
*real* GPIO pin (not `core`'s fake `Actuator`, not the simulator's emulated
one) for both a correct and a wrong code.

Verified these tests actually catch a real regression and aren't just always
green: temporarily changed the relay's initial level to `High` in
`tests/smoke.rs`, reran `cargo test --release`, and got 2 failures
(`relay_starts_locked`, and the wrong-code test, which also checks the relay
ends up low) before reverting.

This is still not a test of the Wiegand/relay *wiring* — see "Known
limitations" below for what nothing here (or anywhere else) has touched yet.

**Running in CI:** the GitHub Actions runner has no board, so
`build_client_firmware` only compiles `tests/smoke.rs`
(`cargo test --release --no-run`) and lints it
(`cargo clippy --release --test smoke`) — enough to catch the test file
drifting out of sync with `core`'s or `main.rs`'s API, not enough to catch a
real hardware regression. `cargo clippy --release --all-targets` does *not*
work on this crate: it tries to build the `[[bin]]` in test mode despite its
`test = false`, which fails with "can't find crate for `test`" on this
no_std target — use the scoped `--test smoke` form instead, as CI does.

### Simulated integration tests

[`sim/`](firmware/sim) runs the actual firmware binary — real GPIO interrupt
handler, real emulated chip — under
[esp32sim](https://github.com/mikroverk/esp32sim) and drives it with a
scripted Wiegand keypad entry: a correct TOTP code must unlock the relay for
exactly `UNLOCK_DURATION` and relock, a wrong one must never touch it. This is
the one path `core`'s unit tests can't reach (they use fake trait objects, not
a real interrupt handler). CI runs this on every push (`simulate_client_firmware`
in `.github/workflows/rust.yml`); see [`sim/README.md`](firmware/sim/README.md)
for local setup — it needs a one-time build of the emulator, not vendored
into this repo.

### TOTP parameters

Same as `totp-server` (see `totp-server/src/totp/mod.rs`): SHA-1, 6 digits,
30-second step. `SKEW_STEPS` in `firmware/src/main.rs` (default 1) is the
lock's side of clock-drift tolerance — the server always returns the code for
its own current time step, and trusts the lock to also accept a code from an
adjacent step.

### Wiegand protocol assumptions — unverified

`core::wiegand::decode_frame` assumes the wire format common to inexpensive
"Wiegand 26" keypads: each keypress is its own 4-bit burst (`0`-`9`, `1010` for
`*`, `1011` for `#`), and a 26-bit frame is a standard card read (ignored — see
below). **This has not been checked against the LUCKING DOOR S601/S602's
actual datasheet**; no unit was available to capture a reference frame from
when this was written. If the real keypad encodes keys differently, only
`decode_frame` needs to change.

Card reads and any other bit length are ignored outright by `LockController` —
they are never treated as a digit or as a wildcard match.

## Known limitations (first pass — see the parts list for more)

- **No persistent time source, fix selected but not yet built.** The ESP32-C6
  has no battery-backed RTC, and this project deliberately has no network
  time sync (the lock must work with no internet connection at all).
  `firmware::clock::SystemClock` reconstructs "now" as *build time + time
  since this boot* — a power loss resets the clock to when the firmware was
  compiled, not flashed or booted. **Fix:** a DS1302 SPI RTC module (CR1220
  battery backup, <1mW retention draw) — see the parts list
  (`plywood-box/laatikko-ohje-ja-ostoslista.md`) for the linked product.
  Its own supply range is 2.0–5.5V, so powered from the ESP32-C6's 3.3V rail
  its logic I/O follows that same 3.3V and needs **no level shifter** —
  unlike the keypad's D0/D1 below, whose pull-up is fixed to the keypad's own
  5V supply regardless of what powers the ESP32. Still worth checking the
  specific breakout board's own schematic/VCC pin before wiring: some DS1302
  modules hardwire 5V on-board even though the chip itself tolerates 3.3V.
- **The secret is a compile-time placeholder.** `SECRET` in
  `firmware/src/main.rs` is a hardcoded byte string, the same kind of stub the
  very first version of this crate had. It needs to move to non-volatile
  storage (e.g. ESP32 NVS), provisioned separately from the firmware image —
  not implemented yet.
- **Level shifting for the keypad's D0/D1 lines is required, confirmed by
  measurement, and not yet built.** Wiegand D0/D1 are open-collector: the
  keypad only ever pulls a line low to signal a bit, and the idle-"high"
  level comes from a pull-up. **Measured directly on the real keypad (powered
  from its own 12V supply, ESP32 disconnected): D0/D1 idle at +5V**, so this
  keypad does supply its own internal pull-up — it was not a safe assumption
  to skip this measurement. ESP32-C6 GPIOs are rated to 3.6V absolute max
  (Espressif's own datasheet, Table 5-1) — exceeding that risks permanently
  damaging the pin — so **D0/D1 must never be wired to GPIO2/GPIO3 directly**;
  doing so would almost certainly destroy those pins.

  **Fix, selected but not yet built:** a 4-channel bidirectional BSS138-based
  logic-level shifter module (LV down to 1.8V, HV up to 10V, 10kΩ pull-ups
  on-board — no resistor sizing needed; see the parts list for the linked
  product) between D0/D1 and GPIO2/GPIO3 (2 of its 4 channels, 2 spare), HV
  side to the keypad, LV side to the ESP32, one shared ground across the
  whole circuit. Open-collector signals like Wiegand's are exactly what this
  style of level shifter is designed for (the same pull-up trick I2C uses),
  and its rated speed (I2C/TTL serial/slow SPI <2MHz) is far above Wiegand's
  actual bit timing (tens-of-µs pulses, ms between bits), so no speed concern
  either. An opto-isolator per line (e.g. PC817) is a more robust alternative —
  galvanically separates the keypad's externally-wired 12V circuit from the
  board's 3.3V logic — and is now buildable with real numbers (5V idle, open-
  collector sink) instead of a guess, if the extra isolation is wanted. The
  relay side (GPIO10 driving the 12V bolt) is a separate, already-noted open
  item — see the parts list (`plywood-box/laatikko-ohje-ja-ostoslista.md`).
- **Pin numbers in `firmware/src/main.rs` are placeholders** (GPIO2/3 for
  D0/D1, GPIO10 for the relay — chosen as plain, unrestricted pins on the
  ESP32-C6-DevKitC-1; see the comment on the relay pin in `main.rs` for which
  pins are strapping/JTAG/USB/UART and must be avoided if this ever changes).
  Update them to match the actual wiring.
- **Boot, the relay's resting state, and `core`'s logic running correctly on
  real silicon are all verified on a real ESP32-C6 — the Wiegand/relay
  *wiring* is not.** The flashing section above and "Hardware smoke tests"
  cover what's been checked: plain-serial boot, `probe-rs` over native
  USB-JTAG, the relay low at boot (both a one-off JTAG register read and an
  automated test now), and `core`'s Wiegand/TOTP logic actually executing
  correctly when cross-compiled for `riscv32imac`, not just on the host or
  in the emulator's modeled CPU. None of that touches GPIO2/3, though — a
  real Wiegand signal needs a real keypad or a signal generator, which
  nothing done so far substitutes for. The wire-format and level-shifting
  unknowns above are both still open precisely because of that gap, and it's
  the one thing that still only exists end-to-end in
  [esp32sim](firmware/sim).
