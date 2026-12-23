<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-robotics.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/banner-kokeb-labs-robotics.svg"
    width="100%" alt="Kokeb Labs Robotics: tools to design, simulate and run robots.">
</picture>

<p align="center">
  <a href="https://github.com/kokeb-labs">Kokeb Labs</a> ·
  <a href="https://github.com/kokeb-labs-platform">Platform</a> ·
  <a href="https://github.com/kokeb-labs-drivers">Drivers</a> ·
  <a href="https://github.com/kokeb-labs-boards">Boards</a> ·
  <a href="https://github.com/kokeb-labs-hil">HIL</a> ·
  <b>Robotics</b>
</p>

## Hello from Robotics

Tools to design, simulate and run robots. Take a robot from CAD to a simulation that behaves, get it ready for
training, and drive real arms and simulated ones from one app.

<p align="center">
  <img src="reel/reel.webp" width="720"
       alt="A looping tour of a six-axis example arm in simulation: collision pieces, clearance volumes, motor
            settings, the space the arm can reach, and export of a simulation package">
</p>

<p align="center"><sub>Simulation only: nothing in this clip ran on hardware.</sub></p>

| | |
| --- | --- |
| **Studios** | Desktop apps to prepare robots for simulation and drive them, real or simulated |
| **CAD to simulation** | Turn a robot designed in CAD into a model a simulator can run |
| **Eskista** | Our humanoid robot family, in design |
| **Robot assets** | Versioned robot models that the apps share |

> **Early days.** The repositories are private while their licences and the terms of third-party models are settled;
> members of the organization can open them. Nothing here has been verified on real hardware unless a repository
> says so.

## The robotics toolchain

<img src="toolchain.svg" width="100%"
  alt="Independent CAD and DCC integrations produce Kokeb Robot Interchange packages. SimPrep Core validates and
  exports them; Kokeb SimPrep refines packages and Kokeb Robot Studio owns motion, learning and operation.">

The source integrations have independent releases. They share the versioned
[Kokeb Robot Interchange](https://github.com/kokeb-labs-robotics/robot-interchange) contract and the headless
[SimPrep Core](https://github.com/kokeb-labs-robotics/simprep-core). Mock and conformance results never stand in for
validation inside a CAD host, simulator or physical robot.

## The ecosystem

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-robotics.dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/profile/map-kokeb-labs-robotics.svg"
    width="100%"
    alt="Map of the Kokeb Labs ecosystem: Kokeb Labs at the centre with its standards and shared tools,
    surrounded by Platform, Drivers, Boards, HIL and Robotics. You are here: Robotics.">
</picture>

## Travel the ecosystem

| Organization | Come here to |
| --- | --- |
| [**Kokeb Labs**](https://github.com/kokeb-labs) | Meet us, read how we build, and start a project from our templates and tools |
| [**Platform**](https://github.com/kokeb-labs-platform) | See the software our devices run on and the cloud that looks after them |
| [**Drivers**](https://github.com/kokeb-labs-drivers) | Talk to a chip: open C++ drivers written to run on any microcontroller |
| [**Boards**](https://github.com/kokeb-labs-boards) | Build on open hardware: development boards you can study, use and adapt |
| [**HIL**](https://github.com/kokeb-labs-hil) | See how we test on real hardware, with benches people and agents share safely |
| [**Robotics**](https://github.com/kokeb-labs-robotics) · *you are here* | Meet our tools to design, simulate and drive robots |

To help, read the [contributing guide](https://github.com/kokeb-labs-robotics/.github/blob/main/CONTRIBUTING.md).

---

<sub>Kokeb (ኮከብ) means "star" in Amharic. Report security problems privately, as the
[security policy](https://github.com/kokeb-labs-robotics/.github/blob/main/SECURITY.md) says, never in a public issue.</sub>
