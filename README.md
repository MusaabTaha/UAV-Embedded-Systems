# UAV Embedded Systems & Flight Control Integration

<p align="center">
  <b>Electronics, embedded software, and flight-control integration for a 7 m V-tail cloud-seeding UAV</b><br>
  Team leadership from stakeholder requirements to flight testing and long-term deployment
</p>

<p align="center">
  <img alt="Platform: Pixhawk" src="https://img.shields.io/badge/Platform-Pixhawk-203C4D">
  <img alt="Firmware: ArduPilot" src="https://img.shields.io/badge/Firmware-ArduPilot-267B8C">
  <img alt="Interfaces: RS-485 and RS-232" src="https://img.shields.io/badge/Interfaces-RS--485%20%7C%20RS--232-526B7A">
  <img alt="Role: Team Lead" src="https://img.shields.io/badge/Role-Team%20Lead-203C4D">
  <img alt="Repository: Engineering Case Study" src="https://img.shields.io/badge/Repository-Engineering%20Case%20Study-267B8C">
</p>

## Overview

This project documents my work as **Team Lead for Electronics, Embedded Systems, Software, and Flight-Control Systems** on a fixed-wing cloud-seeding UAV with a **7 m wingspan, 5 m overall length, V-tail, and 250 kg maximum takeoff weight**.

I built and integrated the aircraft's electronic and embedded systems around a **Pixhawk flight controller running customized ArduPilot firmware**. My work covered flight-surface actuation, a custom engine-ECU driver, an RTOS-based hydraulic-brake controller, airspeed sensing, and the aircraft's power and operator interfaces.

I owned the development process from stakeholder requirements through implementation, system integration, testing, validation, flight testing, and long-term deployment. I worked with aerospace, electronics-manufacturing, and test teams throughout that process.

**Repository scope:** an engineering case study with architecture documentation, subsystem descriptions, and an illustrative airframe drawing. Original aircraft firmware and hardware design files are outside the current repository contents.

## Development Workflow

