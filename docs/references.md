# References and Documentation Basis

[Back to project overview](../README.md)

## Project account

Aircraft configuration, personal contributions, lifecycle ownership, and the historical system interfaces in this repository come from Musaab Taha's project description. Manufacturer documentation provides terminology and product background; it does not independently verify the aircraft implementation.

## Primary technical references

| Reference | Use in this case study |
|---|---|
| [ArduPilot](https://ardupilot.org/) | Name and background of the open-source autopilot framework |
| [ArduPilot: Volz servos](https://ardupilot.org/plane/docs/common-servo-volz.html) | Background on the existing Volz serial integration |
| [Volz Servos](https://www.volz-servos.com/) | Manufacturer name and actuator background |
| [Volz DA 26 product reference](https://www.volz-servos.com/actuators/detail/da-26/) | Manufacturer example of an RS-485 serial actuator option; the aircraft's fitted servo model is unspecified |
| [Zanzottera Technologies](https://www.zanzotteraengines.com/) | Engine-manufacturer name and background; no particular engine model is assigned to this aircraft |

### Serial-interface terminology

The aircraft account identifies its Volz link as RS-485. Volz manufacturer information describes RS-485 serial actuator options. The ArduPilot Volz wiki page uses RS-422 terminology and marks its own setup guidance as a work in progress. This case study preserves the reported aircraft interface without treating that wiki page as a wiring specification for the installed hardware.

## Presentation references

The README's requirements-to-validation organization follows Musaab's existing [BLDC-FOC](https://github.com/MusaabTaha/BLDC-FOC) presentation, with the project-status and specification-table style also used in [EduScope](https://github.com/MusaabTaha/EduScope). Sections are adapted to a retrospective aircraft-integration case study.

## Illustrations

The airframe general-arrangement sheet is a concept illustration using the reported 7 m span, 5 m length, V-tail, and 250 kg MTOW. Geometry beyond those details is illustrative.

The system-architecture diagram is a functional overview prepared from the project account. It is not an original electrical schematic.
