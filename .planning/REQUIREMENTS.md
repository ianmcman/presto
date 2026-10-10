# Requirements: Presto

**Defined:** 2026-10-09
**Core Value:** Full-catalog Apple Music playback and library browsing from a fast native Linux UI, without an Apple Developer account.

## v1.1 Requirements

Research skipped: no new features, only cleanup and verification.

### Code health

- [ ] **LINT-01**: `cargo clippy --workspace --all-targets` reports zero warnings
- [ ] **LINT-02**: The oversized enum variant is boxed or reshaped without changing IPC wire output (snapshots unchanged)
- [ ] **LINT-03**: All existing Rust and engine tests still pass after the cleanup

### Verification

- [ ] **VER-01**: Offline first run (v1.0 checklist item 7) is executed and the result recorded in the checklist
- [ ] **VER-02**: The current PKGBUILD builds and installs on a second machine, result recorded
- [ ] **AUD-01**: A v1.0 milestone audit runs and its findings are recorded; blocking gaps become backlog items

## Future Requirements

- Publish to the AUR
- AppImage and Flatpak packaging (blocked or deferred per `docs/DISTRIBUTION.md`)
- Lyrics, if the web player exposes them
- Re-check Apple, Flathub and castlabs terms against live pages

## Out of Scope

| Feature | Reason |
|---------|--------|
| Publishing to the AUR | User wants improvements first |
| New user-facing features | v1.1 is hardening only |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| LINT-01 | Phase 8 | Pending |
| LINT-02 | Phase 8 | Pending |
| LINT-03 | Phase 8 | Pending |
| VER-01 | Phase 9 | Pending |
| VER-02 | Phase 9 | Pending |
| AUD-01 | Phase 9 | Pending |

**Coverage:** 6 total, 6 mapped, 0 unmapped

---
*Requirements defined: 2026-10-09*
