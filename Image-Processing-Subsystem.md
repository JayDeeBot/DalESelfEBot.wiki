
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

## Dependencies installation

1.Run the following commands to download to dependencies for the image processor subsystem
 ```bash
sudo apt update
pip install "Pillow>=9.0.0" "rembg>=2.0.0" "onnxruntime>=1.10.0" "numpy>=1.21.0,<2.0"
sudo apt install v4l-utils
   ```



## ⚙️ Launch Instructions

Install the image_prc, image_interface package and dependencies following the steps in the user manual page. Afterwards, to launch all three main Ros2 nodes of the image processor together, use the following command in a terminal:

```bash
ros2 launch img_prc img_processor_launch.py camera_index:=<webcam_id>
```
To check which webcam Ids available, run the following command which will list camera devices connected to the systems:
```bash
v4l2-ctl --list-devices
```

![image](https://github.com/user-attachments/assets/1bcafaab-aa0b-4f34-8a89-7d9c28a29cee)

The terminal output should appear similar to the above, listing all connected camera devices. To find the camera index, read the output "/dev/video*" where * is the camera's index. Some webcams may have multiple index so try them all to see which one works.

If no webcam id is provided, the launcher will default to using id 0.

To visualize the results from the image processor subsystem, launch the GUI.