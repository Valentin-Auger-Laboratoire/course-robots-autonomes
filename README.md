# Autonomous robot race: obstacles, localisation and strategies

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/course-robots/

![Preview](apercu.jpg)

## Where it comes from
In a lab session (December 2024), small autonomous robots raced each other. The track was lined with **red** barriers on the outside and **black** ones in the middle. The rule:
- on contact with a barrier, the robot backs up;
- then it sets off again on the right side, depending on the colour it touched.

A ceiling camera made it possible to follow the race on the computer. I had the orange robot, and I won.

![The real race: red and black barriers, my orange robot at the top](img/course-tp.jpg)

*Frame taken from my video of the race, cropped to the track. My robot is the orange one, at the top, on the return straight.*

**The original program is lost.** This repository is a **simulation rebuilt from scratch in 2026**. It is not the 2024 program. The robot, sensor and camera values are **assumptions** (orders of magnitude).

## The model
- **Two-wheel differential drive robot** (unicycle model): 5 cm wheel radius, 10 cm track, 0.25 m/s.
- **Sensors:**
  - a bumper, which detects contact and its side;
  - 5 infrared rangefinders, at 0°, ±45° and ±90°, 40 cm range, 8 mm noise;
  - a colour sensor at the front;
  - wheel encoders.
- **Odometry:** the encoders count wheel rotation, even when the robot slips against a wall. The two wheels do not have quite the same diameter (+0.4 % / −0.3 %). The position estimate therefore drifts.
- **Ceiling camera:** position and heading at 5 Hz, quantised to 2 cm per pixel and noisy. An **extended Kalman filter** fuses them with odometry.
- **Contacts:** the robot is pushed back out of walls and other robots, and the bumper triggers.

## The strategies
| Strategy | Principle | Localisation needed |
|---|---|---|
| Colours (the lab rule) | On contact, back up, then veer right away from black and left away from red: it keeps black on its left | none |
| Random bounce | Back up, then turn by a random angle | none |
| Wall following | PD controller on the distance to the right-hand wall | none |
| Bug2 | Head for the finish, go around whatever blocks it, then resume its line | yes |
| Potential field | Attracted by waypoints, repelled by the rangefinders | yes |

## Results (30 races, U-shaped track)
- **Colours, wall following and Bug2** finish every time.
- **Random bounce** finishes only about 3 times out of 10.
- **Potential field** is the fastest (about 30 s), but only if it is well localised:
  - with odometry alone, the error reaches about 40 cm and it never finishes;
  - with the camera and the Kalman filter, the error stays below one centimetre and it finishes every time.

## Files
| File | Purpose |
|---|---|
| `robots.js` | Engine: tracks, geometry, sensors, odometry, Kalman filter, strategies, races and statistics (testable with Node) |
| `index.html` | French / English interface: top view of the track, pixelated camera, ranking, localisation error, statistics |
| `tests/test.js` | 220 tests |

```bash
node tests/test.js
```
- Rangefinders: exact distances; colour sensor.
- Kalman filter: the prediction equals odometry, the measurement reduces uncertainty, the covariance stays symmetric.
- With perfect encoders and no collision, odometry follows the robot to the millimetre.
- No robot goes through a wall or another robot.
- Finishing requires the U-turn.
- Results of each strategy over 20 races per track, and odometry drift demonstrated.

## Limitations
- Kinematic model: no inertia, no motor dynamics.
- Simplified contacts.
- A single camera, with no latency.
- The tracks and the values are assumptions.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
