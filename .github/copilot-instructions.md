# Copilot Instructions

This file provides guidance for AI coding agents working in this codebase.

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
- CC (Control Change) messages for parameter automation
- Program Change messages for preset/patch selection
- SysEx (System Exclusive) messages for device-specific data
- General MIDI standard compliance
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

## Development Workflows

<!-- TODO: Add specific commands and processes -->

Document essential commands that aren't obvious from file inspection:

### Setup & Dependencies

```bash
# Add actual setup commands when available
npm install
# or yarn install
# or other package manager
```

### Testing

```bash
# Add test commands when implemented
npm test
# npm run test:unit
# npm run test:integration
```

### Building & Deployment

```bash
# Add build/deployment commands
npm run build
# npm run deploy
```

## Coding Conventions

<!-- TODO: Document patterns as they emerge in the codebase -->

Key patterns and conventions specific to this project:

### File Organization

- Naming conventions for files and directories
- Where to place new components/modules
- Import/export patterns

### Code Patterns

- Error handling approaches
- State management patterns
- API interaction patterns
- Component composition strategies

### Configuration

- Environment variable usage
- Configuration file patterns
- Feature flag implementations

## Integration Points

<!-- TODO: Document external dependencies and APIs -->

Key external integrations and dependencies:

- Third-party APIs and their usage patterns
- Database schemas and ORM patterns
- Authentication/authorization flows
- External service configurations

## Key Files & Directories

<!-- TODO: Reference important files as they're created -->

Essential files that exemplify important patterns:

- `package.json` - Dependencies and scripts
- Configuration files (when added)
- Key component examples
- Test file examples

## Common Tasks

<!-- TODO: Add project-specific examples -->

Frequent development tasks with specific examples:

- Adding new features
- Modifying existing components
- Database migrations (if applicable)
- API endpoint creation
- Testing strategies

---

_This file should be updated as the project grows to reflect actual patterns and conventions used in the codebase._
