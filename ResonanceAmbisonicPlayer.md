# ResonanceAmbisonicPlayer

ResonanceAmbisonicPlayer is a higher-order Ambisonics player with HRTF decode. It plays Ambisonic audio through Steam Audio's binaural decoder.

## Overview

- Inherits from **AudioStreamPlayer**.
- Uses **ResonanceAmbisonicInternalStream** as the stream resource.
- Supports first-order (4 channels), second-order (9 channels), and third-order (16 channels) Ambisonics.

## Stream Setup

Assign a **ResonanceAmbisonicInternalStream** to the `stream` property. The internal stream provides:

- **channel_streams** – Array of AudioStream resources, one per Ambisonic channel. Order: ACN/SN3D (W,Y,Z,X,V,T,R,S,U,K,L,M,N,O,P,Q).
- **ambisonic_order** – 1, 2, or 3.
- **stream_w, stream_y, stream_z, stream_x** – Legacy properties for first-order only.

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `rotation_enabled` | bool | Apply listener orientation to Ambisonics decode. When false, decode is fixed in world space. Default: true. |

When `rotation_enabled` is true, the listener's orientation is applied so the sound field rotates with the listener. Disable for fixed/world-space decode.

## See Also

- [Audio-Buffer-and-Latency](Audio-Buffer-and-Latency.md) – `ambisonic_order` in ResonanceRuntimeConfig affects reverb encoding
