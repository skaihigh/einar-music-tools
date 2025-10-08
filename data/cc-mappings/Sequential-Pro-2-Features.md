# Sequential Pro-2 - MIDI CC Features

## Device Overview
The Sequential Pro-2 is a monophonic analog synthesizer with 4 oscillators, dual filters, comprehensive modulation, a powerful step sequencer, and extensive effects processing capabilities.

## MIDI Implementation Summary

**Total Parameters**: 106 CC mappings (including headers)

## Feature Breakdown

### Oscillator Section (32 parameters)
- **4 Independent Oscillators** with per-oscillator controls:
  - **Pitch**: Coarse pitch tuning
  - **Fine Tune**: Fine pitch adjustment
  - **Level**: Oscillator output level
  - **Shape**: Waveform shaping control
  - **Shape Mod**: Shape modulation amount
  - **FM (Frequency Modulation)**: FM amount per oscillator
  - **AM (Amplitude Modulation)**: AM amount per oscillator
  - **Glide Amount**: Per-oscillator portamento
- **Osc 1 Sub Octave**: Sub-octave control for oscillator 1

### Filter Section (7 parameters)
- **Dual Filters**:
  - **Filter 1 Frequency**: Cutoff frequency
  - **Filter 1 Resonance**: Resonance/Q factor
  - **Filter 1 Key Amount**: Keyboard tracking
  - **Filter 2 Frequency**: Second filter cutoff
  - **Filter 2 Resonance**: Second filter resonance
  - **Filter 2 Key Amount**: Second filter keyboard tracking
- **Brightness**: Overall filter brightness control

### Envelope Section (14 parameters)
- **VCA Envelope** (Amplifier):
  - Attack, Decay, Sustain, Release
  - Delay time
  - Velocity amount
- **Filter Envelope**:
  - Attack, Decay, Sustain, Release
  - Delay time
  - Velocity amount
  - Amount (modulation depth)
  - Destination routing

### Effects Section (20 parameters)
- **4-Stage Delay System**:
  - **Delay 1-4**: Each with Time, Sync, Amount, Feedback
  - Independent control per delay stage
- **Distortion Variants**:
  - **Distortion Amount**: Primary distortion
  - **Girth**: Low-frequency emphasis
  - **Air**: High-frequency enhancement
  - **Hack**: Bit reduction/degradation
  - **Decimate**: Sample rate reduction
- **Feedback Controls**: Multiple feedback routing options

### Performance Section (6 parameters)
- **Mod Wheel**: Modulation wheel control
- **Breath**: Breath controller input
- **Foot Controller**: Foot pedal input
- **Expression**: Expression pedal control
- **Slider 1/2 Position**: Physical slider positions
- **Slider 1/2 Pressure**: Pressure-sensitive slider control

### Sequencer/Arpeggiator Section (6 parameters)
- **Mode**: Sequencer/arpeggiator mode selection
- **Range**: Arpeggiator octave range
- **Clock Division**: Tempo division settings
- **Auto Latch**: Automatic note latching
- **Repeats**: Note repeat functionality
- **Additional controls**: Step editing and pattern management

### Global Section (4 parameters)
- **Volume**: Master volume control
- **BPM**: Tempo control
- **Glide Mode**: Portamento mode setting
- **Program Volume**: Per-program volume offset

### System Section (6 parameters)
- **NRPN/RPN Handling**: Non-Registered Parameter Number support
- **Data Entry**: MSB/LSB data entry controls
- **Bank Select**: Program bank selection
- **Data Inc/Dec**: Increment/decrement controls
- **Program Change**: MIDI program change support

## Key Features

- **4-Oscillator Architecture**: Unique for a monophonic synth with independent FM/AM per oscillator
- **Dual Filters**: Two independent filter circuits with resonance and keyboard tracking
- **4-Stage Delay System**: Independent time, sync, amount, and feedback per stage
- **Multiple Distortion Algorithms**:
  - Girth (bass emphasis)
  - Air (treble enhancement)
  - Hack (bit crusher)
  - Decimate (sample rate reduction)
- **Pressure-Sensitive Sliders**: CC#16, CC#17 for expressive control
- **Advanced Arpeggiator**: Auto-latch and repeat functionality
- **Comprehensive Modulation**: Extensive routing and modulation options
- **CC Range**: 1-115 with non-continuous mapping
- **NRPN Support**: Full implementation for extended parameter access
- **Value Range**: Standard 0-127 for all CC parameters

## File Reference

CSV Mapping: [Sequential-Pro-2.csv](Sequential-Pro-2.csv)

Manual: Pro-2 Operation Manual v1.2
