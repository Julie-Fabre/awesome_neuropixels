# The Allen CCF is not a stereotaxic atlas

Most 3D probe-planning tools (Neuropixels Trajectory Explorer, Pinpoint, HERBS) work in the Allen CCF. But the CCF isn't in stereotaxic space. It has no bregma or lambda, and it isn't the size of a representative live brain (it's about 13% taller in DV; see image below).
![alt text](image.png)
It also isn't levelled on bregma and lambda, so its coronal planes are tilted compared with stereotaxic ones. To turn a CCF target into coordinates you can actually use in surgery, you need a transform, and the probe-planning tools have to estimate one.

> **New: an approximate stereotaxic Allen atlas.** The Allen CCFv3 template and region labels in bregma coordinates, so you can read off stereotaxic coordinates for any Allen region directly. [Download the atlas](https://github.com/Julie-Fabre/allen-ccf-stereotaxic/tree/main/atlas); details and code are in [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic) ([doi:10.5281/zenodo.24667254](https://doi.org/10.5281/zenodo.24667254)).

## TLDR

> **A tentative suggestion**
> - **Bregma:** the standard estimate (Allen CCF voxel AP 520, DV 44, ML 570.5 at 10 µm).
> - **Scaling:** in-skull MRI scaling (Qiu et al. 2018).
> - **Tilt:** **4.5° measured in the Allen CCF.**
>   - Pinpoint (tilts before rescaling): 4.5°
>   - Trajectory Explorer and pixelmap (tilt after the Toronto rescaling): 5.3°
> - **Best of all:** check against your own histology. Compare planned and reconstructed probe tracks from your experiments, and adjust bregma, scaling and tilt to match.

<img src="./images/atlas_scaling/overlay_allen.png" width="60%">

*How far each atlas is from Allen. Each one is rotated and scaled onto the Allen template (fitted on bregma +3.5 to −4 mm). The box and grid are its own stereotaxic frame (1 mm), drawn where they land on Allen. The angle mostly follows the brain's long axis, so it reflects the horizontal tilt more than the coronal tilt (see below). Sagittal, about 1 mm lateral.*

## Where the numbers come from

Only references that measured the brain independently of Allen are used. Anything registered to Allen inherits Allen's shape, so comparing it with Allen would be circular.

| Reference | What it is | Used for |
|---|---|---|
| [Duke DMBA](https://pmc.ncbi.nlm.nih.gov/articles/PMC12042906/) | MRI of brains in the skull, levelled on bregma and lambda from micro-CT. Built without Allen. | Shape and tilt |
| [Perens et al.](https://doi.org/10.1007/s12021-023-09623-9) | MRI of brains in the skull, levelled on bregma and lambda from CT. But each brain was registered to Allen when the template was built, so its shape and size are Allen's. | Tilt only |
| [Toronto MRI](https://www.nature.com/articles/s41467-018-04921-2) (Qiu et al.) | MRI of brains in the skull. | Size (scaling) |
| [IBL probe tracks](https://elifesciences.org/articles/100840) | Planned vs histology-reconstructed tracks. | Check |
| Franklin & Paxinos | Drawn sections from one brain. | Check |

- **Tilt:** Duke's coronal planes are tilted 5.5° to Allen on average and Perens' 3.6°. They differ because bregma and lambda are hard to place, so we use their mean, **4.5°**. IBL tracks give about 5° at bregma −2.
- **Shape:** the tilt isn't quite the same everywhere. Duke, set to the 4.5° mean, goes from about 6° at the front to 3° in the hindbrain; the atlas uses this. Paxinos agrees at the front but drifts to about −5° by bregma −7.

<img src="./images/atlas_scaling/tilt_summary.png" width="100%">

*Tilt of stereotaxic coronal (a) and horizontal (b) planes relative to the Allen CCF, in CCF units. Coronal: positive means the ventral end of the plane lies further posterior in Allen. Horizontal: negative means the plane rises going posterior. Black: Duke's shape at the mean tilt, used for the atlas. Paxinos: median of five sagittal plates; the band spans the middle three. IBL: mean of 99 probes; the bar spans the lab means. Curves smoothed over 0.75 mm.*

<img src="./images/atlas_scaling/grid_summary.png" width="100%">

*Each reference's 1 mm stereotaxic grid (solid: coronal planes; dashed: horizontal planes) and brain outline on the same Allen sagittal slice (0.96 mm lateral). Scale bar: 2 mm.*

## Coronal vs horizontal planes

<img src="./images/atlas_scaling/coronal_vs_horizontal.png" width="100%">

*Stereotaxic grid drawn in Allen coordinates (sagittal view, anterior left). Angles exaggerated 3×.*

Allen isn't just rotated relative to stereotaxic space; the grid is a slight parallelogram:

- **Coronal planes** (vertical lines) lean about 4.5°. This sets how far a vertical probe drifts in AP with depth: about 0.4 mm at 5 mm. This is the tilt the tools use.
- **Horizontal planes** slope about 8° on average (13° at the front, 3° in the hindbrain). This sets depth errors away from bregma, and is why whole-brain overlays look more rotated than 4.5°.

## Notes

- **Units.** Angles are measured in the Allen CCF before rescaling. Tools that tilt after rescaling need a larger number: tan(tool angle) = tan(Allen angle) × AP scale ÷ DV scale.
- **Caveats.** Only two in-skull datasets, both averages of adult C57BL/6 mice. Overall tilt is uncertain by about ±2°. Individual animals vary by a few hundred µm.
- **Details, methods and code:** [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic).
