# Openspec Coverage Report: iarmmgrs

Date: 2026-12-25
Specs scanned: `openspec/specs/iarmmgrs/spec.md`

## Total Score: 87 / 100

Previous score (2026-12-24): 52 / 100.

| Category | Weight | Previous | Score |
|---|---|---|---|
| Code to Spec Coverage | 40 | 30.1 | 40 |
| Architecture HLA Specification | 10 | 6 | 10 |
| Performance Specification | 10 | 1 | 6 |
| External Interface Specification | 10 | 7 | 8 |
| Security Specification | 10 | 1 | 9 |
| Versioning & Compatibility Specification | 10 | 0 | 6 |
| Conformance Testing Automation and Validation | 10 | 7 | 8 |
| **Total** | **100** | **52.1** | **87** |

## Code to Spec Coverage (40 / 40)

Scope: production `.c` and `.cpp` files under `sysmgr/`, `dsmgr/`, `mfr/`, `disk/`, `deviceUpdateMgr/` and `utils/`. Tests (`unit_tests/`, `test/`, `mfr/test_mfr/`, `mfr/common/test_mfr_client/`), `stubs/` and headers are excluded.

| Sub-criterion | Max | Score | Basis |
|---|---|---|---|
| Reference Coverage | 20 | 20 | 223 of 223 methods (100%) are listed in `## Covered Code`; no `// Spec:` comments are needed |
| Spec Existence | 10 | 10 | The one referenced spec exists; every file in `## Covered Code` exists and every listed method has a definition |
| Spec Completeness | 5 | 5 | Purpose (the template Overview), Description and Requirements are all present |
| No Orphaned Code | 5 | 5 | No method is outside `## Covered Code` |

### Per-file coverage

| File | Methods | Covered | % |
|---|---|---|---|
| deviceUpdateMgr/deviceUpdateMgrMain.cpp | 16 | 16 | 100 |
| deviceUpdateMgr/jsonParser.cpp | 12 | 12 | 100 |
| deviceUpdateMgr/utils.cpp | 3 | 3 | 100 |
| disk/diskMgr.c | 4 | 4 | 100 |
| disk/diskMgrMain.c | 2 | 2 | 100 |
| dsmgr/dsMgr.c | 28 | 28 | 100 |
| dsmgr/dsMgrMain.c | 3 | 3 | 100 |
| dsmgr/dsMgrProductTraitsHandler.cpp | 38 | 38 | 100 |
| dsmgr/dsMgrPwrEventListener.c | 20 | 20 | 100 |
| mfr/common/cryptolib/mfrCrypto.c | 5 | 5 | 100 |
| mfr/common/mfrMgr.c | 3 | 3 | 100 |
| mfr/common/mfrMgrMain.c | 2 | 2 | 100 |
| mfr/common/rpc/cli/mfrCli.c | 16 | 16 | 100 |
| mfr/common/rpc/srv/mfrSrv.c | 21 | 21 | 100 |
| mfr/mfrMgr.c | 32 | 32 | 100 |
| mfr/mfrMgrMain.c | 2 | 2 | 100 |
| sysmgr/sysMgr.c | 13 | 13 | 100 |
| sysmgr/sysMgrMain.c | 2 | 2 | 100 |
| utils/rdkProfile.c | 1 | 1 | 100 |
| **Total** | **223** | **223** | **100** |

### What changed since the first report

The previous orphaned methods (88) are now mapped through new requirements, each with scenarios taken from the code:

| Previously orphaned area | New requirements |
|---|---|
| `mfr/common/` (47 methods) | Legacy common MFR server, call handling, serialized data and crypto, image write handling, and client |
| `deviceUpdateMgr/jsonParser.cpp` | Device update JSON configuration parsing |
| `deviceUpdateMgr/deviceUpdateMgrMain.cpp`, `utils.cpp` | Update package metadata extraction, update session map protection, device update helper utilities |
| `dsmgr/dsMgr.c` helpers and threads | DSMgr event worker lifecycle, DSMgr resolution worker thread, video port handle lookup |
| `dsmgr/dsMgrPwrEventListener.c` threads and mapping | Power event queueing and dispatch, power state initialisation after connection, power state mapping for `SetAvPortState` |
| `dsmgr/dsMgrProductTraitsHandler.cpp` | Product profile selection, product traits defaults, per-profile power-change, reboot, post-reboot and reboot type requirements |
| `mfr/mfrMgr.c` `isTerminatedString` | Fixed-size string validation |

