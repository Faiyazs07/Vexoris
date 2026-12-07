# VEXORIS

Deterministic spatial replay and root-cause forensics for physical AI and robotics.

VEXORIS takes synchronized robot telemetry (ROS 2, CAN, LiDAR, and MCAP recordings) and replays it in a WebGL 3D view, so an engineer can step through what the robot sensed, decided, and did around a failure, and turn that into a structured root-cause report.

> **Status: in progress.** Code is being moved into this repository. See the roadmap for what exists and what is next.

## Goals

- **Deterministic replay:** the same recording always replays the same way, frame for frame.
- **Time alignment:** sensor, control, and event streams on one timeline.
- **3D view:** LiDAR point clouds and robot pose in the browser with WebGL.
- **Root-cause workflow:** mark events, correlate signals, and export a diagnostic report.

## Stack

ROS 2, CAN, LiDAR, MCAP, WebGL

## Roadmap

- [ ] MCAP ingestion and timeline index
- [ ] WebGL point-cloud and pose replay
- [ ] Synchronized multi-stream timeline
- [ ] Event markers and RCA report export
- [ ] Demo recording and 60-second video
