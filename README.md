# WALL-E

WALL-E is a robot we’re building to move around, sense its surroundings, and interact with people in a more expressive way. Its design takes inspiration from the WALL-E film. The project is a work in progress, and we’re adding and refining its features as we go.

## The robot

- **Movement:** Motors drive the robot, with BTS/IBT motor drivers handling motor control.
- **Sensing:** A 360-degree 2D LiDAR helps the robot sense what is around it. The build also includes sensors such as a temperature sensor.
- **Expressions:** Servo motors move the eyes to give WALL-E more ways to express itself. The hands can move with servos too.
- **Display and sound:** An onboard screen, microphone, audio amplifiers, and speakers support interaction with people.
- **Electronics:** A custom-designed PCB connects the robot’s electronics with its Raspberry Pi and other components.

Our goal is to make WALL-E feel approachable and emotionally engaging when it communicates with people. We plan to explore AI-powered interaction as the project develops.

## Bill of materials

The table below shows the component names and prices from the current BOM. The source sheet doesn’t specify quantities, so the total is the sum of the listed prices.

| Component | Price (INR) | Price (USD) |
| --- | ---: | ---: |
| Arduino UNO Q | ₹6,549 | $70.56 |
| 3.5 inch Touch Display | ₹1,249 | $13.46 |
| 2D LiDar 360 | ₹7,189 | $77.46 |
| Camera Image Sensor Module | ₹159 | $1.71 |
| Motor Driver BTS | ₹558 | $6.01 |
| Audio Decoder Module | ₹129 | $1.39 |
| Microphone Module | ₹118 | $1.27 |
| Servo Motor | ₹290 | $3.12 |
| Servo Motor | ₹300 | $3.23 |
| eSUN orange PETG, 1.75mm | ₹1,058 | $11.40 |
| Black PETG filament | ₹1,190 | $12.82 |
| M3 x 12mm SS304 Allen Countersunk Socket Screws | ₹24 | $0.26 |
| M4 x 8mm SS304 Allen Socket Head Screw | ₹40 | $0.43 |
| White Filament | ₹668 | $7.20 |
| **Total of listed prices** | **₹19,521** | **$210.33** |

Prices are copied from the current BOM and may change. We’ll update this list as the build and parts list evolve.

## What’s next

Leg movement isn’t part of the current build. It’s a complex feature, and we had limited time for this version, but we’d like to work on it in the future.

---

WALL-E is under active development. Hardware and features may change as we test and improve the robot.
