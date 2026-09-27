# Six-Axis Pick-and-Place Mainboard

[Home](Home)

## Overview

This archived collection is named `萌新的六轴贴片机主板` (six-axis pick-and-place mainboard). It contains a custom MX-PNP PCB project and a Marlin firmware tree configured for `BOARD_MX_PNP_6AXIS`.

## Status

- `LEGACY`
- Recent test or deployment status: unknown.

## Historical Context

The directory name identifies this as a six-axis MXPNP board collection. The available material does not establish its adoption date, production use, or the design that replaced it.

## Hardware

The `MX-6轴主板/硬件/` directory contains PCB, schematic, project, and library source/reference files, plus an HTML PCB export. A usage document and a `FLY_D5.pdf` reference file are also present in the collection.

## Firmware

`MX-6轴主板/6轴/MX_6AXIS/` contains a Marlin 2.1 source tree. Its PlatformIO configuration selects the `STM32F103VE` environment and the Marlin configuration selects `BOARD_MX_PNP_6AXIS`. The collection also includes `Marlin-2.1.2.5.zip` and `MKS-Robin-Nano-V2.X-master.zip`.

## Files

Expected repository path: `hardware/萌新的六轴贴片机主板/`

Currently available locally:

- PCB, schematic, project, and library source/reference files
- HTML PCB export
- Marlin firmware source and archived source packages
- Usage document and PDF reference material

Gerber, drill, BOM, and pick-and-place files were not identified during the initial review.

## Known Limitations

The archive does not provide a recent verification record, manufacturing validation, or a compatibility statement for current MXPNP hardware or software.

## Current Status

Retained as a legacy reference. Whether it is superseded by a particular later design is not established by the material reviewed.