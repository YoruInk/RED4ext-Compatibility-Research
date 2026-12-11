# RED4ext Compatibility Research

Independent reverse engineering, runtime diagnostics and binary compatibility research for RED4ext v1.31.1 and Cyberpunk 2077 v2.51.

**Research version:** v0.1.0  
**Research date:** December 8, 2026  
**Status:** Diagnostic phase completed — compatibility patch pending.

## Research Overview

This project investigates the RED4ext runtime initialization failure following the Cyberpunk 2077 v2.51 update.

The investigation focuses on missing address mappings, function identification, executable analysis and potential compatibility solutions.

## Research Statistics

| Metric | Result |
|---|---:|
| Diagnostic tests performed | 35 |
| Address database entries | 913,949 |
| Required hashes investigated | 12 |
| Matching original hashes | 8 |
| Missing hashes | 4 |
| Named replacement mappings | 1 |
| Unverified mapping candidates | 2 |
| Unresolved mappings | 1 |
| Verified compatibility patches | 0 |

## Runtime Error

```
Could not attach the hook for init scripts.
Detour error code: 6
RED4ext did not initialize properly.
```

The investigation identified missing address mappings consistent with the observed initialization failure. Definitive runtime causality remains unverified.

## Research Environment

| Component | Version |
|---|---|
| Cyberpunk 2077 | 2.51 |
| RED4ext | 1.31.1 |
| Architecture | Windows x64 |
| Python | 3.12.10 |
| .NET runtimes | 6, 8, 9, 10 |

## Source Code Analysis

The following RED4ext source components were investigated:

- InitScripts.cpp
- Hook.hpp
- Addresses.cpp
- AddressHashes.hpp
- Microsoft Detours integration
- Runtime hook initialization
- Hash-based address resolution

## Executable Verification

| Property | Result |
|---|---|
| Product version | 2.51 |
| File version | 3.0.5832351 |
| Raw file version | 3.0.88.65183 |
| Executable size | 87,607,760 bytes |
| PE signature | 0x00004550 |
| Preferred image base | 0x140000000 |
| PE timestamp | 0x6B0DCF48 |
| Address database timestamp | 0x6B0DCF48 |
| Timestamp comparison | Match |

### SHA-256 Verification

Cyberpunk2077.exe:

```
D9E567071CF23B4D7BA2CC6C2E9C2333DA43292ABA3A5A5405C4752B90D299B2
```

Address database:

```
70E11EDAC2491A68343398B33A69A75ECB22EC52442E70A4D4742E11D7BB9D35
```

The inspected address database matched the database loaded by RED4ext.

## Missing Address Mappings

| Function | Original hash | Status |
|---|---:|---|
| CBaseEngine_InitScripts | 2875532677 | Strong candidate |
| CBaseEngine_LoadScripts | 3570081113 | Named match |
| GameInstance_CollectSaveableSystems | 3230163856 | Unresolved |
| IGameSystem_vtbl | 1854670959 | Unverified candidate |

## Technical Findings

### CBaseEngine::LoadScripts

Status: Named symbol located.

| Property | Value |
|---|---|
| Original hash | 3570081113 |
| New hash | 280894982 |
| RVA | 0x00E068D0 |
| Preferred VA | 0x140E068D0 |
| File offset | 0x00E05ED0 |
| Function size | 773 bytes |
| Function end | 0x00E06BD5 |
| Database offset | 0001:00e058d0 |

Potential incoming CALL references:

- 0x00E067FB
- 0x00E0681A
- 0x00E0BD8B

The address database explicitly identifies this function as CBaseEngine::LoadScripts. Runtime hook compatibility remains untested.

### CBaseEngine_InitScripts

Status: Strong candidate — unverified.

| Property | Value |
|---|---|
| Original hash | 2875532677 |
| Candidate hash | 4154533426 |
| Candidate RVA | 0x00E0BC80 |
| Preferred VA | 0x140E0BC80 |
| Function size | 515 bytes |
| Function end | 0x00E0BE83 |

Supporting string references:

- Failed to initialize scripts data!
- result
- baseEngineInit.cpp

Additional parent-function references:

- Profiles
- Network
- ViewportManager
- DebugFilters
- FAILED - Scripts

The collected evidence supports the InitScripts hypothesis but does not establish definitive function identity or ABI compatibility.

### Script Loading Helper

Status: Unnamed function candidate.

| Property | Value |
|---|---|
| Hash | 3920175386 |
| RVA | 0x00E06420 |
| Function size | 1,199 bytes |

Associated string references:

- final_noopts.redscripts
- final.redscripts
- profiling.redscripts
- master.redscripts
- scripts

Two potential direct calls to LoadScripts were identified.

### IGameSystem_vtbl

Status: Unverified candidate.

| Property | Value |
|---|---|
| Original hash | 1854670959 |
| Candidate RVA | 0x044EE7B8 |
| Preferred VA | 0x1444EE7B8 |
| Database offset | 0002:0028f7b8 |
| Consecutive executable pointers detected | 16 |
| Associated unique hashes | 132 |

The candidate was identified through internal class-name references associated with gameIGameSystem.

The exact class identity and replacement hash remain unresolved.

### GameInstance_CollectSaveableSystems

Status: Unresolved.

Original hash: 3230163856.

Symbol searches, embedded string analysis and historical database inspection did not identify a reliable replacement mapping.
## Community Findings and Upstream Progress

**Update: December 9, 2026**

Following the initial independent diagnostic investigation completed on December 8, additional technical findings were shared by community members in the official RED4ext issue discussion.

