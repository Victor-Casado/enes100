# UMD ENES100 Fire Mission Robot Code

Final Arduino control code for a University of Maryland ENES100 autonomous robot completing the FIRE mission. This repository contains the navigation, obstacle avoidance, positioning, sensor, and mission logic used to drive the robot through the ENES100 arena, reach the fire site, interact with the fans, and report mission results through the ENES100 vision system.

## Overview

This code controls a four-motor robot using an Arduino-compatible microcontroller, ultrasonic distance sensors, IR sensors, and the ENES100 localization system.

The robot is designed to:

- Initialize motors, ultrasonic sensors, IR sensors, and ENES100 communication.
- Use ENES100 localization to determine position and heading.
- Navigate toward the mission site.
- Correct drift while moving through the field.
- Detect obstacles using ultrasonic sensors.
- Switch lanes when obstacles block the current path.
- Perform the FIRE mission by reading IR sensors and shaking over fan locations.
- Print diagnostic and mission data through Enes100.
