# Virtual Robot Arm Controller

A PyQt6-based virtual controller for robot arm manipulation through ROS2. Supports both Joint and Cartesian control modes with configurable parameters.

## Features

- **Dual Control Modes**
  - Joint Mode: Control n independent joint angles (-90° to 90°, configurable 1-12 joints)
  - Cartesian Mode: Control position (x, y, z) and orientation (roll, pitch, yaw)

- **Intuitive GUI**
  - Tab-based interface for mode switching
  - Slider + numeric input for each axis
  - Individual reset buttons per axis
  - Enable/Disable control
  - Home position button

- **ROS2 Integration**
  - Publishes joint commands (`std_msgs/Float64MultiArray`)
  - Publishes cartesian commands (`geometry_msgs/Twist`)
  - Publishes enable flags (`std_msgs/Bool`)
  - Configurable topic names and publishing frequency

- **Flexible Configuration**
  - YAML-based configuration file
  - Configurable ranges, units, and topic names
  - Automatic unit conversion (degrees/radians, cm/m)

## Requirements

- ROS2 (Humble or later)
- Python 3.8+
- PyQt6
- python3-yaml

## Installation

1. Navigate to your ROS2 workspace:
```bash
cd ~/ros2_ws
```

2. Symlink or copy the package to your workspace:
```bash
# Option 1: Symlink (recommended for development)
ln -s /home/neo/git_repos/virtual_controller/src/virtual_controller src/

# Option 2: Copy
cp -r /home/neo/git_repos/virtual_controller/src/virtual_controller src/
```

3. Build the package:
```bash
colcon build --packages-select virtual_controller
```

4. Source the workspace:
```bash
source install/setup.bash
```

## Usage

### Running the Controller

**Method 1: Using launch file**
```bash
ros2 launch virtual_controller virtual_controller.launch.py
```

**Method 2: Direct execution**
```bash
ros2 run virtual_controller virtual_controller
```

### GUI Controls

1. **Mode Selection**: Click on "Joint Mode" or "Cartesian Mode" tabs
2. **Axis Control**:
   - Move sliders or type values in input fields
   - Click "Reset" to reset individual axis to 0
3. **Enable/Disable**: Toggle robot control on/off
4. **Home Position** (Cartesian only): Reset Cartesian axes to configured home position

### Published Topics

Default topic names (configurable in `config/controller_config.yaml`):

| Topic | Type | Description |
|-------|------|-------------|
| `/joint_cmd` | `std_msgs/Float64MultiArray` | Joint angle commands |
| `/cart_cmd` | `geometry_msgs/Twist` | Cartesian velocity commands |
| `/joint_en` | `std_msgs/Bool` | Joint mode enable flag |
| `/cart_en` | `std_msgs/Bool` | Cartesian mode enable flag |
| `/enable` | `std_msgs/Bool` | Master robot enable flag |

### Monitoring Topics

```bash
# Monitor joint commands
ros2 topic echo /joint_cmd

# Monitor cartesian commands
ros2 topic echo /cart_cmd

# Monitor enable states
ros2 topic echo /enable
```

## Configuration

Edit `config/controller_config.yaml` to customize:

- Number of joints (1-12, default: 6)
- Topic names
- Publishing frequency
- Safety settings (auto-disable on tab switch)
- Joint angle ranges and units
- Cartesian position/orientation ranges and units
- Home position values

**Note**: The GUI window height automatically adjusts based on the number of joints configured.

**Safety Feature**: By default, the robot automatically disables when switching between Joint and Cartesian tabs. This can be disabled by setting `safety.disable_on_tab_switch: false` in the config.

**Window Resize**: When resizing the window, the controller area (tabs) and control panel remain fixed height, while the configuration display area expands to show more information.

Example configuration:
```yaml
topics:
  joint_command: "/joint_cmd"
  cartesian_command: "/cart_cmd"
  robot_enable: "/enable"

frequency: 10

safety:
  disable_on_tab_switch: true  # Auto-disable robot when switching tabs

joint:
  num_joints: 6      # number of joints (1-12)
  min_angle: -90
  max_angle: 90
  resolution: 0.1    # degrees (minimum step)
  angle_unit: "rad"  # "deg" or "rad"

cartesian:
  position:
    min: -0.10     # meters
    max: 0.10      # meters
    resolution: 0.001  # meters (minimum step)
    unit: "m"      # "m" or "cm" - unit for publishing
  orientation:
    min: -30
    max: 30
    resolution: 0.1  # degrees (minimum step)
    unit: "rad"      # "deg" or "rad"

home_position:
  x: 0.0
  y: 0.0
  z: 0.0
  roll: 0.0
  pitch: 0.0
  yaw: 0.0
```

## Operation Logic

### Enable/Disable Behavior

- **Enabled**:
  - Currently selected mode's enable flag is `True`
  - Command messages are published at configured frequency

- **Disabled**:
  - All enable flags are `False`
  - No command messages are published (transmission stopped)

### Unit Conversion

- **GUI Display**: Always shows angles in degrees, positions in meters
- **Publishing**: Converts to configured units automatically
  - Angles: degrees → radians (if configured)
  - Positions: meters → cm (if configured)

## Troubleshooting

### GUI doesn't appear
- Make sure you have PyQt6 installed: `pip install PyQt6`
- Check X11 forwarding if using SSH

### No messages published
- Verify ROS2 is running: `ros2 topic list`
- Check enable button is toggled on (green)
- Verify topic names in configuration match your system

### Configuration not loaded
- Check config file path: `<workspace>/install/virtual_controller/share/virtual_controller/config/controller_config.yaml`
- Verify YAML syntax is correct
- Check console output for warning messages

## License

MIT License