The presentation follows the requirements, specifications, hardware, firmware, and validation structure used in my [BLDC-FOC](https://github.com/MusaabTaha/BLDC-FOC) project.

| Development phase | My ownership |
|---|---|
| Stakeholder requirements | Translate aircraft needs into electronic and embedded-system functions |
| System definition | Define subsystem responsibilities and integration interfaces |
| Development | Develop custom firmware and controller functions; integrate the autopilot platform |
| Integration | Bring actuators, engine control, braking, sensing, and power interfaces together |
| Testing and validation | Take responsibility for development testing, integrated-system validation, and flight testing |
| Deployment | Support long-term deployment and continued system operation |

---

## 1. Requirements

The following summarizes the project's functional scope.

| ID | Functional need | Subsystem |
|---|---|---|
| SYS-01 | Use Pixhawk and customized ArduPilot firmware as the central flight-control platform | Flight control |
| SYS-02 | Control approximately eight servos for flaps, ailerons, and V-tail surfaces | Actuation |
| SYS-03 | Exchange throttle commands and engine data with the Zanzottera ECU | Engine integration |
| SYS-04 | Actuate hydraulic braking in response to flight-controller commands | Braking |
| SYS-05 | Provide reliable airspeed sensing for high-altitude operation | Air data |
| SYS-06 | Read the tank fuel-level signal through a flight-controller ADC input | Fuel monitoring |
| SYS-07 | Support engine charging, onboard-battery operation, and ground-power selection | Power and operator interface |
| SYS-08 | Carry the integrated systems through validation, flight testing, and deployment | System lifecycle |

These requirements summarize the engineering scope described in the project account.

---

## 2. Technical Specifications

### Aircraft

| Item | Configuration |
|---|---|
| Aircraft type | Fixed-wing cloud-seeding UAV |
| Wingspan | 7 m |
| Overall length | 5 m |
| Maximum takeoff weight | 250 kg |
| Tail configuration | V-tail |
| Flight-surface actuators | Approximately eight Volz servos |

### Electronics and embedded systems

| Item | Configuration |
|---|---|
| Flight-controller hardware | Pixhawk |
| Autopilot firmware | Customized ArduPilot firmware |
| Servo communication | Volz serial protocol over RS-485 |
| Engine manufacturer | Zanzottera |
| Engine interface | ECU communication over RS-232 |
| Custom autopilot development | Engine-ECU driver developed from scratch |
| Brake controller | Microcontroller-based embedded controller running an RTOS |
| Brake actuation | Hydraulic pump controlled from flight-controller brake requests |
| Air data | Airspeed-sensing subsystem developed for high-altitude measurement |
| Fuel monitoring | Tank fuel-level sensing through a flight-controller ADC input |
| Power | Engine charging of the onboard battery, battery operation, and ground power |
| Operator interface | External panel with switches and buttons for power operation and selection |

Further hardware detail is recorded in the [subsystem notes](docs/subsystems.md).

---

## 3. Hardware Design

The electronic architecture combined an existing flight-control platform with custom embedded subsystems and aircraft-level integration.

![Functional architecture of the aircraft's embedded systems](assets/system-architecture.svg)

The diagram shows functional relationships. It does not specify connector wiring or electrical interface circuits. The tank fuel-level sensor is connected to an ADC input on the flight controller.

See [system architecture](docs/system-architecture.md) for the interface overview and [subsystems](docs/subsystems.md) for the contribution breakdown.

---

## 4. Firmware Architecture

| Software area | Responsibility |
|---|---|
| ArduPilot platform integration | Adapt and integrate the open-source autopilot firmware with the aircraft's systems |
| Flight-surface actuation | Integrate the Volz serial actuator interface for the aircraft's control surfaces |
| Custom engine-ECU driver | Handle the aircraft's throttle-command and engine-data communication through the ECU |
| Brake-controller firmware | Receive brake requests from the flight controller and control hydraulic-pump actuation using an RTOS-based MCU system |
| Airspeed sensing | Develop the airspeed-measurement subsystem for the aircraft's high-altitude use case |
| Fuel-level sensing | Acquire the tank fuel-level signal through an ADC input on the flight controller |

The custom ECU driver was developed within the ArduPilot integration work. The hydraulic-brake controller was a separate embedded subsystem.

---

## 5. Firmware Design

### Flight-surface actuation

Approximately eight **Volz servos** operated the flaps, ailerons, and V-tail surfaces. They received commands from the autopilot through the **Volz serial protocol over RS-485**.

I integrated the existing Volz serial interface with the flight controller and the aircraft's customized firmware.

### Engine-ECU integration

I developed the **Zanzottera engine-ECU driver from scratch** to integrate the engine with ArduPilot over **RS-232**. The driver provided the communication path for throttle commands and engine data exchanged with the flight controller.

### Hydraulic-brake controller

I designed a **microcontroller-based controller running an RTOS** for the hydraulic braking subsystem. The controller received brake commands from the autopilot and controlled a hydraulic pump to actuate braking.

### Airspeed sensing

I developed the aircraft's airspeed-sensing subsystem with reliable high-altitude measurement as a design objective.

### Fuel-level sensing

The tank fuel-level sensor was connected to an **ADC input on the flight controller**, providing an analog fuel-level measurement to the onboard system.

---

## 6. System Communication Flow

| Source | Destination | Information or action | Interface |
|---|---|---|---|
| Pixhawk / ArduPilot | Volz servos | Flight-surface commands | Volz serial protocol over RS-485 |
| Pixhawk / ArduPilot | Zanzottera ECU | Throttle commands | RS-232 through the custom driver |
| Zanzottera ECU | Pixhawk / ArduPilot | Engine data | RS-232 through the custom driver |
| Pixhawk / ArduPilot | Embedded brake controller | Brake request | Command interface not specified |
| Embedded brake controller | Hydraulic pump | Brake actuation | Pump-drive interface not specified |
| Airspeed-sensing subsystem | Flight-control system | Airspeed measurement | Sensor interface not specified |
| Tank fuel-level sensor | Pixhawk / ArduPilot | Analog fuel-level signal | Flight-controller ADC input |

See the [architecture notes](docs/system-architecture.md) for the subsystem boundaries.

---

## 7. Implementation Status

This is a retrospective account of work performed on the aircraft programme.

| Area | Work performed |
|---|---|
| Pixhawk / ArduPilot | Built and integrated the aircraft's embedded platform around the flight controller |
| Volz actuators | Integrated approximately eight serial servos for the flight surfaces |
| Zanzottera ECU | Developed the ArduPilot engine driver from scratch |
| Hydraulic braking | Designed the RTOS-based MCU controller and integrated brake-command actuation |
| Airspeed | Developed the sensing subsystem for the high-altitude use case |
| Fuel-level sensing | Tank sensor connected to a flight-controller ADC input |
| Power and charging | Integrated within the aircraft's electrical-system scope |
| External operator panel | Designed the switches-and-buttons interface for power operation and selection |
| Lifecycle | Owned development, integration, testing, validation, flight testing, and long-term deployment |

---

## 8. Testing and Validation

My responsibility extended beyond firmware implementation to **subsystem integration, system testing, validation, and flight testing**.

I collaborated with aerospace, electronics-manufacturing, and test teams to carry the electronic and embedded systems through the aircraft development cycle and into long-term deployment.

See [development and validation](docs/development-and-validation.md) for the lifecycle and responsibility summary.

---

## 9. Airframe Overview

![Illustrative three-view drawing of the 7 m V-tail aircraft](assets/airframe-general-arrangement.png)

The concept drawing uses the reported **7 m wingspan, 5 m length, V-tail, and 250 kg MTOW**. Remaining geometry is illustrative.

[View the A3 general-arrangement PDF](assets/airframe-general-arrangement.pdf).

---

## 10. Engineering Focus

- Integrating an open-source flight controller with aircraft-specific embedded systems.
- Connecting serial flight-surface actuators and an engine ECU through different communication interfaces.
- Developing the custom ECU driver within the autopilot software framework.
- Combining central flight-control commands with a separate real-time brake controller.
- Supporting sensing, charging, and operator interaction within the complete aircraft system.
- Coordinating development and validation across aerospace, manufacturing, and test teams.

---

## 11. Team Leadership and Lifecycle Ownership

As team lead, I was responsible for the **electronics, embedded systems, software, and flight-control systems** scope.

My ownership covered stakeholder requirements, development, integration, testing, validation, flight testing, and long-term deployment. The role combined hands-on embedded development with technical coordination across disciplines.

This case study describes my electronic and embedded-system responsibilities within the wider aircraft programme.

---

## 12. Project Structure

| Path | Contents |
|---|---|
| [README.md](README.md) | Project overview, requirements, specifications, firmware responsibilities, and lifecycle ownership |
| [docs/system-architecture.md](docs/system-architecture.md) | Functional boundaries and interface summary |
| [docs/subsystems.md](docs/subsystems.md) | Actuation, engine, brakes, air data, fuel, and power systems |
| [docs/development-and-validation.md](docs/development-and-validation.md) | Development ownership, collaboration, and validation scope |
| [docs/references.md](docs/references.md) | Upstream project and manufacturer references |
| [assets/](assets/) | Functional architecture and illustrative airframe drawings |

---

## 13. Documentation Status

- [x] Document the aircraft configuration and team-lead responsibility.
- [x] Describe the main embedded and electrical subsystems.
- [x] Capture the reported communication interfaces.
- [x] Add a functional architecture diagram.
- [x] Add an illustrative three-view airframe drawing.
- [ ] Add aircraft photographs and original engineering illustrations when available for publication.
- [ ] Add exact hardware models, project dates, and firmware versions.
- [ ] Add publishable test evidence and quantified results.

## Project Goal

Demonstrate end-to-end ownership of **embedded software and electronic-system integration on a deployed fixed-wing cloud-seeding UAV**, combining hands-on development, technical leadership, interdisciplinary collaboration, validation, and flight testing.

---

**Musaab Taha** · [GitHub](https://github.com/MusaabTaha)

Related projects: [EduScope](https://github.com/MusaabTaha/EduScope) · [BLDC-FOC](https://github.com/MusaabTaha/BLDC-FOC) · [STM32 / MATLAB motor-control HIL](https://github.com/MusaabTaha/embedded-motor-control-stm32-matlab)

ArduPilot and referenced third-party products retain their respective licenses and trademarks.
