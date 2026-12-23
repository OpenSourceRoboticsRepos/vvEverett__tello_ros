# CLAUDE.md

AirSwarm / `tello_ros` (IROS 2025): ROS 1 Noetic package that flies several DJI Tello drones from one computer.
Python only. Nothing in it is a simulator: every node expects real drones and an external SLAM.

## Build and run (upstream)

- Clone into `catkin_ws/src`, clone `vvEverett/DJITelloPy` into `src/DJITelloPy` and `pip install -e` it, `catkin_make`.
  `src/DJITelloPy` is a gitlink without `.gitmodules`, and it points to a commit older than `get_frame_read(port=...)`.
- `roslaunch tello_ros NTU.launch`: three drones, GUI, three controllers, AirSLAM relocalization (`air_slam`, CUDA +
  TensorRT, separate repository) and rviz. Needs the drones, a prebuilt map and the network of `NETWORK_SETUP.md`.

## Architecture

- `scripts/multi_tello_node.py`: one `TelloInstance` per entry of `~tello_configs` (id, ip, video_port); SDK over UDP
  through DJITelloPy; publishes camera and telemetry from one 0.1 s timer; accepts `cmd_vel`, `takeoff`, `land`,
  `emergency`. `tello_node.py` is the single-drone version.
- `scripts/tello_slam_control.py`: pose (`POSE_TOPIC_NAME`) + `command_pos` -> PD with filtered derivative -> `cmd_vel`.
  rc convention: `linear.x` forward (map +y at yaw 0), `linear.y` right (map +x), `angular.z` clockwise.
  Sends zero velocity when no pose arrives for 1 s.
- `scripts/multi_tello_ui.py`: Tk GUI; relative letters N, T, U; waypoint tolerance 0.1 m per axis and 5 deg.
- `scripts/tello_ui.py`, `tello_keyboard_control.py`, `sendwaypoint.py`, `take_pictures.py`, `mapline_filter.py`: tools.
- Topics are `/tello<ID>/...`; AirSLAM poses are `/exp<ID>/AirSLAM/frame_pose`.

## Docker (added for replication)

`Dockerfile` (usage in its header) and `docker/`. `docker/run_demo.sh` creates an internal docker network, three fake
Tello containers and the ROS container, presses the buttons of the authors' GUI under Xvfb and prints `[demo] RESULT`.

- Authors' code, unmodified: `multi_tello_node.py`, `tello_slam_control.py`, `multi_tello_ui.py`, DJITelloPy fork.
- Stand-ins, not the authors' code: `docker/demo/fake_tello.py` (SDK, video, motion model) and
  `docker/demo/standin_slam.py` (true pose + noise + delay, instead of AirSLAM).
- `drive_gui.py` (button sequence), `recorder.py`, `evaluate.py` (criterion), `ntu_headless.launch`, `ros_side.sh`.
- `SCENARIO`: `nominal`, `figure3` (start points of Fig. 3b), `dropout`, `no_pose` (must FAIL).
- The ROS container needs about 2.3 CPUs. With less, `cmd_vel` queues in `multi_tello_node` and the drones oscillate.
