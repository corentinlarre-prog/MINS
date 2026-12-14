# MINS profiles of the RoboMaster S1

Settings of MINS (camera + IMU + wheels) used with a DJI RoboMaster S1 driven by a Raspberry Pi 5.
Each folder is a complete MINS profile (the 11 `config_*.yaml` files that MINS reads from `config.yaml`).
Every file starts with a header (FILE, PURPOSE, ROLE, LOCATION, BUILD, RUN, TEST) and every setting that differs from the
MINS default is commented. Code that records, replays and evaluates is in the project repository
(`corentinlarre-prog/robomaster`, folder `scripts/`).

| Folder (in `mins/config/`) | Robot / sensors | Notes |
|---|---|---|
| `robomaster/` | first robot: robot camera + robot IMU + wheels | gimbal in safe mode on this robot |
| `robomaster_r3/` | Banku (third robot): robot camera + robot IMU + wheels | own camera intrinsics, camera tilt estimated online, mask of a cable in the field of view (`mask_cable.png`) |
| `robomaster_d455/` | Intel D455 camera + D455 IMU, wheels off | D455 on the gimbal |
| `robomaster_d455_wheels/` | D455 on the gimbal + wheels | `T_imu_wheel` valid only while the gimbal is aligned with the chassis |
| `robomaster_d455_chassis/` | D455 mounted upside down on the chassis + wheels | `T_imu_wheel` computed for this mounting (recompute it for every recording); `imu_only_init: true`; `imu_thresh: 0.15` (see the comments of `config_init.yaml`) |

## Use

```bash
# copy a profile folder into the MINS workspace, then replay a recording (roscore running)
cp -r mins/config/robomaster_r3 ~/mins_sandbox_ws/src/mins/mins/config/
rosrun mins bag _config_path:=<folder>/config.yaml
```

Check at start-up that MINS prints no `unable to parse` or `invalid boolean` warning: the YAML reader (OpenCV) is
fragile and a comment on the same line as a boolean makes the reading fail without stopping MINS.

## Branch `robomaster_pi`: the exact MINS used for the results

This branch is the MINS code that produced every replay of the Technical Document (ROS 1 Noetic, container `rm-noetic:rp5` on the Raspberry Pi 5).
It is upstream MINS at commit `8360a03` (the version cloned on the Pi) plus the local changes below; the comments are translated to English, the code is otherwise identical to the Pi.
The branch `robomaster` is based on a newer upstream MINS (the wheel code was refactored there): it has the profiles and `MINS_GYRO_SCALE`, but not the options below.

Every option is an environment variable read once by MINS. **If the variable is not set, MINS behaves exactly as upstream.**

| Variable | File | Effect |
|---|---|---|
| `MINS_GYRO_SCALE=<k>` | `core/ROSHelper.cpp` | multiplies the gyro readings (D455 reads ~0.75 % low in yaw; value used: 1.0075) |
| `MINS_WHEEL_LATERAL=1` | `core/ROSHelper.cpp`, `core/ROS2Helper.cpp`, `update/wheel/` | mecanum: the 5th value of `/wheel_joint_states` (sideways speed, m/s, +y left) is used instead of the zero sideways speed of the original model |
| `MINS_WHEEL_LAT_NOISE=<m/s>` | `update/wheel/UpdaterWheel.cpp` | noise of that sideways speed (default: `noise_p`) |
| `MINS_WHEEL_LAT_SCALE=<k>` | `update/wheel/UpdaterWheel.cpp` | multiplies the sideways speed (0.88 on carpet) |
| `MINS_WHEEL_FLOOR_FILE=<file>` | `update/wheel/UpdaterWheel.cpp` | file of tile intervals (`tile <t_start> <t_end>`, epoch time); outside them = carpet, where `MINS_WHEEL_CARPET_SCALE`, `_X`, `_DPHI`, `_LAT` apply (speed factor, noise factor, extra wheel pitch in degrees, sideways factor) |
| `MINS_CAM_FLOOR_FILE=<file>` + `MINS_CAM_TILE_X=<f>` | `update/cam/CamHelper.cpp` | camera pixel noise multiplied by `f` on tiles |
| `MINS_INIT_WHEEL_LEVEL=1` | `init/imu_wheel/IW_Initializer.cpp` | at start-up the wheel plane (not the IMU) is set level |
| `MINS_WHEEL_CALIB_RW=<deg/sqrt(m)>`, `MINS_WHEEL_CALIB_LOG=<file>`, `MINS_WHEEL_CALIB_ROT_ONLY=1` | `update/wheel/UpdaterWheel.cpp` | online wheel/IMU tilt (phi): random walk with distance, log of phi, correction by rotation only |
| `MINS_WHEEL_CALIB_YAW_COV=<rad^2>` | `state/State.cpp` | separate initial variance of the wheel/IMU yaw (1e-10 = locked) |
| `MINS_WHEEL_YAWFIX=1` | `update/wheel/UpdaterWheel.cpp` | swaps the roll and yaw noises of the 3D wheel model (tested, not kept) |
| `MINS_GYRO_BIAS_FILE=<file>` | `core/ROSHelper.cpp` | time-varying gyro bias subtracted from the gyro readings: lines `t_abs bx by bz` (s, rad/s, raw IMU frame, after `MINS_GYRO_SCALE`), linear interpolation, constant outside the time range (replay with the bias measured again at each stop) |
| `MINS_CAM_EXT_LOG=<file>` | `core/SystemManager.cpp` | when the camera-IMU orientation is estimated online (`do_calib_ext: true`), writes at each clone: time, camera number, `R_ItoC` (9 values, row by row), `p_IinC` (3 values) |

Live use under ROS 1: the `subscribe` entry point (`run_subscribe.cpp`, `rosrun mins subscribe <config.yaml>`) has its ROS 1 part back
(`ros::init`, node handle, `ROSPublisher` / `ROSSubscriber`, `ros::spin`), taken unchanged from the version before upstream "Port to ros2"; without it the
program read the config and exited at once under ROS 1. It was used to run MINS live on the Pi while a bag plays at real speed.

Other changes: wheel intrinsics printed with 5 decimals (`core/SystemManager.cpp`); `thirdparty/open_vins/ov_core`: OpenCV components listed explicitly and ArUco off (build fix).
The replay script `d455_replay.py` of the project repository sets these variables; the values used for each result are given in the Technical Document.

Build (ROS 1 Noetic):

```bash
git clone -b robomaster_pi git@github.com:corentinlarre-prog/mins.git ~/mins_sandbox_ws/src/mins
cd ~/mins_sandbox_ws && catkin build mins
```
