# Ender-3 V3 SE OrcaSlicer Profile

This repository contains the currently retained OrcaSlicer configuration for the Creality Ender-3 V3 SE.

## Current configuration

- Printer preset: `M-Creality Ender-3 V3 SE 0.4 nozzle`
- Nozzle: 0.4 mm brass
- Extruder: Direct drive
- Filament preset: `Polymaker-PETG-Ender3v3se-0.4-microswiss-0.4-hyper-hardened`
- Process preset: `M-Testing-prints-0.20mm Standard @Creality Ender3V3SE 0.4`
- Slicer profile format version: OrcaSlicer 2.3.2.89

## Repository contents

The printer bundle directory contains only the retained printer, filament, and process presets, plus `bundle_structure.json`.

## Calibration baseline

This repository is the starting point for the next calibration pass. Preserve the current profiles as the baseline. Record each calibration change and its observed print result before changing another variable.

The immediate investigation is excess material protruding at the Z-seam. Do not assume a correction or change flow, retraction, wipe, or pressure-advance settings without documenting the baseline and test result first.
