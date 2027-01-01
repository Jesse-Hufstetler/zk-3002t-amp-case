# Case for the Wuzhi ZK-3002T amplifier board

A two-part 3D-printed case with a bolt-on handle for the ZK-3002T (TPA3255) board with external potentiometers.

**Status: untested prototype.** The fit test has been printed once; the changes made after it, and the full case, have not been checked on the real parts.

![Front](images/front.png)
![Rear](images/rear.png)

- Rear: AUX, USB, DC barrel jack (the board's own), two SpeakOns mounted inside the wall with screws
- Front: bass, treble and volume knobs above the board
- Hex vents over the fan and on both sides
- Outside size about 132 x 130 x 66 mm, plus 39 mm for the handle

## Files

| File | What it is |
|---|---|
| `dist/amp-case-lid.3mf` | Lid, upside down |
| `dist/amp-case-base.3mf` | Base, floor down |
| `dist/amp-case-handle.3mf` | Handle, on its side |
| `dist/amp-case-fit-test.3mf` | Small plate to check pin and connector positions |
| `dist/amp-case.step` | Case and handle, assembled |
| `cad/amp-case.sc` | SolidCraft model, with stand-ins for the parts |
| `cad/fit-test-with-board.sc` | How the board sits on the fit test |

The print files are intended to need no supports (not yet verified).

## Hardware

- #4 x 1/2 in. pan-head sheet metal screws: 4 from the bottom, 4 for the handle
- 2 panel-mount SpeakOn connectors with their screws

Screw on the handle and the SpeakOns before fitting the board.

## Measurements

| Item | Value | How known |
|---|---|---|
| Board length | 118.6 to 118.7 mm | calipers (the listing's 136 mm is wrong) |
| Board width | 100 mm | photo estimate |
| Hole centers | 94.4 x 110.9 mm | photo estimate; the fit-test pins mostly lined up |
| Connector positions | | photos, then corrected from the first fit test |
| Connector heights, knob hardware | | guesses |

Pins are 2.3 mm (2.5 mm was slightly tight). Knob holes are 8.2 mm in a 2 mm wall.

Designed together with Claude (Anthropic's AI assistant).
