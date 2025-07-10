# Manipulator

The manipulator is a key component of the robot's mechanical system, responsible for interacting with the environment — particularly for handling and transporting objects as required by RoboCup@Work tasks.

Our manipulator was designed from scratch to meet specific requirements in terms of reach, payload capacity, precision, and integration with the robot's mobile base. It is compact, lightweight, and easily mountable on the top surface of the robots "second floor".

---

## 🔧 Design Overview

- **Degrees of Freedom**: The manipulator features 5 degrees of freedom, allowing for flexible object manipulation in constrained environments.
- **End-Effector**: A custom-designed gripper capable of securely holding industrial components of varying shapes and sizes.
- **Actuation**: Each joint is driven by dynamixel motors, selected for torque, precision, and response time.
- **Structure**: Made primarily of 3D-printed PLA and carbon fiber plates, balancing strength and weight.

---

## 📐 Key Specifications

| Feature              | Specification                |
|----------------------|------------------------------|
| Max reach            | 450mm (expandable by editing the link piece)|
| Payload capacity     | WIP                          |
| Number of joints     | 5 + 1 (gripper)              |
| Material composition | PLA + Carbon Fiber + ABS     |

---

## 📎 Mounting and Integration

The manipulator is fixed directly to the front top area of the robot base using eight M5 nut and bolts that ensures stability. The base bracket includes pass-through holes for wiring and communication cables

---

## ⚙️ Kinematic Control

Kinematic models of the arm were developed to support inverse kinematics and trajectory planning. These models are integrated with the robot's software stack using ROS2, enabling precise and coordinated motion.

---

## 🛠️ Manufacturing and Assembly

All parts were designed using Fusion 360, and most were fabricated using 3D printing and CNC machining. M2.5 nut and bolts were selected to be standard and easy to replace.

Assembly is modular, allowing for:

- Easy disassembly and maintenance
- Rapid testing of new end-effectors or toolheads
- Future upgrades (e.g., adding a wrist joint or force sensors)

---

## 📁 Related Resources

Cad files ....

