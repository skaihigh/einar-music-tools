# Claude Instructions for EinarProjects

This file provides permanent instructions for Claude when working in this codebase.

## Project Overview

This is an electronic music production project focused on MIDI format transformations and CC (Control Change) mappings. The primary goal is to create tools and utilities for converting between different MIDI formats and standardizing CC mappings across various synthesizers and hardware devices.

**Main Purpose:**

- Transform MIDI data between different file formats (MIDI → CSV, CSV → MIDI, etc.)
- Create standardized CC mapping files for synthesizers and hardware
- Parse and extract CC information from manufacturer manuals and specifications
- Build utilities for electronic music producers to manage their hardware configurations

**Target Users:**

- Electronic music producers using multiple synthesizers
- MIDI developers and researchers
- Hardware manufacturers creating CC mapping documentation

**Key Domain Concepts:**

- MIDI (Musical Instrument Digital Interface) protocol and file formats
- CC (Control Change) messages for parameter automation (values 0-127)
- Program Change messages for preset/patch selection
- SysEx (System Exclusive) messages for device-specific data
- General MIDI standard compliance
- MIDI channels (1-16)
- CSV format for human-readable CC mappings

## Architecture & Structure

The project is organized around MIDI data transformation and CC mapping management:

**Expected Structure:**

```
src/
├── parsers/       # MIDI file parsers and format readers
├── transformers/  # Format conversion utilities (MIDI ↔ CSV ↔ JSON)
├── mappers/       # CC mapping generators and validators
├── extractors/    # Manual/PDF data extraction tools
├── validators/    # MIDI standard compliance checkers
└── types/         # MIDI message and CC mapping type definitions

data/
├── cc-mappings/   # CSV files with CC mappings for different devices
├── manuals/       # Source manuals and documentation
└── templates/     # CSV templates and format specifications

scripts/
├── extract-cc/    # Scripts to extract CC info from manuals
├── convert/       # Batch conversion utilities
└── validate/      # Format validation scripts
```

**Data Flow:**

1. Extract CC information from manufacturer manuals (PDF/web sources)
2. Parse and structure CC data according to standardized CSV format
3. Validate against MIDI standards and device specifications
4. Generate transformation scripts for format conversion
5. Create utilities for producers to use mappings with their DAWs

## Development Guidelines

### When Adding Features

- Follow the modular structure (parsers, transformers, mappers, extractors, validators)
- Consider MIDI standard compliance in all implementations
- Validate against manufacturer specifications
- Use standardized CSV formats for CC mappings
- Keep code modular and testable

### When Working With MIDI Data

**MIDI Protocol Constraints:**
- CC values: 0-127 (7-bit)
- MIDI channels: 1-16 (or 0-15 in some contexts)
- Note values: 0-127
- Velocity values: 0-127
- Tempo: typically 1-999 BPM
- Time signature: numerator and denominator

**Best Practices:**
- Respect MIDI protocol constraints
- Handle edge cases in format conversions
- Preserve timing and velocity information
- Validate message structure and ordering
- Document MIDI-specific assumptions
- Provide clear error messages for validation failures
- Reference manufacturer specs when implementing device-specific features

### File Organization

- Place parsers in `src/parsers/`
- Place format converters in `src/transformers/`
- Place CC mapping logic in `src/mappers/`
- Place data extraction tools in `src/extractors/`
- Place validation logic in `src/validators/`
- Place type definitions in `src/types/`
- Store CC mapping data in `data/cc-mappings/`

### Code Patterns

- Use TypeScript for type safety with MIDI data structures
- Implement proper error handling for invalid MIDI data
- Validate all MIDI messages against protocol specifications
- Use descriptive names for CC parameters (not just numbers)
- Comment device-specific quirks and limitations
- Include manufacturer references in comments

### Testing

- Test with valid and invalid MIDI data
- Test boundary conditions (0, 127, channel limits)
- Test format conversions in both directions
- Validate against MIDI standard specifications
- Include test fixtures with real-world MIDI files

## Common MIDI Tasks

### Parsing MIDI Files

- Use established MIDI libraries when possible
- Handle different MIDI file formats (SMF 0, 1, 2)
- Parse track chunks, tempo maps, and time signatures
- Extract CC messages, Program Changes, and SysEx

### CC Mapping Format

Standard CSV format for CC mappings:
```
CC Number, Parameter Name, Min Value, Max Value, Default, Description
1, Modulation Wheel, 0, 127, 0, Controls vibrato/modulation depth
7, Volume, 0, 127, 100, Master volume control
```

### Format Conversions

- Maintain data integrity during conversions
- Preserve all MIDI events and timing
- Handle format-specific features gracefully
- Document any lossy conversions

### Validation

- Check MIDI standard compliance
- Verify CC number ranges (0-127)
- Validate channel assignments (1-16)
- Check for malformed messages
- Verify timing and delta-time calculations

## Key References

- MIDI 1.0 Specification
- General MIDI Level 1 specification
- Manufacturer-specific CC implementation guides
- DAW integration documentation

## Notes for Claude

- Always validate MIDI data against protocol specifications
- Be aware of manufacturer-specific implementations and quirks
- Consider cross-platform compatibility (Windows, macOS, Linux)
- Think about real-world use cases for electronic music producers
- Prioritize data integrity in transformations
- Make error messages helpful for musicians, not just developers

---

*This file is read by Claude Code to understand the project context and conventions. Keep it updated as the project evolves.*
