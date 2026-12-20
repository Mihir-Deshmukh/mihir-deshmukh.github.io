---
layout: project
title: Deep and Classical Visual-Inertial Odometry (VIO)
permalink: /projects/vio/
code: https://github.com/AshwinDisa/Visual_Inertial_Odometry
report: https://github.com/AshwinDisa/Visual_Inertial_Odometry/blob/main/Report.pdf
---

Co-authored with [Ashwin Disa](https://github.com/AshwinDisa) (WPI Robotics Engineering).

### Phase I: Classical VIO (MSCKF)
- Implemented a tightly coupled stereo Visual-Inertial Odometry pipeline using the Multi-State Constraint Kalman Filter (MSCKF) with 4th-order Runge-Kutta IMU propagation, JPL quaternion error-state modeling, and QR-compressed measurement updates.
- Evaluated on the **EuRoC MH_01_easy** dataset with SE(3) alignment:
  - **RMSE ATE:** `0.0860 m`
  - **Median Translation Error:** `0.0724 m`
  - **Scale Error RMSE:** `1.0833%`

### Phase II: Deep VIO
- Generated 9 simulated quadcopter trajectories (6 train, 3 test; 100 s each, synchronized 100 Hz IMU & 10 Hz downward-facing camera frames) with realistic Gaussian sensor noise.
- Trained and compared neural odometry networks using L1 translation loss paired with geodesic (and Bingham) quaternion orientation losses, including a Bi-LSTM inertial odometry baseline.

See the full [Report.pdf](https://github.com/AshwinDisa/Visual_Inertial_Odometry/blob/main/Report.pdf) for trajectory plots, ablation details, and results.
