# PETZOOQUENCER

**4-track generative step sequencer** for Akai MPC standalone (Live, One, X, Key, Force, Live III).

## Features

- **4 independent tracks** × 16 steps each
- **Pitch / Length / Velocity** per step (filmstrip knobs)
- **Per-row Q-Link mapping** (Column mode: Q-Links 1/5/9/13 → Row 1/2/3/4 pitch)
- **Generative functions**: Random, Mutate, Clear, Left/Right shift
- **Conditional step visibility** (track length < 16 hides inactive steps)
- **Playhead & Last-step markers** per track
- **Custom full-screen skin** (1280×800) with touch-optimized layout
- **MIDI out** (drives other tracks/instruments via MPC's MIDI routing)

## Requirements

- MPC OS **3.10.1 or later**
- **External Plugin Support** enabled: Preferences → Enhancements (Beta) → Enable Enhancements + External Plugin Support
- Compatible with **Gen1** (ARM32: Live, One, X, Key 61, Force) and **Gen2** (ARM64: Live III, One G2, Key G2)

## Installation

### Via OpenMPC Plugin Manager (recommended)
1. Install the **OpenMPC Plugin Manager VST** on your MPC
2. Open its web UI, browse catalog → search "PETZOOQUENCER" → Install

### Manual (USB/SD)
1. Download latest release zips:
   - `PETZOOQUENCER-<version>-mpc-armv7.zip` (Gen1)
   - `PETZOOQUENCER-<version>-mpc-aarch64.zip` (Gen2)
2. Unzip and copy the `PETZOO - VST - PETZOOQUENCER` folder to `<drive>/VST2 Plugins/` on your MPC drive
3. On MPC: Browser → External Plugins → Load PETZOOQUENCER

## Usage

Add PETZOOQUENCER to a track. It receives MIDI from pads/keys/sequencer and sends MIDI out to drive other tracks. Configure MIDI output routing in the MPC track settings.

**Q-Links** (Column mode):
- Q-Link 1 → Row 1 Pitch
- Q-Link 5 → Row 2 Pitch
- Q-Link 9 → Row 3 Pitch
- Q-Link 13 → Row 4 Pitch

## Building from Source

This plugin is built with the **Akai MPC Plugin SDK**:
```bash
python tools/build.py plugins/PETZOOQUENCER-FINAL2
