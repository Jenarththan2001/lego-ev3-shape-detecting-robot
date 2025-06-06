# LEGO EV3 Robot: Line Following and Shape Identification

An autonomous LEGO Mindstorms EV3 robot that drives one full lap around a circular track using **PID line following**, and **identifies the shape of an object at the centre of the circle** (circle, triangle or square) by counting the corners its ultrasonic sensor sees. The result is shown on the EV3's status light. No camera and no geometry computation: just three sensors and a control loop.

**Period:** March - June 2025 · **Platform:** LEGO Mindstorms EV3, EV3 Classroom block programming · **Team project (4 members)**

![Robot circling a square object](assets/robot-around-square.png)

## How it works
| Task | Sensor | Method |
|---|---|---|
| Stay on the circular path | Colour sensor (reflected light, facing down) | PID controller steering a differential drive |
| Know when one lap is done | Gyro sensor | Stop when the accumulated heading reaches -360° |
| Detect corners of the centre object | Ultrasonic sensor (facing the centre) | Count sudden jumps in measured distance |
| Report the shape | EV3 status light | Green = circle, Red = triangle, Orange = square |

### The arena
A yellow tape circle of radius about 1.3 m (5 cm wide) on a smooth floor, with a cylinder, square box or triangle placed at the centre. The robot starts on the circle and completes one lap while navigating and detecting at the same time.

![Arena layout](assets/arena-layout.png)

### Hardware
EV3 brick, two large motors (ports A and D, differential drive), colour sensor (port 1), gyro sensor (port 3), ultrasonic sensor (port 4), standard LEGO wheels.

## Navigation: PID line following
The robot follows the *edge* of the yellow tape, steering to hold a target reflected-light value. The floor reads about 18 and the tape about 58, so the target is the midpoint, **38**.

```
error        = target - reflected_light
integral    += error
derivative   = error - last_error
speedChange  = Kp*error + Ki*integral + Kd*derivative

motor A speed = 60 + speedChange
motor D speed = 60 - speedChange
```

| Gain | Value | Role |
|---|---|---|
| Kp | 0.075 | Strong but stable correction. Higher values caused oscillation, lower values made steering sluggish. |
| Ki | 0.00005 | Small, to remove steady drift from calibration or wheel asymmetry without integral windup. |
| Kd | 0.050 | Damps rapid swings near curves and noisy readings. |

The gains were tuned by hand: P alone first, then D to cut overshoot, then a small I term, then all three refined under different lighting and floor conditions.

## Shape detection: counting corners
While circling, the ultrasonic sensor points at the centre object. Facing a **flat side** the distance stays roughly constant. Passing a **corner**, the beam suddenly opens out and the distance jumps. A corner is counted only when both conditions hold:

```
|distance_now - distance_previous| > 130 cm   AND   time_since_last_corner > 6 s
```

The 6-second timer is a debounce, so noise around one corner is not counted twice. Each counted corner makes the robot beep. At the end of the lap:

| Corners counted | Shape | Status light |
|---|---|---|
| 0 | Circle | Green |
| 3 | Triangle | Red |
| 4 (anything else) | Square | Orange |

| Cylinder | Square | Triangle |
|---|---|---|
| ![Cylinder](assets/robot-around-cylinder.png) | ![Square](assets/robot-around-square.png) | ![Triangle](assets/robot-around-triangle.png) |
| ![Cylinder geometry](assets/detection-geometry-cylinder.png) | ![Square geometry](assets/detection-geometry-square.png) | ![Triangle geometry](assets/detection-geometry-triangle.png) |

*Top row: the robot in the arena. Bottom row: the geometry seen by the ultrasonic sensor as it passes each object (the cylinder gives a constant distance, the square four corners, the triangle three).*

## Stopping after one lap
The gyro angle is reset to 0 at the start and the robot stops when it reaches -360°. The motor-encoder route was calculated (a 1.3 m radius is about 8.17 m, or 46 wheel rotations of a 5.6 cm wheel) but deliberately not used, since the gyro measures the lap directly and does not depend on wheel slip.

## System flowchart and program
| Flowchart | EV3 Classroom program |
|---|---|
| ![Flowchart](assets/system-flowchart.png) | ![Block program](assets/ev3-block-program.png) |

The program is in [ev3-program/shape-detection-robot.lmsp](ev3-program/shape-detection-robot.lmsp). Open it with LEGO **EV3 Classroom** and connect an EV3 with the ports listed above.

## Results
Tested on all three objects, each classified within a single lap of about 30 seconds:

| Object | Corners counted | Classified as | Light |
|---|---|---|---|
| Cylinder | 0 | Circle | Green |
| Triangle | 3 | Triangle | Red |
| Square | 4 | Square | Orange |

All three were classified correctly across multiple trials under standard lab conditions, with no misclassifications observed.

## Limitations and ideas
- **Gyro drift** caused a small angle overshoot on longer runs.
- **Sensor noise at corners** sometimes triggered early detections, mitigated by the debounce.
- **Lighting** affects the colour sensor, so the 38 target needs recalibrating in a new environment.
- **The thresholds are tuned to this arena.** The 130 cm jump relates to the 1.3 m radius, and the fixed 6 s debounce is tight when a lap takes about 30 s (four corners are roughly 7.5 s apart). An adaptive debounce based on angular speed would be more robust.
- **Classification is by edge count only**, so it assumes the object sits at the centre and cannot tell a square from a rectangle.
- Possible next steps: a moving-average filter on the ultrasonic readings, motor-encoder cross-checking for distance travelled, and modular code for other arenas or shapes.

## Repository layout
```
ev3-program/shape-detection-robot.lmsp   EV3 Classroom program
docs/design-report.pdf                   Full report (setup, PID tuning, detection logic, results)
assets/                                  Photos, geometry diagrams, flowchart and block-program screenshot
```

## License
MIT
