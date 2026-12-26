---
title: Bryce Canyon LFSR
tier: premium
tags: [oscillator, low-frequency oscillator, noise, random, sequencer, polyphonic]
tagline: "LFSR noise generator"
type: LFSR
order: 11
hp: 9
panel: brycecanyon.webp
panel_dark: brycecanyon-dark.webp
sitemap: false
robots: noindex
---

## Overview
Pitched noise from a linear-feedback shift register, with adjustable length from 2 to 31 bits.

## Controls
- **RANGE**: Three-position switch for the frequency range: Full, Low or High. Defaults to Full.
- **FREQUENCY**: Clock frequency of the shift register.
- **LENGTH**: Shift register length, 2 to 31 bits. Steps in whole bits. Defaults to 14.
- **FM (attenuverter)**: Scales and inverts the FM input, -100% to 100%.
- **LENGTH (attenuverter)**: Scales and inverts the LENGTH input, -100% to 100%.
- **PUSH**: Button with light.
- **RESET**: Button with light.

## Inputs
- **V/OCT**: 1V/octave clock frequency, polyphonic.
- **FM**: Frequency CV, polyphonic.
- **TRIG**: Trigger input, polyphonic.
- **LENGTH**: Shift register length CV, polyphonic.
- **RESET**: Reset trigger, polyphonic.

## Outputs
- **OUT**: Audio output, polyphonic.

## Tips
- Each LENGTH has its own character, and longer doesn't always mean noisier. Step through them to find ones you like.
- LENGTH 15 matches the NES long noise mode. The NES short mode uses a different tap, so it can't be matched here, but LENGTH 7 gives the Game Boy's short mode.
- The clock frequency does not correspond to waveform cycles per second. Each frequency value will produce a different spectrum with different harmonic and inharmonic frequencies.

## About the Park
Bryce Canyon has the greatest concentration of hoodoos on Earth. Water seeps into cracks in the rock, freezes and expands, splitting it apart, and temperatures there cross the freezing point on about 180 days a year.