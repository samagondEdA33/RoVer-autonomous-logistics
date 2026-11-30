# How we developed RoVer

We started by building a six-wheel chassis in Uzbekistan. Across six prototype versions, we refined the mechanics, navigation and drive controls. The workshop photos and videos document parts of that work. We are still collecting dated build records and configuration details for versions 1–5. [Project history](../README.md#how-we-started) · [Workshop build video](https://www.youtube.com/shorts/TMK4AAX9Rsg)

## Chassis and fabrication

The workshop materials show an early frame on the bench, work on the body panels, and the equipment we use to cut and bend sheet metal. We used Viktor Belov's open frame drawings as a reference when estimating fabrication work. The drawings describe the reference chassis. We still need to document the differences between those drawings and our assembled prototype. [Workshop fabrication](demonstrations.md#workshop-fabrication) · [Frame reference and license](https://github.com/belovictor/rover6_hardware/tree/d6840e5173b1e565bb48dae304bf13e7e7588584)

## Rover6 today

Rover6 is our current prototype for carrying orders on mapped routes. The demonstrations show driving and maneuvering on asphalt, crossing a low curb, a LiDAR map and route planning, and movement under load. The open-body workshop setup differs from the configuration in the project photographs. The public control demo documents the path from ROS 2 velocity commands to the ESP32-S3 drive controller and explains the bench check. [Prototype demonstrations](demonstrations.md) · [ROS 2 and ESP32-S3 demo](../jury_demo/README.md)

Our November 2026 team summary reports trials at approximately 600 m, 800 m and 1 km. One of the 600 m trials completed a handoff after an operator assisted at an uncontrolled crossing. We are using the next café pilot to record how often we can complete a delivery, how much operator time it takes, and what each completed order costs. [Reported trial outcomes](test-results.md) · [Pilot measurements](pilot-metrics.md)
