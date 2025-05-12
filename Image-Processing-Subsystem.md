
# 🖼️ Image Processing Subsystem

## 📌 Purpose

The **Image Processing Subsystem** captures a live webcam feed and processes it into an **edge-detected image**, optionally removing the background upon GUI request. The resulting edge image is passed to the **Toolpath Planning Subsystem** through the GUI to generate tool paths for the robot arm.

---

## 🧩 Subsystem Architecture

The subsystem includes the following ROS 2 nodes:

### 🔹 Webcam_pub
- **Function**: Captures live webcam feed.
- **Publishes to**: `/webcam_image`
- **Features**:
  - Built-in GUI using **Tkinter**.
  - Real-time control of:
    - Brightness
    - Contrast
    - Exposure
    - Gain

### 🔹 edge_pub
- **Function**: Subscribes to `/webcam_image`, converts it into an edge-detected version, and publishes the result.
- **Publishes to**: `/edge_image`
- **Purpose**: Provides a **live preview** of what the tool path source image will look like.

### 🔹 bg_rmv_server
- **Function**: Handles **action requests** for background removal from the GUI.
- **Why separate?**: Background removal takes several seconds, so this node prevents slowdowns in the main edge-processing flow.

---

## ⚙️ Launch Instructions

To launch all three nodes together, build the project packages and use the following command in a terminal:

```bash
ros2 launch img_prc img_processor_launch.py camera_index:=<webcam_id>
```
To check which webcam Ids availiable, install and run the following command which will list camera devices connected to the systems:
```bash
sudo apt install v4l-utils
v4l2-ctl --list-devices
```

If no webcam id is provided, the launcher will default to using id 0.

To visualize the results from the image processor subsystem, launch the GUI