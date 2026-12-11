# Autonomous Delivery Bot – Operator Module

## Overview
The Operator Module is the control and monitoring interface for an Autonomous Delivery Robot designed for gated communities and residential apartments. It allows operators to manage delivery operations, monitor robot status, assign delivery tasks, and track robot movement within the environment.

The module acts as the communication layer between the human operator and the autonomous robot system, helping coordinate deliveries efficiently and safely.

## Key Features
- **Robot Monitoring:** Monitor robot status, connectivity, and operational state.
- **Delivery Management:** Create, assign, and manage delivery tasks.
- **Navigation Control:** Initiate, monitor, and manage autonomous navigation.
- **Task Tracking:** Track delivery progress from pickup to destination.
- **Operator Control:** Provide manual intervention and control when required.
- **Status Updates:** Display task completion, errors, and robot alerts.

## System Architecture
The Operator Module communicates with the robot's software stack to manage delivery operations.

- **Operator Interface:** Provides the control and monitoring interface.
- **ROS 2 Communication:** Handles communication with robot nodes.
- **Navigation System:** Integrates with Nav2 for autonomous navigation.
- **Simulation Environment:** Uses Gazebo for testing and validating robot operations.
- **Visualization:** Uses RViz for monitoring robot position, maps, and navigation data.

## Technology Stack
- ROS 2 Jazzy
- Python
- Gazebo Harmonic
- RViz
- Nav2
- Ubuntu Linux

## Workflow
1. Operator accesses the control interface.
2. Robot status and availability are monitored.
3. A delivery task is created and assigned.
4. The robot receives the destination and navigation goal.
5. The autonomous navigation system plans and executes the route.
6. The operator monitors delivery progress.
7. The task is marked complete after successful delivery.

## Project Objective
To develop a centralized operator module that simplifies autonomous delivery management in gated communities by connecting human operators with intelligent robotic systems.

## Future Enhancements
- Live camera streaming.
- Multi-robot fleet management.
- Apartment and flat-level destination selection.
- Real-time delivery analytics.
- Automated elevator integration.
- Resident-facing delivery application.



**Project:** Autonomous Delivery Bot  
**Module:** Operator Module  
**Platform:** ROS 2 Jazzy | Gazebo Harmonic | Nav2 | RViz
