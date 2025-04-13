# Introduction

This project presents a comparative study of three advanced control strategies applied to missile guidance and autopilot systems:

- **State Feedback with Integral Action (SFI)**
- **Linear Quadratic Regulator (LQR) with Integral Augmentation**
- **Model Predictive Control (MPC)**

Each controller is evaluated within a realistic missile simulation environment for its ability to:

- Track reference acceleration and pitch rate
- Minimize actuator usage
- Reach a predefined ground target with accuracy
- Exhibit stable and smooth flight characteristics

### Background

Missile Guidance, Navigation, and Control (GNC) is a crucial field that ensures precise trajectory correction, target interception, and system stability under dynamic constraints. With the rise of AI-driven autonomy in modern defense systems, it becomes essential to benchmark classical and optimal control techniques for responsive and agile guidance laws.

### Simulation Framework

All controllers were developed and evaluated using MATLAB with custom physics-based models of a short-period longitudinal missile. Each controller was tested under:

- Realistic aerodynamic dynamics
- Acceleration and pitch rate tracking
- Target-based Line-of-Sight (LOS) guidance laws
- Visualizations including 3D trajectory animation and cinematic HUD overlays

### Objective

The goal of this project is to:

1. Implement each controller using standard techniques (pole placement, Riccati equations, nonlinear optimization)
2. Visualize missile trajectories using a 3D animation with cinematic effects
3. Log quantitative performance metrics such as tracking error, control effort, and response time
4. Compare and interpret results to identify trade-offs among SFI, LQR, and MPC strategies

This comparative analysis aims to guide researchers and engineers in choosing the most effective autopilot controller for precision missile navigation and future AI-enabled aerospace systems.

> 📌 For implementation details, proceed to the individual controller pages.

- [[State Feedback Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/State-Feedback-Controller.md)](./State-Feedback-Controller.md)
- [[LQR Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/LQR-Controller.md)](./LQR-Controller.md)
- [[MPC Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/MPC-Controller.md)](./MPC-Controller.md)
- [[Performance Evaluation](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Performance-Evaluation.md)](./Performance-Evaluation.md)