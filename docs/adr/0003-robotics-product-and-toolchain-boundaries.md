# ADR-0003: Robotics product and toolchain boundaries

- Status: **accepted**
- Date: 2026-12-13
- Decider: Nebiyu Tadesse
- Affects: every source integration, Robot Interchange, SimPrep Core, SimPrep and Robot Studio

## Context

The first CAD exporter combined SOLIDWORKS host integration, a neutral robot model, preparation and target exporters.
SimPrep later added dataset, retargeting and learning workflows. That proved the end-to-end workflow, but coupled host,
interchange, preparation and product concerns. It also made it difficult to add another source application without
copying format and validation logic.

The toolchain must preserve one-click export while giving every source integration an independent version and host
release lifecycle. Direct target export must remain usable without a graphical application.

## Decision

1. **Kokeb Robot Studio** is the complete robotics workspace. It owns datasets, motion libraries, mocap provenance,
   retargeting, learned motion, reinforcement learning, experiments, policies, full MuJoCo laboratories, ROS,
   telemetry, deployment and permissioned robot operation. Eskista is a first-party robot family inside the product.
2. **Kokeb SimPrep** has one promise: turn a robot package into a validated, simulation-ready package. It owns model
   inspection, mechanics, collision preparation, inertia, actuators, placement, validation and verification previews.
3. **Kokeb Robot Interchange (KRI)** is the versioned compatibility authority. It owns the source- and
   simulator-neutral package schema, migrations, bindings, fixtures and conformance rules.
4. **SimPrep Core** owns the canonical in-memory model, KRI parsing and migration, preparation and validation, and
   direct URDF, MJCF, SDF and USD exporters. Its command line and library do not require either graphical product.
5. Every source integration is a separate repository and release lifecycle. It snapshots its host model, maps that
   snapshot to KRI, produces a machine-readable capability/loss report, and invokes shared headless libraries for
   direct export. Host-only code does not enter KRI or SimPrep Core.
6. Repositories use the handbook `software` kind. Their lifecycle role (`app`, `addon`, `integration`, `workbench`,
   `spec` or `library`) is catalog metadata, not a new repository kind.

## Compatibility contract

- KRI uses semantic versions and explicit migration rules. Integrations publish the supported KRI version range.
- Stable canonical IDs never depend only on mutable source display names.
- Source provenance, units, frames, checksums and losses are required package data.
- A target exporter is conformant only after its result loads in the real runtime where that runtime is available.
- Mock and fixture results are reported separately from host-application and hardware validation.
- The generated integration catalog is the single inventory rendered by Robot Studio, SimPrep and the organization
  profile.

## Extraction and migration order

1. Accept KRI v1 and its conformance fixtures.
2. Establish SimPrep Core behind the existing SW2SIM Python interfaces.
3. Prove SW2SIM output parity, then rename the repository and preserve compatibility shims and download redirects.
4. Move SimPrep motion, dataset, retargeting and learning modules into Robot Studio with provenance and tests before
   removing their old entry points.
5. Narrow SimPrep to preparation and verification.
6. Validate Onshape first, then Fusion, Blender and FreeCAD, without overstating host validation.

## Alternatives considered

| Option | Assessment |
| --- | --- |
| Keep every exporter in SW2SIM | Fast initially, but gives SOLIDWORKS ownership of unrelated hosts and shared formats |
| Put all source integrations in one repository | One CI surface, but couples host packaging, releases and marketplaces |
| Make SimPrep the required export path | Central UI, but breaks headless and one-click source workflows |
| Split each target exporter immediately | Independent releases, but premature operational and dependency overhead |

## Consequences

- Shared formats and target exporters have one compatibility authority and one implementation home.
- Host adapters stay small enough to validate inside proprietary applications.
- Cross-repository changes merge bottom-up and temporarily require compatibility shims.
- Host credentials, proprietary applications and physical robots remain explicit validation boundaries.
- A rename is not complete until tags, releases, installers, docs, consumers and redirects pass a recorded parity check.

