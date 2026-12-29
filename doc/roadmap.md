# Roadmap

What each release contains is in the [changelog](../CHANGELOG.md); this page is about
what comes next.

## Planned

### Further PHY configuration

Decided when the layer that needs it is built; as trait methods with default
implementations they are not breaking changes, as required methods they would be:

- **Lane mapping** — lane order and polarity, for both mode traits. Fixed by the board, so
  it may belong in a backend's configuration at construction rather than in the traits.
- **TMDS pre-emphasis and swing** — today the implementation's own settings, outside
  `TmdsPhy`; whether they move into the trait or stay in the backend's configuration is
  decided when the mode-setting layer needs them, as for lane mapping. FRL's transmitter
  equalization is already each lane's TxFFE level in `EqParams`.
- **Spread-spectrum clocking.**
- **Power states beyond off and on** — standby, partial power.

### CEC traits

Two levels, because CEC hardware comes at both: a message-level trait (as Linux's
`/dev/cecN` and most CEC controllers, which do the bit timing in hardware, provide), and a
bit-level line trait (bit-bang read, write, collision detection) for firmware that drives the
line itself, with an adapter that implements the message level over it. To be defined when
CEC implementation begins. The bar for inclusion here is that more than one crate needs the
contract and that it abstracts hardware.
