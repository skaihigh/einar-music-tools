# Elektron Analog Four MKII - MIDI CC Features

## Device Overview
The Elektron Analog Four MKII is a premium 4-voice analog synthesizer with dual oscillators per voice, dual filters, multiple envelopes, dual LFOs, and comprehensive modulation routing capabilities.

## MIDI Implementation Summary

**Total Parameters**: 72 CC mappings

## Feature Breakdown

### Modulation Section (2 parameters)
- **Modwheel**: Modulation wheel control (with high-resolution LSB)
- **Breath Controller**: Breath controller input (with high-resolution LSB)

### Performance Section (10 parameters)
- **10 Assignable Performance Parameters** (A through J):
  - Real-time performance controls
  - Freely assignable to synthesis parameters
  - Ideal for live performance and automation

### OSC 1 Section (9 parameters)
- **Pitch**: Oscillator pitch control (with high-resolution LSB)
- **Detune**: Fine detuning (NRPN only)
- **Keytracking**: Keyboard tracking amount (NRPN only)
- **Level**: Oscillator output level
- **Waveform**: Waveform selection
- **Sub Oscillator**: Sub oscillator level
- **Pulsewidth**: Pulse width for pulse waveforms
- **PWM Speed**: Pulse width modulation speed
- **PWM Depth**: Pulse width modulation depth

### OSC 2 Section (9 parameters)
- **Pitch**: Oscillator pitch control (with high-resolution LSB)
- **Detune**: Fine detuning (NRPN only)
- **Keytracking**: Keyboard tracking amount (NRPN only)
- **Level**: Oscillator output level
- **Waveform**: Waveform selection
- **Sub Oscillator**: Sub oscillator level
- **Pulsewidth**: Pulse width for pulse waveforms
- **PWM Speed**: Pulse width modulation speed
- **PWM Depth**: Pulse width modulation depth

### OSC Common Section (5 parameters)
- **Slide Time**: Portamento/slide time
- **Sync Amount**: Oscillator sync amount
- **Bend Amount**: Pitch bend range/amount
- **Vibrato Speed**: Vibrato LFO speed
- **Vibrato Depth**: Vibrato LFO depth

### Noise Section (3 parameters)
- **Noise S&H**: Sample and hold rate
- **Noise Fade**: Noise fade time
- **Noise Level**: Noise output level

### Filter Section (7 parameters)
- **Filter1 Frequency**: Filter 1 cutoff frequency (with high-resolution LSB)
- **Filter1 Resonance**: Filter 1 resonance/Q factor
- **Filter1 Keytracking**: Filter 1 keyboard tracking (NRPN only)
- **Filter1 Envelope Amount**: Filter 1 envelope modulation
- **Filter2 Frequency**: Filter 2 cutoff frequency (with high-resolution LSB)
- **Filter2 Resonance**: Filter 2 resonance/Q factor
- **Filter2 Envelope Amount**: Filter 2 envelope modulation
- **Filter Overdrive**: Filter overdrive/saturation

### Amp Section (9 parameters)
- **Full ADSR Envelope** (EnvA): Attack, Decay, Sustain, Release
- **Volume**: Amplifier volume level
- **Pan**: Stereo pan position
- **Effect Sends**:
  - Chorus Send Level
  - Delay Send Level
  - Reverb Send Level

### ENVF Section (6 parameters)
- **Full ADSR Envelope**: Attack, Decay, Sustain, Release (for filter)
- **Depth A**: Envelope depth to destination A (with high-resolution LSB)
- **Depth B**: Envelope depth to destination B (with high-resolution LSB)
- **Destination A/B**: Routing targets (NRPN only)
- **Gate Length**: Envelope gate length (NRPN only)

### ENV2 Section (6 parameters)
- **Full ADSR Envelope**: Attack, Decay, Sustain, Release (general purpose)
- **Depth A**: Envelope depth to destination A (with high-resolution LSB)
- **Depth B**: Envelope depth to destination B (with high-resolution LSB)
- **Destination A/B**: Routing targets (NRPN only)
- **Gate Length**: Envelope gate length (NRPN only)

### LFO1 Section (4 parameters)
- **Speed**: LFO 1 speed/rate
- **Speed Multiplier**: LFO 1 speed multiplier
- **Depth A**: LFO depth to destination A (with high-resolution LSB)
- **Depth B**: LFO depth to destination B (with high-resolution LSB)
- **Additional NRPN**: Fade, Start Phase, Mode, Waveform, Destination A/B

### LFO2 Section (4 parameters)
- **Speed**: LFO 2 speed/rate
- **Speed Multiplier**: LFO 2 speed multiplier
- **Depth A**: LFO depth to destination A (with high-resolution LSB)
- **Depth B**: LFO depth to destination B (with high-resolution LSB)
- **Additional NRPN**: Fade, Start Phase, Mode, Waveform, Destination A/B

### Track Section (2 parameters)
- **Mute**: Track mute on/off
- **Track Level**: Individual track level control

## Key Features

- **Full NRPN Support**: All parameters include NRPN values
- **4-Voice Analog Polyphony**: True analog synthesis
- **Dual Oscillators per Voice**: Independent control with PWM
- **Dual Filters**: Independent frequency and resonance per filter
- **3 Envelopes**:
  - Amp (EnvA)
  - Filter (EnvF)
  - General-purpose (Env2) with dual destinations
- **Dual LFOs**: Each with dual modulation destinations
- **10 Performance Parameters**: Real-time assignable controls
- **High-Resolution Parameters**: Many parameters support CC LSB for fine control
- **Oscillator Sync**: With amount control
- **PWM**: Independent pulse width modulation on both oscillators
- **Built-in Effects**: Sends for Chorus, Delay, and Reverb
- **Vibrato**: Dedicated vibrato control with speed and depth

## File Reference

CSV Mapping: [Elektron-Analog-Four-MKII.csv](Elektron-Analog-Four-MKII.csv)

Manual: [Analog Four MKII User Manual](https://www.elektron.se/wp-content/uploads/2024/09/Analog-Four-MKII-User-Manual_ENG_OS1.51C_220204-1.pdf)
