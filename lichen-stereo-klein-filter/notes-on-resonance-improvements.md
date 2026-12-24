# Stereo Klein Filter Resonance

I don't love the sound of the resonance on this version of the filter. It sounds whistley and squeally.

There doesn't seem to be any mistakes in the design. It matches Moritz Klein's version very closely.

## Uncommitted Changes

1. R1/R49 went from 100k to 200k
2. 2. R25/R41 from 33k to 39k, raising the output gain from x33 to x39
3. Silkscreen updates
4. Film caps changed to 5mm wide Kemet footprint
5. Slight nudging of cap position and associated rerouting

## Troublehshooting

Scope U2 pin 14 with the resonance turned up. It should be soft-limited at around 1 volt. If it swings toward the rails, D1B/D1C aren’t conducting.

## Things to Improve

### CV Clamp

In Klein’s version, the clamp node is loaded by R18 (33k) and R20+R21 (66k). The 100k/27k divider therefore sees about 12k on its lower leg and sits at about –1.3 V. That’s the "right before the ladder starts glitching" limit he describes.

In this version, the buffer removes that load, so the clamp sits at –12 x 27/127 = ~–2.55 V.

As built with R1 = 100k, the effect Effect as built is that the knob alone reaches about –2.3 V, so roughly the top third of its travel overdrives the ladder.

A fix: the current working copy changes R1/R49 to 200k. If this is why, the better fix is to change R13/R54 to 12k. That puts the clamp at about –1.29 V and also limits the external CV.

### Add Input Gain 

The input is fixed at Klein’s maximum drive, and the squelch depends on a full 10 Vpp signal. A quieter source gives a cleaner, more whistly resonance. For more grit, raising R23/R38 from 2k to 3.3k adds drive. That's the same trick Klein used when he went from 1k to 2k.
