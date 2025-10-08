# Elektron Digitone - MIDI CC Features

## Device Overview
The Elektron Digitone is a compact 8-voice digital FM synthesizer with 4 tracks, featuring advanced FM synthesis, dual LFOs, comprehensive envelopes, and built-in effects.

## MIDI Implementation Summary

**Total Parameters**: 70 CC mappings

## Feature Breakdown

### Trig Section (7 parameters)
- **Root**: Note root/pitch setting
- **Velocity**: Note velocity value
- **Length**: Note length/duration
- **Filter Trig**: Filter trigger mode
- **LFO Trig**: LFO trigger mode
- **Portamento Time**: Portamento/glide time
- **Portamento On**: Portamento on/off toggle

### FM Synth Section (25 parameters)
- **Algorithm**: FM algorithm selection (8 algorithms)
- **Ratio A/B/C**: FM operator frequency ratios
- **Harmonics**: Harmonic content control
- **Detune**: FM operator detuning amount
- **Feedback**: FM feedback amount
- **Mix**: FM operator mix/balance
- **Phase Reset**: FM phase reset control
- **A/B Envelope Controls**:
  - Attack, Decay, End Level for operators A & B
  - Delay time for A & B
  - Trigger mode for A & B
  - Envelope reset for A & B
- **A/B Level**: Output levels for operators A & B

### Filter Section (11 parameters)
- **Filter Frequency**: Cutoff frequency
- **Resonance**: Filter resonance/Q factor
- **Filter Type**: Filter type selection
- **Full ADSR Envelope**: Attack, Decay, Sustain, Release
- **Env. Depth**: Filter envelope modulation depth
- **Env. Delay**: Filter envelope delay time
- **Base**: Filter envelope base level
- **Width**: Filter envelope width control

### Amp Section (11 parameters)
- **Full ADSR Envelope**: Attack, Decay, Sustain, Release
- **Drive**: Amplifier drive/saturation
- **Pan**: Stereo pan position
- **Volume**: Track volume level
- **Effect Sends**:
  - Chorus Send
  - Delay Send
  - Reverb Send
- **Amp Env Reset**: Amplifier envelope reset

### LFO Section (16 parameters)
- **Dual Independent LFOs** (LFO1 & LFO2):
  - Speed/Rate
  - Depth (modulation amount)
  - Multiplier (speed multiplier)
  - Fade In/Out time
  - Destination (modulation routing)
  - Waveform selection
  - Start Phase position
  - Trig Mode

### Track Section (2 parameters)
- **Mute**: Track mute on/off
- **Track Level**: Individual track level control

## Key Features

- **FM Synthesis**: 8 algorithms with 3 operators (A, B, C)
- **Full NRPN Support**: All parameters include NRPN values
- **Dual LFOs**: Two independent LFOs with extensive modulation routing
- **Complete Envelope Control**: Dedicated envelopes for Filter and Amp
- **Individual Operator Envelopes**: Full envelope control for FM operators A & B
- **Built-in Effects**: Sends for Chorus, Delay, and Reverb
- **Per-Note Trigger Controls**: Dynamic performance capabilities
- **8-Voice Polyphony**: 4 tracks with up to 8 voices total

## File Reference

CSV Mapping: [Elektron-Digitone.csv](Elektron-Digitone.csv)

Manual: [Digitone User Manual](https://www.elektron.se/wp-content/uploads/2024/09/Digitone_User_Manual_ENG_OS1.41_231108.pdf)
