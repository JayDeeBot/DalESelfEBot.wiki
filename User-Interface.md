# DalESelfEBot Graphical User Interface (GUI)

## Brief Description

The DalESelfEBot GUI provides an intuitive and user-friendly interface for operating, setting up, and managing the Dal-e-self-e Bot public attraction. Designed with simplicity in mind, it allows users with basic computer skills to interact with the bot for tasks like initiating a drawing, while also providing operators with necessary tools for calibration and system management. The GUI is built using Python with the Tkinter library for the visual elements and integrates deeply with ROS2 for real-time communication with the robot's various subsystems.

It is important that members of the public with basic computer skills can operate the Dal-e-self-e Bot as it is a public attraction.

---

## Features Breakdown

The GUI is organized into a main interaction window and several specialized sub-windows for settings and calibration tasks.

### Main Operator Window

* **Live Video Feeds:**
    * **Webcam Feed:** Displays the direct video stream from the robot's camera.
    * **Edge Feed:** Shows a real-time processed video stream, typically highlighting detected edges, useful for visual feedback on image processing.
* **Image Capture and Processing:**
    * **"Capture Image" Button:** When clicked, this button sends the current frame from the "Webcam Feed" to a ROS2 image processing action server.
    * **Processed Image Display:** After processing, the GUI switches to a view showing the resulting image (e.g., a monochrome pixel map intended for drawing).
    * **"Take Another" Button:** Appears in the processed image view, allowing the user to discard the current processed image and return to the live feeds to capture a new one.
* **Drawing Initiation:**
    * **"Draw" Button:** Becomes active once a processed image is available. Clicking this button (after a safety confirmation) publishes the processed image to a specific ROS2 topic, signaling the robot to begin the drawing sequence.
    * **Safety Confirmation:** A modal dialog appears before drawing, reminding the operator to ensure the robot's environment is clear and safety measures (like the E-stop) are attended to.
* **Status and Error Display:**
    * A status bar at the bottom provides real-time operational messages (e.g., "Processing request...", "Published to /pixel_map").
    * A dedicated section in the status bar displays error messages received from other ROS2 nodes via the `/control_error` topic.
* **Access to Settings:**
    * **"Settings" Button:** Opens a dedicated "Robot Settings" window for system configuration and launch operations.

### Robot Settings Window

This modal window provides access to various setup and launch functionalities, ordered as follows:

1.  **Set Robot IP Address:**
    * Allows the operator to input and save the robot's IP address.
    * This IP is stored in a central `parameters.yaml` configuration file, which is used by other launch functions.
2.  **Calibrate Robot:**
    * Initiates the robot's calibration procedure by launching the `calibration_correction.launch.py` script from the `ur_calibration` package.
    * Uses parameters like the robot IP (fetched from `parameters.yaml`) and a target calibration file.
3.  **Launch UR System ("Launch Driver"):**
    * Starts the primary robot drivers by launching `ur_control.launch.py` from the `ur_robot_driver` package.
    * Retrieves the robot IP from `parameters.yaml`.
    * Configurable parameters include `ur_type` (hardcoded to `ur3e`), `launch_rviz`, and `kinematics_config` (path needs to be correctly set in the GUI script).
4.  **Localise Canvas:**
    * Launches the `localisation_node` from the `ur3_localisation` package.
    * Opens the separate "Localisation Window" to guide the operator through registering the canvas corners. (Note: The success confirmation pop-up for this has been removed as the window opening is obvious feedback).
5.  **Launch Dale System ("Launch System"):**
    * Initiates the main DalESelfEBot application logic by launching `dale_launch.py` from the `dale_integration` package.
6.  **Service End Effector:**
    * A toggle button that alternates its label between **"Service End Effector"** and **"Service Complete"**.
    * Publishes an empty message to the `/service_ee` ROS2 topic each time it's pressed, used to signal a service state change for the end effector.

### Localisation Window

* A guided, step-by-step interface for defining the robot's drawing canvas.
* Presents buttons for each of the four corners: **"Bottom Left"**, **"Bottom Right"**, **"Top Right"**, and **"Top Left"**, which are enabled sequentially.
* When a corner button is pressed, it signals the robot (via the `/save_position` topic) to record its current position for that corner.
* Provides instructional text to guide the operator (e.g., "Move robot to Bottom Left and click the button.").

