# Subsystem Contributions

[Back to project overview](../README.md)

## 1. Flight-control platform

**Platform:** Pixhawk hardware running customized ArduPilot firmware.

Musaab built the aircraft's embedded-system integration around this platform and led the electronics, embedded software, and flight-control scope. His responsibility extended to coordination with aerospace, manufacturing, and test teams.

## 2. Flight-surface actuation

**Hardware:** approximately eight Volz servos.

**Communication:** the Volz serial protocol over the aircraft's reported RS-485 interface.

**Aircraft functions:** flaps, ailerons, and V-tail surfaces.

The work covered integration of serial actuator control with the autopilot and the aircraft's flight surfaces, using the existing Volz protocol available within the ArduPilot ecosystem.

Exact servo types, address assignments, surface allocation, interface circuits, and mechanical linkages have not been supplied.

## 3. Engine and ECU integration

**Manufacturer:** Zanzottera.

**Interface:** RS-232 between the engine ECU and the flight-controller integration.

Musaab developed the engine-ECU driver from scratch within the ArduPilot software work. It enabled throttle-command communication and exchange of engine data with the flight controller.

The engine model, ECU version, complete telemetry-field set, and source code are not part of the supplied material. No model-specific engine ratings are inferred from manufacturer examples.

## 4. Hydraulic braking

**Controller:** a microcontroller-based embedded system running an RTOS.

**Actuation:** hydraulic pump.

**Command source:** the autopilot / flight controller.

Musaab designed the real-time brake-control subsystem to receive braking commands and control pump actuation. The MCU, RTOS name, command transport, hydraulic ratings, and detailed pump-drive circuitry have not been specified.

## 5. Airspeed sensing

Musaab developed airspeed-sensing systems for the aircraft, with reliable measurement at high altitude as the stated design objective.

The available account does not specify a sensor model, sensing arrangement, compensation method, operating-altitude limit, or numerical accuracy. Those details can be added from the original engineering record when available.

## 6. Fuel-level sensing

The aircraft included fuel-level sensing in its tank as part of the onboard system scope. The sensor's analog signal was connected to an **ADC input on the flight controller** for fuel-level measurement.

## 7. Charging, power, and operator interface

The aircraft included:

- Charging of the onboard battery from the engine.
- Operation using the onboard battery.
- Ground-power connection.
- An external operator panel containing switches and buttons for power operation and source selection.

Musaab designed the external user interface. Charging and power functions were included in his aircraft-level electronics and integration scope. The available account does not establish a particular charger design, battery chemistry, or switching topology.
