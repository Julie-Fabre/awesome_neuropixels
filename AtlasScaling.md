# The Allen CCF is not a stereotaxic atlas

Most 3D probe-planning tools (Neuropixels Trajectory Explorer, Pinpoint, HERBS) work in the Allen CCF. But the CCF isn't in stereotaxic space. It has no bregma or lambda, and it isn't the size of a representive live brain (it's scaled in DV by about 15%- see image below). 
![alt text](image.png)
It also isn't levelled on bregma and lambda, so its coronal planes are tilted compared with stereotaxic ones. To turn a CCF target into coordinates you can use in surgery, you need a transform, and the probe planign tools have to estimate one.

In these tools, DV scaling comes from in-skull MRI ([Qiu et al. 2018](https://www.nature.com/articles/s41467-018-04921-2)). The tilt was originally a single 5° rotation, based on IBL probe tracks ([IBL et al. 2025, figure 2f](https://elifesciences.org/articles/100840)). This page looks more closely at the tilt: how big it is, whether it changes along the brain, and what to use as the reference.

## Short version

The best reference for a live mouse is a brain imaged still inside the skull. Two independent MRI atlases do this, each levelled on bregma and lambda taken from micro-CT, and they broadly agree. We recommend the Duke atlas, because its template was built without reference to Allen and its lambda sits where Paxinos puts it. Compared with Allen, Duke's stereotaxic coronal planes tilt by about 6° through the forebrain and midbrain, easing to about 3° in the hindbrain. Perens comes out 1.5–2° flatter.

Real probe tracks agree. In the IBL's reproducibility study, 99 probes aimed at the same site (bregma −2 mm) ended up tilted by about 5° in the CCF compared with their planned angle ([figure 2f](https://elifesciences.org/articles/100840)). It's a noisy measurement, though: individual probes range from about −8° to +19°, and the average for each lab ranges from about 1° to 8°. 

<img src="./images/atlas_scaling/ibl_fig2f.png" width="45%">

*IBL repeated-site probes, histology angle relative to the planned angle (figure 2f from [IBL et al. 2025](https://elifesciences.org/articles/100840)). Each line is one probe, coloured by lab; crosses are lab means, and the black cross is the overall mean. Negative AP here means the tip ended up further back, which is positive in the plots on this page.*

Franklin & Paxinos is often used as the stereotaxic reference, but it's one fixed brain cut into sections. It matches the in-skull brains at the front, but behind bregma its plates gradually tilt the other way, reaching about −6° in the hindbrain. That is 7–9° away from the in-skull brains, or roughly 0.7 mm AP at 5 mm depth. So matching Allen to Paxinos isn't the same as making it stereotaxic.

> **What we recommend**
> - **Tilt:** follow the Duke curve: about 6° through the forebrain and midbrain, easing to about 3° in the hindbrain.
> - **If your tool only takes one number:** 5.2°, measured in the Allen CCF. If your tool applies the tilt after a 0.885 DV squish (Trajectory Explorer, Pinpoint and pixelmap do), that's about 5.8°.
> - **Best of all:** measure your own offset. Compare planned and histology-reconstructed probe tracks from your own experiments, and adjust bregma, scaling and tilt to match.


<img src="./images/atlas_scaling/tilt_profile.png" width="100%">

*Tilt of each atlas's coronal planes relative to Allen, along the brain. Positive means the bottom of the plane sits further back in Allen. Curves are smoothed over 0.75 mm. Duke is left out in front of bregma +3.5, where its olfactory bulb doesn't fit. The dashed line is the single-value recommendation. The red diamond is the IBL probe-track average; its bar spans the range of lab averages.*

A note on units: the angles on this page are measured in the Allen CCF as published, before any resizing. Tools that resize Allen first and then pitch it quote the angle after resizing, which comes out about 10–15% larger because the CCF is squashed in DV. So 5.2° in Allen is about 5.8° after a 0.885 DV squish, and the common 5° pitch applied after resizing is about 4.3° in Allen.

## How this was measured

Each atlas was registered to Allen using about 44 shared regions: the brain outline, major nuclei, fibre tracts and ventricles. The fit is local, every 0.4 mm along the brain, so the tilt can change from front to back.

- **[Franklin & Paxinos, 3rd ed.](https://www.elsevier.com/books/paxinos-and-franklins-the-mouse-brain-in-stereotaxic-coordinates/franklin/978-0-12-374244-5).** One fixed, sectioned brain, fitted plate by plate using the plate matches from [Chon et al. 2019](https://www.nature.com/articles/s41467-019-13057-w).
- **[Perens et al. 2023](https://doi.org/10.1007/s12021-023-09623-9).** Average in-skull MRI with a micro-CT skull frame.
- **[Duke DMBA (Mansour et al. 2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12042906/).** Average in-skull MRI built without reference to Allen, also with a micro-CT skull frame. The authors themselves report that Allen is tilted by about 4°.
- **[Dorr / MICe](https://www.mouseimaging.ca/technologies/mouse_atlas/).** Tried, but its fit was too rough to use.
- **[IBL probe tracks](https://elifesciences.org/articles/100840).** Not an atlas, but the angle between each probe's planned trajectory and its histology track in the CCF (their figure 2f; a negative AP angle there means the tip ended up further back, i.e. positive here). It only covers one site, so it's a single point on the plot.

The plot below draws each atlas's coronal planes on the Allen brain. Planes from the same atlas share a colour; the numbers above are bregma, and the numbers below are the tilt.

<img src="./images/atlas_scaling/tilt_sagittal_overlay.png" width="100%">

To check the fits, here are the other atlases' region outlines (colour) on top of Allen's (white). 

<img src="./images/atlas_scaling/fit_outlines_sag.png" width="100%">

## Caveats

- There are only two in-skull datasets, both averages of adult C57BL/6 mice, and individual animals vary by a few degrees.
- Perens and Duke differ by about 1.5–2° through the middle of the brain. We recommend Duke: Perens was partly registered to Allen in its final processing step, which can pull it towards Allen, and its lambda lands about 0.7 mm further back on the brain than Duke's or Paxinos'. Either way, the difference is about 0.1 mm at the bottom of the brain.
- Both MRI atlases are levelled on bregma and lambda by construction (Duke also uses the anterior commissure, but only to set the left–right rotation).


