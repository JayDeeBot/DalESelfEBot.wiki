
# DalESelfieBot – User Manual

This manual guides you through setting up and using the DalESelfieBot system, from hardware connection to executing a drawing.

---

## 📦 System Requirements

### ✅ Hardware
- UR3e Robot Arm (with External Control URCap)
- Computer with ROS 2 installed
- Ethernet cable
- 1080p+ Webcam
- LED ring light
- A4 paper and drawing board
- Marker pens
- Custom-designed pen-holding end-effector

### ✅ Software
- Ubuntu 22.04
- ROS 2 Humble
- MoveIt 2
- UR ROS 2 driver
- OpenCV, Python3, YAML-CPP, Matplotlib

---

## 🔌 Hardware Setup

1. **Power on UR3e Robot**
   - Make sure the robot boots fully.
   - Open **URCaps > External Control** and enable it.

2. **Connect PC to Robot**
   - Use an Ethernet cable.
   - On the robot pendant, go to **Settings > About** to find its IP.
   - On your PC, run:
     ```bash
     ping <robot_ip>
     ```

3. **Set URCap IP Settings**
   - On the URCap:
     - Set `Host IP` = your computer’s Ethernet IP (e.g., `192.168.0.100`)
     - Ensure `Host name` is correct.

4. **Enable Freedrive Mode**
   - Use the **freedrive button** or activate it via the pendant to calibrate the canvas later.

5. **Connect Webcam to Computer**
   - If using a virtual machine, ensure that the webcam device is connected to the VM through the VM settings
---

## 💻 Software Setup
0. Clone the DalESelfEBot package into your ros2 workspace.

1.Run the following command to download to dependencies for the image processor subsystem
 ```bash
sudo apt update
pip install "Pillow>=9.0.0" "rembg>=2.0.0" "onnxruntime>=1.10.0" "numpy>=1.21.0,<2.0"
sudo apt install v4l-utils

   ```

2. **Build the Workspace**
   ```bash
   cd ~/ros2_ws
   rosdep install --from-paths src --ignore-src -r -y
   colcon build --packages-select ur3_control ur3_localisation img_prc img_prc_interface --symlink-install
   source install/setup.bash
   ```

3. **Connect to the Robot**
   ```bash
   ros2 launch ur_robot_driver ur_control.launch.py \
       ur_type:=ur3e \
       robot_ip:=<robot_ip> \
       launch_rviz:=true
   ```

341. . **Launch MoveIt (Optional)**
   ```bash
   ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3e
   ```

---

## 🧭 Localisation Calibration

1. **Start Localisation Node**
   ```bash
   ros2 run ur3_localisation localisation_node
   ```

2. **Save Canvas Corners**
   - Move the robot (via freedrive) to each canvas corner.
   - At each corner, run:
     ```bash
     ros2 topic pub /save_position std_msgs/msg/Empty "{}"
     ```
   - Repeat for all 4 corners.

3. **Exit Freedrive Mode**
   - Once all corners are saved, the system computes the canvas plane.

---

## 🎨 Performing a Drawing

1. **Launch the Drawing System**
   ```bash
   ros2 launch ur3_control moveit_stack.launch.py ur_type:=ur3e
   ```
2. **Launch the Image Processing System**
   ```bash
   ros2 launch img_prc img_processor_launch.py camera_index:=<webcam_id>
   ```
   To check which webcam Ids available, run the following command which will list camera devices connected to the systems:
   ```bash
   v4l2-ctl --list-devices
   ```

  ![image](https://github.com/user-attachments/assets/1bcafaab-aa0b-4f34-8a89-7d9c28a29cee)

  The terminal output should appear similar to the above, listing all connected camera devices. To find the camera index, read the output "/dev/video*"  
  where * is the camera's index. Some webcams may have multiple index so try them all to see which one works.

  If no webcam id is provided, the launcher will default to using id 0.

3. **Use the GUI**
   - Open the GUI interface.
   - Click **Capture Image** to take a selfie.
   - Review the processed image.
   - Click **Start Drawing** to begin.

4. **Continue Execution (If Needed)**
   - If prompted, publish:
     ```bash
     ros2 topic pub /continue_execution std_msgs/msg/Empty "{}"
     ```

5. **Shutdown the System**
   ```bash
   ros2 topic pub /shutdown std_msgs/msg/Empty "{}"
   ```

---

## 🛠️ Troubleshooting

| Issue                        | Solution                                                  |
|-----------------------------|-----------------------------------------------------------|
| Robot not moving            | Check connection, IP settings, and URCap config           |
| Drawing inaccurate          | Re-do canvas localisation and calibration                 |
| GUI not launching           | Ensure required packages are sourced and built            |
| Safety stop on robot        | Check for collisions or try reducing motion speed         |

---

## 📏 Tips for Best Results

- Ensure consistent lighting (use the LED ring).
- Hold still for 2–3 seconds when taking the selfie.
- Use fine-tipped pens for better image resolution.
- Replace paper and recalibrate if the canvas shifts.

---

## 🧪 Validation

- Run included test scripts for accuracy:
  ```bash
  ros2 test ur3_control test_tool_path_accuracy
  ros2 test ur3_control test_tool_path_z_consistency
  python3 scripts/plot_actualpath_against_desiredpath.py
  ```

---

## 🧑‍💻 Credits

DalESelfieBot Team:
- Jarred Deluca – Robot Control & Localisation
- Hoang Nam Kevin Pham – Image Processing
- Amrith David – Tool Path Planning
- Wil Coxon – End Effector & GUI

For support, please raise a GitHub issue or consult the system documentation.
***
