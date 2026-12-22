# DevCleaner: open-source reuse assessment

**Review date:** 2026-12-23. **Scope:** planned issues #1–#45 in `masterlifting/devcleaner`; new multi-client / MCP goals added to the rubric.

This is a **source-level/documentation assessment**, not a claim of installed/built/tested Windows behavior. Repositories are moving targets. Where a README states roadmap items, treat them as unverified until the exact runnable path is proven.

## Scoring method

20 functional capability groups are defined below. They are intentionally **not** weighted as equal-cost tasks. `Y` = meaningful comparable implementation established by source documentation or inspected code; `P` = partial, analogous, other-platform, or not yet meeting the DevCleaner-specific security contract; `-` = absent or not verified. Numbers should not be read as compliance, readiness, or product value. In particular, direct-deletion functionality does not satisfy the managed-quarantine requirement.

## Summary

| Project | Y / 20 | P / 20 | Approx. overlap, Y+0.5P / 20 | Source |
|---|---:|---:|---:|---|
| ReClaim Cleaner | 6 | 9 | 52% | [GitHub](https://github.com/yusufky63/reclaim-cleaner) |
| Kleaner | 5 | 10 | 50% | [GitHub](https://github.com/Swaksm/Kleaner) |
| App Cleanup Doctor | 6 | 5 | 42% | [GitHub](https://github.com/AlinTibi/AppCleanupDoctor) |
| Purify | 5 | 8 | 45% | [GitHub](https://github.com/Mahdi-mortazavi/purify) |
| DiskSage | 3 | 12 | 45% | [GitHub](https://github.com/ContextualWisdomLab/disksage) |
| AgentRinse | 2 | 10 | 35% | [GitHub](https://github.com/vincentkoc/agentrinse) |
| DIMD | 2 | 6 | 25% | [GitHub](https://github.com/GongyiChuren/dont-infringe-on-my-disk) |
| disk-cleaner-mcp | 3 | 3 | 22% | [GitHub](https://github.com/pqcqaq/disk-cleaner-mcp) |
| BleachBit | 3 | 6 | 30% | [GitHub](https://github.com/bleachbit/bleachbit) |
| Czkawka | 5 | 2 | 30% | [GitHub](https://github.com/qarmin/czkawka) |
| BCUninstaller | 1 | 6 | 20% | [GitHub](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller) |
| Kondo | 3 | 4 | 25% | [GitHub](https://github.com/tbillington/kondo) |

## Capability inventory

| # | Capability | DevCleaner issues |
|---:|---|---|
| 1 | Portable Windows GUI | #1 |
| 2 | Reusable core and/or scriptable CLI | #1, #45; proposed core API |
| 3 | MCP client/server adapter | Proposed MCP producer |
| 4 | Selectable scan scope and exclusions | #4, #9 |
| 5 | Recursive scan, hierarchy, size and progress | #5–#8 |
| 6 | Filesystem safety: reparse, cloud, hardlinks, physical size | #8, #20 |
| 7 | Deterministic risk classification | #10 |
| 8 | Developer artifacts and cache discovery | #11, #43 |
| 9 | Editable rules, preview and conflict semantics | #12 |
| 10 | Full Git-aware protection (tracked, nested, worktrees) | #13 |
| 11 | Active-process and recent-item warnings | #14, #21 |
| 12 | Frozen dry-run / approval / revalidation | #15, #22 |
| 13 | Same-volume managed quarantine | #16 |
| 14 | Strict restore and user-only permanent disposal | #17, #23 |
| 15 | Durable interrupted-operation history/recovery | #2, #18 |
| 16 | Configurable LLM providers and privacy | #24, #25 |
| 17 | Bounded LLM investigation tools and web evidence | #26–#31 |
| 18 | Installed apps, registry, services, tasks correlation | #32, #33, #42 |
| 19 | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) | #34–#41 |
| 20 | Native package-manager cleanup and outcome verification | #43, #44 |

## Per-project coverage

### [ReClaim Cleaner](https://github.com/yusufky63/reclaim-cleaner)

**Y:** 1, 5, 6, 7, 8, 11. **P:** 2, 4, 9, 10, 12, 15, 18, 19, 20.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | Y | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | Y | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | P | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | Y | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | P | Installed apps, registry, services, tasks correlation |
| 19 | P | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | P | Native package-manager cleanup and outcome verification |

### [Kleaner](https://github.com/Swaksm/Kleaner)

**Y:** 1, 5, 6, 7, 8. **P:** 2, 4, 9, 11, 12, 14, 15, 18, 19, 20.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | Y | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | Y | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | P | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | P | Installed apps, registry, services, tasks correlation |
| 19 | P | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | P | Native package-manager cleanup and outcome verification |

### [App Cleanup Doctor](https://github.com/AlinTibi/AppCleanupDoctor)

**Y:** 1, 6, 11, 12, 13, 18. **P:** 2, 4, 7, 14, 15.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | - | Recursive scan, hierarchy, size and progress |
| 6 | Y | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | - | Developer artifacts and cache discovery |
| 9 | - | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | Y | Active-process and recent-item warnings |
| 12 | Y | Frozen dry-run / approval / revalidation |
| 13 | Y | Same-volume managed quarantine |
| 14 | P | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | Y | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [Purify](https://github.com/Mahdi-mortazavi/purify)

**Y:** 1, 2, 5, 7, 8. **P:** 4, 6, 9, 11, 12, 13, 14, 15.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | Y | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | P | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | Y | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | P | Same-volume managed quarantine |
| 14 | P | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [DiskSage](https://github.com/ContextualWisdomLab/disksage)

**Y:** 1, 5, 8. **P:** 2, 4, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | P | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | P | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | P | Same-volume managed quarantine |
| 14 | P | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | P | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [AgentRinse](https://github.com/vincentkoc/agentrinse)

**Y:** 2, 8. **P:** 4, 5, 6, 7, 9, 10, 11, 12, 15, 19.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | - | Portable Windows GUI |
| 2 | Y | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | P | Recursive scan, hierarchy, size and progress |
| 6 | P | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | P | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | P | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [DIMD](https://github.com/GongyiChuren/dont-infringe-on-my-disk)

**Y:** 1, 4. **P:** 5, 7, 8, 9, 15, 16.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | - | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | Y | Selectable scan scope and exclusions |
| 5 | P | Recursive scan, hierarchy, size and progress |
| 6 | - | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | P | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | - | Active-process and recent-item warnings |
| 12 | - | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | P | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [disk-cleaner-mcp](https://github.com/pqcqaq/disk-cleaner-mcp)

**Y:** 3, 4, 5. **P:** 2, 6, 17.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | - | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | Y | MCP client/server adapter |
| 4 | Y | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | P | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | - | Deterministic risk classification |
| 8 | - | Developer artifacts and cache discovery |
| 9 | - | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | - | Active-process and recent-item warnings |
| 12 | - | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | - | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | P | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [BleachBit](https://github.com/bleachbit/bleachbit)

**Y:** 1, 7, 8. **P:** 4, 5, 6, 9, 11, 12.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | - | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | P | Recursive scan, hierarchy, size and progress |
| 6 | P | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | Y | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | P | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | - | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [Czkawka](https://github.com/qarmin/czkawka)

**Y:** 1, 2, 4, 5, 6. **P:** 7, 12.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | Y | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | Y | Selectable scan scope and exclusions |
| 5 | Y | Recursive scan, hierarchy, size and progress |
| 6 | Y | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | - | Developer artifacts and cache discovery |
| 9 | - | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | - | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | - | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [BCUninstaller](https://github.com/BCUninstaller/Bulk-Crap-Uninstaller)

**Y:** 1. **P:** 2, 7, 11, 12, 15, 18.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | P | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | - | Selectable scan scope and exclusions |
| 5 | - | Recursive scan, hierarchy, size and progress |
| 6 | - | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | - | Developer artifacts and cache discovery |
| 9 | - | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | P | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | P | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | P | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

### [Kondo](https://github.com/tbillington/kondo)

**Y:** 1, 2, 8. **P:** 4, 5, 7, 12.

| # | Coverage | Capability |
|---:|:---:|---|
| 1 | Y | Portable Windows GUI |
| 2 | Y | Reusable core and/or scriptable CLI |
| 3 | - | MCP client/server adapter |
| 4 | P | Selectable scan scope and exclusions |
| 5 | P | Recursive scan, hierarchy, size and progress |
| 6 | - | Filesystem safety: reparse, cloud, hardlinks, physical size |
| 7 | P | Deterministic risk classification |
| 8 | Y | Developer artifacts and cache discovery |
| 9 | - | Editable rules, preview and conflict semantics |
| 10 | - | Full Git-aware protection (tracked, nested, worktrees) |
| 11 | - | Active-process and recent-item warnings |
| 12 | P | Frozen dry-run / approval / revalidation |
| 13 | - | Same-volume managed quarantine |
| 14 | - | Strict restore and user-only permanent disposal |
| 15 | - | Durable interrupted-operation history/recovery |
| 16 | - | Configurable LLM providers and privacy |
| 17 | - | Bounded LLM investigation tools and web evidence |
| 18 | - | Installed apps, registry, services, tasks correlation |
| 19 | - | Extended Windows inventory (drivers, events, WSL, Docker, VHD, etc.) |
| 20 | - | Native package-manager cleanup and outcome verification |

## Key engineering findings (verified by inspecting named source files)

- ReClaim: Rust library `crates/core/src/lib.rs` exposes scanners, rules, path guard, Windows inventory and cleaner; `crates/core/src/clean.rs` defaults to permanent deletion or Recycle Bin, not application-managed quarantine. `docs/research.md` includes a prior-art survey; `docs/rules.md` describes auditable JSON rule schema. The core is reusable as Rust source/crate, but its public compatibility contract and independent packaging require validation.
- Kleaner: `src-tauri/src/lib.rs` is tightly coupled to Tauri commands. `src-tauri/src/guard.rs` implements Windows path restrictions; `knowledge.json` classifies, while `cleaners.json` and a filtered Winapp2 catalog authorize deletion. `WINAPP2-NOTICE.md` confirms the catalog is CC BY-SA 4.0, distinct from the MIT application code.
- App Cleanup Doctor: Go/Wails; `docs/safety-model.md` documents a single-use frozen plan, revalidation, same-volume rename, durable journal, no overwriting on restore, and acknowledged Windows rename race. It has no purge and is not a general disk scanner. Strong safety reference or isolated Go-code reuse; poor full-product fork.
- Purify: `crates/purify-core` and `crates/purify-cli` provide a genuine Rust library and CLI. `quarantine.rs` has `purge_expired`; `fsutil.rs` falls back from rename to cross-volume copy+delete. Both require changing for DevCleaner. `purify-core` is `publish=false`; a fork/path dependency is currently more realistic than an off-the-shelf published package.
- AgentRinse: `docs/platforms.md` says native Windows is audit-only (no apply); `docs/architecture.md` separates evidence/policy/authorization/mutation. Its Git safety model is relevant, but production code for Windows mutation is not reusable unchanged.
- DiskSage: extensive Rust/Tauri/Svelte roadmap and local LLM; README labels features as a roadmap, and several sophisticated workflows are cloud-provider-specific. Verify compiled Windows paths before giving full implementation credit.
- DIMD: Electron/TypeScript Windows GUI offers provider calls and stored user decisions but is intentionally analysis-only; README says provider credentials can be persisted via safeStorage, contrary to DevCleaner's ephemeral secret policy.
- disk-cleaner-mcp: Python MCP server provides four read-only bounded tools and optional NTFS fast path; useful contract reference, but it is not a shared UI/CLI cleanup core.
- Czkawka: `czkawka_core` is MIT and broad mature scanner/deduplicator; Krokiet as a packaged GUI has distinct GPL-3.0-only constraints. No direct replacement for user-approved cleanup/quarantine.
- BCUninstaller: Apache-2.0 Windows application inventory and leftover detection, but primary use is uninstall; DevCleaner v1 Windows investigation is read-only.
- BleachBit/CleanerML: GPL-3.0-or-later. Study workflow and language; do not copy implementation or cleaner data into a permissively licensed project without a compatible license strategy.
- Kondo: MIT developer artifact discovery and CLI/UI, but project explicitly warns it behaves like `rm -rf` with a prompt, not a managed quarantine.

## Library-first integration candidates (preliminary; revalidate before adoption)

These suggestions are **not approved dependencies**. They must pass license, version, API stability, Windows support, safety, and integration-cost checks under [issue #48](https://github.com/masterlifting/devcleaner/issues/48).

| Capability | Candidate to verify | Preferred integration approach |
|---|---|---|
| Filesystem scan and metadata | .NET `System.IO` and existing Windows platform APIs | Built-in first; profile performance before considering Rust FFI |
| Restart Manager / identifying file holders | `Meziantou.Framework.Win32.RestartManager`, Vanara Win32 wrappers | NuGet package only when it avoids substantive interop code |
| Registry, services, tasks and Windows inspection | Supported Windows/.NET APIs; Vanara for missing Win32 edges | Direct API/package; keep Windows changes read-only |
| Git protection | Installed Git executable (`git status`, `git ls-files`, `git worktree`) | Deterministic CLI; do not parse Git internal object storage |
| Shared records, domain decisions and errors | F# records/DU/`Result` and .NET abstractions | No additional framework by default |
| LLM provider abstraction | `Microsoft.Extensions.AI` and actual provider SDKs | Stable interface behind privacy/tool authorization boundary |
| MCP frontend | Existing `mcp-store` F# SDK adapter and Resolver | Thin stdio producer; Core owns state and safety |
| Official cache operations | Tool-supported NuGet/npm/pnpm/Yarn CLI subcommands | Narrow CLI adapters after scope review and observable verification |
| Reusable Rust subsystem | ReClaim/Czkawka/Purify audited source where justified | Prefer independently reusable crate/CLI; native ABI only with measurable payoff |

An upstream application fork is a **competing strategy**, not the default outcome. For each capability prefer built-in API, then maintained library, then licensed and audited source, and finally minimal custom implementation. The research below is source-level evidence; it does **not** certify safe execution on Windows.

## Recommended decisions

1. **Candidate A:** Evaluate ReClaim as a complete Rust/Tauri fork, preserving its scanner/rules/Windows readers. Make managed same-volume quarantine, typed mutation contracts, actor ownership and Git-aware checks hard acceptance gates before allowing deletion. Keep any LLM path read-only and separately authorized.
2. **Candidate B:** Keep original F#/.NET/Avalonia and consume permissively licensed, independently auditable rule data or native helper CLI integrations rather than porting an entire Rust engine; no forced FFI/NuGet facade for an unrelated runtime. This saves integration risk but requires more core implementation.
3. **Purify:** Do not use the quarantine module unchanged. Only consider a fork after a Windows canary demonstrates same-volume-only, no unattended purge, strict identity validation, and interrupted transaction behavior.
4. **MCP:** The production `mcp-store` has a .NET F# stdio adapter and a resolver; if using Rust, prefer a single typed core and narrow process/CLI JSON contract or introduce a Rust producer with normal mcp-store distribution support. Do not independently implement cleanup state in the MCP host.
5. **Before choosing:** Build/run 2 candidates on disposable Windows fixture with symlinks, nested junctions, dirty Git worktree, locked file, cloud placeholder, destination conflict, interrupted quarantine, and concurrent UI/MCP. Do not test cleanup against the operator's real home directory.

## Primary source links

- [ReClaim architecture](https://github.com/yusufky63/reclaim-cleaner/blob/main/docs/architecture.md)
- [ReClaim rules](https://github.com/yusufky63/reclaim-cleaner/blob/main/docs/rules.md)
- [Kleaner guard](https://github.com/Swaksm/Kleaner/blob/main/src-tauri/src/guard.rs)
- [Kleaner Winapp2 notice](https://github.com/Swaksm/Kleaner/blob/main/WINAPP2-NOTICE.md)
- [App Cleanup Doctor safety model](https://github.com/AlinTibi/AppCleanupDoctor/blob/main/docs/safety-model.md)
- [Purify quarantine](https://github.com/Mahdi-mortazavi/purify/blob/main/crates/purify-core/src/quarantine.rs)
- [Purify move/copy fallback](https://github.com/Mahdi-mortazavi/purify/blob/main/crates/purify-core/src/fsutil.rs)
- [AgentRinse platforms](https://github.com/vincentkoc/agentrinse/blob/main/docs/platforms.md)
- [AgentRinse architecture](https://github.com/vincentkoc/agentrinse/blob/main/docs/architecture.md)
- [disk-cleaner-mcp README](https://github.com/pqcqaq/disk-cleaner-mcp)
- [Czkawka core](https://github.com/qarmin/czkawka/tree/master/czkawka_core)
- [BleachBit/CleanerML license](https://github.com/bleachbit/cleanerml)
