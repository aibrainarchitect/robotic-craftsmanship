# Robotic Craftsmanship

**Capturing and Reproducing the Tacit Skills of a Master Dressmaker**

When pressing a seam, a dressmaker uses both hands. One guides the iron while the other keeps the fabric aligned and moves out of the iron’s path. This project studies how to reproduce that coordination on a dual-arm robot.

![Simulated seam pressing with the supporting hand and iron shown in close-up](media/ironing.gif)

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

| Motion study | What to look for |
| --- | --- |
| Bimanual approach and return · v16 | The two arms coordinate their approach, pressing stroke and withdrawal around the narrow board. |
| Seam finishing · v17 | A close-up shows the raised thumb and the supporting fingers alongside the moving iron. |

The v17 simulation uses assisted iron motion and a simplified contact surface. The footage illustrates coordinated motion in simulation. Autonomous execution and physical crease quality still require hardware validation.

## DEUX bimanual simulation variant

![DEUX ironing a flat fabric panel in simulation, shown from two angles](media/deux-ironing.gif)

The wide view shows how DEUX coordinates both arms. In the close-up, follow the supporting fingers as the iron moves across the flat fabric panel. This simulation illustrates hand coordination on a second robot platform. Physical crease quality and autonomous execution still require hardware validation.

## Next experiments

- Annotate first contact, supporting-hand repositioning and release in the human demonstration.
- Compare the timing of these events with the robot motion. Measure seam displacement, iron tracking error and minimum hand-to-iron clearance.
- Test whether a vision–language–action policy can adapt the supporting hand to changes in fabric placement. Evaluate reinforcement learning for local corrections during pressing.

