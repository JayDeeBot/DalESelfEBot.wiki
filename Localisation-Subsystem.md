
# DalESelfieBot – Localisation Subsystem Documentation

## 📍 Overview

The **Localisation Subsystem** is responsible for determining the exact drawing surface boundaries for the UR3e robot. This enables accurate mapping between tool path coordinates and the real-world canvas, ensuring the drawing fits perfectly within the physical space.

The localisation process relies on **manual calibration** using freedrive mode to register four corner points of the A4 drawing area. These points are used to compute a transformation from image-space paths to robot-space trajectories.

---

## 🛠️ Responsibilities

- Enable freedrive mode for manual positioning.
- Allow user to register four corner points of the canvas.
- Save positions in Cartesian coordinates.
- Compute the rectangle bounds of the canvas in 3D space.
- Provide the transform to downstream control and planning nodes.
- Disable freedrive mode after calibration.

---

## 📦 Install Instructions

### 1. Install Dependencies

- ROS 2 (Humble or Foxy)
- Standard ROS 2 build tools (`colcon`, `ament`)
- `yaml-cpp` for config parsing

### 2. Build Package
```bash
cd ~/ros2_ws
colcon build --packages-select ur3_localisation --symlink-install
source install/setup.bash
```

---

## 🚀 Using the Localisation Node

### 1. Launch robot driver and enable freedrive
```bash
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=<robot_ip>
```

### 2. Start localisation node
```bash
ros2 run ur3_localisation localisation_node
```

### 3. Register corner points
Move the robot manually to each canvas corner using **freedrive mode**, then run:
```bash
ros2 topic pub /save_position std_msgs/msg/Empty "{}"
```

Repeat this for each of the four corners (Top-Left, Top-Right, Bottom-Right, Bottom-Left).

### 4. Exit freedrive
The node will compute the localisation transform and save the bounding box.

---

## 🔄 Coordinate Mapping

The subsystem calculates the 2D bounding rectangle (defined by 4 corners in 3D space). This defines a local frame that aligns with the canvas. All tool path planning will map image vectors to this plane.

Internally:
- Points are stored in a YAML or JSON config file.
- Transform is made available to control nodes via parameter or ROS topic.

---

## 📂 Output Data

Upon completion, a file such as the following is saved:
```yaml
canvas_corners:
  - [0.123, 0.456, 0.003]
  - [0.323, 0.456, 0.003]
  - [0.323, 0.256, 0.003]
  - [0.123, 0.256, 0.003]
```

This file is loaded by control nodes to transform planned paths into joint trajectories.

---

## ✅ Validation Strategy

Refer to the Subsystem Test Plan (Validation Sheet: `ur3_localisation`).

| Test                             | Description                                              |
|----------------------------------|----------------------------------------------------------|
| Canvas Alignment Check           | Visually validate rectangle drawn by robot matches paper|
| Coordinate Repeatability         | Save and reload localisation data — confirm accuracy     |
| Corner Data Export               | Check if 4 corners are correctly saved to file           |
| Compatibility with Control Node  | Ensure saved transform is usable in `spline_follower`    |

---

## 📌 Example Workflow Summary

```bash
# Step 1: Connect and launch robot
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.0.192

# Step 2: Start localisation
ros2 run ur3_localisation localisation_node

# Step 3: At each corner:
ros2 topic pub /save_position std_msgs/msg/Empty "{}"

# Step 4: Continue to tool path execution
ros2 launch ur3_control moveit_stack.launch.py ur_type:=ur3e
```

---

## 👨‍🔧 Developer Notes

- Codebase includes utility classes for vector math and ROS parameter parsing.
- Supports debug output to confirm successful corner detection.
- If fewer than 4 corners are saved, the node will reject further processing.
- Consider adding service-based interface in future versions.

---

## 👥 Contributors

- Jarred Deluca – Localisation Lead
- Wil Coxon – Support on integration with GUI