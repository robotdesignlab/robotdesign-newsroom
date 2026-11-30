---
title: "Why Humanoids Need More Than Position Feedback: The Case for Direct Force and Torque Sensing"
date: 2026-11-30T19:00:35+09:00
draft: false
categories: ["Humanoid"]
tags: ["Robotics", "Humanoid", "AI"]
source_url: "https://www.therobotreport.com/why-humanoids-need-more-than-position-feedback/"
source_name: "The Robot Report"
desk: "humanoid"
---

Humanoid robots that lift unfamiliar objects, traverse uneven terrain, or physically interact with humans cannot rely on joint position feedback alone. According to an analysis from Texas Instruments, direct force and torque sensing is needed to detect external loads, adapt to shifting payloads, and maintain balance — and it also supports functional safety measures such as power and force limiting addressed by standards including ISO 13849 and ISO/TS 15066.

Position feedback sensors provide valuable state feedback, but they are typically blind to external mechanical loads. When a humanoid lifts an unmodeled payload, the resulting center-of-mass shift alters torque across the kinematic chain — shoulder, elbow, and wrist. Without direct force feedback, rotor inertia and gearbox friction, especially in high-ratio planetary or strain-wave drives, obscure those external loads. The result can be current-based estimation that is too sluggish or imprecise for fast impedance adjustment.

> Without direct force feedback, rotor inertia and gearbox friction, especially in high-ratio planetary or strain-wave drives, **obscure those external loads**.

In bipedal locomotion, the source notes that ground reaction forces fluctuate on submillisecond timescales. When stepping onto uneven terrain or encountering unexpected obstacles, the real-time controller needs to detect contact forces within a few hundred microseconds to adjust balance loops. Direct force and torque sensing provides a direct, unfiltered measurement of the actual mechanical load, which position feedback alone cannot supply.

On the measurement side, the article points to resistive and silicon-based strain gauges as a common approach for capturing microvolt-level strain signals, illustrated with a Wheatstone bridge configuration. The broader challenge for humanoid developers is accurately measuring these forces and integrating that feedback into real-time control systems — making joint-specific force sensing an important design consideration rather than an optional add-on.

---

*Source: [The Robot Report](https://www.therobotreport.com/why-humanoids-need-more-than-position-feedback/)*
