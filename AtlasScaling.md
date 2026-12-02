# The Allen CCF is not a stereotaxic atlas

Most 3D probe-planning tools (Neuropixels Trajectory Explorer, Pinpoint, HERBS) work in the Allen CCF. But the CCF isn't in stereotaxic space. It has no bregma or lambda, and it isn't the size of a representative live brain (it's about 13% taller in DV; see image below).
![alt text](image.png)
It also isn't levelled on bregma and lambda, so its coronal planes are tilted compared with stereotaxic ones. To turn a CCF target into coordinates you can actually use in surgery, you need a transform, and the probe-planning tools have to estimate one.

> **an approx. stereotaxic Allen atlas.** The Allen CCFv3 template and region labels, resampled into bregma coordinates, using in-skull MRI scaling, Duke's shape and the mean in-skull tilt. [Download the atlas](https://github.com/Julie-Fabre/allen-ccf-stereotaxic/tree/main/atlas); the analysis code is in [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic) ([doi:10.5281/zenodo.24667254](https://doi.org/10.5281/zenodo.24667254)).

## TLDR

<img src="./images/atlas_scaling/overlay_allen.png" width="60%">

*Each atlas rotated and scaled onto the Allen template, fitted on the forebrain and midbrain (bregma +3.5 to −4 mm). The box and grid are the atlas's own stereotaxic frame (1 mm), drawn as they land on Allen. The angle is driven mostly by the brain's long axis, so it reflects the horizontal tilt more than the coronal tilt. Paxinos doesn't match behind bregma −4, because its tilt changes along the brain. Sagittal, about 1 mm lateral.*


- **In-skull MRI atlases** ([Duke](https://pmc.ncbi.nlm.nih.gov/articles/PMC12042906/), [Perens](https://doi.org/10.1007/s12021-023-09623-9)), levelled on bregma and lambda from micro-CT. Their coronal planes are tilted 4.5° to Allen on average (Duke 5.5°, Perens 3.6°). Perens is used for this overall tilt only, because its final registration to Allen gives it Allen's shape. Duke's shape at that mean tilt (black curve; used for the atlas) runs from about 6° at the front to 3° in the hindbrain.
- **IBL probe tracks:** about 5° at bregma −2, with large variation between probes and labs ([figure 2f](https://elifesciences.org/articles/100840)).
- **Franklin & Paxinos sagittal plates:** similar at the front, decreasing to about −5° by bregma −7.

> **A tentative suggestion**
> - **Bregma:** the standard estimate (Allen CCF voxel AP 520, DV 44, ML 570.5 at 10 µm).
> - **Scaling:** in-skull MRI scaling (Qiu et al. 2018).
> - **Tilt:** **4.5° measured in the Allen CCF.**
>   - Pinpoint (tilts before rescaling): 4.5°
>   - Trajectory Explorer and pixelmap (tilt after the Toronto rescaling): 5.3°
> - **Best of all:** check against your own histology. Compare planned and reconstructed probe tracks from your experiments, and adjust bregma, scaling and tilt to match.

<img src="./images/atlas_scaling/tilt_summary.png" width="100%">

*Tilt of stereotaxic coronal (a) and horizontal (b) planes relative to the Allen CCF, measured in CCF units before rescaling. Coronal: positive means the ventral end of the plane lies further posterior in Allen. Horizontal: negative means the plane rises going posterior. Paxinos: median of five sagittal plates; the band spans the middle three. IBL: mean of 99 probes; the bar spans the lab means. Curves smoothed over 0.75 mm.*

<img src="./images/atlas_scaling/grid_summary.png" width="100%">

*Each reference's 1 mm stereotaxic grid (solid: coronal planes; dashed: horizontal planes) and brain outline on the same Allen sagittal slice (0.96 mm lateral). Scale bar: 2 mm.*

## Coronal vs horizontal planes

<img src="./images/atlas_scaling/coronal_vs_horizontal.png" width="100%">

*Stereotaxic grid drawn in Allen coordinates (sagittal view, anterior left). Angles are exaggerated 3× so the difference is visible.*

If Allen were simply rotated, the stereotaxic grid would turn rigidly. Instead it is a slight parallelogram:

- **Vertical lines** (coronal planes) lean about 4.5°. They set how a vertical probe drifts in AP with depth: about 0.4 mm at 5 mm.
- **Horizontal lines** slope about 8° on average, about 13° at the front and 3° in the hindbrain. They set depth errors away from bregma.


## Notes

- **Units.** Angles are measured in the Allen CCF before rescaling. Tools that tilt after rescaling need a larger number: tan(tool angle) = tan(Allen angle) × AP scale ÷ DV scale.
- **Caveats.** There are only two in-skull datasets, both averages of adult C57BL/6 mice. Overall tilt is uncertain by about ±2°, depending on how bregma and lambda are placed. Individual animals vary by a few hundred µm.
- **Details, methods and code:** [allen-ccf-stereotaxic](https://github.com/Julie-Fabre/allen-ccf-stereotaxic).
