# ADR-0001: Organisation scope and the robotics audience

- Status: **proposed**. An owner decides; until then the scope below is a working assumption
- Date: 2026-12-11
- Affects: [profile/README.md](../../profile/README.md), the repository list in `kokeb-labs/.github` `org/repos.json`

## Context

Kokeb Labs Robotics holds the tools that take a robot from CAD to a simulation that behaves, prepare it for
training, and drive real and simulated arms. It started with five repositories, three software (`app-*`), one robot
(`robot-*`) and one asset collection. The audience differs from the drivers and boards organisations: people who
build and simulate robots, often with large CAD and mesh files and third-party vendor models whose terms limit
redistribution.

## Options considered

| Option | For | Against |
| --- | --- | --- |
| One organisation for all robotics work (this proposal) | One place for apps, robots and assets; shared rules for large files and provenance | Mixed audiences: tool users and robot builders |
| Split apps and robots into two organisations | Cleaner audiences | More settings to keep in step; the apps pin the assets, so they change together |
| Keep robotics inside `kokeb-labs` | Fewer organisations | Mixes private, licence-pending material with the public driver ecosystem |

## Recommendation

Keep one organisation, `kokeb-labs-robotics`, with these audiences, in this order:

1. Engineers who want to export a CAD robot to simulation and make it training-ready (`app-sw2sim`,
   `app-sim-prep-studio`).
2. Teams who run several different arms from one app (`app-arm-studio`).
3. Builders of the Eskista robot family and anyone who pins its published models (`robot-eskista`, `robot-assets`).

Naming: `app-*` is software, `robot-*` is one robot's design, `robot-assets` is generated output that apps pin.
Repositories with non-redistributable material stay private. A claim in any repository says whether it rests on
simulation or on hardware.

## Decision

Not made. An owner accepts, changes or rejects this note.

## Consequences

- If accepted, the profile README and the registry entries stay as they are, and new repositories follow the prefixes.
- Licences are not decided here. No repository in this organisation has a `LICENSE` file until an owner chooses one;
  see the placeholder note in [README.md](../../README.md).
- Public visibility is a separate owner decision per repository.
