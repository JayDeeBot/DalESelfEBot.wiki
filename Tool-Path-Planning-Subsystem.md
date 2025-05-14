# Tool Path Planning Subsystem Documentation

## Project Overview

The Tool Path Planning subsystem transforms edge-detected images of faces into optimised drawing paths for the UR3e robot arm. It serves as the crucial bridge between image processing and robot control, converting pixel-based edge data into coordinate-based toolpaths that the robot can execute to create a physical drawing on canvas.

### Key Features

- **Vector Path Extraction**: Converts edge-detected images into smooth vector paths
- **Coordinate Transformation**: Maps image coordinates to physical robot workspace coordinates
- **Path Optimisation**: Reorders paths to minimise drawing time using nearest neighbour algorithm
- **JSON Toolpath Formatting**: Structures drawing data in the format required by the robot control system

## Dependencies

### Hardware Requirements

- **UR3e Robot Arm**: Industrial robotic arm executing the drawing paths
- **Drawing Canvas**: A4 paper drawing pad mounted securely on a flat surface
- **Webcam**: 1080p minimum resolution for capturing portrait images

### Computing Specifications

- **Operating System**: Ubuntu 22.04 LTS
- **RAM**: 4GB minimum (8GB recommended)
- **Processor**: Intel i5 or equivalent (2 cores minimum)
- **Storage**: 10GB free space

### Software Dependencies

- **ROS2 Humble**: Robot Operating System framework
- **Python 3.10+**: Programming language
- **OpenCV 4.2+**: Computer vision library for image processing
- **NumPy**: Numerical operations library
- **PyYAML**: YAML file parsing
- **Matplotlib**: (Optional) For visualisation during development

## Installation

### Hardware Setup

1. **Canvas Setup**:
   - Secure the A4 drawing pad on a flat surface within the UR3e robot's workspace
   - Position the pad consistently within the robot's reach
   - Mark the four corners for easy reference during calibration

2. **Canvas Calibration**:
   - The system requires proper canvas corner coordinates for accurate drawing
   - Canvas corners must be calibrated using the localisation subsystem
   - Corner positions must be saved in the proper YAML format

### Software Installation

1. **Clone the Repository**:
   ```bash
   cd ~/ros2_ws/src
   git clone https://github.com/JayDeeBot/DalESelfEBot.git
   ```

2. **Install Dependencies**:
   ```bash
   cd ~/ros2_ws
   rosdep install --from-paths src --ignore-src -r -y
   ```

3. **Build the Workspace**:
   ```bash
   colcon build
   source install/setup.bash
   ```

## Configuration

### Canvas Corner Positions

The subsystem requires canvas corner positions to be defined in a YAML file at `~/ros2_ws/src/ur3_localisation/config/params.yaml` with the following structure:

```yaml
corner_positions:
  - x: -0.21018228011199253
    y: -0.29699508816460113
    z: 0.050020036972763748
  - x: -0.42003667910641102
    y: -0.29702873856280132
    z: 0.050009497351192755
  - x: -0.42000196529916051
    y: 0.29699923604858003
    z: 0.050009867572219299
  - x: -0.21006551997962075
    y: 0.29696923501609795
    z: 0.050023309815535003
```

**Important**: The corner order must be: Bottom-Left, Bottom-Right, Top-Right, Top-Left.

### Canvas Margins

The subsystem uses fixed margins to ensure the drawing stays within the canvas boundaries:
- X-axis margin: 29.5mm from each side
- Y-axis margin: 21.0mm from top and bottom

## Running the System

### Launch Commands

The Tool Path Planning subsystem should be run alongside the other subsystems:

```bash
# Terminal 1: Image Processing
ros2 launch img_prc img_processor_launch.py camera_index:=0

# Terminal 2: GUI
cd ~/ros2_ws/src/GUI
python3 gui_node.py

# Terminal 3: Tool Path Planning
ros2 run tool_path_planning tool_path_planner_node

# Terminal 4 (optional): Monitor toolpath output
ros2 topic echo /toolpath
```

### Expected Outcome

1. The GUI will display the webcam feed and edge-detected image
2. When you capture an image and click "Draw", the processing will begin
3. The Tool Path Planning node will extract paths from the edge image
4. The paths will be transformed to robot coordinates
5. The paths will be optimised and published as a JSON toolpath
6. The robot will execute the drawing

