## <img src="NvAPIWrapper/Icon.png" width="24" alt="NvAPIWrapper"> NvAPIWrapper-V (Modernized NVIDIA NVAPI Wrapper)

[![NuGet](https://img.shields.io/nuget/v/Varun.NvAPIWrapper.Net?logo=nuget&label=NuGet)](https://www.nuget.org/packages/Varun.NvAPIWrapper.Net/)
[![Downloads](https://img.shields.io/nuget/dt/Varun.NvAPIWrapper.Net?logo=nuget&label=Downloads)](https://www.nuget.org/packages/Varun.NvAPIWrapper.Net/)

Fork of [falahati/NvAPIWrapper](https://github.com/falahati/NvAPIWrapper) with safe modernization work focused on newer NVIDIA drivers/GPUs and better fallback behavior on older systems.

- Repository: `https://github.com/varun875/NvAPIWrapper-V`
- Package ID: `Varun.NvAPIWrapper.Net`
- Published NuGet version: `9.0.4`
- Package version in this repo: `9.0.4`
- Published NuGet `9.0.4` targets `net6.0`
- Library target framework in this repo: `net8.0`
- Library language version: C# `9.0`

`master` also contains unreleased driver-first GPU power telemetry and the `net8.0` retarget. That work is documented below and is not in the published `9.0.4` package. The next tagged package will require .NET 8 or later.

## What Changed In This Fork

### 1. R580-era modern function mappings added
Modern IDs and delegates were wired for:

- `NvAPI_GPU_GetGspFeatures`
- `NvAPI_GPU_NVLINK_GetCaps`
- `NvAPI_SYS_GetDisplayDriverInfo`
- `NvAPI_SYS_GetPhysicalGPUs`
- `NvAPI_SYS_GetLogicalGPUs`
- `NvAPI_RegisterRiseCallback`
- `NvAPI_RequestRise`
- `NvAPI_UninstallRise`

### 2. Safe capability-first APIs (`Try*`) added
New `Try*` wrappers were added so unsupported drivers/GPUs do not throw in common telemetry paths:

- `GPUApi.TryGetGSPInfo`
- `GPUApi.TryGetNVLinkCaps`
- `GPUApi.TryGetPhysicalGPUHandleData`
- `GPUApi.TryGetLogicalGPUHandleData`
- `GPUApi.TryClientPowerTopologyGetStatus`
- `GPUApi.TryClientPowerPoliciesGetStatus`
- `GPUApi.TryClientPowerPoliciesGetInfo`
- `GPUApi.TryGetPerformancePoliciesStatus`
- `GPUApi.TryGetPerformanceDecreaseInfo`
- `GPUApi.TryGetCurrentPerformanceState`
- `GeneralApi.TryGetDisplayDriverInfo`
- `NVIDIA.TryGetDisplayDriverInfo`

### 3. High-level GPU improvements

- `PhysicalGPU.GetPhysicalGPUs()` and `LogicalGPU.GetLogicalGPUs()` now try modern metadata enumeration first, then fall back to legacy enumeration.
- Added `PhysicalGPU.GSPFirmwareVersion`
- Added `PhysicalGPU.NVLinkCapabilities`
- Added `PhysicalGPU.IsNVLinkSupported`
- Added power telemetry snapshot support:
  - `PhysicalGPU.TryGetPowerTelemetrySnapshot(out GPUPowerTelemetrySnapshot?)`
  - `PhysicalGPU.TryGetPowerTelemetrySnapshot(GPUPowerTelemetryOptions, out GPUPowerTelemetrySnapshot?)`
  - `PhysicalGPU.TryGetEstimatedBoardPowerUsageInWatts(...)`
  - `PhysicalGPU.TryGetEstimatedGPUPowerUsageInWatts(...)`
- Added safe thermal/usage helpers:
  - `GPUThermalInformation.TryGetCurrentThermalLevel(...)`
  - `GPUThermalInformation.TryGetThermalSensors(...)`
  - `GPUUsageInformation.TryGetUtilizationDomainsStatus(...)`
  - `GPUUsageInformation.TryGetDynamicPerformanceStatesEnabled(...)`
  - `GPUPowerTopologyInformation.TryGetPowerTopologyEntries(...)`
  - `GPUPowerTopologyInformation.TryGetPowerUsageInPercent(...)`
  - `GPUPowerTopologyInformation.TryGetBoardPowerUsageInWatts(...)`
  - `GPUPowerTopologyInformation.TryGetEstimatedPowerUsageInWatts(...)`

### 4. Updated enum coverage for modern GPU reporting

- Memory: `GDDR6`, `GDDR6X`, `GDDR7`, `HBM2`, `HBM2e`, `HBM3`, `HBM3e`, `LPDDR5`, `DDR5`
- PCIe: `PCIe4`, `PCIe5` (plus display formatting updates)
- System: `Workstation`, `DataCenter`, `Hyperscale`, `Edge`
- Public clock domains: `BaseClock`, `VideoEncode`, `Tensor`, `Display`
- Voltage domains: `PCIeCore`, `SOCCore`, `Memory`
- Cooler types: `AIOLiquid`, `Passive`, `Immersion`

### 5. Packaging metadata modernized for NuGet

- Uses modern package metadata:
  - `<license type="file">`
  - `<icon>`
  - `<readme>`
- Package includes:
  - `LICENSE`
  - `README.md`
  - `Icon.png`

## Quick Start

```csharp
using NvAPIWrapper;
using NvAPIWrapper.GPU;

NVIDIA.Initialize();

foreach (var gpu in PhysicalGPU.GetPhysicalGPUs())
{
    Console.WriteLine(gpu.FullName);

    // Modern capability data with safe fallback behavior
    Console.WriteLine($"GSP FW: {gpu.GSPFirmwareVersion ?? "N/A"}");
    Console.WriteLine($"NVLink supported: {gpu.IsNVLinkSupported}");

    // Power telemetry snapshot (when available)
    if (gpu.TryGetPowerTelemetrySnapshot(out var snapshot) && snapshot != null)
    {
        Console.WriteLine($"Board power: {snapshot.BoardPower}");
        Console.WriteLine($"Board power %: {snapshot.BoardPowerUsageInPercent}");
        Console.WriteLine($"GPU power %: {snapshot.GPUPowerUsageInPercent}");
    }
}

NVIDIA.Unload();
```

## Power In Watts

Power snapshots prefer direct NVML watt readings for the matched physical GPU. Each watt value carries provenance through `GPUPowerValue`:

- `Source` is `NVML`, `UserProvided`, `ReferenceDatabase`, or `Unavailable`
- `IsEstimated` is true when watts were derived from an NVAPI percentage and a reference limit

Estimation is opt-in. By default, model-level TDP database values are not used. To estimate when NVML is unavailable, pass `GPUPowerTelemetryOptions`:

```csharp
var options = new GPUPowerTelemetryOptions(
    boardPowerReferenceInWatts: 450,
    allowReferenceDatabaseEstimates: false);

if (gpu.TryGetPowerTelemetrySnapshot(options, out var snapshot) && snapshot != null)
{
    Console.WriteLine(snapshot.BoardPower);
}
```

NVAPI still reports many power fields as percentages. The older helpers `TryGetEstimatedBoardPowerUsageInWatts` and `TryGetEstimatedGPUPowerUsageInWatts` convert a caller-supplied limit with:

`powerPercent * providedPowerLimitWatts / 100`

Those helpers remain estimates. Inspect `BoardPower.IsEstimated` and `BoardPower.Source` before presenting a snapshot watt reading as a measurement.

NVML reports GPU power and associated circuitry. It is not whole-system power, and the driver may average the sample.

## Build And Test

```powershell
dotnet build NvAPIWrapper.Net.sln -c Release
dotnet test NvAPIWrapper.Tests\NvAPIWrapper.Tests.csproj -c Release
dotnet pack NvAPIWrapper\NvAPIWrapper.csproj -c Release -p:SignAssembly=false
```

Library artifacts are generated in `Release\`. All projects in this repo target `net8.0`.

## API Surface

- `NvAPIWrapper.Display` - Display and display-control APIs
- `NvAPIWrapper.GPU` - GPU APIs and high-level telemetry helpers
- `NvAPIWrapper.Mosaic` - Mosaic/Surround APIs
- `NvAPIWrapper.DRS` - Driver profile APIs
- `NvAPIWrapper.Stereo` - Stereo APIs
- `NvAPIWrapper.Native` - Low-level NVAPI delegates/structures
- `NvAPIWrapper.NVIDIA` - General system entry points

## Compatibility Philosophy

This fork prioritizes:

1. Additive changes
2. Capability checks before feature usage
3. Legacy fallback paths to avoid regressions on older drivers/GPUs

## License

Copyright (C) 2017-2026 Soroush Falahati and contributors

This project is licensed under LGPL v3. See `LICENSE`.
