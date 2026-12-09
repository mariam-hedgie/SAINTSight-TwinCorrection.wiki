**Goal: use stereo microscope point clouds to correct a surgical drilling digital twin.**
Notes and slides are kept in the project's [Overleaf](#).

## Research question
The digital twin removes voxels as the tracked drill moves. Running open loop, with the optical tracker alone, it matches the post-operative scan with a [result removed]. Can stereo microscope point clouds correct the twin during drilling and improve that agreement?

## Timeline
| Date | Milestone |
|---|---|
| Jan 20, 2027 | Simulation, code and writing complete (work that does not need the physical setup) |
| Feb 25, 2027 | MICCAI 2027 paper deadline |
| Early March 2027 | IROS (alternative venue) |

## Simulation
1. Run the AMBF + SAINT demo with `bash scripts/run_demo.sh` (see the [README](https://github.com/mariam-hedgie/computer-assisted-surgery/blob/main/README.md)).
2. Build two scenes: the correctly registered phantom, and one with injected registration and calibration error. Both are configured through the ADF and YAML files in `volumetric_drilling_saint` (`ADF/`, `launch.yaml`).
3. Add two pinhole cameras that match the microscope calibration, looking down at the phantom.
4. Render depth and back-project it to point clouds.
5. Correction: align the observed surface to the twin's predicted surface, then update the twin.
6. Evaluation: Dice of removed voxels against the error-free twin.

## Real data
- Stereo calibration of the microscope on the `C2/` image set with [OpencvCameraCalibration](https://github.com/jabarragann/OpencvCameraCalibration) (board details on [Repositories](Repositories#microscope-stereo-calibration)).
- Point clouds from calibrated stereo pairs: an SGBM baseline compared with [FoundationStereo](https://github.com/NVlabs/FoundationStereo).
- Phantom experiments with the physical setup are planned for spring 2027.

## Open problems
1. Reliable 6D drill pose tracking from the microscope view.
2. Intraoperative refinement of the registration to the digital twin (the focus of this project).

## Future directions
- **Multimodal robustness:** keep the twin reliable when vision degrades (glare, blur, occlusion, low texture) by combining stereo with other signals, such as the optical tracker and drill data.
- **Supervised autonomy:** use the corrected twin and its safety map for drilling supervised by a surgeon, with the system proposing or limiting motion and the surgeon approving it.
