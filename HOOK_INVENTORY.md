# Hook Inventory — Buff HUD

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Buff HUD |
| Plugin ID | buff-panel |
| Release version | 1.1.2 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 a6b45345f474855a49ef5245fb2dcae8b39062d9ee77b0363b61c7a9bce98f09 |
| D2R build(s) audited | D2R build 93847; source contracts are not qualified for other builds |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, ABI 5 |
| Audit status | Partial |

## Scope and method

Inspected src/plugin.cpp, src/native/native_contract.hpp, src/core/hook_registry.hpp, src/core/rip_indirect_bridge.hpp, src/core/stat_list_post_bus.hpp, src/core/hook_registry.cpp, README.md, and CMakeLists.txt. The plugin chains one D2RLoader RIP-indirect bridge slot. The GetUnitStat bridge is resolved for reads but is not replaced.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | shared slot | PostStatList D2RLoader RIP-indirect bridge | RVA 0x2F2CB0; expected bridge slot RVA 0x3E2A208 | PatchWriteU64 replaces the resolved bridge-slot target with the StatListPostBus dispatch hook and retains the previous target for chaining | Validates expected entry bytes and bridge structure, checks the resolved slot region, and compares the live pointer before writing; registry rejects duplicate hook ownership | src/core/stat_list_post_bus.hpp — EnsureInstalled; src/core/hook_registry.hpp — InstallRipIndirectChain; src/native/native_contract.hpp | Shared loader bridge slot; a competing owner of this slot may conflict. |

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|

None identified in the current inventory; this is not a compatibility guarantee.

## Audit notes

GetUnitStat at RVA 0x2F5020 and bridge slot RVA 0x3E2A1B0 are used as a qualified read path and are not replaced. Native target contracts are documented for D2R build 93847 only. Source-only review; no in-game validation was performed for this inventory.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
