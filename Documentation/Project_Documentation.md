# NIDAR Delivery Drone — Project Documentation

## 1. Project overview

The NIDAR Delivery Drone is a custom-built quadcopter developed as an aerial package-delivery platform for emergency-response operations. Its purpose was to transport small survival packages to a set of geotagged locations and release them after a final, vision-assisted approach.

The aircraft combined a custom mechanical structure, PX4-based flight control, a Raspberry Pi 5 companion computer, camera-based survivor detection, range sensing, and a five-channel servo release carrier.

The platform was designed around a batch of five packages. Each package weighed approximately 200 g, giving a total carried payload of 1 kg.

### 1.1 Design objectives

- Build a large-format quadcopter using a custom frame rather than a standard commercial frame.
- Carry five independent packages and release them sequentially.
- Use a flight controller for low-level flight control and autonomous waypoint execution.
- Use a companion computer for mission preparation and visual correction near delivery locations.
- Detect survivors using a CNN-based vision system.
- Measure ground clearance during the final descent using a ToF sensor.
- Make the aircraft identifiable in flight using onboard lights.

### 1.2 Aircraft overview

The aircraft footprint was approximately 4 ft × 4 ft with propellers installed. The structure used carbon-fibre rods and sheets together with custom 3D-printed ASA components.

<p align="center">
  <img src="../Images/Delivery_Drone_1.jpeg" alt="Physical NIDAR delivery quadcopter" width="82%">
</p>

<p align="center">
  <img src="../Images/Delivery_Drone_2.jpeg" alt="Top view of the assembled delivery quadcopter" width="82%">
</p>

## 2. System specifications

| Parameter | Project specification |
|---|---|
| Aircraft configuration | Quadcop­ter |
| Approximate footprint | 4 ft × 4 ft, including propellers |
| Frame materials | 3D-printed ASA, carbon-fibre rods and sheets |
| Motor | Tarot 4008, 330 KV |
| Motor count | 4 |
| Propeller size | 15-inch |
| Reported maximum thrust | Approximately 10 kgf |
| Flight controller | MicroAir H743 V2 flight stack |
| Flight firmware | Custom PX4 build |
| ESC | 4-in-1 ESC |
| ESC protocol | DShot |
| Companion computer | Raspberry Pi 5 |
| Companion-to-flight-controller link | MAVLink |
| Camera | Raspberry Pi AI Camera |
| Survivor-detection algorithm | CNN-based detector |
| Range sensor | ToF sensor, up to 10 m range |
| Battery | 6S, 16,000 mAh |
| Reported maximum flight time | Up to 30 minutes |
| Total delivery payload | 1 kg |
| Package count and mass | 5 packages, approximately 200 g each |
| Package release | Five-servo carrier |
| Servo controller | Arduino Nano |
| Raspberry Pi-to-Nano interface | Telemetrix |
| Identification | Onboard lights |

**Performance figures:** The thrust and flight-time values above are the reported project figures. They should be treated as approximate maximum values, not guaranteed operating performance. The available repository material does not specify the test mass, payload state, weather, battery age, flight profile, or measurement procedure associated with those figures.

## 3. System architecture

The design separates the responsibilities of mission management, flight stabilization and navigation, visual perception, and payload actuation.

### 3.1 Functional blocks

- **Ground Control Station:** Provides the set of five geotagged delivery locations and transmits the coordinates to the companion computer through telemetry.
- **Raspberry Pi 5:** Receives coordinates, prepares the mission, communicates with the flight controller using MAVLink, uses survivor-detection results to guide the final approach, reads ground-clearance information from the ToF sensor, and issues package-release commands.
- **MicroAir H743 V2 flight stack:** Runs the custom PX4 build and is responsible for the aircraft's flight-control functions and mission execution.
- **4-in-1 ESC:** Receives motor commands from the flight controller using DShot and drives the four propulsion motors.
- **Raspberry Pi AI Camera:** Supplies the camera and AI inference capability used by the survivor-detection workflow.
- **Arduino Nano:** Receives commands from the Raspberry Pi through Telemetrix and operates the five package-release servos.

### 3.2 Architecture diagram

