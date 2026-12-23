# Robotic Craftsmanship

**Capturing and Reproducing the Tacit Skills of a Master Dressmaker**

When pressing a seam, a dressmaker uses both hands. One guides the iron while the other keeps the fabric aligned and moves out of the iron’s path. This project studies how to reproduce that coordination on a dual-arm robot.

[![Simulated seam pressing with the supporting hand and iron shown in close-up](media/ironing.gif)](media/seam.mp4)

**[Watch the full seam-pressing simulation · 29 s](media/seam.mp4)**  
Watch the left thumb as the iron advances. The fingers hold the fabric near the seam while the thumb stays clear of the iron.

## From a demonstration to a robot motion

The project began with recording a master dressmaker at work on a dress. I focused on ironing because the supporting hand makes a series of small adjustments that are easy to miss when tracking only the iron.

| Phase | Tool hand | Supporting hand |
| --- | --- | --- |
| Prepare | Align the iron with the seam. | Position the fabric over the narrow pressing board. |
| Press | Guide the soleplate along the seam. | Hold the seam allowance in place while keeping fingers clear. |
| Finish | Lift the iron and return to the starting pose. | Release the fabric without shifting the pressed section. |

## Simulation studies

**Platform** · Galaxea R1 Pro · Wuji Hand 2 · Newton VBD

| Video | What to look for |
| --- | --- |
| [Flat fabric panel · 29 s](media/panel.mp4) | The overhead view shows how the iron travels relative to the fabric boundary. |
| [Bimanual approach and return · v16 · 31 s](media/press.mp4) | The two arms coordinate their approach, pressing stroke and withdrawal around the narrow board. |
| [Seam finishing · v17 · 29 s](media/seam.mp4) | A close-up shows the raised thumb and the supporting fingers alongside the moving iron. |

The v17 simulation uses assisted iron motion and a simplified contact surface. The footage illustrates coordinated motion in simulation. Autonomous execution and physical crease quality still require hardware validation.

## DEUX bimanual simulation variant

A separate **DEUX dual-arm** ironing simulation has also been recorded, as an additional embodiment of the fabric-support and iron-motion coordination study. This is a simulation recording, not evidence of autonomous real-world execution or validated pressing quality.

**[Open the 1-second DEUX upload verification clip](media/deux_upload_test_1s.mp4)** — this is a short technical transfer test, **not** the complete ~29-second DEUX recording. The full recording will be linked here once the original MP4 has actually been committed.

This DEUX study is listed separately from the Galaxea R1 Pro / Wuji Hand 2 / Newton VBD footage above to avoid conflating the two robot setups.

## Next experiments

- Annotate first contact, supporting-hand repositioning and release in the human demonstration.
- Compare the timing of these events with the robot motion. Measure seam displacement, iron tracking error and minimum hand-to-iron clearance.
- Test whether a vision–language–action policy can adapt the supporting hand to changes in fabric placement. Evaluate reinforcement learning for local corrections during pressing.

