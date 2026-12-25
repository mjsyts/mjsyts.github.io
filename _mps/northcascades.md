---
title: North Cascades Transistor Filter
tier: free
tags: [filter, polyphonic]
tagline: "4-pole transistor ladder filter after the Moog VCF"
type: Transistor Filter
order: 4
hp: 9
accent: "#413c28"
panel: northcascades.webp
panel_dark: northcascades-dark.webp
sitemap: false
robots: noindex
---

## Overview
Four-pole Moog-style ladder filter with simultaneous lowpass and highpass outputs. Switch between an ideal textbook ladder and a circuit model built from the schematic's component values.

## Controls
- **CUTOFF**: Cutoff frequency, about 8.6 Hz to 8 kHz. Defaults to about 262 Hz (middle C).
- **RES**: Resonance, 0% to 100%. Defaults to 0%.
- **MODEL**: Switches between two versions of the ladder. **Ideal** is a textbook four-pole ladder: four identical one-pole stages in a feedback loop, with resonance as the loop gain, so it self-oscillates exactly at the cutoff you set. **Circuit** uses the component values from the Moog filter schematic, so resonance and distortion behave the way they do on the analog filter. Defaults to Ideal.
- **CUTOFF (attenuverter)**: Scales and inverts the cutoff CV, -100% to 100%.
- **RES (attenuverter)**: Scales and inverts the resonance CV, -100% to 100%.

## Inputs
- **IN**: Audio input, polyphonic.
- **FREQ**: Cutoff CV, polyphonic.
- **RES**: Resonance CV, polyphonic.

## Outputs
- **LPF**: Lowpass output, polyphonic. Bypassing the module passes IN to this output.
- **HPF**: Highpass output, polyphonic.

## Tips
- Both outputs run at once, so one filter gives you lowpass and highpass of the same signal.
- In Ideal, turning RES all the way up makes the filter oscillate at the cutoff pitch. The lowpass output is the closer of the two to a sine. The highpass output is a bit more distorted, so use it when you want a richer waveform. Circuit saturates differently at that point, so compare the two.

## About the Park
North Cascades is home to 75 species of mammals, including mountain goats and black bears, as well as some of the rarest in North America: the gray wolf, Canada lynx, and grizzly bear.