```mermaid
flowchart TB
    subgraph GROUND["Ground segment"]
        GCS["Ground Control Station<br/>Selects 5 geotagged locations"]
    end

    subgraph COMPANION["Companion-computer and perception layer"]
        RPI["Raspberry Pi 5<br/>Mission planning<br/>Approach correction"]
        AICAM["Raspberry Pi AI Camera<br/>CNN survivor detection"]
        TOF["ToF sensor<br/>Ground-clearance measurement"]
    end

    subgraph FLIGHT["Flight-control and propulsion layer"]
        FC["MicroAir H743 V2<br/>Custom PX4 build"]
        ESC["4-in-1 ESC<br/>DShot"]
        MOTORS["4 × Tarot 4008 330 KV<br/>15-inch propellers"]
    end

    subgraph PAYLOAD["Payload release layer"]
        NANO["Arduino Nano<br/>Telemetrix interface"]
        SERVO["5 servos"]
        CARRIER["5-bay package carrier<br/>5 × 200 g packages"]
    end

    GCS -->|"Telemetry coordinates"| RPI
    AICAM -->|"Image and detection output"| RPI
    TOF -->|"Range data"| RPI
    RPI <-->|"MAVLink mission / external control"| FC
    FC -->|"DShot motor output"| ESC
    ESC --> MOTORS
    RPI -->|"Telemetrix commands"| NANO
    NANO --> SERVO
    SERVO --> CARRIER
```

The diagram represents the functional interfaces described for the project. It is not a wiring diagram and does not specify electrical pin assignments, connector types, power rails, or telemetry radio hardware.

## 4. Mechanical design

### 4.1 Frame construction

The aircraft was designed and built around a custom frame. Carbon-fibre rods and sheets formed the primary structural members, while 3D-printed ASA parts were used for custom mounting and structural components.

The approximate overall footprint was 4 ft × 4 ft with the propellers installed. The CAD views show the four-arm quadcopter layout, central equipment stack, landing structure, battery mounting region, and underside package carrier.

### 4.2 Material selection: ASA

Acrylonitrile Styrene Acrylate (ASA) was selected for the printed components because of its UV resistance, chemical resistance, and rigidity profile similar to ABS. These properties made it suitable for the exposed, custom-fitted parts of the airframe.

The primary structural members also used carbon-fibre rods and sheets. The combination allowed the design to use printed geometry for custom interfaces while retaining carbon-fibre members in the frame.

### 4.3 CAD views

**Overall assembly**

![Overall 3D assembly](../Images/Deliver_Drone_3D.png)

**Top view**

![Top view](../Images/Deliver_Drone_Top.png)

**Bottom view**

![Bottom view](../Images/Deliver_Drone_Bottom.png)

**Front view**

![Front view](../Images/Deliver_Drone_Front.png)

**Side view**

![Side view](../Images/Deliver_Drone_Side.png)

### 4.4 Custom components

The repository includes renders of selected custom components:

- **Motor mount:** Printed mount interface between the motor assembly and the carbon-fibre arm.
- **Battery holder:** Dedicated mounting structure for the flight battery.
- **Delivery carrier:** Under-slung structure with five package positions.
- **Drop mechanism:** Individual servo-operated release elements for the package bays.
- **Compute/electronics mounting:** CAD view of the central electronics mounting arrangement.

![Motor mount render](../Images/Deliver_Drone_Motor_Mount.png)

![Battery holder render](../Images/Deliver_Drone_Battery_Holder.png)

![Companion-computer and electronics mounting render](../Images/Deliver_Drone_Compute.png)

The renders are visual design references. The editable CAD source files are not present in the current repository snapshot.

## 5. Propulsion and power system

### 5.1 Propulsion

The quadcopter used four Tarot 4008 motors rated at 330 KV, paired with 15-inch propellers. The motors were driven through a 4-in-1 ESC connected to the flight controller using the DShot protocol.

The reported maximum thrust for the aircraft was approximately 10 kgf. This is recorded as a project-reported system figure; no thrust-stand data or motor/propeller test table is currently included in the repository.

### 5.2 Battery

The aircraft used a 6S, 16,000 mAh battery. The reported maximum flight time was up to 30 minutes.

Endurance is affected by total take-off mass, payload, battery condition, weather, and the mission profile. The 30-minute figure should therefore be interpreted as a reported maximum, not an endurance guarantee for every delivery mission.

### 5.3 Identification lights

Lights were installed on the drone to make it easier to identify while airborne.

## 6. Flight-control system

### 6.1 Flight controller

The flight controller was a MicroAir H743 V2 flight stack. A custom-built PX4 firmware image was flashed onto the flight controller.

