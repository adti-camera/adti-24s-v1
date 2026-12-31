# ADTi 24S V1 Mapping Camera

The ADTi 24S V1 is the second generation of ADTi's 24MP APS-C drone/UAV mapping cameras. The aluminum housing has mounting holes on the side (for gimbal) and back, designed as a 3-axis gimbal mounting or LiDAR mounting camera, with all buttons at the back for easy setup.

Official product page: [https://www.adti.camera/products/adti-24mp-24s-v1-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24s-v1-surveyor-lite-drone-mapping-cameras)

## Highlights

- 24MP APS-C Sony CMOS sensor
- Aluminum housing with side and back mounting holes
- Designed for 3-axis gimbal or LiDAR mounting
- Rear buttons for camera setup
- 152 g body, 76.5 × 62 × 38.4 mm per feature list
- JPEG / RAW / RAW+JPEG stills; HDMI HD video output

## Power

10–25 V DC (LiPo or Li-ion). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
1.0 s per capture.

## Geotagging

The official page does not specify the geotagging workflow or whether an external POS&CTRL module is required for the 24S V1. Confirm with ADTi before assuming real-time EXIF geotagging.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

## Documentation

- [Specifications](specifications/adti-24s-v1-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