Several of these findings align with the results documented in this repository.

### Community Contributions

- **BistDuEsTels:** Reported the same initialization failure on Linux/Steam Proton and identified a reduction in address database entries between patches 2.50 and 2.51.
- **RossT76:** Identified matching missing address hashes, investigated changes to function signatures and calling conventions, and provided an experimental C++ compatibility patch with preliminary startup testing.
- **VyrBy:** Reported matching InitScripts and LoadScripts mappings and identified function inlining affecting CollectSaveableSystems.
- **VitorSantosH:** Linked an upstream pull request introducing support for Cyberpunk 2077 patch 2.51.

### Research Integrity

The original 35 diagnostic tests and initial technical findings remain documented as independent research conducted on December 8, 2026.

Community contributions are documented separately to maintain clear attribution, transparency and reproducibility.

The next research phase will focus on comparing the original findings against upstream changes, independently validating technical results and investigating remaining compatibility issues.

### References

- Official issue discussion: https://github.com/wopss/RED4ext/issues/171
- Upstream compatibility pull request: https://github.com/wopss/RED4ext/pull/172

Community-reported results have not yet been independently reproduced within this research project. No independently verified compatibility patch is currently claimed.

## Diagnostic Test Register

| Test | Investigation | Result |
|---|---|---|
| 001–012 | Runtime diagnostics, source analysis, hash analysis and PE verification | Completed |
| 013 | Development environment inspection | Completed |
| 014 | Python and .NET inspection | Completed |
| 015 | Incoming CALL scan | 3 candidates |
| 016 | Caller function identification | 2 function ranges |
| 017 | Address database symbol resolution | 3 records |
| 018 | Machine code extraction | 2,487 bytes |
| 019 | Outgoing CALL analysis | 47 candidates |
| 020 | Call target symbol resolution | Completed |
| 021 | Function string analysis | Relevant strings identified |
| 022 | Initialization error cross-reference | 1 candidate |
| 023 | InitScripts caller investigation | 1 candidate |
| 024 | Parent function string analysis | Completed |
| 025 | Calling convention inspection | Preliminary |
| 026 | Saveable systems symbol search | No matches |
| 027 | Embedded class string search | Class strings located |
| 028 | Native RTTI investigation | 982 patterns examined |
| 029 | Internal class references | 2 candidates |
| 030 | Class-related function analysis | 2 function ranges |
| 031 | Vtable candidate discovery | 1 potential table |
| 032 | Vtable validation | Inconclusive |
| 033 | Vtable hash analysis | 132 unique hashes |
| 034 | Historical executable discovery | No backup found in searched directory |
| 035 | Alternative database inspection | Unrelated geographical data |

## Technologies and Methodologies

- Reverse engineering
- Static binary analysis
- Runtime diagnostics
- PowerShell
- Python
- C++ source code analysis
- JSON address database analysis
- SHA-256 integrity verification
- PE/COFF executable analysis
- x64 machine code inspection
- Function boundary identification
- Relative Virtual Address calculation
- Function cross-reference scanning
- RTTI investigation
- Virtual function table analysis
- Microsoft Detours
- REDengine internals

## Completed Milestones

- [x] Runtime failure investigation
- [x] Source code analysis
- [x] Executable integrity verification
- [x] Address database verification
- [x] Missing hash identification
- [x] PE header and section analysis
- [x] Function boundary investigation
- [x] Incoming and outgoing CALL candidate analysis
- [x] LoadScripts named mapping discovery
- [x] InitScripts candidate discovery
- [x] Vtable candidate discovery
- [x] Historical database investigation
- [x] Current diagnostic phase completed

## Development Roadmap

- [ ] Definitive InitScripts identification
- [ ] ABI and calling convention validation
- [ ] IGameSystem vtable verification
- [ ] CollectSaveableSystems mapping reconstruction
- [ ] Compatibility patch development
- [ ] Native C++ compilation
- [ ] Runtime hook testing
- [ ] Stability testing
- [ ] Regression testing
- [ ] Verified compatibility release

## Research Limitations

The investigation was conducted without a dedicated disassembler, decompiler or native C++ compiler.

Raw machine code pattern scans may produce false positives or miss indirect references.

Candidate addresses must not be treated as production-ready replacements until their identity and runtime compatibility have been verified.

No working compatibility patch or verified bug fix is currently included.

## Privacy and Research Integrity

All diagnostic operations were performed locally without installing additional software, removing installed mods or modifying the original game executable.

This repository does not include:

- Personal information
- Private device identifiers
- Screenshots
- Personal directory paths
- Proprietary game executables
- Private account information

## Conclusion

The investigation identified four missing RED4ext address mappings, located one named replacement mapping and established two additional unverified candidates.

The collected findings are intended to support further compatibility development, technical collaboration and reproducible research.

## Upstream Project

Official RED4ext repository:

https://github.com/WopsS/RED4ext

### Upstream Development Reference

The original compatibility issue (#171) was referenced by upstream pull request #172, "Add support for patch 2.51."

- Issue: https://github.com/wopss/RED4ext/issues/171
- Pull request: https://github.com/wopss/RED4ext/pull/172
- PR status: Closed
- Independent compatibility validation: Pending

This reference documents the connection between the reported issue and upstream development activity. No authorship of the proposed fix is claimed.

## Disclaimer

This is an independent and unofficial research project. It is not affiliated with CD Projekt Red or the official RED4ext development team.

All findings are provided for technical research and diagnostic purposes. No verified compatibility fix is claimed.
