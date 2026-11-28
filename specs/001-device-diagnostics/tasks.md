---
description: "Implementation tasks for GA36 Device Diagnostics"
---

# Tasks — GA36 Device Diagnostics

**Inputs** [Specification](spec.md), [plan](plan.md), [research](research.md),
[data model](data-model.md), [UI contract](contracts/diagnostics-ui.md),
[package contract](contracts/package.md) and [quickstart](quickstart.md).

Paths in tasks are relative to the repository root. Write and run each story's acceptance
tests before implementing its behavior. Record the expected failures and rerun the tests
after implementation. `[P]` marks tasks that can run concurrently within their group.

## Phase 1 — Setup

- [X] T001 Align local output ignores in `.gitignore` and `.dockerignore`, and set up the native C11/SDL2 build and test, coverage and package-check entry points in `Makefile` for the source layout in `specs/001-device-diagnostics/plan.md`.
- [X] T002 Version shared text, C, and binary handling rules in `.editorconfig`, `.clang-format` and `.gitattributes`. Provide format-on-save setup, applicable lint rules, and matching `make lint` and `make format-check` commands in `Makefile` and `README.md`.

## Phase 2 — Foundation

- [X] T003 Define snapshot ownership and publication in `src/diagnostics/snapshot.h` and `src/diagnostics/snapshot.c`, implementing [Diagnostic snapshot](data-model.md#diagnostic-snapshot) fields `Diagnostic snapshot.categories`, `Diagnostic snapshot.readings` and `Diagnostic snapshot.lists`, and [Diagnostic reading](data-model.md#diagnostic-reading) fields `Diagnostic reading.field key`, `Diagnostic reading.category`, `Diagnostic reading.display label`, `Diagnostic reading.status`, `Diagnostic reading.typed value`, `Diagnostic reading.units` and `Diagnostic reading.diagnostic reason`.
- [X] T004 Add a read-only probe boundary in `src/diagnostics/probe.h` and fixture support in `tests/diagnostics/fixtures.h` and `tests/diagnostics/fixtures.c` for file contents, directory listings and system calls, including simulated denial and slow sources.

## Phase 3 — US1 Inspect device information (P1, MVP)

**Independent test** Install the ARMv7 artifact, check the Puppy icon, time the automatic splash
transition, navigate all six categories with the GA36 controller, compare known reported
values and units, read a long value, and exit to Puppy. Repeat navigation and exit on desktop.

### Tests first

- [X] T005 [P] [US1] Write and run known-input probe acceptance tests in `tests/diagnostics/test_probes.c` covering every FR-002 category, expected units and source selection, and assert that collection performs read-only I/O.
- [X] T006 [P] [US1] Write and run the [UI contract](contracts/diagnostics-ui.md) acceptance tests in `tests/diagnostics/test_ui.c` for splash ordering, automatic transition, all category and scrolling actions, long UTF-8 values, and controller and keyboard exit.
- [X] T007 [P] [US1] Write and run the [package contract](contracts/package.md) checks in `tests/diagnostics/check_package.sh` for the payload tree, executable and ARMv7 hard-float ABI, PNG, notices and exact installed launcher paths, including the hidden launcher subtree.

### Implementation

- [X] T008 [US1] Implement system, CPU, memory and physical display probes in `src/diagnostics/probe_system.c` using `src/diagnostics/probe.h` and the source precedence in `specs/001-device-diagnostics/research.md`. Validate [Diagnostic reading](data-model.md#diagnostic-reading) fields `Diagnostic reading.device model`, `Diagnostic reading.goodluckOS version`, `Diagnostic reading.kernel release`, `Diagnostic reading.machine architecture`, `Diagnostic reading.uptime`, `Diagnostic reading.CPU model`, `Diagnostic reading.online logical core count`, `Diagnostic reading.total memory`, `Diagnostic reading.available memory`, `Diagnostic reading.physical width` and `Diagnostic reading.physical height`.
- [X] T009 [US1] Implement block discovery, mount parsing and local capacity collection in `src/diagnostics/probe_storage.c`. Implement [Detected device and mount](data-model.md#detected-device-and-mount) fields `Detected device.source-scoped identity`, `Detected device.kind`, `Detected device.reported name`, `Mount.mount ID`, `Mount.source`, `Mount.filesystem type`, `Mount.decoded location`, `Mount.total capacity`, `Mount.available capacity` and `Mount.block device association`, applying the [capacity reading rules](data-model.md#diagnostic-reading).
- [X] T010 [US1] Implement battery and sensor discovery in `src/diagnostics/probe_power.c` and SDL controller, Linux input and USB inventory in `src/diagnostics/probe_peripherals.c`. Apply [Diagnostic reading](data-model.md#diagnostic-reading) fields `Diagnostic reading.charge level`, `Diagnostic reading.charging state`, `Diagnostic reading.temperature readings`, `Diagnostic reading.controllers` and `Diagnostic reading.other reported peripherals`. Preserve [device and sensor identity](data-model.md#detected-device-and-mount) through `Detected device.source-scoped identity`, `Detected device.kind`, `Detected device.reported name`, `Sensor reading.source identity` and `Sensor reading.label`.
- [X] T011 [US1] Create the original Puppy icon in `assets/device-diagnostics.png` and matching SDL splash in `src/diagnostics/view.c`. Implement category input, UTF-8 wrapping and clamped scrolling in `src/diagnostics/view.c` and `src/diagnostics/view.h` according to the UI contract.
- [X] T012 [US1] Integrate snapshot collection, splash, view and exit in `src/main.c`. Keep SDL events and rendering on the main thread, leave the GA36 mapping in place and include all diagnostics sources in the native build in `Makefile`.
- [X] T013 [US1] Add `device-diagnostics.puppy` and stage the executable, icon, launcher and notices in `Dockerfile`; migrate the sample launcher and artifact names together in `Makefile`, `.github/workflows/build.yml` and `README.md`. Make the CI upload include the hidden launcher subtree and run `tests/diagnostics/check_package.sh` against the payload.
- [X] T014 [US1] Rerun US1 checks in `tests/diagnostics/test_probes.c`, `tests/diagnostics/test_ui.c` and `tests/diagnostics/check_package.sh`, and verify the desktop path in `specs/001-device-diagnostics/quickstart.md`.

## Phase 4 — US2 Continue when readings are unavailable (P2)

**Independent test** Launch with fixture data that combines valid zero, missing temperature,
unreadable and invalid readings, an empty controller or storage inventory, a partially available
inventory and a slow source. Check statuses and timing, then navigate and exit.

### Tests first

- [X] T015 [P] [US2] Write and run the degraded-source acceptance tests in `tests/diagnostics/test_unavailable.c` for missing, denied, malformed and overflowing data, valid zero, valid negative temperature, successful empty inventories, partial discovery and per-mount failures.
- [X] T016 [P] [US2] Write and run the degraded-view acceptance tests in `tests/diagnostics/test_degraded_ui.c` for distinct unavailable and empty labels, partial inventory rendering, bounded startup, exit during collection and navigation after partial publication.

### Implementation

- [X] T017 [US2] Propagate independent source and entry failures through `src/diagnostics/probe_system.c`, `src/diagnostics/probe_storage.c`, `src/diagnostics/probe_power.c`, `src/diagnostics/probe_peripherals.c` and `src/diagnostics/snapshot.c`. Implement [Diagnostic reading](data-model.md#diagnostic-reading) fields `Diagnostic reading.status`, `Diagnostic reading.typed value` and `Diagnostic reading.diagnostic reason`, and [list state](data-model.md#detected-device-and-mount) fields `List.state` and `List.entries`.
- [X] T018 [US2] Bound collection in `src/main.c` and `src/diagnostics/snapshot.c` so the first view and exit remain responsive. Publish finished results once, mark unfinished readings unavailable, and ensure late results cannot mutate the visible snapshot or access released resources.
- [X] T019 [US2] Render explicit unavailable, empty and partial list states in `src/diagnostics/view.c`, preserving usable rows and numeric zero with its unit. Rerun `tests/diagnostics/test_unavailable.c` and `tests/diagnostics/test_degraded_ui.c`.

## Phase 5 — Cross-cutting verification

- [X] T020 Version and document local post-commit and successful-pull checks, including merge, rebase, fast-forward and already-up-to-date pulls, in `.githooks/post-commit`, `scripts/git-pull-check.sh`, `scripts/check-local.sh` and `README.md`. Run tests with coverage and lint independently and report both outcomes.
- [ ] T021 Add required merge validation for test/coverage, lint, formatting and ARMv7 packaging in `.github/workflows/build.yml`, including revalidation against the current target. Verify branch protection through repository settings and record any permission blocker in the merge request verification notes described in `README.md`.
- [ ] T022 Check native build/test/coverage, lint, formatting, Buildx export and downloaded artifact verification against `specs/001-device-diagnostics/quickstart.md`. Verify that `README.md` documents customization and installation and that `LICENSE` and `NOTICE.md` preserve licensing and attribution.
- [X] T023 Run the maintainer GA36 smoke test in `specs/001-device-diagnostics/quickstart.md`, including identification of the firmware version source, Puppy icon, offline timed launch, controller navigation and exit. Record results and any outstanding checks in the merge request verification notes described in `README.md`.

## Dependencies and execution order

```text
Setup → Foundation → US1 → US2 → Cross-cutting verification
                     └→ MVP checkpoint
```

Within US1, complete T005–T007 and record their failures before T008–T013. T014
validates the integrated story. Within US2, complete T015–T016 before T017–T019.
US2 uses the collectors and view delivered by US1. Its fixture suite applies independently
of on-device source availability. Run T022 after the build and workflow changes and T023
with the verified package.

## Parallel examples

- **US1** Write T005 probe tests, T006 UI tests and T007 package checks concurrently after the foundation.
- **US2** Write T015 source failure tests and T016 view and deadline tests concurrently after US1.

## Implementation strategy

Deliver US1 first as the MVP. Validate install, icon, automatic startup, known readings and
navigation before adding the US2 degraded-source behavior. Complete both stories and the full
verification workflow before merge.

## Verification notes

- Host build, probe fixtures, SDL software rendering and navigation, degraded-source tests,
  coverage, lint, and formatting passed. The package contract passed against the Buildx
  export and a fresh extraction of the local ZIP.
- The in-memory snapshot retains typed metadata alongside the formatted rows. Host fixtures
  verify exact mount capacity in bytes, mount ID and device association, and independent
  sensor and controller identity.
- GitHub reports that `main` is unprotected. The workflow defines the checks locally,
  but GitHub did not find the workflow by filename and listed no current diagnostics artifact.
  T021 and T022 remain open for branch protection and verification of a GitHub Actions download.
- Copied and compared all five payload files on the connected GA36 over MTP. After the
  maintainer enabled execution, Puppy showed the icon, the app showed its splash briefly
  after Puppy's launch animation, and the maintainer could access all six categories and
  scroll with the controller. Pressing B returned to the Puppy menu. The maintainer
  reported that readings appeared immediately, without recording a measured launch time.
  The maintainer also confirmed offline launch. The report comparison is recorded below.
- The maintainer supplied the GA36 source values for comparison. Firmware reports
  goodluckOS 0.0.1, kernel 7.2.9-dirty, architecture armv7l and CPU model
  ARMv7 Processor rev 5 (v7l). The memory reading was 494.11 MiB total and
  441.39 MiB available at the time of the shell check.
- Added analog stick navigation with a dead zone. Host tests cover direction changes,
  scrolling and the dead zone. See the on-device results below.
- FR-008 was added after the initial device test. Host tests verify TXT export,
  display values and availability, storing a second report, and a failed save.
  The maintainer retrieved a TXT produced by the app on the GA36, confirming export and
  retrieval. The report matches the shell's firmware version, kernel, architecture, CPU model,
  total memory, and storage capacities at the displayed precision. Available memory was
  448.62 MiB in the app snapshot and 441.39 MiB in the separate shell sample.
  Follow-up source checks matched the board model, four online CPUs (0–3), the
  advertised 640 × 480 display mode, battery (100%, Charging), and all three input
  device names. The cpu-thermal source reported 45.522 °C in the later sample
  versus 45.8 °C in the TXT.
- The maintainer reported horizontal stick movement works but vertical movement does not.
  The firmware's SDL mapping matches the app mapping. Added a lower vertical activation
  threshold and held-stick repetition with host regression tests. The maintainer confirmed
  vertical scrolling with both sticks in Storage on the updated GA36 build.

## Remaining work on GitHub

The local commits contain the workflow and the GA36 validation results. Use a feature
branch and a pull request targeting `main` to finish T021 and T022.

1. Create a feature branch at the latest local commit, publish that branch, and open the
   pull request. Wait for `build-device-diagnostics` to run against the PR. Record the PR
   and successful run links and the verified commit SHA in the verification notes.
2. **T021** With repository administrator access, protect `main` with a branch rule
   that requires a pull request and both checks from the run: `Host tests, coverage, lint
   and formatting` and `ARMv7 build and package`. Use the exact check names shown on the
   PR. Require the branch to be up to date before merging, or use the merge queue. Verify
   the rule applies to `main` and that GitHub requires the checks on the current PR revision.
   Record any permissions or plan limitation that prevents this.
3. **T022** From the successful run for that revision, download the
   `device-diagnostics-armhf` artifact. From the repository root, verify the extracted
   payload with the following commands. The package check must include the hidden Puppy
   launcher directory, the matching executable and icon, and the license and notice files.

   ```sh
   artifact_dir=$(mktemp -d /tmp/ga36-actions.XXXXXXXX)
   run_id=123456789 # Replace with the ID of the successful Actions run.
   gh run download "$run_id" --name device-diagnostics-armhf --dir "$artifact_dir"
   make check-package PACKAGE_DIR="$artifact_dir"
   ```

4. Mark T021 and T022 complete once the rule and the downloaded artifact are verified.
   Include those results and the previously recorded GA36 smoke test in the PR description.
