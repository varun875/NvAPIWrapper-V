# Changelog

All notable changes to this fork are documented in this file.

## [Unreleased]

### Added
- Driver-first GPU power telemetry: optional NVML watt readings matched by PCI
  identity, independent power limits, diagnostics, and `GPUPowerValue` provenance.
- `GPUPowerTelemetryOptions` for NVML enablement, explicit board/GPU references,
  and opt-in model-level TDP estimates (`AllowReferenceDatabaseEstimates` is off
  by default).
- Unit tests for power telemetry, NVML matching, and realtime monitor sample
  history. The suite currently has 219 tests.

### Changed
- Power snapshots and `TryGetBoardPowerUsageInWatts` prefer direct driver watts
  and leave unavailable fields empty instead of assuming a default limit.
- Realtime monitor statistics skip unavailable power samples.
- GPU power spec matching and validation hardened for laptop and data-center names.
- Retargeted the library, sample, and code generator from `net6.0` to `net8.0`.
  Tests and the realtime monitor were already on `net8.0`.
- Publish workflow now installs the .NET 8 SDK.

### Notes
- Library language version remains C# `9.0`.
- Published NuGet package remains `9.0.4` until the next tagged release.
- Consumers of the next package will need .NET 8 or later.
- No breaking changes to the library API surface.

### Packaging
- Package ID: `Varun.NvAPIWrapper.Net`
- Current package version: `9.0.4`
- Current library target framework: `net8.0`

## [9.0.4] - 2026-09-09

### Fixed
- `GPUPowerSpecDatabase` longest-pattern-first matching: laptop GPU names
  (e.g. "RTX 4090 Laptop GPU") previously matched the desktop entry.
- Added a bare `H100` fallback entry (700W Hopper) alongside the SXM/PCIe/NVL variants.
- Silenced all 41 CS1591 missing-XML-doc warnings across fan cooler V1 structs,
  thermal cooler APIs, monitor capability properties, and `ToString()` overrides.

### Changed
- Test project (`NvAPIWrapper.Tests`) retargeted from `net6.0` to `net8.0`;
  151 tests passing with zero build warnings.
- Nullable annotations on `GPUPowerSpecDatabase.TryGetSpec`/`GetDefaultTDP` and
  `GPUFamilyClassifier.DetectFamily`.
- Consolidated six overlapping 9.0.2 summary docs into `RELEASE_NOTES_9.0.x.md`.
- Removed `Icon.psd` (Photoshop source) from git tracking; `*.psd` and
  `.commandcode/` added to `.gitignore`.

### Notes
- No breaking changes to the library API surface.

### Packaging
- Package ID: `Varun.NvAPIWrapper.Net`
- Current package version: `9.0.4`
- Current library target framework: `net6.0`

## [9.0.3] - 2026-09-09

### Added
- New unit test project (`NvAPIWrapper.Tests`) with 60+ tests covering
  `GPUPowerSpecDatabase`, `GPUFamilyClassifier`, and enum value coverage.

### Notes
- No breaking changes to the library API surface.
- Release build validated successfully.

### Packaging
- Package ID: `Varun.NvAPIWrapper.Net`
- Current package version: `9.0.3`
- Current library target framework: `net6.0`

## [9.0.2] - 2026-03-08

### Changed
- Aligned the maintained library target framework to `net6.0`.
- Hardened nullable contracts and null-handling across core wrapper models and APIs.
- Improved GPU telemetry and fallback behavior in power, thermal, and usage paths.
- Expanded GPU power spec matching and thread-safety improvements.
- Added shared capability-unavailable handling to reduce unsupported-feature failures.

### Packaging
- Package ID: `Varun.NvAPIWrapper.Net`
- Current package version: `9.0.2`
- Current library target framework: `net6.0`

## [0.9.0] - 2025-02-11

### Added
- Initial modernization wave for newer RTX families and updated GPU enum coverage.
- Additive API improvements focused on capability-first `Try*` usage patterns.

### Notes
- This entry is preserved for historical context from earlier fork documentation.
