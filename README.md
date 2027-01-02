# Case for the Wuzhi ZK-3002T amplifier board

A two-part 3D-printed case with a bolt-on handle for the ZK-3002T (TPA3255) board with external potentiometers.

**Status: not fully tested. I made this mostly for my own use.** The first version of the full case was printed and assembled once. **The current files are untested:** the changes made after that print have not been printed. Check everything against your own parts before relying on it.

## The parts it was designed around

- Board: [Wuzhi ZK-3002T, external potentiometer version](https://www.amazon.com/dp/B0CKDZ4LF5)
- Speaker connectors: [Howonder 4-pole square SpeakON-style panel sockets, 8-pack with screws](https://www.amazon.com/dp/B0CZLDLJWG) (listed as unavailable on 2027-01-01). Other D-style sockets may fit, but have not been tried.
- A DC supply for the board's barrel jack (5.5 x 2.5 mm, 18-50 V; check polarity, the board has no reverse protection)

![Front](images/front.png)
![Rear](images/rear.png)

- Rear: AUX, USB, DC barrel jack (the board's own), two SpeakOns mounted inside the wall with screws
- Front: bass, treble and volume knobs above the board, marked with clef and speaker icons
- Hex-lattice vents: round over the fan, two rectangular panels on each side with a rib and screw between them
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

- #4 x 1/2 in. pan-head sheet metal screws: 7 from the bottom (4 corners, front, both sides), 4 for the handle
- 2 of the SpeakON sockets above, with their screws

Screw on the handle and the SpeakOns before fitting the board.

## Measurements

| Item | Value | How known |
|---|---|---|
| Board length | 118.6 to 118.7 mm | calipers (the listing's 136 mm is wrong) |
| Board width | 100 mm | photo estimate |
| Hole centers | 94.4 x 110.5 mm | photo estimate; tightened 0.4 mm after the first full print |
| Connector positions | | photos, then corrected from the fit test and first full print |
| Knob cable plug height | 13.4 to 13.7 mm above the board | measured |
| Connector heights | | estimated from photos |
| Knob hardware | | guesses |

Pins are 2.3 mm (2.5 mm was slightly tight). Knob holes are 8.2 mm in a 2 mm wall.

Designed together with Claude (Anthropic's AI assistant).

## License

[CC0 1.0](LICENSE): public domain, use it however you like.
