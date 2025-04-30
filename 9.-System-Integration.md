
# DalESelfieBot – System Integration Documentation

## 🔗 Overview

The **System Integration** layer brings together all core subsystems of the DalESelfieBot into a unified launch process using the ROS 2 package: `dale_integration`.

This package handles:
- Coordinated launch of **MoveIt**, **control**, **image processing**, and **path planning**
- Calibration and localisation alignment
- Compatibility with real or simulated hardware
- Entry point for public demo deployment

---

## 🧩 Subsystems Integrated

| Subsystem             | Description                                        |
|-----------------------|----------------------------------------------------|
| `img_prc`             | Captures and processes images to vector data       |
| `tool_path_planning`  | Generates robot-space paths from vector features   |
| `ur3_control`         | Executes drawing using the UR3e robot              |
| `ur_moveit_config`    | Provides kinematic solvers and collision models    |
| `ur3_localisation`    | Defines canvas space via freedrive calibration     |
| GUI (TBA)             | User interaction and status feedback               |

---

## 📦 Installation

Assumes you already have the DalESelfieBot workspace (`ros2_ws`) with all packages cloned and ROS 2 Humble installed.

```bash
cd ~/ros2_ws
colcon build --packages-select dale_integration --symlink-install
source install/setup.bash
```

---

## 🚀 System Startup Sequence

### 1. Perform Calibration
```bash
ros2 launch ur_calibration calibration_correction.launch.py \
  robot_ip:=<ROBOT_IP> \
  target:="path/to/calibration.yaml"
```

### 2. Connect to UR3e
```bash
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur3e \
  robot_ip:=<ROBOT_IP> \
  launch_rviz:=true \
  kinematics_config:="path/to/calibration.yaml"
```

### 3. Run Localisation
```bash
ros2 run ur3_localisation localisation_node
```

Save canvas corners:
```bash
ros2 topic pub /save_position std_msgs/msg/Empty "{}"
```

### 4. Launch Full System
```bash
ros2 launch dale_integration dale_launch.py
```

> 📝 This file launches motion planning, robot control, and (future) image + path nodes.

### 5. Start the GUI
(Integration pending — placeholder for final GUI launch command.)

---

## 🧠 How Integration Works

The launch file `dale_launch.py` uses `IncludeLaunchDescription` to combine several launch files from separate packages. Each component launches with its own settings but under one central process.

**Components launched:**
- `ur_moveit.launch.py` – kinematics + planning pipeline
- `moveit_stack.launch.py` – spline follower control execution
- **TODO:** Add `img_prc.launch.py` and `tool_path.launch.py`

Example block in `dale_launch.py`:
```python
IncludeLaunchDescription(
    PythonLaunchDescriptionSource([
        PathJoinSubstitution([
            FindPackageShare('ur3_control'),
            'launch',
            'moveit_stack.launch.py'
        ])
    ]),
    launch_arguments={'ur_type': 'ur3e', 'launch_rviz': 'false'}.items()
)
```

---

## 🧪 Integration Testing

Refer to `Integration Test Plan.xlsx` for validation strategy.

| Test Area         | Description                                              |
|-------------------|----------------------------------------------------------|
| Launch Order      | Ensure all nodes are launched in correct sequence        |
| Communication     | Validate topic flow between image, planning, and control |
| End-to-End Draw   | Run a full drawing sequence from image to canvas         |
| Runtime Safety    | Monitor for errors, CPU spikes, controller faults        |

---

## 🧾 Codebase Summary

- `launch/dale_launch.py` – primary integration launch file
- `package.xml` – lists launch and ROS 2 dependencies
- `setup.py` / `setup.cfg` – defines build and installation rules
- `test_*.py` – PEP257, Flake8, and Copyright

---

## 🛠️ Future Work

- Add GUI launch integration
- Automate setup (camera preview, ROS parameters, etc.)
- Validate timing constraints for 3-minute drawing
- Include fallback logic for hardware errors

---

## 👥 Maintainers

- Jarred Deluca – Integration Lead  
[jarred.g.deluca@student.uts.edu.au](mailto:jarred.g.deluca@student.uts.edu.au)

For help, raise an issue in the GitHub repository.