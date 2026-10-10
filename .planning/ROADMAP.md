# Roadmap: Presto

## Milestones

- 🚧 **v1.1 Hardening** - Phases 8-9 (in progress)
- ✅ **v1.0 Linux Apple Music client** - Phases 1-7 (shipped 2026-10-09). Archive: [milestones/v1.0-ROADMAP.md](milestones/v1.0-ROADMAP.md)

## Phases

<details>
<summary>✅ v1.0 Linux Apple Music client (Phases 1-7) - SHIPPED 2026-10-09</summary>

- [x] Phase 1: IPC Contract and Mock Engine (4 plans)
- [x] Phase 2: Engine Feasibility Spike (GATE) (6 plans)
- [x] Phase 3: Core Backend, Supervisor, Auth (15 plans)
- [x] Phase 4: Data Layer and Cache (9 plans)
- [x] Phase 5: Playback UI and Demo Mode (12 plans)
- [x] Phase 6: Desktop Integration (5 plans)
- [x] Phase 7: Packaging and Distribution Notes (5 plans)

</details>

### 🚧 v1.1 Hardening (Phases 8-9)

- [ ] **Phase 8: Lint Cleanup** - Clippy-clean workspace, tests green
- [ ] **Phase 9: Verification and Audit** - Offline first run, second-machine build, v1.0 audit

## Phase Details

### Phase 8: Lint Cleanup
**Goal**: The workspace builds clippy-clean with no behavior change
**Requirements**: LINT-01, LINT-02, LINT-03
**Success Criteria**:
1. `cargo clippy --workspace --all-targets` prints no warnings
2. IPC snapshot tests pass unchanged
3. `cargo test --workspace` and the engine `npm test` pass

### Phase 9: Verification and Audit
**Goal**: The v1.0 known gaps are closed or recorded
**Requirements**: VER-01, VER-02, AUD-01
**Depends on**: Phase 8
**Success Criteria**:
1. Offline first-run result is recorded in the manual checklist
2. PKGBUILD build on a second machine is recorded (needs user's second machine)
3. Audit findings are written and blockers turned into backlog items
