# ResonanceAmbisonicPlayer

ResonanceAmbisonicPlayer is a higher-order Ambisonics player with HRTF decode. It plays Ambisonic audio through Steam Audio's binaural decoder.

## Overview

- Inherits from **AudioStreamPlayer**.
- Uses **ResonanceAmbisonicInternalStream** as the stream resource.
- Supports first-order (4 channels), second-order (9 channels), and third-order (16 channels) Ambisonics.

## Stream Setup

Assign a **ResonanceAmbisonicInternalStream** to the `stream` property. The internal stream provides:

- **ambisonic_order** – Inspector enum: 1st (4 channels), 2nd (9), or 3rd (16). Changing order resizes **channel_streams** to match.
- **channel_streams** – Array of AudioStream resources, one per Ambisonic channel (length always `(order+1)²`). Order: ACN/SN3D (W,Y,Z,X,V,T,R,S,U,K,L,M,N,O,P,Q).

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `rotation_enabled` | bool | Apply listener orientation to Ambisonics decode. When false, decode is fixed in world space. Default: true. |

When `rotation_enabled` is true, the listener's orientation is applied so the sound field rotates with the listener. Disable for fixed/world-space decode.

## See Also

- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency) – `ambisonic_order` in ResonanceRuntimeConfig affects reverb encoding
