# CoreXY Mechanical Reference Designs

[Home](Home)

## Overview

This page records two historical CoreXY mechanical-design collections retained as MXPNP reference material. They are intended for DIY study, modification, and experimentation only.

## Status

- `LEGACY`
- `EXPERIMENTAL`
- `UNTESTED`

Author assessment: practical suitability is limited. These designs are not presented as validated machine designs and are not recommended for direct production use.

## Reference Collections

### CoreXY Base Design

Local archive: `Mechanical Design/萌新的corexy贴片机.zip` (approximately 348.7 MiB).

The archive contains a CoreXY mechanical-design collection with STEP and SolidWorks part/reference files, plus component and feeder-related material. Some material appears to be third-party reference content; its original attribution and license information must be retained where applicable.

### CoreXY Yamaha CL Version

Local archive: `Mechanical Design/萌新的corexy贴片机 雅马哈cl版本.zip` (approximately 94.5 MiB).

This variation adds Yamaha CL feeder and base-plate reference material, including STEP, STL, and SolidWorks assembly/part files. It is a separate historical variant, not a validated upgrade path for the base design.

## Distribution Notes

The 348.7 MiB base-design archive exceeds GitHub's 100 MiB normal Git-file limit and must not be committed as an ordinary Git blob. The 94.5 MiB archive is below that hard limit, but large compressed archives are still unsuitable for normal Git history.

For publication, prefer a GitHub Release asset for each archive, then link the release assets from this page. A separate immutable file host is also acceptable when it provides a stable public URL. Publish a SHA-256 checksum with every archive and keep this page limited to the design description, download link, checksum, and known limitations.

Git LFS is possible, but it adds storage and bandwidth quota management for public downloads. It is less convenient for occasional archive users than release assets.

## Known Limitations

No assembly validation, motion-performance record, safety review, calibration procedure, parts list, or compatibility statement with current MXPNP hardware or software is provided. Users must independently verify all mechanical interfaces, loads, motion geometry, fasteners, electrical integration, and safety before any use.

## Contact

For uncertain or archive-specific information, contact `1025971921@qq.com`.

## Current Status

Retained as DIY-only legacy reference material.