# NIDAR Delivery Drone

A fully custom-built quadcopter developed for the NIDAR rescue-delivery workflow. The aircraft was designed to carry five lightweight emergency packages and deliver them at geotagged locations using a combination of PX4 flight automation, Raspberry Pi 5 mission logic, AI-assisted survivor detection, and a servo-operated release carrier.

<p align="center">
  <img src="Images/Delivery_Drone_1.jpeg" alt="Physical NIDAR delivery drone" width="80%">
</p>

## Project overview

The delivery drone was designed as an aerial logistics platform for emergency-response scenarios. A Ground Control Station (GCS) supplied a set of five geotagged delivery locations to the Raspberry Pi 5 over telemetry. The Raspberry Pi prepared and uploaded the flight mission to the H743 flight controller using MAVLink.

At each delivery location, the companion computer used the Raspberry Pi AI Camera to detect the target survivor, used a time-of-flight (ToF) sensor to estimate clearance from the ground, and corrected the approach position before commanding the corresponding package bay to release. After completing the delivery sequence, the aircraft returned to base for reloading and battery replacement or charging.

## Key capabilities

- Fully custom quadcopter frame using 3D-printed ASA parts and carbon-fibre members.
- PX4-based flight control on a MicroAir H743 V2 flight stack.
- Raspberry Pi 5 companion computer for mission planning and vision-assisted delivery.
- MAVLink communication between the companion computer and flight controller.
- CNN-based survivor detection using the Raspberry Pi AI Camera.
- ToF-based ground-clearance measurement during the final approach.
- Five independently actuated package bays, controlled by an Arduino Nano and five servos.
- Onboard identification lights.

## System specifications

| Subsystem | Specification |
|---|---|
| Aircraft type | Custom quadcopter |
| Approximate footprint | 4 ft × 4 ft with propellers installed |
| Frame construction | 3D-printed ASA components, carbon-fibre rods and sheets |
| Motors | 4 × Tarot 4008, 330 KV |
| Propellers | 15-inch |
| Reported maximum thrust | Approximately 10 kgf |
| Flight controller | MicroAir H743 V2 flight stack |
| Flight-control firmware | Custom PX4 build |
| ESC | 4-in-1 ESC using DShot |
| Companion computer | Raspberry Pi 5 |
| Camera | Raspberry Pi AI Camera |
| Ground-clearance sensor | ToF sensor, up to 10 m range |
| Battery | 6S, 16,000 mAh |
| Reported maximum flight time | Up to 30 minutes |
| Delivery payload | 1 kg total: 5 packages of 200 g each |
| Release mechanism | Five-servo package carrier |
| Servo controller | Arduino Nano |
| Pi-to-Nano interface | Telemetrix |
| Flight-computer interface | MAVLink |

> **Performance note:** Thrust and endurance are the reported project figures. Actual flight time and payload capability depend on battery condition, aircraft mass, weather, flight profile, and the test configuration. The repository does not currently include a test log defining the conditions under which the maximum figures were measured.

## System architecture

The system was divided into a flight-control layer, a companion-computer layer, and a dedicated package-release controller.

```mermaid
flowchart LR
    GCS["Ground Control Station<br/>5 geotagged locations"]
    RPI["Raspberry Pi 5<br/>Mission planning and corrections"]
    CAM["Raspberry Pi AI Camera<br/>CNN survivor detection"]
    TOF["10 m ToF sensor<br/>Ground clearance"]
    FC["MicroAir H743 V2<br/>Custom PX4 firmware"]
    ESC["4-in-1 ESC<br/>DShot"]
    MOTORS["4 × Tarot 4008 motors<br/>15-inch propellers"]
    NANO["Arduino Nano<br/>Telemetrix"]
    SERVOS["5 servos<br/>Package release carrier"]

    GCS -->|"Telemetry: coordinates"| RPI
    CAM -->|"Detection results"| RPI
    TOF -->|"Range measurements"| RPI
    RPI <-->|"MAVLink: mission and control"| FC
    FC -->|"DShot"| ESC
    ESC --> MOTORS
    RPI -->|"Telemetrix commands"| NANO
    NANO --> SERVOS
```

## Mission sequence

1. The GCS collects or selects five geotagged delivery locations.
2. The coordinates are transmitted to the Raspberry Pi 5 over telemetry.
3. The Raspberry Pi prepares the mission and sends it to the PX4 flight controller using MAVLink.
4. With the five packages loaded and the mission ready, the aircraft takes off and follows the uploaded route.
5. At a delivery waypoint, the Raspberry Pi takes over the final approach using the camera-based detection and positioning workflow.
6. The AI Camera provides survivor-detection results. The ToF sensor measures the distance to the ground while the Raspberry Pi corrects the drop position.
7. Once the aircraft reaches the configured safe release height and position, the Raspberry Pi commands the Arduino Nano to actuate the selected servo.
8. The aircraft returns to the mission route and proceeds to the next delivery location.
9. After all five packages have been released, the drone returns to base for reloading, a new set of coordinates, and a charged battery.

