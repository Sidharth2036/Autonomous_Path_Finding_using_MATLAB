# 🦾 Multi-Level Cognitive Quadruped Robot Simulation in MATLAB

## 📘 Overview

This project implements a **bio-inspired quadruped robot** simulation in **MATLAB**, designed to traverse **unpredictable rough terrains** using a **Multi-Level Smart Brain Architecture**.  
The robot adapts its gait, height, and motion dynamically based on real-time terrain analysis and obstacle detection — effectively combining *fast reflexes* and *strategic decision-making* into a single integrated control system.

The simulation demonstrates a **Multi-Scopic Cognitive Model**, comprising three conceptual layers:
- 🧩 **Fast Brain (Microscopic):** Reacts instantly to nearby obstacles or terrain changes.
- 🧠 **Medium Brain (Mesoscopic):** Maintains short-term terrain memory and handles obstacle avoidance.
- 🧮 **Slow Brain (Macroscopic):** Plans long-term navigation strategies and global movement (future work).

Current implementation integrates the **Fast** and **Medium** levels, enabling real-time obstacle detection, terrain adaptation, and decision-driven motion (go-over / go-around).

---

## 🎯 Project Objectives

1. Simulate a quadruped robot with articulated legs and a body structure.
2. Generate dynamic rough terrain with unpredictable obstacles.
3. Implement a **multi-level cognitive control** mechanism that:
   - Detects terrain changes and obstacles.
   - Decides to climb or go around obstacles.
   - Adjusts gait and elevation dynamically.
4. Demonstrate **real-time adaptive locomotion** using MATLAB’s 3D visualization.
5. Lay the foundation for future **AI-based navigation and learning**.

---

## 🧠 System Architecture

### 1. **Robot Physical Model**
- **Body:** Rectangular wireframe representing the robot frame.
- **Legs:** Four articulated legs with hip and knee joints.
- **Degrees of Freedom:** 8 (two per leg).
- **Gait Type:** Alternating diagonal walking pattern for stability.

### 2. **Terrain Generator**
Procedurally generates realistic uneven terrain using:
- Sinusoidal base undulations.
- Random noise for fine roughness.
- Gaussian “bumps” and “pits” as obstacles.

Each run produces a **unique environment**, creating unpredictable terrain challenges.

### 3. **Multi-Level Cognitive Model**

| Cognitive Layer | Function | Implementation |
|------------------|-----------|----------------|
| **Fast Brain (Microscopic)** | Reacts instantly to terrain under each foot; adjusts leg positions to prevent collision or sinking. | Real-time interpolation of terrain height and leg adaptation. |
| **Medium Brain (Mesoscopic)** | Detects obstacles ahead; decides whether to climb or sidestep. | Height-based obstacle detection and directional decision logic. |
| **Slow Brain (Macroscopic)** | Long-term path planning and memory (future work). | Future integration: A*, RRT*, or reinforcement learning planners. |

---

## ⚙️ Features and Functionalities

✅ **Procedural Terrain Generation**  
- Randomly generated uneven 3D surface with obstacles and depressions.

✅ **Adaptive Gait Control**  
- Each leg moves in a coordinated walking cycle, maintaining body stability.

✅ **Terrain-Adaptive Motion**  
- Real-time adjustment of leg height and foot placement.

✅ **Obstacle Detection and Response**  
- Robot scans ahead for obstacles and decides to:
  - Step higher (for small obstacles).
  - Move sideways (for large obstacles).
  - Pause when terrain is too steep or unsafe.

✅ **3D Real-Time Visualization**  
- Dynamic wireframe animation showing the robot walking and adapting to terrain.

---

## 🧩 MATLAB Implementation

**Language:** MATLAB (R2021a or later recommended)

**Key Functions:**
- `surf()` → 3D terrain generation and visualization  
- `interp2()` → Terrain height interpolation under each leg  
- `plot3()` / `line()` → Wireframe rendering of body and legs  
- **Main Loop:** Controls gait timing, terrain adaptation, and animation updates

**Execution Command:**
```matlab
>> quadruped_walk_brain
