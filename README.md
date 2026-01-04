# SVG Optimizer

A bash script for optimizing SVG files using SVGO with safe configuration settings for web and Flutter applications.

## Features

- Interactive mode selection (overwrite original files or create suffixed copies)
- Safe optimization settings that preserve visual fidelity
- Batch processing of multiple files and directories
- Automatic dependency checking
- Responsive sizing support (removes fixed dimensions)

## Prerequisites

- Node.js
- npm
- SVGO (`sudo npm install -g svgo`)

## Installation

1. Make the script executable:
   ```bash
   chmod +x svg_optimizer
   ```

2. Install SVGO globally:
   ```bash
   sudo npm install -g svgo
   ```

## Usage

```bash
# Optimize a single file
./svg_optimizer path/to/file.svg

# Optimize multiple files
./svg_optimizer file1.svg file2.svg

# Optimize all SVG files in a directory
./svg_optimizer path/to/directory/

# Optimize files in multiple locations
./svg_optimizer path/to/file.svg path/to/directory/
```

## Configuration

The script uses an embedded SVGO configuration that:
- Preserves floating point precision for shape fidelity
- Removes metadata and design tool artifacts
- Sorts attributes for better compression
- Makes SVGs responsive by removing fixed dimensions

## Modes

- **Overwrite**: Replaces original files with optimized versions
- **Suffix**: Creates new files with `-optimized` suffix (e.g., `icon-optimized.svg`)

## Safety

This script uses conservative optimization settings that are safe for:
- Web applications
- Flutter applications
- Icons and graphics where visual fidelity is important