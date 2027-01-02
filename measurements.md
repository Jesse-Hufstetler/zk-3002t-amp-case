# Rough clipping test

A quick, informal test of this build. The brick question is still open because the supply voltage was not measured.

## Setup

- Amplifier: Wuzhi ZK-3002T (TPA3255), on a 48 V power brick
- Speakers: old Philips Magnavox, model FB365C/37 (also marked 3139-118-74430), about 6 ohms. Probably from the Philips FW365C mini system, inferred from the model number.
- Signal: 55 Hz test tone, turned up until it was pretty much clipping, for a short time
- Battery-powered oscilloscope, clipped across a speaker with the speaker connected

## Scope readings

| Measurement | Value |
|---|---|
| Vmax | +37.5 V |
| Vmin | -37 V |
| Vpp | 74.5 V |
| Vrms | 28.92 V |
| Vavg | -1.10 V |

## What it suggests

- The waveform was clipping: a clean sine with a 37.5 V peak would read about 26.5 V RMS.
- At 6 ohms, 28.9 V RMS is roughly 140 W in that channel.
- On 48 V we expected roughly 90 to 95 Vpp. The shortfall could be the brick sagging, or clipping earlier in the signal chain.

## Smell

A sweet smell came from the speaker ports, probably the voice coils heating up. Do not hold a full-power tone on speakers like these.

## Still to do

- Check the speakers at low volume for scratching or buzzing, and compare their resistance.
- Check for DC across each speaker output with no signal.
- Measure the supply voltage during loud bass (both scope grounds on board ground, not across the speaker).

## Speaker rating

No power rating was found for the FB365C speakers or the FW365C system (searched 2027-01-02).
