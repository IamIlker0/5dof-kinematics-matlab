# 5-DOF Industrial Robotic Arm: Kinematics & Trajectory Planning

A comprehensive MATLAB/Simulink project demonstrating the kinematic modeling, trajectory planning, and 3D simulation of a 5-Degree of Freedom (5-DOF) vertical articulated robot manipulator. This project focuses on industrial-standard motion control, utilizing an analytical inverse kinematics solver and S-Curve trajectory generation.

> **IMPORTANT NOTE:** 
> This README provides a visual summary of the simulation results and system architecture. For in-depth mathematical derivations, Denavit-Hartenberg (D-H) parameter calculations, and detailed theoretical analysis, please refer to the **[5DOF_Robotic_Arm_Project_Documentation.pdf](5DOF_Robotic_Arm_Project_Documentation.pdf)** included in this repository.

## Simulation Demonstration
Watch the system in action:

**[Click Here to Watch the Simulation Video]**


## Key Features
*   **Custom Graphical User Interface (GUI):** Developed using MATLAB App Designer (`.mlapp`) to allow users to input target Cartesian coordinates (X, Y, Z) and desired motion duration effortlessly.
*   **Analytical Inverse Kinematics:** A robust geometric approach to solve the inverse kinematics problem, specifically engineered to maintain a collision-free **"Elbow-up"** configuration during operation.
*   **Minimum Jerk Trajectory Planning:** Implements a 5th-degree polynomial (S-Curve) motion profile. This ensures zero acceleration at the start and end points, preventing mechanical vibrations and sudden current spikes in the motors.
*   **Workspace Protection (E-STOP):** Built-in software safety mechanisms that automatically block target coordinates exceeding the robot's physical reach limit.

## Simulation & Visualization Summary

Below is a visual summary of the system architecture and the resulting motion control graphs.

### 1. Control Architecture


<img width="1373" height="496" alt="image44" src="https://github.com/user-attachments/assets/d022b7e6-d341-4814-8c61-3c4ad685db00" />

The MATLAB/Simulink architecture where calculated target angle values from the kinematic control algorithms are directly transferred to the Simscape Multibody revolute joint inputs.


### 2. 3D Kinematic Validation

<img width="772" height="484" alt="image40" src="https://github.com/user-attachments/assets/e6c25814-ab9a-4fe2-bacd-a841e0633c8e" />

The solid model successfully transitioning to the desired spatial target. The inverse kinematics block ensures the robot maintains an "Elbow-up" posture jerk-free.

### 3. Joint Angle Trajectories (S-Curve)

<img width="702" height="629" alt="image41" src="https://github.com/user-attachments/assets/3f02683c-7c0c-4ed4-a542-6634268b987f" />


Time variation graph of motor joint angles (θ1, θ2, θ3, θ4, θ5) during a 5-second motion. The smooth "S" form confirms zero acceleration at the start and stop regions, preventing sharp turns (jerk).

### 4. End-Effector Cartesian Path

<img width="702" height="629" alt="image42" src="https://github.com/user-attachments/assets/a329e263-f15c-4f81-b2b5-181ad4afe1bd" />


Time variation graph of the end-effector's position in Cartesian Space (X, Y, Z). This graph verifies the success of the 5th-degree polynomial trajectory planning by minimizing instantaneous loads on the mechanical system.

## Tech Stack & Tools
*   **MATLAB & App Designer** (Logic, GUI, and Kinematic Calculations)
*   **Simulink & Simscape Multibody** (Dynamic Simulation and 3D Visualization)
*   **SolidWorks** (Initial CAD Modeling)

## How to Run
1. Clone this repository to your local machine.
2. Open MATLAB and navigate to the repository folder.
3. Run `RobotInterface.mlapp`.
4. Input your desired X, Y, Z coordinates and motion duration in the interface.
5. Click the "Start Motion" button and observe the trajectory tracking in the Simscape window.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
