---
layout: default
title: Home
---

# MIDI CC Mapping Library

A comprehensive collection of MIDI Control Change (CC) mapping files for electronic music synthesizers and hardware. Standardized CSV files with complete MIDI implementation details.

---

## Supported Synthesizers

### Elektron

<div class="device-grid">

#### Analog Heat
**Type:** Analog Distortion/Effects Processor
**Parameters:** 40 CC mappings
[📄 CSV File](https://github.com/skaihigh/einar-music-tools/blob/main/data/cc-mappings/Elektron-Analog-Heat.csv) | [📋 Features](analog-heat)

---

#### Digitone
**Type:** 8-Voice FM Synthesizer
**Parameters:** 70 CC mappings
[📄 CSV File](https://github.com/skaihigh/einar-music-tools/blob/main/data/cc-mappings/Elektron-Digitone.csv) | [📋 Features](digitone)

---

#### Analog Rytm MKII
**Type:** Analog Drum Machine
**Parameters:** 99 CC mappings
[📄 CSV File](https://github.com/skaihigh/einar-music-tools/blob/main/data/cc-mappings/Elektron-Analog-Rytm-MKII.csv) | [📋 Features](analog-rytm-mkii)

---

#### Analog Four MKII
**Type:** 4-Voice Analog Synthesizer
**Parameters:** 72 CC mappings
[📄 CSV File](https://github.com/skaihigh/einar-music-tools/blob/main/data/cc-mappings/Elektron-Analog-Four-MKII.csv) | [📋 Features](analog-four-mkii)

</div>

### Sequential

<div class="device-grid">

#### Pro-2
**Type:** Monophonic Analog Synthesizer
**Parameters:** 106 CC mappings
[📄 CSV File](https://github.com/skaihigh/einar-music-tools/blob/main/data/cc-mappings/Sequential-Pro-2.csv) | [📋 Features](pro-2)

</div>

---

## Quick Start

### CSV File Format

Each CSV file follows this standardized structure:

```csv
manufacturer,device,section,parameter_name,parameter_description,cc_msb,cc_lsb,cc_min_value,cc_max_value,nrpn_msb,nrpn_lsb
```

### Usage Examples

**Import into DAWs:**
- Ableton Live
- Logic Pro
- FL Studio
- Bitwig Studio

**MIDI Controllers:**
- Map hardware controls to synth parameters
- Create custom control surfaces

**Development:**
- Parse CSV for MIDI automation scripts
- Build custom control interfaces
- Max/MSP and Pure Data patches

---

## Features

✅ **Standardized Format** - Consistent CSV structure across all devices
✅ **NRPN Support** - Full Non-Registered Parameter Number implementation
✅ **Detailed Documentation** - Parameter descriptions and feature lists
✅ **Organized by Section** - Logical grouping (Oscillators, Filters, LFO, etc.)
✅ **Open Source** - Free to use for the music production community

---

## Resources

- [📦 GitHub Repository](https://github.com/skaihigh/einar-music-tools)
- [📖 Full Documentation](https://github.com/skaihigh/einar-music-tools/blob/main/README.md)
- [📝 Project Report](https://github.com/skaihigh/einar-music-tools/blob/main/PROJECT_REPORT.md)

---

## Contributing

Want to add your synthesizer to the library? Contributions are welcome!

1. Extract MIDI CC information from the manual
2. Create CSV file following the standard format
3. Add feature documentation
4. Submit a pull request

---

## Use Cases

### Music Production
Map MIDI controllers to hardware synthesizer parameters and create DAW controller templates.

### Live Performance
Build custom control surfaces and automate scene changes for live shows.

### Development
Build MIDI control software, web-based controllers, or Max/MSP patches.

### Education
Learn MIDI implementation details and understand synthesizer architecture.

---

<div class="footer">
  <p><strong>Einar Music Tools</strong> | Making hardware integration easier for electronic music producers</p>
  <p><a href="https://github.com/skaihigh/einar-music-tools">View on GitHub</a></p>
</div>
