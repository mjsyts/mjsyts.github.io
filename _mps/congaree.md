---
title: Congaree Saw Oscillator
tier: premium
tags: [oscillator, low-frequency oscillator, polyphonic]
tagline: "Saw wavebank oscillator using a Kuramoto model"
type: Oscillator
order: 13
hp: 9
panel: congaree.webp
panel_dark: congaree-dark.webp
sitemap: false
robots: noindex
---

## Overview
Eight saw oscillators coupled by a Kuramoto model: SWARM detunes them, and PULL draws them back into phase.

## Controls
- **FREQUENCY**: Frequency of the saw bank. In LFO range it is a low-frequency oscillator; in VCO range it tracks pitch.
- **SWARM**: Detunes the eight saws apart, up to ±100 cents. Defaults to 0%.
- **PULL**: Coupling that draws the saws' phases toward each other. 0% to 100%. Defaults to 50%.
- **FM (attenuverter)**: Scales and inverts the FM input, -100% to 100%.
- **SWARM (attenuverter)**: Scales and inverts the SWARM input, -100% to 100%.
- **PULL (attenuverter)**: Scales and inverts the PULL input, -100% to 100%.
- **RANGE**: Switch between LFO and VCO. Defaults to VCO.
- **FM MODE**: Latch with light. Switches the FM input between 1V/octave and linear. Defaults to 1V/octave.
- **SYNC MODE**: Latch with light. Hard sync resets the phase on each pulse; soft sync reverses direction. Only active with a cable in SYNC. Defaults to hard.

## Inputs
- **FM**: Frequency modulation, polyphonic.
- **SWARM**: Swarm CV, polyphonic.
- **PULL**: Pull CV, polyphonic.
- **V/OCT**: 1V/octave pitch, polyphonic. Sets the number of output channels.
- **SYNC**: Sync input, polyphonic.

## Outputs
- **OUT**: Audio output, polyphonic.

## Tips
- For a supersaw-like tone, set PULL to 0 and SWARM to a low value (~18%). For a pure saw wave, set SWARM to 0%.

## About the Park
Congaree National Park is home to *Photuris frontalis*, one of only three species of synchronous fireflies in North America. For about two weeks between mid-May and mid-June, the males flash in unison along the edge of the floodplain.