<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guidance Protocol: Maverick</h1>
<p>Welcome to the official documentation for <strong>Guidance Protocol: Maverick</strong> — a missile autopilot simulation and comparative study of modern control strategies for air-to-ground guidance. This project explores three distinct controllers:</p>
<ul>
<li>
<p><strong>State Feedback with Integral (SFI)</strong></p>
</li>
<li>
<p><strong>Linear Quadratic Regulator (LQR)</strong></p>
</li>
<li>
<p><strong>Model Predictive Control (MPC)</strong></p>
</li>
</ul>
<p>Each controller is implemented in MATLAB and evaluated using realistic missile dynamics, 3D trajectory animation, and performance metrics.</p>
<hr>
<h2>🚀 What You'll Find Here</h2>

Section | Description
-- | --
Introduction | Overview of missile GNC and motivation for this study
State Feedback Controller | Implementation and visualization of SFI control
LQR Controller | Augmented LQR with integral action for tracking
MPC Controller | CasADi-based predictive controller for target interception
Performance Evaluation | Metric-based comparison across all three strategies
Limitations and Future Work | Areas for improvement and exploration
Demo and Visuals | Missile trajectory GIFs, videos, and animations
Authors | Credits and contributors


<hr>
<h2>💡 Project Name Meaning</h2>
<p><strong>Guidance Protocol: Maverick</strong> draws inspiration from the bold, precise, and dynamic guidance style of the legendary ace pilot <em>Maverick</em>. The controllers in this repo aim to emulate that precision in algorithmic form.</p>
<hr>
<h2>📂 Repo Structure</h2>
<pre><code class="language-bash">📁 controllers/
  |- sfi_controller.m
  |- lqr_controller.m
  |- mpc_controller.m

📁 assets/
  |- gifs, plots, animations

📄 README.md
📄 main_simulation.m
</code></pre>
<hr>
<h2>📌 Requirements</h2>
<ul>
<li>
<p>MATLAB (R2022b or higher recommended)</p>
</li>
<li>
<p>CasADi toolbox (for MPC only)</p>
</li>
</ul>
<hr>
<h2>📽️ Preview</h2>
<p>Missile trajectory visualizations, HUD overlays, and dynamic camera views are available under <a href="https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Demo-and-Visuals.md">Demo and Visuals</a>.</p>
<hr>
<p>Continue to the <a href="https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Introduction.md">Introduction ➔</a></p></body></html><!--EndFragment-->
</body>
</html># Guidance Protocol: Maverick

Welcome to the official documentation for **Guidance Protocol: Maverick** — a missile autopilot simulation and comparative study of modern control strategies for air-to-ground guidance. This project explores three distinct controllers:

- **State Feedback with Integral (SFI)**
- **Linear Quadratic Regulator (LQR)**
- **Model Predictive Control (MPC)**

Each controller is implemented in MATLAB and evaluated using realistic missile dynamics, 3D trajectory animation, and performance metrics.

---

## 🚀 What You'll Find Here

| Section | Description |
|--------|-------------|
| [[Introduction](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Introduction.md)](./Introduction.md) | Overview of missile GNC and motivation for this study |
| [[State Feedback Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/State-Feedback-Controller.md)](./State-Feedback-Controller.md) | Implementation and visualization of SFI control |
| [[LQR Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/LQR-Controller.md)](./LQR-Controller.md) | Augmented LQR with integral action for tracking |
| [[MPC Controller](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/MPC-Controller.md)](./MPC-Controller.md) | CasADi-based predictive controller for target interception |
| [[Performance Evaluation](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Performance-Evaluation.md)](./Performance-Evaluation.md) | Metric-based comparison across all three strategies |
| [[Limitations and Future Work](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Limitations-and-Future-Work.md)](./Limitations-and-Future-Work.md) | Areas for improvement and exploration |
| [[Demo and Visuals](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Demo-and-Visuals.md)](./Demo-and-Visuals.md) | Missile trajectory GIFs, videos, and animations |
| [[Authors](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Authors.md)](./Authors.md) | Credits and contributors |

---

## 💡 Project Name Meaning

**Guidance Protocol: Maverick** draws inspiration from the bold, precise, and dynamic guidance style of the legendary ace pilot *Maverick*. The controllers in this repo aim to emulate that precision in algorithmic form.

---

## 📂 Repo Structure

```bash
📁 controllers/
  |- sfi_controller.m
  |- lqr_controller.m
  |- mpc_controller.m

📁 assets/
  |- gifs, plots, animations

📄 README.md
📄 main_simulation.m
```

---

## 📌 Requirements

- MATLAB (R2022b or higher recommended)
- CasADi toolbox (for MPC only)

---

## 📽️ Preview

Missile trajectory visualizations, HUD overlays, and dynamic camera views are available under [[Demo and Visuals](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Demo-and-Visuals.md)](./Demo-and-Visuals.md).

---

Continue to the [[Introduction ➔](https://chatgpt.com/g/g-p-67aa277f42a881919f8dc580cbc71db9-gnc/c/Introduction.md)](./Introduction.md)