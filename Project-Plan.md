Short version. The full plan is in [docs/project_plan.md](https://github.com/mariam-hedgie/computer-assisted-surgery/blob/main/docs/project_plan.md); if the two disagree, that file wins.

## Question
The digital twin removes voxels as the tracked drill moves. Open loop (optical tracker only) it matches the post-op scan with [result removed]. Can stereo microscope point clouds correct the twin and raise that score?

## Deadlines
| Date | Milestone |
|---|---|
| Jan 20, 2027 | All work that doesn't need the physical setup (sim, code, writing) |
| Feb 25, 2027 | MICCAI paper deadline |
| Early March 2027 | IROS, as backup |

## Simulation (no lab needed)
1. Run the AMBF + SAINT demo.
2. Build two scenes: correct phantom, and one with injected registration/calibration error.
3. Add two pinhole cameras matching the microscope calibration.
4. Render depth and back-project to point clouds.
5. Align the observed surface to the twin's predicted surface and update the twin.
6. Evaluate Dice of removed voxels against the error-free twin.

## Real data (prep now, lab test in spring)
- Stereo calibration of the microscope on the C2 image set.
- Point clouds from calibrated pairs: SGBM baseline vs. FoundationStereo.

## Needed from Juan
- Recorded trajectories and post-drill segmentations for the 8 sessions
- Microscope calibration for the sim cameras
- Dice evaluation script

## Open problems
1. Reliable 6D drill pose tracking from the microscope view
2. Intraoperative refinement of registration to the digital twin (this paper)