### Missing or mismatched specs

- No missing specs and no stale `## Covered Code` entries.
- Header files and `conf/*.service` files are listed as covered files without methods.

## Architecture HLA Specification (10 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence of HLA spec | 3 | 3 | `## Architecture / Design` section |
| Diagram clarity | 3 | 3 | Mermaid flowchart of the five daemons, the IARM Bus, PowerController and the vendor layer |
| Component/module mapping | 2 | 2 | Component to code table covers every manager, the legacy MFR variant, the profile utility and the interface-only managers |
| Traceability to code | 2 | 2 | The table and `## Covered Code` map components to files and methods |

## Performance Specification (6 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence | 3 | 3 | `## Performance` section with a limits table |
| Defined metrics | 3 | 2 | Nine timing and size limits are listed; there are no latency or throughput targets |
| Test coverage | 2 | 1 | CI runs the L1 tests under valgrind with leak and descriptor checks; no timing tests |
| Results & validation | 2 | 0 | No performance results are recorded |

## External Interface Specification (8 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence | 3 | 3 | `## External Interfaces` with an interface details table |
| Inputs/outputs defined | 3 | 2 | Every call and event is listed with its direction and payload type and header; field layouts stay in the headers |
| Documentation completeness | 2 | 1 | The DSMgr `SetStandbyVideoState`, `SetLEDStatus` and `SetRebootConfig` payloads point to internal headers |
| Validation/examples | 2 | 2 | WHEN/THEN scenarios and L1 tests |

## Security Specification (9 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence | 3 | 3 | `## Security` with controls, threat model, residual risks and validation |
| Threat model | 3 | 2 | Six threats with mitigations, derived from the code rather than a formal analysis |
| Security requirements | 2 | 2 | Requirements for string validation, crypto symbol and buffer bounds, metadata size limit and service hardening |
| Validation/testing | 2 | 2 | Three scripts under `unit_tests/L1Tests/security/`, run through `TESTS` in `Makefile.am` |

## Versioning & Compatibility Specification (6 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence | 3 | 3 | `## Versioning & Compatibility` section |
| Scheme defined | 3 | 2 | `major.minor.patch` tags with `auto-changelog`; `configure.ac` still says 1.0 (Open Query) |
| Backward/forward compatibility | 2 | 1 | Public headers as the contract, build variants, graceful vendor library gaps and default configuration values |
| Migration/upgrade path | 2 | 0 | None defined (Open Query) |

## Conformance Testing Automation and Validation (8 / 10)

| Sub-criterion | Max | Score | Note |
|---|---|---|---|
| Presence | 3 | 3 | 375 gtest cases plus three security scripts, run in CI |
| Test coverage | 3 | 2 | Every manager has tests and the spec maps test directories to requirement groups; `mfr/common/` and the product-traits classes have no L1 tests of their own |
| Test documentation | 2 | 2 | Step-by-step build and run instructions |
| Validation results | 2 | 1 | CI uploads JSON results, the valgrind log and the lcov report; results are not recorded in the spec |

## Remaining Suggestions

1. Resolve the spec Open Queries that affect behaviour: the `default-stb` and `default-tv-eu` profiles are never selected, the reboot-type helpers are not called, and `mfr_init` in the legacy client registers its event handler only after a failure.
2. Add timing tests for the listed limits and record results, which is worth up to 4 points under Performance.
3. Define a migration path and settle the authoritative version (`configure.ac` or tags), worth up to 3 points under Versioning.
4. Add L1 tests for `mfr/common/` and the product-traits classes, worth about 1 point under Conformance.
5. Review the two residual security risks (`system()` calls in `processDeviceFile` and the fixed key material in `mfrCrypto.c`).

## Method and Limitations

- Methods were found by a regex scan of top-level function definitions, with `extern "C"` and `namespace` blocks treated as transparent.
- A method counts as covered when its name (with class prefix where present) is listed under the same file in `## Covered Code`; the scan also confirmed that every listed method has a definition.
- Requirements for the added areas were written from the code and the existing tests; behaviour that is defined but not called (the reboot-type helpers) is stated as helper behaviour and flagged in Open Queries.
- Scores for categories other than code coverage are judgement-based, using the spec first and repository evidence second.
