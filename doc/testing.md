# Testing strategy

hdmi-hal defines traits and the value types they carry; it has no implementation of its
own beyond the default methods. Its tests check that the traits can be implemented and
called as documented, using small mock implementations, and that the value types keep
their invariants. Behaviour against real hardware is tested in the backends and in the
crates that drive the traits.

## Test structure

### Unit tests

Unit tests live in a `#[cfg(test)]` module at the end of each file, or in `tests.rs` beside it:

| File | What the tests check |
|---|---|
| `src/cancel.rs` | An `AtomicBool` cancels once set, and `NoCancel` never does |
| `src/ddc/tests.rs` | Which addresses are usable, how `DdcCapabilities` is built and what it reaches, the error kinds, and a mock `DdcBus`: several users share it through references, empty buffers cause no bus activity, and what its capabilities rule out is refused as unsupported |
| `src/phy/mod.rs` | Mocks of `FrlPhy`, `TmdsPhy` and `PhyPower` record each call: FRL rate, output, link training patterns and equalization; TMDS configuration, scrambling and output; power, beside one mode trait and beside both on one type. The LTP values match their SCDC encoding; `TxFfeLevel` accepts 0–7 and rejects the rest; the equalization parameters and FFE restrictions keep their register order and default to no restriction; low-rate scrambling counts only with a scrambler; the value types can be hashed; the colour types and `tmds_character_rate_khz` are display-types' at both paths |
| `src/scdc/mod.rs` | `read_block_bytewise`, the fallback for transports that cannot burst-read: it reads consecutive registers, reads nothing for an empty buffer, stops at the first error, wraps past `0xFF`, and works through a trait object; a mock transport's writes read back. `ScdcOverDdc`: one transaction per call at 0x54, bus errors passed through, a bus that cannot serve SCDC refused, and any kind of handle taken |
| `src/time/mod.rs` | `Timestamp`'s conversions, order, and arithmetic at its limits; `Clock` and `Delay` implemented on one type |

### Doctests

The README's Rust examples run as doctests (`ReadmeDoctests` in `src/lib.rs`). The
backend example is a sketch: its error type is defined in a hidden line and its method
bodies are `todo!()`, so it is compiled against the trait but never run.

### The simulate example

`examples/simulate` is a separate crate with its own lockfile: a simulated SCDC
transport and PHY driven through the traits. CI runs it, so it keeps compiling and
running against the current traits.

## Builds

The crate has no features. CI runs the tests on stable and on the MSRV, and builds the
crate for `thumbv7em-none-eabi`, which has no `std`, on both.

## Coverage

Coverage is measured with `cargo-llvm-cov` and kept from falling by a ratchet: CI fails
when line coverage drops below `.coverage-baseline` (with a 0.1 point tolerance), and
opens a PR raising the baseline when a push improves it. See
[setup.md](setup.md#measuring-coverage) for the commands.

## Mutation testing

Coverage shows which lines the tests run; mutation testing shows whether they would notice
those lines being wrong. [`cargo-mutants`](https://mutants.rs) makes one small change at a
time and runs the tests again: a change no test fails on is a missed mutant.

On a pull request CI tests the mutants in the changed lines and fails on a miss. Weekly, and
by hand, it tests all of them and keeps the misses in one issue labelled `mutants`. A mutant
that no test can catch is excluded in `.cargo/mutants.toml`, with the reason, and listed in
`.cargo/mutants-excluded.txt`.

## Philosophy

- **Test the contract, not an implementation.** A mock records what the trait was asked
  to do; the tests check the calls and values the documentation promises.
- **Invariants at construction.** Value types that restrict their range (`TxFfeLevel`)
  are tested at both ends of it.
