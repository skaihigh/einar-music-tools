# MIDI CC Mapping Project

A comprehensive collection of MIDI Control Change (CC) mapping files for electronic music synthesizers and hardware. This project provides standardized CSV files containing complete MIDI implementation details for various synthesizers, making it easier for electronic music producers to integrate their hardware with DAWs and MIDI controllers.

## Project Overview

This project focuses on:
- Extracting MIDI CC information from manufacturer manuals
- Creating standardized CSV mapping files
- Documenting synthesizer features and capabilities
- Building a comprehensive library for the electronic music production community

## Supported Synthesizers

### Elektron

| Device | Parameters | Type | CSV | Features |
|--------|-----------|------|-----|----------|
| **Analog Heat** | 40 | Analog Distortion/Effects | [CSV](data/cc-mappings/Elektron-Analog-Heat.csv) | [Features](data/cc-mappings/Elektron-Analog-Heat-Features.md) |
| **Digitone** | 70 | FM Synthesizer | [CSV](data/cc-mappings/Elektron-Digitone.csv) | [Features](data/cc-mappings/Elektron-Digitone-Features.md) |
| **Analog Rytm MKII** | 99 | Analog Drum Machine | [CSV](data/cc-mappings/Elektron-Analog-Rytm-MKII.csv) | [Features](data/cc-mappings/Elektron-Analog-Rytm-MKII-Features.md) |
| **Analog Four MKII** | 72 | Analog Synthesizer | [CSV](data/cc-mappings/Elektron-Analog-Four-MKII.csv) | [Features](data/cc-mappings/Elektron-Analog-Four-MKII-Features.md) |

### Sequential

| Device | Parameters | Type | CSV | Features |
|--------|-----------|------|-----|----------|
| **Pro-2** | 106 | Monophonic Analog Synthesizer | [CSV](data/cc-mappings/Sequential-Pro-2.csv) | [Features](data/cc-mappings/Sequential-Pro-2-Features.md) |

## Quick Start

### Using the CSV Files

Each CSV file follows a standardized format:

```csv
manufacturer,device,section,parameter_name,parameter_description,cc_msb,cc_lsb,cc_min_value,cc_max_value,nrpn_msb,nrpn_lsb
```

**Column Descriptions:**
- `manufacturer`: Device manufacturer (e.g., Elektron, Sequential)
- `device`: Device model name
- `section`: Functional section (e.g., Filter, LFO, Amp)
- `parameter_name`: Short parameter name
- `parameter_description`: Detailed parameter description
- `cc_msb`: CC number (MSB - Most Significant Byte)
- `cc_lsb`: CC LSB for high-resolution parameters (if applicable)
- `cc_min_value`: Minimum value (typically 0)
- `cc_max_value`: Maximum value (typically 127)
- `nrpn_msb`: NRPN MSB value (if applicable)
- `nrpn_lsb`: NRPN LSB value (if applicable)

### Example Usage

Import the CSV files into:
- **DAWs**: Ableton Live, Logic Pro, FL Studio, Bitwig Studio
- **MIDI Controllers**: Map hardware controls to synth parameters
- **Max/MSP, Pure Data**: Create custom control interfaces
- **Programming Projects**: Parse CSV for MIDI automation scripts

## Project Structure

```
.
├── README.md                           # This file
├── PROJECT_REPORT.md                   # Detailed project documentation
├── .claude/
│   └── instructions.md                 # Claude AI instructions for this project
├── .github/
│   └── copilot-instructions.md         # Development guidelines
├── data/
│   └── cc-mappings/                    # MIDI CC mapping files
│       ├── Elektron-Analog-Heat.csv
│       ├── Elektron-Analog-Heat-Features.md
│       ├── Elektron-Digitone.csv
│       ├── Elektron-Digitone-Features.md
│       ├── Elektron-Analog-Rytm-MKII.csv
│       ├── Elektron-Analog-Rytm-MKII-Features.md
│       ├── Elektron-Analog-Four-MKII.csv
│       ├── Elektron-Analog-Four-MKII-Features.md
│       ├── Sequential-Pro-2.csv
│       └── Sequential-Pro-2-Features.md
└── manuals/                            # Source PDF manuals (downloaded)
```

## Device Highlights

### Elektron Analog Heat
Professional analog distortion processor with 8 circuit types, comprehensive modulation (ENV, LFO), dual destinations, and CV/Expression inputs.

