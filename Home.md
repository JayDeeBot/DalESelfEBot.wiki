
# DalESelfieBot – System Documentation

## Overview

**DalESelfieBot** is an integrated robotics system designed for public demonstration. It captures a webcam image of a person, processes that image into drawable vector paths, and commands a UR3e robotic arm to draw the portrait on an A4 canvas within 3 minutes. This system merges computer vision, motion planning, robotic control, and physical interaction in a seamless pipeline designed for real-world use.

---

## System Objectives

- Demonstrate real-time robotic perception and actuation.
- Produce consistent, recognisable portraits using robotic motion.
- Handle full pipeline execution autonomously with minimal user intervention.
- Operate safely and reliably in public spaces such as exhibitions.

---

## Subsystem Architecture

The system is composed of six core subsystems:

| Subsystem           | Purpose                                                                 |
|---------------------|-------------------------------------------------------------------------|
| Image Processing    | Captures image and performs edge detection and segmentation.           |
| Tool Path Planning  | Converts image data to optimised vector paths for drawing.             |
| Robot Control       | Executes motion based on planned paths using a spline follower.        |
| Localisation        | Determines the canvas bounds through user-guided calibration.          |
| End Effector        | A compliant tool holder ensuring ink delivery with pressure tolerance. |
| User Interface      | Provides a graphical interface for user interaction and feedback.      |

---

## Hardware Components

| Component             | Description                                                                      |
|------------------------|----------------------------------------------------------------------------------|
| UR3e Robot Arm         | Executes the physical drawing via joint-space control.                          |
| Custom End Effector    | Holds markers/pens with compliance for smooth contact.                          |
| Webcam (1080p+)        | Captures user portrait; mounted with consistent framing and lighting.           |
| LED Ring Light         | Ensures uniform facial illumination during image capture.                       |
| Drawing Surface        | Custom mount board with calibration markers; holds A4 paper securely.           |
| Computer/Laptop        | Runs all ROS 2 nodes and user interface; handles image and motion processing.   |

---

## Software Stack

- **ROS 2**: Core robotics middleware
- **OpenCV**: Image processing and edge detection
- **MoveIt 2**: Motion planning and kinematics
- **Python / C++**: Subsystem development
- **YAML / JSON**: Configuration and waypoint storage
- **RViz**: Visualisation of robot state
- **Matplotlib**: Hardware validation plots

---

## Execution Pipeline

1. **Image Capture**  
   The GUI captures a webcam image when prompted by the user. Background is removed, and key facial features are detected.

2. **Image Processing**  
   Using OpenCV, edges and contours are extracted. These are simplified into vector paths suitable for robotic execution.

3. **Path Planning**  
   Tool path planning transforms these vectors into robot-space trajectories. Waypoints are ordered to reduce non-drawing time and pen liftoffs.

4. **Localisation**  
   The canvas corners are calibrated manually using freedrive mode and saved using a `ros2 topic pub` command.

5. **Motion Control**  
   The `spline_follower` node loads waypoints and computes joint trajectories using quintic spline interpolation.

6. **Drawing Execution**  
   The robot executes the drawing while maintaining safe motion. Completion signals are published to proceed through the phases.

7. **User Feedback**  
   GUI updates show drawing progress and allow repeat/reset.

---

## System Diagram

```
+------------+     +------------------+     +-------------------+     +----------------+
|  Webcam    | --> | Image Processing | --> | Path Planner Node | --> | UR3e Robot Arm |
+------------+     +------------------+     +-------------------+     +----------------+
                                 |                   |
                                 v                   v
                          +--------------+     +---------------------+
                          |  GUI Display |     | Localisation System |
                          +--------------+     +---------------------+
```

---

## System Highlights

- **Modular ROS 2 Design**: Each subsystem is built as a ROS 2 package or node, enabling modular development and independent debugging.
- **Compliance in Hardware**: The pen is held with compliant force to ensure smooth pressure even under slight table irregularities.
- **Public-Ready**: Design prioritises robustness, minimal calibration, and repeatability for exhibition scenarios.
- **Real-Time Feedback**: The GUI provides real-time camera views, drawing progress, and interactive buttons for calibration and start.

---

## Performance Targets

| Metric                  | Target                        |
|--------------------------|-------------------------------|
| Drawing Duration         | ≤ 3 minutes                   |
| Path Accuracy (mm)       | ≤ 2 mm deviation              |
| Setup Time               | < 5 minutes (incl. calibration) |
| UI Interactions          | ≤ 3 clicks to execute drawing |
| Operational Safety       | Passes interaction compliance  |

---

## Development Milestones

| Week | Goal                                               |
|------|----------------------------------------------------|
| 3    | Complete system design and interface specifications|
| 5    | Functional prototypes of individual subsystems     |
| 7    | Integration of image processing with path planning |
| 9    | First end-to-end test on real robot                |
| 11   | Performance optimisation and reliability testing   |
| 13   | Final demonstration and documentation              |

---

## Repository Layout (Suggested)

```
DalESelfieBot/
├── image_processing/
├── tool_path_planning/
├── ur3_control/
├── ur3_localisation/
├── end_effector/
├── gui_interface/
├── data/
│   ├── hardware_waypoints.json
│   └── hardware_ground_truth.json
├── scripts/
│   └── plot_actualpath_against_desiredpath.py
├── launch/
│   └── moveit_stack.launch.py
├── config/
│   └── calibration.yaml
└── wiki/
    └── System_Documentation.md
```

---

## Contributors

| Name                 | Role                               |
|----------------------|------------------------------------|
| Jarred Deluca        | Robot Control & Localisation Lead  |
| Wil Coxon            | End-Effector & GUI Development     |
| Hoang Nam Kevin Pham | Image Processing Lead              |
| Amrith David         | Tool Path Planning Lead            |

---

For technical support or questions, please raise an issue in the GitHub repository or contact the relevant subsystem lead.