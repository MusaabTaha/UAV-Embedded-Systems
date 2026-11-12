# System Architecture

[Back to project overview](../README.md)

The aircraft used Pixhawk hardware with customized ArduPilot firmware as its central flight-control platform. Aircraft-specific functions were integrated through serial actuator and engine interfaces, a separate real-time brake controller, and sensing and power subsystems.

![Functional architecture](../assets/system-architecture.svg)

## Command and measurement boundaries

| Boundary | Direction | Reported interface | Scope |
|---|---|---|---|
| Flight controller to flight-surface actuators | Command output | Volz serial protocol over RS-485 | Approximately eight servos across flaps, ailerons, and V-tail surfaces |
| Flight controller to engine ECU | Command output | RS-232 | Throttle-command communication through the custom ArduPilot driver |
| Engine ECU to flight controller | Data input | RS-232 | Engine-data communication through the same driver |
| Flight controller to brake controller | Command output | Not specified | Brake request from the autopilot |
| Brake controller to hydraulic pump | Actuation output | Not specified | Pump control for braking |
| Airspeed sensing to flight-control system | Measurement input | Not specified | Airspeed information for the high-altitude use case |
| Tank fuel-level sensor to flight controller | Measurement input | Flight-controller ADC input | Analog fuel-level measurement |

The servo count is approximate. A channel-by-channel allocation and the fitted actuator models have not been supplied.

## Power and operator functions

The aircraft included engine charging of the onboard battery, operation from the onboard battery, ground-power connection, and an external switches-and-buttons panel for the operator. Musaab designed the external operator interface.

These functions are shown as part of the aircraft's electrical-system scope. The drawing does not establish a wiring topology, source-switching circuit, battery-management design, or electrical rating.

## Fuel monitoring

A fuel-level sensing system was fitted in the aircraft tank. Its analog signal was connected to an ADC input on the Pixhawk flight controller for fuel-level measurement.

## Software ownership boundaries

| Component | Project relationship |
|---|---|
| Pixhawk | Existing flight-controller hardware platform |
| ArduPilot | Existing open-source autopilot framework, customized and integrated for the aircraft |
| Volz protocol | Existing servo communication protocol used in the integration |
| Engine-ECU driver | Developed from scratch by Musaab within the ArduPilot integration work |
| Brake-controller firmware | Custom MCU / RTOS subsystem designed by Musaab |
| Airspeed subsystem | Developed by Musaab for the aircraft's measurement use case |

This case study describes functional integration boundaries. Source-level module names, RTOS tasks, timing budgets, and packet formats are not specified.