![System Workflow](https://example.com/system_workflow.png)

## Subsystem Specifics

### Architecture

The Tool Path Planning subsystem consists of two main components:

1. **ToolPathPlannerNode (ROS2 Node)**:
   - Handles ROS2 communication
   - Subscribes to edge images
   - Publishes toolpaths
   - Coordinates the workflow

2. **PathPlanner (Core Algorithm)**:
   - Contains the algorithms for vector extraction, transformation, and optimisation
   - Processes images independently of ROS

### ROS Topics

| Topic | Type | Direction | Description |
|-------|------|-----------|-------------|
| `/pixel_map` | `sensor_msgs/Image` | Subscribe | Edge-detected image from Image Processing |
| `/toolpath` | `std_msgs/String` | Publish | JSON-formatted toolpath for Robot Control |

### Coordinate Transformation Process

The transformation from image coordinates to robot workspace involves four key steps:

1. **Bounding Box Calculation**: Finds the minimum and maximum x,y coordinates across all paths
2. **Normalisation**: Maps each point to a [0,1] range based on the bounding box
3. **Y-Inversion**: Flips the Y-coordinate to match robot coordinate system (image has 0,0 at top-left, robot has bottom-left origin)
4. **Bilinear Interpolation**: Maps normalised coordinates to physical robot coordinates based on canvas corner positions

### Toolpath Format

The subsystem publishes toolpath data in the following JSON format:

```json
{
    "splines": [
        {
            "id": 0,
            "waypoints": [
                [0.25, 0.2],
                [0.249, 0.209],
                ...
            ]
        },
        {
            "id": 1,
            "waypoints": [
                [0.3, 0.25],
                ...
            ]
        }
    ]
}
```

Each spline represents a continuous drawing path (pen down), and the robot handles transitions between splines (pen up). Spline IDs must be sequential starting from 0.

### Path Optimisation Algorithm

The subsystem uses a nearest neighbour algorithm to optimise the drawing sequence:

1. Start at the origin (0,0)
2. Find the closest unused path (to either its start or end point)
3. If the end point is closer than the start, reverse the path direction
4. Add the path to the optimised sequence
5. Move to the end of the path
6. Repeat until all paths are used

## Troubleshooting & FAQs

### Common Issues

#### "Canvas corners YAML file not found"

- **Cause**: The localisation YAML file is missing or in the wrong location
- **Solution**: 
  1. Ensure the localisation YAML file exists at `~/ros2_ws/src/ur3_localisation/config/params.yaml`
  2. Check file permissions with `ls -la ~/ros2_ws/src/ur3_localisation/config/`
  3. Create the file if needed: `mkdir -p ~/ros2_ws/src/ur3_localisation/config/`

#### "YAML file does not contain proper corner data"

- **Cause**: The YAML file has incorrect format or missing corners
- **Solution**:
  1. Check that the YAML file has the correct structure with four corner positions
  2. Verify that each corner has x, y, and z coordinates
  3. Ensure the corner order follows the specified format (BL, BR, TR, TL)

#### No paths extracted from image

- **Cause**: Edge detection issues or poor image quality
- **Solution**:
  1. Verify that the edge image has clear, visible edges
  2. Adjust lighting conditions for better contrast
  3. Check that the image is properly converted to binary format
  4. Try a simpler test image to verify system functionality

#### System runs but drawing is distorted

- **Cause**: Coordinate transformation issues
- **Solution**:
  1. Recalibrate the canvas corners using the localisation subsystem
  2. Verify canvas is flat and properly secured
  3. Check that the canvas corners YAML file has accurate coordinates

### FAQs

#### Q: How many paths can the system handle?
A: The system can handle up to 100 distinct paths in a single image, but 20-50 is optimal for drawing quality and time.

#### Q: How long should a drawing take?
A: The system aims to complete drawings within 3 minutes, with the exact time depending on the complexity of the image.

#### Q: Can the system handle colour?
A: No, the system works with binary edge-detected images only.

#### Q: How do I adjust the drawing size?
A: The drawing automatically scales to fit within the canvas margins. To change the size, adjust the margins in the code.

## Performance Metrics

The path optimisation algorithm aims to reduce the total path length by at least 20%. Current performance meets this goal, however if edge image has less than 20 paths the reduction may be lower.

## Future Improvements

- **Feature Identification**: Detecting and identifying facial features (eyes, nose, mouth)
- **Feature Prioritisation**: Drawing important features first for better recognition
- **Advanced Optimisation**: Adapting to varying input complexity for more efficient drawing