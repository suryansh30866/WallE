# WALL-E

WALL-E is a robot we’re building to move around, sense its surroundings, and interact with people in a more expressive way. Its design takes inspiration from the WALL-E film. The project is a work in progress, and we’re adding and refining its features as we go.

<img width="1080" height="720" alt="{AD033E16-05F9-4202-9009-17E914F6E888}" src="https://github.com/user-attachments/assets/34ac1108-7a6f-4a4a-ab0d-7feb27e892c7" />

<img width="1080" height="719" alt="{13F53F7E-D268-4D90-A9F6-6B937521895A}" src="https://github.com/user-attachments/assets/99419cdf-1541-4b83-8fb6-cbb053376b6f" />

<img width="1080" height="720" alt="{42974914-C8C6-4BD0-9161-67F94780F169}" src="https://github.com/user-attachments/assets/01303b17-054e-4d64-b028-7d4f24a522cb" />

<img width="1080" height="720" alt="{A3F09CD5-D716-495D-8826-442C3D0E48EA}" src="https://github.com/user-attachments/assets/d1814ed7-d215-47b8-bd5d-d77828191887" />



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
