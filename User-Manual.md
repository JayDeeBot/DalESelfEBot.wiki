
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

---

## 🖥️ GUI Setup & Execution

1. **Launch the GUI**
   - Run your main GUI script:
     ```bash
     ros2 run ur3_control gui_node
     ```

2. **Open Settings Menu and Complete the Following in Order:**
   - **Set Robot IP Address**
   - **Launch UR System**
   - **Localise Canvas**
     - This will open a localisation window.
     - Use Freedrive to move the robot to each corner of the canvas.
     - Follow prompts: BL → BR → TR → TL.
     - Press the button for each corner when positioned correctly.
   - **Press Play on the Robot Teach Pendant**
     - The GUI will show **Connected** once communication is established.
   - **Launch Dale System**
     - This causes the robot to move immediately.
     - **Ensure the area is clear and someone is holding the E-stop.**
     - Wait for the movement to finish before continuing.

---

## 🤳 Taking a Selfie & Drawing

1. **Capture the Image**
   - In the GUI, click **Capture Image**.
   - Wait for the image to process.
   - The button will change to **Take Another** if successful.

2. **Confirm the Processed Image**
   - If happy, click **Draw** to send it to the robot.
   - Confirm when prompted (clear area, hand on E-stop).

3. **Drawing Controls**
   - **Stop Drawing** halts execution.
   - **Restart Drawing** resumes from where it left off.
   - **Take Another** starts over with a new selfie.

4. **Service End Effector (Settings Menu)**
   - Only use if absolutely necessary.
   - Can cause control state errors (e.g., tolerance violations).
   - If system becomes unresponsive, seek technical assistance.

---

## ⚠️ Shutdown Procedure

**Do not attempt to shut down or restart the system without technical support.**

Contact the DalESelfieBot team if issues arise during operation.

---

## 🧑‍💻 Credits

DalESelfieBot Team:
- Jarred Deluca – Robot Control & Localisation
- Hoang Nam Kevin Pham – Image Processing
- Amrith David – Tool Path Planning
- Wil Coxon – End Effector & GUI

For support, please raise a GitHub issue or consult the system documentation.
***