### Elektron Digitone
8-voice FM synthesizer with 8 algorithms, dual LFOs, complete envelope control, and built-in effects (Chorus, Delay, Reverb).

### Elektron Analog Rytm MKII
Premium analog drum machine with 8 tracks, sample playback, Euclidean sequencer, 12 performance parameters, and comprehensive FX section.

### Elektron Analog Four MKII
4-voice analog synthesizer with dual oscillators, dual filters, 3 envelopes, dual LFOs, and 10 performance parameters for expressive control.

### Sequential Pro-2
Monophonic analog powerhouse with 4 oscillators, dual filters, 4-stage delay system, multiple distortion algorithms, and pressure-sensitive sliders.

## MIDI Implementation Features

### Standard Features (All Devices)
- ✅ CC (Control Change) mapping
- ✅ NRPN (Non-Registered Parameter Numbers) support
- ✅ Standard value range: 0-127
- ✅ Organized by functional sections

### Advanced Features (Select Devices)
- 🎛️ **High-Resolution Parameters**: CC MSB + LSB support (Analog Four MKII, Analog Rytm MKII)
- 🎯 **Dual Modulation Destinations**: LFO and Envelope routing (Analog Heat, Analog Four MKII)
- 🎵 **Performance Controls**: Assignable parameters for live use
- 🔄 **Euclidean Sequencing**: Algorithmic pattern generation (Analog Rytm MKII)
- 🎹 **FM Synthesis**: Multiple algorithms and operators (Digitone)

## Contributing

This project welcomes contributions! To add a new synthesizer mapping:

1. Obtain the official manufacturer manual (PDF)
2. Extract MIDI CC implementation tables
3. Create CSV file following the standard format
4. Add feature documentation in markdown
5. Update this README with device information

## Methodology

### Extraction Workflow

1. **PDF Processing**: Use `pdftotext` to extract text from manuals
2. **Pattern Matching**: Grep for MIDI implementation sections
3. **Data Validation**: Cross-reference with MIDI specification
4. **Manual Curation**: Add descriptions and categorization
5. **Format Standardization**: Convert to CSV structure

### Tools Used

- **Poppler** (`pdftotext`): PDF text extraction
- **Grep**: Pattern matching and filtering
- **Manual Analysis**: Parameter description and categorization

## Resources

### MIDI Standards
- [MIDI 1.0 Specification](https://www.midi.org/specifications)
- [General MIDI Level 1](https://www.midi.org/specifications/midi1-specifications/general-midi-specifications)

### Manufacturer Documentation
- [Elektron Support](https://www.elektron.se/support/)
- [Sequential Documentation](https://www.sequential.com/support/)

## Project Documentation

For detailed project history, methodology, and technical insights, see:
- [PROJECT_REPORT.md](PROJECT_REPORT.md) - Complete project documentation
- [.claude/instructions.md](.claude/instructions.md) - AI development context

## Use Cases

### Music Production
- Map MIDI controllers to hardware synthesizer parameters
- Create DAW controller templates for seamless integration
- Automate complex parameter changes in your productions

### Live Performance
- Build custom control surfaces for live shows
- Create performance-optimized MIDI routing
- Automate scene changes and parameter morphing

### Development
- Build MIDI control software and applications
- Create web-based synthesizer controllers
- Develop Max/MSP or Pure Data patches

### Education
- Learn MIDI implementation details
- Understand synthesizer architecture
- Study parameter organization and routing

## Future Development

### Planned Additions
- Additional Elektron devices (Octatrack, Syntakt, Digitakt)
- Sequential Prophet series (Prophet-5, Prophet-6, OB-6)
- Moog synthesizers (Subsequent, Matriarch, DFAM)
- Arturia synthesizers (MiniBrute, MatrixBrute)

### Feature Enhancements
- JSON format exports
- MIDI file format conversions
- DAW-specific template generators
- Web-based visualization tools
- Validation scripts for CSV format compliance

## License

This project is intended for educational and personal use. All synthesizer names, trademarks, and specifications are property of their respective manufacturers.

## Acknowledgments

- **Elektron** for comprehensive MIDI implementation documentation
- **Sequential** for detailed parameter specifications
- The electronic music production community for inspiration and support

---

**Version**: 1.0
**Last Updated**: 2025
**Maintained By**: EinarProjects

For questions, issues, or suggestions, please open an issue in the project repository.
