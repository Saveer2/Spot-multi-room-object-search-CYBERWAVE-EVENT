# MuJoCo Spot Multi-Room Patrol

![Simulation Preview](images/img1.png)

A MuJoCo simulation built in Cyberwave where a Boston Dynamics Spot quadruped patrols a 5-room indoor facility and inspects colored target cubes across rooms.

## Overview

- **Environment:** Central hub connected to four outer rooms (North, South, East, West) with 3.5 m doorways.
- **Navigation:** 9 waypoints (hub center, 4 doorway checkpoints, and 4 inspection points) wired sequentially via `Move Twin` workflow nodes.
- **Control & Sensing:** Uses the Spot MuJoCo velocity policy for locomotion and captures front-camera frames at each inspection stop.

