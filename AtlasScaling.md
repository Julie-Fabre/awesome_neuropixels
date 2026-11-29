# The Allen CCF is not a stereotaxic atlas

Most 3D probe-planning tools (Neuropixels Trajectory Explorer, Pinpoint, HERBS) work in the Allen CCF. But the CCF isn't in stereotaxic space. It has no bregma or lambda, and it isn't the size of a representive live brain (it's scaled in DV by about 15%- see image below). 
![alt text](image.png)
It also isn't levelled on bregma and lambda, so its coronal planes are tilted compared with stereotaxic ones. To turn a CCF target into coordinates you can use in surgery, you need a transform, and the probe planign tools have to estimate one.

In these tools, DV scaling comes from in-skull MRI ([Qiu et al. 2018](https://www.nature.com/articles/s41467-018-04921-2)). The tilt was originally a single 5° rotation, based on IBL probe tracks ([IBL et al. 2025, figure 2f](https://elifesciences.org/articles/100840)). This page looks more closely at the tilt: how big it is, whether it changes along the brain, and what to use as the reference.

## Short version

- **In-skull MRI atlases.** Two atlases image the brain inside the skull and level it on bregma and lambda from micro-CT: [Duke](https://pmc.ncbi.nlm.nih.gov/articles/PMC12042906/) and [Perens](https://doi.org/10.1007/s12021-023-09623-9). Averaged, they put stereotaxic coronal planes at about +5° to Allen at the front of the brain and about +3° in the hindbrain.
- **IBL probe tracks.** At bregma −2, IBL probes came out tilted by about 5° in the CCF, with large variation between probes and labs ([figure 2f](https://elifesciences.org/articles/100840)).
- **Franklin & Paxinos sagittal plates.** Similar to the in-skull atlases at the front, then decreasing to about −5° by bregma −7.
- **Horizontal planes.** At the front of the brain these are tilted more than the coronal planes (about 8–13°, against 4–5°). Coronal planes set the AP drift of a probe with depth.

> **What I'd recommend**
> - **Bregma:** the standard estimate (Allen CCF voxel AP 520, DV 44, ML 570.5 at 10 µm).
> - **Scaling:** in-skull MRI scaling (Qiu et al. 2018).
> - **Tilt:** **4.5° measured in the Allen CCF**, the in-skull average over the whole brain. How to enter it depends on whether your tool tilts before or after rescaling:
>   - Pinpoint (tilts before rescaling): 4.5°
>   - Trajectory Explorer (tilts after rescaling): 5.3°
>   - pixelmap (tilts after its DV squish): 5.1°
> - **If your tool supports a tilt that changes along AP,** follow the in-skull average: about 5.4° at the front, easing to 3.2° in the hindbrain.
> - **Best of all:** check against your own histology. Compare planned and reconstructed probe tracks from your experiments, and adjust bregma, scaling and tilt to match. Animals and rigs vary by a few hundred µm.

<img src="./images/atlas_scaling/tilt_summary.png" width="100%">

*How much stereotaxic coronal (left) and horizontal (right) planes are tilted relative to the Allen CCF, along the brain. Black: in-skull average. Brown: the Franklin & Paxinos sagittal plates. Red: IBL probe tracks.*

<img src="./images/atlas_scaling/grid_summary.png" width="100%">

*Each reference's 1 mm stereotaxic grid drawn on the same Allen sagittal slice (0.96 mm lateral). The Paxinos grid's tilt changes from front to back. The in-skull MRI grids are closer to a single tilt, with Duke steeper than Perens.*

## Options and how different they are

| Reference | What it is | Tilt vs Allen (coronal) | Notes |
|---|---|---|---|
| **In-skull average** (recommended) | Mean of the Duke and Perens in-skull MRI atlases | +5.4° (front) → +3.2° (hindbrain); 4.5° on average | The two atlases place lambda differently, which would shift their tilts in opposite directions. Averaging partly offsets this. |
| Duke alone | In-skull MRI, built without reference to Allen | +6.5° → +4° | Bregma and lambda sit about 0.4 mm further forward on the brain than the standard estimates. Rough estimate: 1–3° flatter if levelled on the standard landmarks. |
| Perens alone | In-skull MRI | +4.4° → +2.4° | Lambda sits about 0.6 mm further back on the brain. Processing included a final coarse registration to Allen. |
| IBL probe tracks | 99 real probes at one site (bregma −2) | about +5° (lab means 1° to 8°) | Measured in real surgeries; noisy, one site. |
| Franklin & Paxinos sagittal plates | One fixed, sectioned brain | +5° (front) → −5° (hindbrain) | Tilt changes along its length. |
| Standard 5° tilt (current tools) | Earlier IBL-based estimate | 4.3° in Allen units in the Trajectory Explorer (it tilts after rescaling); 5° in Pinpoint | Close to the in-skull average. |

**How much this matters in practice.** Compared with a full 3D map onto the Duke brain, any sensible single tilt (4.3–5.2° in Allen units) leaves shape errors of about 0.1–0.3 mm. The choice of bregma matters more: different estimates disagree by up to about 0.5 mm in AP. The Paxinos hindbrain bend matters most, at up to about 0.7 mm at depth. These are similar in size to animal-to-animal variability. Checking against your own histology covers all of them.

<img src="./images/atlas_scaling/ibl_fig2f.png" width="45%">

*IBL repeated-site probes: histology angle relative to the planned angle (figure 2f from [IBL et al. 2025](https://elifesciences.org/articles/100840), CC BY 4.0). Each line is one probe, coloured by lab. Negative AP here means the tip ended up further back, which is positive on this page.*

## Notes

- **Units.** Angles on this page are measured in the Allen CCF as published, before any rescaling. Tools that rescale Allen first and then tilt it need a larger number, because the CCF is about 13% taller in DV than a live brain: tan(tool angle) = tan(Allen angle) × AP scale ÷ DV scale.
- **Scaling.** The planning tools rescale Allen with the Toronto MRI values ([Qiu et al. 2018](https://www.nature.com/articles/s41467-018-04921-2)), which were adopted before the Duke and Perens atlases were published. Compared with the in-skull atlases (live brain size ÷ Allen size):

  | | AP | DV | ML |
  |---|---|---|---|
  | Toronto (Qiu 2018) | 1.031 | 0.885 | 0.952 |
  | Duke | 1.078 | 0.890 | 0.991 |
  | Perens | 1.008 | 1.005 | 1.001 |

  Duke and Toronto agree on DV, the largest correction. Duke is larger in AP and ML; its reference brain is its largest specimen (bregma–lambda 4.67 mm, against an average of 4.31 mm). Perens comes out at about 1.0 on every axis, consistent with its final registration to Allen, so it doesn't inform size. Brain size also varies by a few % between animals, which is why the tools rescale each mouse by its bregma–lambda distance.
- **Why coronal and horizontal tilts differ.** Part of it is units: Allen is stretched in DV, so in Allen coordinates near-vertical lines lean less and near-horizontal lines tilt more. The rest is a difference in shape between Allen and the in-skull brains at the front. A single tilt can't match both; for frontal targets the difference is about 0.3–0.5 mm in DV.
- **How the numbers were made.**
  - The in-skull atlases were registered to Allen in 3D, using about 40 shared regions. Duke was also registered with a non-rigid map (ANTs).
  - Five Franklin & Paxinos sagittal plates (lateral 0.48–1.44 mm) were registered to the Allen template with a 2D fit whose tilt changes smoothly along AP.
  - Earlier versions of this page used the Paxinos coronal plates, which show the same trend.
- **Caveats.** Only two in-skull datasets, both averages of adult C57BL/6 mice. Overall tilt is uncertain by about ±2°, depending on how bregma and lambda are placed. The horizontal tilt is less certain than the coronal tilt.
