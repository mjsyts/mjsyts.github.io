---
title: Yellowstone Acid Filter
tier: premium
tags: [filter]
tagline: "Circuit modeled TB-303 voice without the oscillator: diode ladder filter, envelope, env mod, VCA and accent."
type: Filter
order: 12
hp: 12
panel: yellowstone.webp
panel_dark: yellowstone-dark.webp
sitemap: false
robots: noindex
---

## Overview
303-style lowpass filter with its own decay envelope and accent. Patch in an oscillator and gates to get acid basslines.

## Controls
- **CUTOFF**: Cutoff frequency, about 8.6 Hz to 8 kHz. Defaults to about 262 Hz (middle C).
- **RES**: Resonance, 0% to 100%. Defaults to 0%.
- **ENV MOD**: Envelope modulation amount, 0% to 100%. Defaults to 50%.
- **DECAY**: Envelope decay, 0% to 100%. Defaults to 50%.
- **ACCENT**: Accent amount, 0% to 100%. Defaults to 50%.
- **CUTOFF, RES, ENV MOD, DECAY, ACCENT (attenuverters)**: Each scales and inverts its CV input, -100% to 100%.

## Inputs
- **IN**: Audio input.
- **GATE**: Gate input.
- **ACCENT GATE**: Accent gate input.
- **FREQ**: Cutoff CV.
- **RES**: Resonance CV.
- **ENV MOD**: Envelope modulation CV.
- **DECAY**: Decay CV.
- **ACCENT**: Accent CV.

## Outputs
- **LPF**: Lowpass output. Bypassing the module passes IN to this output.

## Tips
- With nothing patched into GATE, the filter stays open, so you can run any sound through its 303 character without sequencing it.
- Accented notes ignore DECAY and use the shortest decay, like on a 303. Send the accent along with a gate.

## About the Park
Since at least the 1880s, visitors to Yellowstone have reported "lake music" -- a buzz that travels across Yellowstone Lake. No one has pinned down what causes it.