## Mechanical design

The airframe was designed specifically for this build rather than assembled from a standard off-the-shelf frame. The structure combines carbon-fibre rods and sheets with custom 3D-printed ASA components for the central structure, component mounts, and supporting fixtures.

ASA was selected for its UV and chemical resistance and for a rigidity profile similar to ABS. The CAD renders below show the overall layout and selected custom components.

<p align="center">
  <img src="Images/Deliver_Drone_3D.png" alt="Overall 3D CAD render of the delivery drone" width="75%">
</p>

| CAD view / component | Preview |
|---|---|
| Top view | ![Top view](Images/Deliver_Drone_Top.png) |
| Bottom view | ![Bottom view](Images/Deliver_Drone_Bottom.png) |
| Front view | ![Front view](Images/Deliver_Drone_Front.png) |
| Side view | ![Side view](Images/Deliver_Drone_Side.png) |
| Motor mount | ![Motor mount](Images/Deliver_Drone_Motor_Mount.png) |
| Battery holder | ![Battery holder](Images/Deliver_Drone_Battery_Holder.png) |

## Payload carrier and drop mechanism

The carrier accommodates five individual packages, each weighing approximately 200 g. A dedicated servo operates each release bay, allowing the packages to be released one at a time at their assigned delivery locations.

The five servos are connected to a separate Arduino Nano. The Raspberry Pi 5 sends release commands to the Nano through Telemetrix, keeping the servo actuation interface separate from the flight controller.

<p align="center">
  <img src="Images/Deliver_Drone_Carrier.png" alt="Five-bay delivery carrier CAD render" width="75%">
</p>

<p align="center">
  <img src="Images/Deliver_Drone_Drop_Mechanism_1.png" alt="Package release mechanism CAD render" width="48%">
  <img src="Images/Deliver_Drone_Drop_Mechanism_2.png" alt="Package release assembly CAD render" width="48%">
</p>

## Companion computer and perception

The Raspberry Pi 5 acts as the mission-level computer. Its responsibilities include receiving the delivery coordinates, preparing the flight plan, communicating with the flight controller over MAVLink, processing survivor-detection results, and calculating final delivery-position corrections.

A CNN-based model was trained for survivor detection and integrated with the Raspberry Pi AI Camera. The AI Camera was selected to reduce the image-inference workload placed on the Raspberry Pi. During the final approach, the ToF sensor provides ground-clearance measurements so the aircraft can descend to the configured release height.

A thermal camera was identified as a future improvement to support detection in conditions where visible-light imagery may be insufficient. It was not part of the documented build.

## Flight control and propulsion

The MicroAir H743 V2 flight stack runs a custom PX4 firmware build. The Raspberry Pi communicates with the flight controller through MAVLink for mission transfer and companion-computer control. The flight controller drives the 4-in-1 ESC using DShot, and the ESC controls the four Tarot 4008 330 KV motors.

The aircraft uses 15-inch propellers and a 6S 16,000 mAh battery. Onboard lights were added to make the aircraft easier to identify while in the air.

## Media

- [View the physical drone photograph 1](Images/Delivery_Drone_1.jpeg)
- [View the physical drone photograph 2](Images/Delivery_Drone_2.jpeg)
- [Watch the package drop-test video](Images/Delivery_Drone_Drop_Test.mp4)

## Documentation

See **[Documentation/Project_Documentation.md](Documentation/Project_Documentation.md)** for the detailed design description, subsystem architecture, mission workflow, and implementation notes.

## Repository contents

```text
NIDAR-Delivery-Drone/
├── Documentation/
│   ├── README.md
│   └── Project_Documentation.md
├── Images/
│   ├── Deliver_Drone_3D.png
│   ├── Deliver_Drone_Battery_Holder.png
│   ├── Deliver_Drone_Bottom.png
│   ├── Deliver_Drone_Carrier.png
│   ├── Deliver_Drone_Compute.png
│   ├── Deliver_Drone_Drop_Mechanism_1.png
│   ├── Deliver_Drone_Drop_Mechanism_2.png
│   ├── Deliver_Drone_Front.png
│   ├── Deliver_Drone_Motor_Mount.png
│   ├── Deliver_Drone_Side.png
│   ├── Deliver_Drone_Top.png
│   ├── Delivery_Drone_1.jpeg
│   ├── Delivery_Drone_2.jpeg
│   └── Delivery_Drone_Drop_Test.mp4
├── LICENSE
└── README.md
```

**Repository scope:** The current repository contains project documentation, CAD renders, photographs, and the drop-test video. Editable CAD source files, PX4 source/configuration, companion-computer software, CNN model files, and detailed wiring diagrams are not currently included.

## Future scope

- Integrate a thermal camera and evaluate whether it improves survivor detection in low-visibility conditions.
- Publish the CNN model, inference pipeline, and companion-computer software.
- Add detailed wiring, power-distribution, and interface diagrams.
- Record repeatable payload, endurance, and delivery-position accuracy test results.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
