# RoVer — Autonomous Delivery on Mapped Routes

We build Rover6 in Uzbekistan to carry orders between pickup and handoff points along mapped routes. Food delivery is our first use case. We’re looking for a café partner for our first paid pilot. The same platform can also be adapted for routine transport in warehouses and industrial facilities.

[Development history](docs/development-history.md) · [Field test results](docs/test-results.md) · [Prototype demonstrations](docs/demonstrations.md) · [ROS 2 and ESP32 demo](jury_demo/README.md)

[Tashkent market analysis](docs/tashkent-market.md) · [Pilot build and budget options](docs/pilot-build.md) · [Pilot metrics](docs/pilot-metrics.md)

<p align="center">
  <img src="media/1.jpg" width="850" alt="Rover6 Autonomous Mobile Robot">
</p>

## 🎬 Rover6 in Motion

https://github.com/user-attachments/assets/35bc0364-f688-46a4-8c9d-c0f6164b4cb8

*Development prototype.* Rover6 drives away from the camera during an outdoor test on asphalt.

[View all prototype demonstrations](docs/demonstrations.md).


---

## 🚀 Project Status

Rover6 is currently at the **working MVP stage**.

We have demonstrated movement on asphalt, a low curb crossing, LiDAR mapping and route planning. We plan to measure repeatability on a mapped café route before starting paid operations.

Current capabilities include:

- Autonomous mapping and localization
- Autonomous point-to-point navigation
- Route planning
- Wheel odometry
- LiDAR-based environment perception
- Depth-camera perception
- IMU-based motion data
- ROS 2 integration
- Emergency Stop system
- On-board computing
- Independent left/right drivetrain control

---

## 🤖 Hardware Platform

Rover6 is based on a six-wheel mobile robotic platform.
## 📸 Rover6 Platform

<p align="center">
  <img src="media/1.jpg" width="48%">
  <img src="media/2.jpg" width="48%">
</p>

<p align="center">
  <img src="media/3.jpg" width="48%">
  <img src="media/4.jpg" width="48%">
</p>

