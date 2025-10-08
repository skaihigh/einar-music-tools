# Elektron Analog Rytm MKII - MIDI CC Features

## Device Overview
The Elektron Analog Rytm MKII is a premium analog drum machine with sample playback, 8 tracks, comprehensive synthesis controls, Euclidean sequencer, and professional effects processing.

## MIDI Implementation Summary

**Total Parameters**: 99 CC mappings

## Feature Breakdown

### Trig Section (7 parameters)
- **Note**: MIDI note number
- **Velocity**: Note velocity value
- **Length**: Trig length/duration
- **Synth Trig**: Synth trigger mode
- **Sample Trig**: Sample trigger mode
- **ENV Trig**: Envelope trigger mode
- **LFO Trig**: LFO trigger mode

### Synth Section (8 parameters)
- **8 Machine-Dependent Parameters**: Varies based on selected drum machine type
  - Each parameter is specific to the active machine (BD Plastic, SD Acoustic, etc.)
  - Provides direct control over synthesis parameters per machine

### Sample Section (8 parameters)
- **Tune**: Sample pitch tuning
- **Fine Tune**: Sample fine pitch tuning
- **Bit Reduction**: Sample bit reduction/degradation effect
- **Slot**: Sample slot selection
- **Start**: Sample start point
- **End**: Sample end point
- **Loop**: Sample loop on/off
- **Level**: Sample playback level

### Filter Section (8 parameters)
- **Full ADSR Envelope**: Attack, Decay, Sustain, Release
- **Filter Frequency**: Cutoff frequency
- **Filter Resonance**: Resonance/Q factor
- **Filter Mode**: Filter mode/type selection
- **Filter Env Depth**: Envelope modulation depth

### Amp Section (8 parameters)
- **Envelope Controls**: Attack, Hold, Decay times
- **Volume**: Amplifier volume level
- **Pan**: Stereo pan position
- **Overdrive**: Amplifier overdrive/distortion
- **Effect Sends**:
  - Delay Send
  - Reverb Send

### LFO Section (8 parameters)
- **Speed**: LFO speed/rate
- **Multiplier**: LFO speed multiplier
- **Fade In/Out**: LFO fade time
- **Destination**: LFO modulation destination
- **Waveform**: LFO waveform selection
- **Start Phase**: LFO starting phase position
- **Trig Mode**: LFO trigger mode
- **Depth**: LFO modulation depth (high-resolution with CC MSB + LSB)

### Performance Section (12 parameters)
- **12 Assignable Performance Parameters**: Real-time performance controls
  - Freely assignable to various synthesis parameters
  - Ideal for live performance and automation

### Euclidean Sequencer Section (7 parameters)
- **Pulse Generator 1 & 2**: Euclidean pulse generators
- **Boolean Operator**: Logic operations between patterns
- **Rotation Generator 1 & 2**: Pattern rotation controls
- **Track Rotation**: Per-track rotation
- **Euclidean On/Off**: Global Euclidean sequencer toggle

### Kit Section (5 parameters)
- **Track Level**: Individual track level control
- **Track Mute**: Track mute on/off
- **Track Solo**: Track solo on/off
- **Machine Type**: Select drum machine type per track
- **Active Scene**: Scene selection

### FX Delay Section (8 parameters)
- **Time**: Delay time
- **Pingpong**: Pingpong delay mode
- **Stereo Width**: Stereo width control
- **Feedback**: Delay feedback amount
- **Highpass Filter**: HP filter cutoff
- **Lowpass Filter**: LP filter cutoff
- **Reverb Send**: Delay to reverb send
- **Mix Volume**: Delay wet/dry mix

### FX Reverb Section (7 parameters)
- **Predelay**: Reverb pre-delay time
- **Decay Time**: Reverb tail/decay time
- **Shelving Freq**: Shelving EQ frequency
- **Shelving Gain**: Shelving EQ gain
- **Highpass Filter**: HP filter cutoff
- **Lowpass Filter**: LP filter cutoff
- **Mix Volume**: Reverb wet/dry mix

### FX Distortion Section (5 parameters)
- **Amount**: Distortion amount/drive
- **Symmetry**: Distortion symmetry control
- **Delay Overdrive**: Delay overdrive amount
- **Delay Dist/Comp Routing**: Pre/post routing for delay
- **Reverb Dist/Comp Routing**: Pre/post routing for reverb

### FX Compressor Section (8 parameters)
- **Threshold**: Compressor threshold level
- **Attack Time**: Compressor attack time
- **Release Time**: Compressor release time
- **Makeup Gain**: Compressor makeup gain
- **Ratio**: Compression ratio
- **Sidechain EQ**: Sidechain EQ control
- **Dry/Wet Mix**: Compressor parallel processing
- **Output Volume**: Compressor output level

## Key Features

- **Full NRPN Support**: All parameters include NRPN values
- **Analog Drum Synthesis**: Multiple machine types per track
- **Sample Playback**: With bit reduction and loop controls
- **Advanced Euclidean Sequencer**: Algorithmic pattern generation
- **Comprehensive FX Section**: Delay, Reverb, Distortion, Compressor
- **12 Performance Parameters**: Real-time assignable controls
- **High-Resolution Parameters**: LFO depth with CC MSB + LSB
- **Flexible Routing**: Pre/post FX routing options
- **8 Tracks**: Independent control per track

## File Reference

CSV Mapping: [Elektron-Analog-Rytm-MKII.csv](Elektron-Analog-Rytm-MKII.csv)

Manual: [Analog Rytm MKII User Manual](https://www.elektron.se/wp-content/uploads/2025/01/Analog-Rytm-MKII-User-Manual_ENG_OS1.72_250130.pdf)
