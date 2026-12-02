# The Allen CCF is not a stereotaxic atlas

Most 3D probe-planning tools (Neuropixels Trajectory Explorer, Pinpoint, HERBS) work in the Allen CCF. But the CCF isn't in stereotaxic space. It has no bregma or lambda, and it isn't the size of a representative live brain (it's about 13% taller in DV; see image below).
![alt text](image.png)
It also isn't levelled on bregma and lambda, so its coronal planes are tilted compared with stereotaxic ones. To turn a CCF target into coordinates you can actually use in surgery, you need a transform, and the probe-planning tools have to estimate one.

> **New: an approximate stereotaxic Allen atlas.** The Allen CCFv3 template and region labels in bregma coordinates. [Download the atlas](https://github.com/Julie-Fabre/allen-ccf-stereotaxic/tree/main/atlas); details and code are in [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic) ([doi:10.5281/zenodo.24667254](https://doi.org/10.5281/zenodo.24667254)).


## Atlas comparison


<img src="./images/atlas_scaling/overlay_allen.png" width="100%">

*(a) The Allen CCF, with the standard bregma at 0. (b) The same slice scaled to in-skull size (Toronto MRI). (c–e) Each stereotaxic atlas rotated and scaled onto the scaled Allen slice, fitted on bregma +3.5 to −4 mm. The box and grid are the atlas's own stereotaxic frame (1 mm), drawn where they land on Allen. (f) The recommended single tilt. Sagittal, about 1 mm lateral.*

Allen is the wrong size (a vs b), and even once it is scaled, stereotaxic atlases sit rotated by 4–9° on it (c–e). The difference has three parts: **tilt**, **bregma** and **size**.

## Breakdown

### Tilt

Allen isn't levelled on bregma and lambda. Relative to stereotaxic space it isn't simply rotated; the grid is a slight parallelogram:

- **Coronal planes** lean about **4.5°**. This sets how far a vertical probe drifts in AP with depth: about 0.4 mm at 5 mm. This is the tilt planning tools correct.
- **Horizontal planes** slope about 8°. This sets depth errors away from bregma, and is why the overlays above look rotated by more than 4.5°.

<img src="./images/atlas_scaling/coronal_vs_horizontal.png" width="100%">

*Stereotaxic grid drawn in Allen coordinates (sagittal view, anterior left). Angles exaggerated 3×.*

The tilt also changes along the brain: about 6° at the front and 3° in the hindbrain.

<img src="./images/atlas_scaling/tilt_summary.png" width="100%">

*Tilt of stereotaxic coronal (a) and horizontal (b) planes relative to the Allen CCF, in CCF units. Coronal: positive means the ventral end of the plane lies further posterior in Allen. Horizontal: negative means the plane rises going posterior. Black: used for the atlas. Paxinos: median of five sagittal plates; the band spans the middle three. IBL: mean of 99 probes; the bar spans the lab means. Curves smoothed over 0.75 mm.*

| Reference | Coronal tilt |
|---|---|
| Duke in-skull MRI | 5.5° on average |
| Perens in-skull MRI | 3.6° on average |
| IBL probe tracks ([figure 2f](https://elifesciences.org/articles/100840)) | about 5° at bregma −2 |
| Franklin & Paxinos sagittal plates | about 5° at the front, drifting to −5° by bregma −7 |

<img src="./images/atlas_scaling/grid_summary.png" width="100%">

*The Allen template in each stereotaxic frame, with a straight 1 mm grid (solid: coronal planes; dashed: horizontal planes). (a) Allen CCF with the standard bregma. (b) Scaled to in-skull size. (c–e) Warped to fit each reference; the coloured line is that reference's own brain outline. (f) The stereotaxic Allen atlas. Sagittal, 0.96 mm lateral.*

### Bregma

The CCF has no skull, so it has no bregma. The tools use a standard estimate: CCF 10 µm voxel ML 570.5, AP 520, DV 44. Published estimates differ by up to about 0.5 mm in AP. A bregma error shifts every target by the same amount; no tilt can fix it.

### Size

As in the image at the top, the Allen brain is about 13% taller in DV than a brain in the skull, 3% shorter in AP and 5% wider in ML. The Toronto in-skull MRI scaling corrects this (AP 1.031, ML 0.952, DV 0.885; Qiu et al. 2018).

### Individual animals

Brains differ by a few hundred µm from animal to animal, whatever reference you use.

## How to fix it

**1. Use the [stereotaxic Allen atlas](https://github.com/Julie-Fabre/allen-ccf-stereotaxic/tree/main/atlas).** Allen's template and region labels, already in bregma coordinates. It includes the tilt, bregma and size corrections, and how the tilt changes along the brain.

**2. Or set a single tilt and scaling in your planning tool.**

> - **Bregma:** the standard estimate (Allen CCF voxel AP 520, DV 44, ML 570.5 at 10 µm).
> - **Scaling:** in-skull MRI scaling (Qiu et al. 2018).
> - **Tilt:** **4.5° measured in the Allen CCF.**
>   - Pinpoint (tilts before rescaling): 4.5°
>   - Trajectory Explorer and pixelmap (tilt after the Toronto rescaling): 5.3°

This lands within a median of 0.15 mm of the atlas (90th percentile 0.24 mm, largest at the front), less than the variation between animals.

**3. Best of all, check against your own histology.** Compare planned and reconstructed probe tracks from your experiments, and adjust bregma, scaling and tilt to match.

### Why these values

Only references that measured the brain independently of Allen are used. Anything registered to Allen inherits Allen's shape, so comparing it with Allen would be circular.

| Reference | What it is | Used for |
|---|---|---|
| [Duke DMBA](https://pmc.ncbi.nlm.nih.gov/articles/PMC12042906/) | MRI of brains in the skull, levelled on bregma and lambda from micro-CT. Built without Allen. | Tilt, and the atlas's shape |
| [Perens et al.](https://doi.org/10.1007/s12021-023-09623-9) | MRI of brains in the skull, levelled on bregma and lambda from CT. Its brains were registered to Allen when the template was built, so its shape and size are Allen's. | Tilt only |
| [Toronto MRI](https://www.nature.com/articles/s41467-018-04921-2) | MRI of brains in the skull. | Size |
| [IBL probe tracks](https://elifesciences.org/articles/100840) | Planned vs histology-reconstructed tracks. | Check |
| Franklin & Paxinos | Drawn sections from one brain. | Check |

- **Tilt = 4.5°:** the mean of Duke (5.5°) and Perens (3.6°). They differ because bregma and lambda are hard to place on a skull, so neither is clearly better. Overall tilt is uncertain by about ±2°.
- **Atlas shape = Duke:** Duke is the only in-skull atlas built without Allen, so it is the only one whose shape tells us something. It is rotated by 1° to match the 4.5° mean.
- **Bregma = standard:** it is what the planning tools already use, so the atlas and the tools agree.

## Notes

- **Units.** Angles are measured in the Allen CCF before rescaling. Tools that tilt after rescaling need a larger number: tan(tool angle) = tan(Allen angle) × AP scale ÷ DV scale.
- **Caveats.** Only two in-skull datasets, both averages of adult C57BL/6 mice.
- **Details, methods and code:** [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic).
