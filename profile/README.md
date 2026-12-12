<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark-dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark.svg" alt="" width="96" height="96">
</picture>

# Kokeb Labs Robotics

Tools to design, simulate and run robots. Take a robot from CAD to a simulation that behaves, prepare it for training,
and drive real arms and simulated ones from one app: sequences, smooth motion, camera views and live feedback of where
the arm is against where it should be.

*Kokeb (ኮከብ) means "star" in Amharic.*

> **Early days.** The organization and its first repositories were set up in December 2026. Most repositories are
> private while their licences and the terms of third-party models are settled. Nothing here has been verified on
> real hardware unless a repository says so.

## A look at it

<p align="center">
  <img src="reel/reel.webp" width="720"
       alt="A looping tour of SimPrep in simulation: the built-in example robots, collision pieces for a six-axis arm,
            automatic clearance between its links, and reach analysis around the tool.">
</p>

<p align="center">
  <img src="reel/explainer.webp" width="300"
       alt="An interactive explainer view of the six-axis example arm: seven links, six labelled revolute joints with
            their angle stops.">
</p>

*Simulation; nothing here ran on hardware.* Real captures of the SimPrep studio and an sw2sim explainer, all of the
six-axis example arm that sw2sim builds from plain boxes and cylinders, with no third-party robot model.

## Repositories

| Repository | What it is |
| --- | --- |
| `app-arm-studio` | One app for many robot arms (Dobot Magician, ArmPi Mini and more): sequences, simulation, camera feedback, live control |
| `app-eskista-studio` | A desktop app for robot models, motion capture, replay and live control (prototype) |
| `app-sw2sim` | Export a SOLIDWORKS robot to simulation: a CAD add-in and a MuJoCo, URDF and USD pipeline |
| `app-sim-prep-studio` | Make a robot simulation-ready: collision geometry, clearances, motors, reach and training |
| `robot-eskista` | The ESKISTA humanoid robot family: CAD, models, electronics and bill of materials |
| `robot-assets` | Published, versioned robot models (URDF, MJCF, USD, meshes) with a checksum for every file |

## How it fits together

`app-*` repositories are software; `robot-*` repositories are one robot's design, and the source of its models.
`robot-assets` is generated from `robot-eskista` and pinned by the apps. Every large file is in Git LFS with its source
and terms in a manifest, so you always know what a file is, where it came from and whether it may be shared.

## Contribute and report

- [Contributing](https://github.com/kokeb-labs-robotics/.github/blob/main/CONTRIBUTING.md), [code of conduct](https://github.com/kokeb-labs-robotics/.github/blob/main/CODE_OF_CONDUCT.md),
  [governance](https://github.com/kokeb-labs-robotics/.github/blob/main/GOVERNANCE.md), [getting help](https://github.com/kokeb-labs-robotics/.github/blob/main/SUPPORT.md)
- Security problems: see [SECURITY.md](https://github.com/kokeb-labs-robotics/.github/blob/main/SECURITY.md).
  Report by email or a private advisory; robots move, so say so if unsafe motion is possible
- Part of [Kokeb Labs](https://github.com/kokeb-labs): the same CI, handbook and repository standard everywhere
