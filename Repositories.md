## Project code
[computer-assisted-surgery](https://github.com/mariam-hedgie/computer-assisted-surgery): code for this project.

## Simulator (ROS 2 workspace)
| Repo | Branch | What it is |
|---|---|---|
| [AMBF](https://github.com/WPI-AIM/ambf) | ambf-3.0 | Asynchronous Multi-Body Framework, the simulator |
| [volumetric_drilling](https://github.com/jabarragann/volumetric_drilling) | main | SAINT scene and drilling plugin (the digital twin) |
| [ambf_registration_plugin](https://github.com/LCSR-CIIS/ambf_registration_plugin) | ros2 | AMBF registration plugin |
| [ambf_tf_plugin](https://github.com/LCSR-CIIS/ambf_tf_plugin) | ros2 | AMBF TF plugin |

## Tools
| Repo | Branch |
|---|---|
| [OpencvCameraCalibration](https://github.com/jabarragann/OpencvCameraCalibration) | main |
| [nrrd_to_adf](https://github.com/hisashiishida/nrrd_to_adf) | devel |
| [Saint-analysis-utils](https://github.com/jabarragann/Saint-analysis-utils) | main |
| [saint_phantoms](https://github.com/jabarragann/saint_phantoms) | main |
| [FoundationStereo](https://github.com/NVlabs/FoundationStereo) | master |

Branches are listed in `deps/*.repos`. Exact commits for the simulator repos are pinned in [deps/ros.lock.repos](https://github.com/mariam-hedgie/computer-assisted-surgery/blob/main/deps/ros.lock.repos).

## Microscope stereo calibration
Script: [stereo_camera_calibration_charuco_board.sh](https://github.com/jabarragann/OpencvCameraCalibration/blob/main/bash_scripts/stereo_camera_calibration_charuco_board.sh)

ChArUco board: 10 × 7 squares, 5 mm squares, 3 mm markers.