The flight controller handled the flight-control layer, while the Raspberry Pi 5 acted as the companion computer for mission preparation and high-level delivery logic.

### 6.2 ESC interface

A 4-in-1 ESC was used for the four motors. The flight controller communicated motor commands to the ESC using DShot.

### 6.3 MAVLink communication

The Raspberry Pi 5 communicated with the flight controller over MAVLink. The companion computer used this link to upload the waypoint mission and coordinate the flight with the final delivery-approach logic.

### 6.4 Flight-mode terminology

The project workflow describes the final approach as entering **Guided mode**, followed by a return to **Mission mode** after the package was released.

The exact flight-mode mapping should be checked against the custom PX4 build and its flight logs before this is used as a firmware-level implementation reference. In standard PX4 documentation, companion-computer control using external MAVLink setpoints is described under **Offboard mode**. This project documentation retains the team's Guided-mode description without assuming that the custom firmware used the standard PX4 mode mapping.

## 7. Companion computer and computer vision

### 7.1 Raspberry Pi 5

The Raspberry Pi 5 served as the companion computer and mission-level controller. Its responsibilities included:

- Receiving the five geotagged mission locations from the GCS through telemetry.
- Preparing the delivery mission and transferring it to the flight controller using MAVLink.
- Coordinating the transition between waypoint travel and the final delivery approach.
- Receiving survivor-detection output from the AI-camera workflow.
- Calculating position corrections for the delivery approach.
- Using ToF range measurements to monitor the distance to the ground.
- Sending package-release commands to the Arduino Nano.

### 7.2 Survivor detection using a CNN

A convolutional neural network (CNN) was trained for survivor detection and integrated into the Raspberry Pi AI Camera workflow. The AI Camera was used to reduce the image-inference workload that would otherwise be placed on the Raspberry Pi 5.

The detection output was used by the companion computer during the final approach to identify the target and help correct the delivery position.

The current repository does not include the trained model, dataset, training configuration, model conversion artifacts, inference code, confidence thresholds, or detection-performance metrics. Those details should be added when the model and software are published.

### 7.3 Time-of-flight ranging

A ToF sensor with a stated range of up to 10 m was used to measure the distance between the drone and the ground during descent.

The Raspberry Pi used the range information to determine when the drone approached the configured safe release height. Range sensing was used alongside camera-based target detection and position correction.

## 8. Payload carrier and release mechanism

### 8.1 Payload arrangement

The delivery carrier was designed to carry five packages. Each package weighed approximately 200 g, for a total payload of 1 kg.

![Five-package carrier CAD render](../Images/Deliver_Drone_Carrier.png)

### 8.2 Servo-operated release

Each package bay had an independently actuated servo. This made it possible to release the five packages sequentially rather than dropping the payload as a single unit.

![Drop mechanism assembly](../Images/Deliver_Drone_Drop_Mechanism_1.png)

![Drop mechanism detail](../Images/Deliver_Drone_Drop_Mechanism_2.png)

### 8.3 Arduino Nano and Telemetrix

The five servos were connected to a separate Arduino Nano. The Raspberry Pi 5 controlled this Arduino using Telemetrix.

The functional command path was:

1. The Raspberry Pi determines which package bay should be released.
2. The Pi sends the corresponding command to the Arduino Nano through Telemetrix.
3. The Nano actuates the selected servo.
4. The selected bay releases its package.

The precise servo pin mapping, angle limits, release timing, power distribution, and mechanical reset procedure are not documented in the current repository.

## 9. Mission planning and delivery workflow

### 9.1 Mission preparation

The GCS supplied five geotagged delivery points. The coordinates were transferred to the Raspberry Pi 5 through telemetry. The companion computer then generated the mission and uploaded it to the flight controller using MAVLink.

### 9.2 Flight and package delivery

The operational sequence was:

