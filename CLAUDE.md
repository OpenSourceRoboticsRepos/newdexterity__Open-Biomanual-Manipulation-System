# CLAUDE.md

## What this is

Hardware repository of the New Dexterity Open-Source Bimanual Manipulation Platform (OpenBMP,
formerly MOAH, "Modular Open-source Arm Hand"), ICRA 2024: CAD (STEP), printer settings, bill
of materials, and the control software in `Software/`:

- `Software/moah_src/` - ROS 1 (Noetic/Melodic) catkin packages for the main computer:
  - `moa_description` - URDF/xacro of the two arms (`urdf/dual_arm.xacro`), meshes, RViz launch,
    Polhemus-to-robot calibration helpers.
  - `moa_driver` - a *fake* ros_control hardware interface (`pos = 0.8 pos + 0.2 cmd` at 200 Hz);
    the real joints are driven by forwarding joint states to a Raspberry Pi over the network.
  - `ndx_controllers/func_antro_controller` - the functional-anthropomorphism controller
    (ros_control plugin): NLopt COBYLA position IK of the wrist (`human/<side>_arm_frame7`) and
    elbow (`frame3`, weight 0.03) to the operator's Polhemus wrist/elbow poses; wrist joints
    5-7 copied from the palm/wrist relative orientation.
  - `moa_bringup` - spawns the fake drivers and controllers for `moa_left` / `moa_right`.
  - `moa_servoing` - launch files with `tf_router` nodes (Polhemus station TF -> PoseStamped
    targets); also MoveIt Servo based pose tracking (unused by default).
  - `polhemus_glove` - remapper `tf2bimanualarmhand_playback.py` (joint states -> degree
    commands `/leftarm|/rightarm/position_controller/command`, finger angles -> `/leftservo`,
    `/rightservo` for the ESP32 hands), CSV playback scripts.
  - `polhemus_ros_driver` - Polhemus Liberty USB driver (hardware).
  - `moah_bags/moah_paper_how_r_u_2_actual.7z` - 48 s Polhemus recording (15 stations, 240 Hz)
    of the paper's "How are you" sign-language motion, plus CaptoGlove finger values.
- `Software/pi_catkin_ws_src/moa_odrv_ros` - Raspberry Pi side: ROS topics -> CAN bus -> ODrive.
- `Software/Arduino_ESP32` - hand firmware; `Software/CaptoGloveDocker` - Bluetooth glove bridge.

## Build (replication image)

    docker build --progress=plain -t osrr/newdexterity__open-biomanual-manipulation-system:demo .

ROS Noetic (`osrf/ros:noetic-desktop-full`), `catkin build -p1 -j3`; all 11 packages build.

## Run

    docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=34 \
      --name osrr_obmp osrr/newdexterity__open-biomanual-manipulation-system:demo

`docker/run_demo.bash`: roscore, `docker/launch/demo.launch` (robot_state_publisher, moa_bringup,
both track_pose launches, playback remapper; no RViz), `docker/evaluate.py`, then
`rosbag play` of the bundled recording. The evaluator samples TF at 50 Hz and compares robot
wrist/elbow frames with the operator's Polhemus stations (left 3/2, right 5/4), reports errors,
path length, peak speeds, frozen periods and the remapper's joint commands, and prints
`[demo] RESULT: PASS|FAIL` (pass: median wrist error <= 5 cm for both arms, >= 90 % coverage).

Environment: `DEMO_OUT` (output dir, CSV + logs), `DEMO_RATE` (bag rate),
`DEMO_POLHEMUS_ORIGIN` = `cal2` (default) | `cal1` | `upstream`: the tracked URDF uses a
placeholder `map_2_polhemus` origin and keeps the authors' calibrated origins as comments;
`docker/set_polhemus_origin.py` writes a URDF copy with the chosen one.

## Docker files

- `Dockerfile` - Noetic image; replaces the dead `snapshots.ros.org` apt source with
  `packages.ros.org`; installs ros_control, NLopt, MoveIt Servo, libusb, `python-is-python3`;
  unpacks the bag; builds the workspace; runs as user `moah`.
- `docker/run_demo.bash`, `docker/launch/demo.launch`, `docker/evaluate.py`,
  `docker/set_polhemus_origin.py`.

## Not testable without hardware

ODrive/CAN arms, ESP32 hands, Polhemus Liberty, CaptoGlove, the lockable joints and payload /
speed tests of the paper.