### General GUI Characteristics

* **User Experience:** Employs a dark theme for visual comfort and clear, Tkinter-based modal dialogs for focused interactions.
* **Responsiveness:** The main window's video feed areas adjust to window resizing.
* **Robustness:** Utilizes threading for ROS2 operations and GUI updates to maintain responsiveness and prevent freezing.
* **Clean Shutdown:** Implements a cleanup routine on exit to attempt termination of any ROS2 processes launched directly by the GUI.

---

## Inputs and Outputs for Subsystem Integration

The GUI acts as a central hub, communicating with various other ROS2 subsystems through topics, actions, and system calls.

### Inputs to the GUI (Data received from other subsystems)

#### ROS Topic Subscriptions

* **Topic:** `/webcam_image`
    * **Type:** `sensor_msgs/Image`
    * **Purpose:** Receives raw video frames from the robot's camera for live display.
* **Topic:** `/edge_image`
    * **Type:** `sensor_msgs/Image`
    * **Purpose:** Receives processed (edge-detected) video frames for live display.
* **Topic:** `/control_error`
    * **Type:** `std_msgs/String`
    * **Purpose:** Receives text-based error messages from other nodes for display in the GUI's error status bar.

#### ROS Action Client (Feedback/Results)

* **Action:** `/process_edge_image`
    * **Type:** `img_prc_interface/action/Img`
    * **Purpose:** Listens for the result of the image processing task, which includes the processed `sensor_msgs/Image` (e.g., the pixel map). It also handles goal acceptance/rejection.

### Outputs from the GUI (Data/Commands sent to other subsystems)

#### ROS Topic Publications

* **Topic:** `/pixel_map`
    * **Type:** `sensor_msgs/Image`
    * **Purpose:** Publishes the final processed image (pixel map) that the robot system will use as the blueprint for drawing.
* **Topic:** `/save_position`
    * **Type:** `std_msgs/Empty`
    * **Purpose:** Published by the Localisation Window when a canvas corner is registered, signaling a backend node to save the robot's current pose for that corner.
* **Topic:** `/service_ee`
    * **Type:** `std_msgs/Empty`
    * **Purpose:** Published by the **"Service End Effector"** button to trigger a state change or service routine in the end effector's control system.

#### ROS Action Client (Goals)

* **Action:** `/process_edge_image`
    * **Type:** `img_prc_interface/action/Img`
    * **Purpose:** Sends a goal containing the raw `sensor_msgs/Image` (from the webcam) to the image processing action server.

#### System Calls (Launching External ROS Processes)

* Launches `localisation_node` (from `ur3_localisation` package) using `ros2 run`.
* Launches `calibration_correction.launch.py` (from `ur_calibration` package) using `ros2 launch`.
* Launches `ur_control.launch.py` (from `ur_robot_driver` package) using `ros2 launch`.
* Launches `dale_launch.py` (from `dale_integration` package) using `ros2 launch`.

#### File System Interactions

* **`parameters.yaml` (Input/Output):**
    * **Reads:** Robot IP address (key: `robot.ip_address`) for use in launching robot drivers and calibration.
    * **Writes:** Updates the robot IP address in this file when configured via the **"Set Robot IP Address"** feature.
    * *(Location: `project_main_folder/parameters.yaml` relative to the script's location)*
* **Kinematics Configuration File (Input):**
    * **Reads:** The `kinematics_config` YAML file specified for the `ur_control.launch.py` script.
    * *(Path is hardcoded in `GuiNode.launch_ur_system` and **MUST be verified/updated by the user/developer** to point to the correct file, e.g., `/home/jarred/git/DalESelfEBot/ur_configs/ur3e_kinematics.yaml` or an installed path.)*
* **Calibration Target File (Input):**
    * **Reads:** The `target_filename` YAML file used by the `calibration_correction.launch.py` script.
    * *(Path example: `/home/jarred/git/DalESelfEBot/ur3_control/calibration/ur3e_calibration_1.yaml`)*

---