1. **Coordinate preparation:** The GCS identifies or selects the five target coordinates and transmits them to the Raspberry Pi.
2. **Mission upload:** The Raspberry Pi prepares the waypoint mission and uploads it to the H743 flight controller over MAVLink.
3. **Pre-flight preparation:** The carrier is loaded with five packages and the aircraft is prepared for flight.
4. **Take-off and transit:** The drone takes off and follows the mission route to the first delivery waypoint.
5. **Target detection:** At the delivery location, the companion computer uses the AI Camera's CNN-based detection workflow to detect the survivor.
6. **Final position correction:** The Raspberry Pi uses the camera-based target information to correct the approach position.
7. **Controlled descent:** The ToF sensor measures ground clearance while the drone descends toward the configured safe drop height.
8. **Package release:** Once the release conditions are met, the Raspberry Pi commands the Arduino Nano to actuate the corresponding servo.
9. **Mission continuation:** After the package is released, the drone returns to the mission route and proceeds toward the next delivery point.
10. **Return to base:** Once all five packages are delivered, the drone returns to base.
11. **Turnaround:** The carrier is reloaded, a new set of coordinates is supplied, and the battery is charged or replaced before the next sortie.

### 9.3 Mission workflow diagram

```mermaid
flowchart TD
    A["GCS selects 5 geotagged locations"] --> B["Coordinates sent to Raspberry Pi 5"]
    B --> C["Pi prepares waypoint mission"]
    C --> D["Mission uploaded to PX4 using MAVLink"]
    D --> E["Load 5 packages and complete pre-flight checks"]
    E --> F["Take off and follow Mission route"]
    F --> G["Reach next delivery waypoint"]
    G --> H["Begin companion-computer-guided approach"]
    H --> I["AI Camera detects survivor"]
    I --> J["Pi corrects target/drop position"]
    J --> K["ToF measures ground clearance"]
    K --> L["Descend to configured safe release height"]
    L --> M["Pi commands Arduino Nano"]
    M --> N["Selected servo releases one package"]
    N --> O{"Packages remaining?"}
    O -- "Yes" --> P["Resume mission route"]
    P --> G
    O -- "No" --> Q["Return to base"]
    Q --> R["Reload packages, update coordinates,<br/>charge or replace battery"]
```

The sequence describes the intended operating workflow. Detailed mission parameters, safety interlocks, abort conditions, and failsafe behavior are not included in the current repository.

## 10. Test media

A package drop-test video is included in the Images folder:

[Open the delivery drone drop-test video](../Images/Delivery_Drone_Drop_Test.mp4)

The repository also contains two photographs of the assembled drone. The available media demonstrates the physical build and provides a visual record of the package-release test. Quantitative delivery accuracy, repeatability, and full-mission endurance results are not currently documented.

## 11. Future scope

### Thermal imaging

A thermal camera was planned as a future addition to improve survivor detection, particularly in conditions where visible-light imagery may be less informative. It was not part of the documented hardware configuration.

### Further engineering documentation

The following additions would make the project easier to reproduce and evaluate:

- Editable CAD source files and a mechanical bill of materials.
- Electrical wiring and power-distribution diagrams.
- PX4 build configuration, parameters, and firmware source or build instructions.
- Raspberry Pi mission-planning and MAVLink software.
- CNN training details, model artifacts, and inference pipeline.
- Arduino Nano firmware and servo-channel mapping.
- Measured thrust, endurance, payload, and delivery-position test results.
- Documented failsafe, lost-link, low-battery, and package-release interlock behavior.

## 12. Repository contents and current scope

The repository currently contains the photographs, CAD renders, package drop-test video, and this documentation.

It does **not** currently contain the editable CAD source, flight-controller firmware source, Raspberry Pi application code, CNN training or deployment artifacts, Arduino firmware, or detailed electrical schematics. The diagrams in this document therefore describe the functional architecture and should not be treated as wiring or firmware implementation references.

## 13. Technical references

- [PX4 Mission Mode — Multicopter](https://docs.px4.io/main/en/flight_modes_mc/mission) — background on mission execution in PX4.
- [PX4 Offboard Mode](https://docs.px4.io/main/en/flight_modes/offboard) — standard PX4 companion-computer control using external setpoints.
- [Raspberry Pi AI Camera documentation](https://www.raspberrypi.com/documentation/accessories/ai-camera.html) — camera architecture, model deployment, and inference output.

These references explain the standard platform concepts. The project's custom PX4 build and actual software implementation should be consulted for exact parameter names, mode mappings, and message behavior.

## 14. Safety and use

This document is a project description, not a flight manual or a validated operational procedure. A large multirotor carrying a suspended payload presents significant risks. Any reproduction or flight testing requires appropriate airworthiness review, propeller-safe bench procedures, calibrated sensors, verified failsafe behavior, controlled test areas, and compliance with applicable aviation rules. Do not infer that a particular safety feature was implemented unless it is verified in the actual firmware and test records.