See the [workshop hardware overview](docs/demonstrations.md#hardware-overview) for a closer look at the open-body development prototype and six-wheel chassis.

Main components include:

- 6-wheel electric drivetrain
- Wheel encoders
- ESP32-S3 low-level controller
- On-board high-performance computer
- RPLIDAR
- Intel RealSense depth camera
- 9-axis IMU
- Motor drivers
- Battery-powered architecture
- Emergency Stop system

The prototype's estimated weight is about **50 kg**.

We are still validating the safe payload limit. The [current field test summary](docs/test-results.md) explains the scope of the earlier load figures.

---

## 🧪 Field Testing

The team reported trial runs on routes of approximately 600 m, 800 m and 1 km. One 600 m trial completed the handoff after assistance at an uncontrolled crossing. See [field test results](docs/test-results.md) for the reported outcomes and the remaining measurements.

### Curb Traversal

https://github.com/user-attachments/assets/64afe0c8-857d-4f76-8a03-fc134440ae34

*Development prototype.* The rover crosses a low concrete curb from asphalt to soil, showing the six-wheel chassis adapting to the height change.

Explore the [complete demonstration gallery](docs/demonstrations.md) for additional workshop, driving and load demonstrations.

---

## 🧠 Software Architecture

For implementation details, see the [ROS 2 and ESP32-S3 control demo](jury_demo/README.md), which includes selected source code for the velocity-command bridge, drivetrain controller and communication watchdogs.

The autonomous navigation stack is based on:

- Ubuntu Linux
- ROS 2
- SLAM
- Localization
- Navigation and path planning
- Sensor integration
- Wheel odometry
- LiDAR processing
- Depth-camera data
- IMU data
- ESP32 motor-control interface

High-level architecture:

Sensor Data  
↓  
Localization & Mapping  
↓  
Route Planning  
↓  
Autonomous Navigation  
↓  
Velocity Commands  
↓  
ESP32-S3  
↓  
Motor Drivers  
↓  
6-Wheel Drivetrain

---

## 🗺 Autonomous Navigation

During the initial deployment, Rover6 maps its operating environment.

After the map is created, the robot can localize itself and autonomously navigate between specified points without continuous human control.

---

## 🏭 Target Applications

Our first application is food delivery on mapped routes. We are also exploring routine transport in structured environments such as:

- Manufacturing facilities
- Warehouses
- Logistics centers
- Industrial campuses
- Internal cargo transportation
- Material movement between production areas
- Autonomous delivery within controlled facilities

---

## 🎯 Project Goal

The goal of Rover6 is to reduce the cost and human workload of repetitive deliveries. A café pilot would let us measure the time and operator effort involved.

The platform is being developed as a locally engineered autonomous logistics solution for Uzbekistan with future expansion potential across Central Asia.

---

## 📌 Development Stage

**Stage:** MVP

The main hardware and software systems have been integrated and autonomous navigation is operational.

Current development focus:

- Reliability testing
- Payload testing
- Obstacle-handling validation
- Café pilot preparation
- Commercialization

Watch the [prototype load demonstration](docs/demonstrations.md#load-demonstration) and [driving and maneuvering test](docs/demonstrations.md#driving-and-maneuvering).

---

## 🇺🇿 Developed in Uzbekistan

Rover6 is designed and developed in Uzbekistan for delivery on mapped routes.

---

## 🔒 Repository Notice

This public repository contains selected project information and demonstration materials.

Some production source code, hardware configurations and proprietary components are intentionally not published.

---

## About RoVer

We are a team from Uzbekistan building an autonomous robot that carries orders along mapped routes.

[Earlier English presentation (archived PDF)](docs/rover-overview-en.pdf). It includes preliminary load and test figures. See the [current field test summary](docs/test-results.md) for the evidence and measurement gaps behind those claims.

### How We Started

We started by building a six-wheel chassis in Uzbekistan and refined the mechanics, navigation and controls across six prototype versions. Rover6 is our current build. We develop the software and mechanical design in-house. See the [development history](docs/development-history.md) and [field test results](docs/test-results.md) for workshop evidence and reported outcomes.

<p align="center">
  <img src="media/rover-build-frame.jpg" height="280" alt="Early RoVer frame on a workshop bench">
  <img src="media/rover-build-bodywork.jpg" height="280" alt="A RoVer team member working on a metal panel">
</p>

[Watch us build RoVer](https://www.youtube.com/shorts/TMK4AAX9Rsg).

### Our Team

- **Nursultan** handles mechanical design, parts fabrication, assembly, and testing.
- **Abduazim** develops the software, navigation, and robot control systems.
- **Arslan** brings experience in robotics and works on project development.

<table>
  <tr>
    <td align="center"><img src="media/team-nursultan.png" height="120" alt="Portrait of Nursultan"><br><strong>Nursultan</strong></td>
    <td align="center"><img src="media/team-abduazim.png" height="120" alt="Portrait of Abduazim"> <img src="media/team-abduazim-rover-1.png" height="120" alt="Abduazim on Rover6 showing a peace sign"> <img src="media/team-abduazim-rover-2.png" height="120" alt="Abduazim on Rover6 looking at the camera"><br><strong>Abduazim</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="media/team-arslan-2.png" height="120" alt="Second portrait of Arslan"><br><strong>Arslan</strong></td>
    <td align="center"><img src="media/team-arslan.png" height="120" alt="Portrait of Arslan"><br><strong>Arslan</strong></td>
  </tr>
</table>

### Where We're Going

We want to make autonomous delivery practical for everyday use in Uzbekistan. Our first use case is food delivery from a pickup point to a handoff point. We map the route in advance so Rover6 can carry the order autonomously. We're improving the prototype so it can make these trips reliably day after day.
