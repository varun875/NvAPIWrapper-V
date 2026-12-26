# NvAPIWrapper GPU Support Modernization Guide
## Upgrade for 40 Series (Ada Lovelace) & 50 Series (Blackwell) Support

**Project Status**: This fork modernized enum coverage, family classification, and power telemetry on top of the original R410-era wrapper.
**Target**: Full support for RTX 40, 50 series and data center variants, with capability checks and legacy fallbacks.

---

## Implementation Status (Completed)

### Phase 1: Enum Updates
All GPU identification enums have been modernized:
- **GPUMemoryType**: Added GDDR6, GDDR6X, HBM2, HBM2e, GDDR7, HBM3, HBM3e, LPDDR5, DDR5
- **GPUFoundry**: Added Samsung, IntelFoundryServices
- **GPUMemoryMaker**: Added Samsung
- **PCIeGeneration**: Added PCIe4, PCIe5
- **PerformanceVoltageDomain**: Added PCIeCore, SOCCore, Memory
- **SystemType**: Added Workstation, DataCenter, Hyperscale, Edge
- **CoolerType**: Added AIOLiquid, Passive, Immersion
- **PublicClockDomain**: Added BaseClock, VideoEncode, Tensor, Display

### Phase 2: Power Telemetry Upgrade
Power monitoring now prefers driver readings:
- **GPUPowerSpecDatabase**: Built-in TDP/TGP database for model-level reference data, with `RegisterSpec()` for custom entries. Snapshots use this database only when `AllowReferenceDatabaseEstimates` is enabled or the spec is user-provided.
- **GPUPowerTelemetrySnapshot**: Prefers NVML watts, exposes `BoardPower` / `GPUPower` as `GPUPowerValue`, and keeps power limits independent of usage.
- **GPUPowerTelemetryOptions**: Controls NVML, explicit board/GPU references, and opt-in estimates.
- **GPUPowerTopologyInformation**: `TryGetBoardPowerUsageInWatts()` follows the same driver-first rules as a snapshot.
- **GPUPowerLimitInfo** / **GPUPowerLimitPolicy**: Watt conversion helpers remain available when a caller supplies a reference.
- **GPUPowerStateMonitoring**: `Refresh()` reads clocks, power, and thermals; unavailable power samples stay unavailable.

### Phase 3: Family classification
- **GPUFamilyClassifier**: Detects Kepler through Blackwell, plus Hopper and Orin.
- Live NVLink capability is available from `PhysicalGPU.NVLinkCapabilities` / `IsNVLinkSupported`.

### Phase 4: PCIe display
- `PCIeInformation.ToString()` reports PCIe 4.0 and PCIe 5.0.

---

## Current State Analysis

### What Works (Architecture-Agnostic)
- **GPU detection & enumeration** - Works via dynamic NVAPI calls
- **Core architecture queries** - Codename, core counts, revision (queried at runtime)
- **Memory amount detection** - Capacity detection works
- **Thermal monitoring** - Temperature sensors (if supported by driver)
- **Clock domains** - Graphics/Memory/Processor clocks available
- **Power percentages** - NVAPI topology percentages when the driver exposes them
- **Power watts** - Direct NVML readings when the NVIDIA driver library is present and PCI matching succeeds

### Remaining Work

#### 1. NVLink / NVSwitch topology
Capability detection exists. Fabric, peer, and NVSwitch topology is still missing.
Location to add: a topology helper on top of the existing NVLink capability APIs.

#### 2. Incomplete clock domains
`PublicClockDomain` now includes BaseClock, VideoEncode, Tensor, and Display.
Still missing if a future driver exposes them:
- MaxNClock (boost/Max clock)
- Additional media clock types for newer encoders/decoders

#### 3. Cooler policy APIs
`GPUCoolerInformation` still has TODOs for:
- Pascal-only policy table methods
- `GetCoolerPolicyTable` / `SetCoolerPolicyTable` / `RestoreCoolerPolicyTable`
- Broader ClientFanCoolers support

#### 4. NVAPI refresh
- Original wrapper baseline: R410 (2018)
- This fork added selected R580-era function IDs
- A full NVAPI header refresh remains open

#### 5. Hardware validation
Enum and classifier coverage is in place. Per-GPU hardware checks are still recommended for RTX 40/50, professional, and data-center cards.

---

## Testing Checklist

- [ ] Test with RTX 4090/4080/4070 (GDDR6X)
- [ ] Test with RTX 4080 Laptop (GDDR6)
- [ ] Test with RTX 6000 Ada (HBM2e)
- [ ] Test with H100/H200 (HBM3/HBM3e)
- [ ] Test with RTX 50 series devices
- [ ] Verify memory detection accuracy
- [ ] Verify PCIe generation reporting (4.0/5.0)
- [ ] Verify thermal sensor accuracy (new layouts)
- [ ] Verify NVML board watts and PCI device matching

Unit tests:

```powershell
dotnet test NvAPIWrapper.Tests\NvAPIWrapper.Tests.csproj -c Release
```

---

## Breaking Changes to Consider

None if remaining work stays additive. Power telemetry kept the existing snapshot entry point and added options/provenance on top of it.

---

## Long-term Improvements

1. **Refresh to a current NVAPI SDK**
   - More functions available
   - Broader 50-series coverage

2. **NVLink topology helper**
   ```csharp
   public class GPUTopologyInformation
   {
       public bool SupportsNVLink { get; }
       public int NVLinkCount { get; }
       public int[] ConnectedGPUIds { get; }
       public bool SupportsNVSwitch { get; }
   }
   ```

3. **Library retarget**
   - The library, sample, and code generator now target `net8.0`
   - Tests and the realtime monitor were already on `net8.0`

---

## Version Numbers

| Version | NVAPI | Year | Latest GPU |
|---------|-------|------|-----------|
| 9.0.4 (published) | R410+ | 2026 | RTX 40/50 series |
| master (unreleased power telemetry) | R410+ with optional NVML | 2026 | RTX 40/50 series |
| Next target | R545+ | 2026+ | RTX 50 series and beyond |

**Published release version: 9.0.4**. This guide is a modernization reference for the current repository.

---

## Dependencies to Update

- Visual Studio: 2022 17.8 or later, if you build with the IDE. The .NET 8 SDK is enough for `dotnet` CLI builds.
- .NET target: net8.0 (current maintained target)
- NVAPI SDK: Download a current package from the NVIDIA developer portal before a full header refresh
- NVML: Provided by the installed NVIDIA driver on Windows
