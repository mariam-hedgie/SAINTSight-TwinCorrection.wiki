**MICCAI plan: microscope point clouds to correct digital-twin drilling.**
Source of truth is [docs/project_plan.md](https://github.com/mariam-hedgie/computer-assisted-surgery/blob/main/docs/project_plan.md); if the two disagree, that file wins.
Notes and slides live in the [Overleaf project](#).

## Question
The digital twin removes voxels as the tracked drill moves. Open loop (optical tracker only) it matches the post-op scan with [result removed]. Can stereo microscope point clouds correct the twin and raise that score?

## Deadlines
| Date | Milestone |
|---|---|
| Jan 20, 2027 | All work that doesn't need the physical setup (sim, code, writing) |
| Feb 25, 2027 | MICCAI paper deadline (per Juan) |
| Early March 2027 | IROS, as backup |

## Simulation (no lab needed)
1. Run the AMBF + SAINT demo: `bash scripts/run_demo.sh` (see the [README](https://github.com/mariam-hedgie/computer-assisted-surgery/blob/main/README.md)).
2. Build two scenes: the correct phantom, and one with injected registration/calibration error. Both are set up through the ADF/YAML configs in `volumetric_drilling_saint` (`ADF/`, `launch.yaml`).
3. Add two pinhole cameras matching the microscope calibration, looking down at the phantom.
4. Render depth and back-project it to point clouds.
5. Correction algorithm: align the observed surface to the twin's predicted surface, then update the twin.
6. Evaluate: Dice of removed voxels against the error-free twin.

## Real data (prep now, lab test in spring)
- Stereo calibration of the microscope on the `C2/` image set with [OpencvCameraCalibration](https://github.com/jabarragann/OpencvCameraCalibration) (board details on [Repositories](Repositories#microscope-stereo-calibration)).
- Point clouds from calibrated pairs: SGBM baseline vs. [FoundationStereo](https://github.com/NVlabs/FoundationStereo).

## Needed from Juan
- [ ] Recorded trajectories and post-drill segmentations for the 8 sessions
- [ ] Microscope calibration to use for the sim cameras
- [ ] Dice evaluation script

## Open problems Juan flagged
1. Reliable 6D drill pose tracking from the microscope view
2. Intraoperative refinement of registration to the digital twin (**this paper**)

## Future plans
After the MICCAI work, two directions:
- **Multimodal robustness:** keep the twin reliable when vision degrades (glare, blur, occlusion, low texture) by combining stereo with other signals, such as the optical tracker and drill data.
- **Supervised autonomy:** use the corrected twin and its safety map for drilling that a surgeon supervises, with the system proposing or limiting motion and the surgeon approving it.
