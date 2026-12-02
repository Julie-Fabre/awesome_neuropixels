# Awesome Neuropixels [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of awesome Neuropixels resources, in no particular order. 

Want to add something to this list? Create a pull request, raise a github issue or send me a message: [julie[dot]mfabre[at]gmail[dot]com](julie.mfabre@gmail.com).

## Contents

<!-- START_TOC -->
* [Community](#community)
* [Neuropixels papers and manuals](#neuropixels-papers-and-manuals)
* [Images and svgs of the probes](#images-and-SVGs-of-probes)
* [Courses, talks and videos](#courses-talks-and-videos)
* [Probe setup, care and sharpening](#probe-setup-care-and-sharpening)
* [Chronic implants](#chronic-implants)
* [Data acquisition](#data-acquisition)
* [General frameworks](#General-frameworks-that-many-incorporate-of-the-steps-below)
* [Data preprocessing](#data-preprocessing)
* [Spike-sorting](#spike-sorting)
* [Quality control](#quality-control)
* [Classifying cell types](#classifying-cell-types)
* [Tracking cells across days](#tracking-cells-over-days)
* [Loading and plotting data](#loading-and-plotting-data)
* [Trajectory planning and histology](#trajectory-planning-and-histology)

<!-- END_TOC -->

## Community
- <img src="./images/slack.svg" width="3%"> Neuropixels slack - now archived and replaced with [Discord server](https://discord.gg/jmnneS85CY)
  
## Neuropixels papers and manuals
- [Neuropixels 1.0](https://www.nature.com/articles/nature24636/), [manual](https://www.neuropixels.org/_files/ugd/832f20_ba7f3e9e639b49809458cf64d76abdcc.pdf)
- [Neuropixels 2.0](https://www.science.org/doi/10.1126/science.abf4588), [manual](https://github.com/Julie-Fabre/awesome-neuropixels/blob/master/Neuropixels%202.0%20User%20Manual%20V1.0.pdf)
- [Neuropixels ultra](https://www.biorxiv.org/content/10.1101/2023.08.23.554527v2)
- [Neuropixels for NHP](https://www.biorxiv.org/content/10.1101/2023.02.01.526664v3)
- [Neuropixels for humans](https://www.nature.com/articles/s41596-023-00871-2)
- [Opto-Neuropixels](https://www.biorxiv.org/content/10.1101/2025.02.04.636286v2)

## Images and SVGs of probes
Images and SVGs of probes can be found in [this folder](https://github.com/Julie-Fabre/awesome_neuropixels/tree/main/Neuropixels_images)

## Courses, talks and videos
- **2025 October - UCL Neuropixels Course 2025**, [<img src="./images/youtube.svg" width="3%"> youtube videos](https://www.youtube.com/playlist?list=PLfhWmWntvjl7ObKO4G1Qi7u4EkBFwTza_)
- 2024 October - [UCL Neuropixels Course 2024](https://www.ucl.ac.uk/neuropixels/training/2024-neuropixels-course), [<img src="./images/youtube.svg" width="3%"> youtube videos](https://youtube.com/playlist?list=PLfhWmWntvjl7SYCcrM5Qy1RFIiIIO6MK-&si=Eol8yHf8PbgLsqc3)
- 2023 October - [UCL Neuropixels Course 2023](https://www.ucl.ac.uk/neuropixels/training/2023-neuropixels-course), [<img src="./images/youtube.svg" width="3%"> youtube videos](https://www.youtube.com/watch?v=epxx_w2mhhg&list=PLfhWmWntvjl4Wi-K9Wx1Wx3WkCqpHnwaQ)
- _2022 October - [UCL Neuropixels Course 2022](https://www.ucl.ac.uk/neuropixels/training/2022-intro-neuropixels-course)_, [<img src="./images/youtube.svg" width="3%"> youtube videos](https://www.youtube.com/watch?v=koukfLPyPSc&list=PLfhWmWntvjl7fpEDt-Ip8phYETFGUQDXc)
- _2021 October - [UCL Neuropixels Course 2021 ](https://www.ucl.ac.uk/neuropixels/training/2021-neuropixels-course)_, [<img src="./images/youtube.svg" width="3%"> youtube videos](https://www.youtube.com/watch?v=KBjwNRp41T4&list=PLfhWmWntvjl64ti_a-MzHlwqwEU0ZlALb)
- _2020 April - [UCL Neuropixels Course 2020](https://www.ucl.ac.uk/neuropixels/training/2020-neuropixels-course)_, [<img src="./images/youtube.svg" width="3%"> youtube videos](https://www.youtube.com/watch?v=5pAI3Rs_GTg&list=PLfhWmWntvjl7kljKozClpjS29DoY8V5pB)
- _2019 April - [UCL Neuropixels Course 2019](http://www.ucl.ac.uk/neuropixels/courses/2019-course)_
- _2018 April - [UCL Neuropixels Course 2018](http://www.ucl.ac.uk/neuropixels/courses/2018-course)_
- _2017 May - [UCL Neuropixels Course 2017](http://www.ucl.ac.uk/neuropixels/courses/2017-course)_

## Probe setup, care and sharpening
- [Sharpening probes](https://github.com/cortex-lab/neuropixels/wiki/Sharpening)
- [Cleaning and caring for probes](https://github.com/cortex-lab/neuropixels/wiki/Probe_care)
- [Slack thread about how to store probes](https://neuropixelsgroup.slack.com/archives/C93JDLKJP/p1699504147935669), and [files for a wall-mounted enclosure](https://github.com/MarinManuel/NeuropixelsEnclosure)
- [Some tips to seperate shanks from each other](https://github.com/Julie-Fabre/awesome_neuropixels/blob/main/Some_tips_to_seperate_shanks_from_each_other.md)

## Chronic implants

Recoverable implants:

| Feature\Implant | Aery-Jones et al | Aydin, van Daal et al (Neuropixels 2 paper) | Bimbard, Coen et al. - "Apollo" implant | Couto & Melin - "indie" implant | Ghestem et al| Horan et al | Juavinett et al | Luo, Bondy et al | van Daal, Aydin & Michon et al (Nat Protocol) | Vöröslakos, Petersen, Vöröslakos et al |
|-------------|------------|-------|---------------------|-------------------|----------|------------------|--------|------------|-------|---------|
| **Organisms** | Mouse | Mouse | Mouse/rat | Mouse | Rat | Mouse/rat | Mouse | Rat / mouse | Mouse/rat | Mouse/rat |
| **Brain areas tested** | HPC, MEC | > 10 brain regions | > 10 brain regions | > 6 brain regions | HPC, thalamus, amygdala | HPC, MEC, V1, Amygdala | Visual cortex, subiculum, midbrain | > 10 brain regions | > 10 brain regions | HPC, V1 in paper, >10 since then |
| **NPX version** | 1.0/2.0 | 2.0 | 1.0/2.0 | 2.0 | 1.0 | 1.0/2.0 | 1.0 | 1.0/2.0 | 1.0 | 1.0 |
| **# of probes/implant** | 1 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 (mouse) or 2 (rat) | 1 |
| **max # of probes implantable** | 2 | 2 (mice), 4 (rats) | 2 | 6 | 1 | 1 | 1 | 8 (rat, 2.0 probes), 4 (rat, 1.0 probes), 2 (mice) |  1 (mouse) or 2 (rat) | 2 (mice), 3 (rats) |
| **Weight per implant** |  |  | 1.4g for dual 2.0 probes | 0.57g |  | 2.6g | 1.5g | rat 1.0 implant: 2.6g, mouse: 0.7 - 1.0 g | 2.1g | 0.47g (machined in aluminum), 0.87g (3D print in steel) |
| **Weight per implant w/ probes + estimated cement** | previous: <4g dual 2.0, new: <3g dual 2.0 |  | 2.5g |  | 13g w/ HS | 3.5g 2.0 w/ HS | 2.0g |   | 3.5g - 6.8g w/ HS |  |
| **Implant stability & yield*** | [Ext. data fig 1e](https://www.biorxiv.org/content/10.1101/2024.07.23.604815v1.full.pdf) | [Fig S2](https://www.science.org/doi/full/10.1126/science.abf4588#supplementary-materials) | [Fig 4](https://elifesciences.org/reviewed-preprints/98522#fig4) | | [Fig 6](https://iopscience.iop.org/article/10.1088/1741-2552/ace218#jneace218f6)| [Fig 3](https://elifesciences.org/reviewed-preprints/98977v1#fig3) | [Fig 4](https://elifesciences.org/articles/47188#fig4) | [Fig 4 + supplements](https://elifesciences.org/articles/59716#fig4) | [Fig 11](https://www.nature.com/articles/s41596-021-00539-9#Fig11)| [Fig 5](https://elifesciences.org/reviewed-preprints/98977v1#fig5) |
| **Additional features** | Custom positions, angles and depths for each probe | Tested in social interactions (Eco-HAB) | | Custom positions, angles and depths for each probe | | Tested for social interactions | Tested in high velocity escape behaviors | Custom positions, angles and depths for each probe | Tested in social interactions (Eco-HAB) | Drivable |
| **Links** | [protocol](https://open-neuroscience.com/post/chronic_recoverable_neuropixels_in_mice/) used in [paper](https://www.biorxiv.org/content/10.1101/2024.07.23.604815v1) | [paper](https://www.science.org/doi/full/10.1126/science.abf4588), [citation](https://zenodo.org/records/4564136), [GitHub page](https://github.com/nerf-common/chronic-neuropixels2) | [paper](https://elifesciences.org/reviewed-preprints/98522), [GitHub page](https://github.com/Coen-Lab/chronic-neuropixels) | [GitHub page](https://github.com/spkware/chronic_holder) | [paper](https://iopscience.iop.org/article/10.1088/1741-2552/ace218), [GitHub page](https://github.com/INS-PhysioNet/npx-ghestem) | [paper](https://elifesciences.org/reviewed-preprints/98977v1), [protocol](https://www.protocols.io/view/protocol-for-repix-reliable-reusable-versatile-chr-4r3l2qm2ql1y/v1),| [paper](https://elifesciences.org/articles/47188), [GitHub page](https://github.com/churchlandlab/ChronicNeuropixels) | [paper](https://elifesciences.org/articles/59716), [GitHub page](https://github.com/Brody-Lab/chronic_neuropixels), [mouse versions](https://github.com/Brody-Lab/mouse_npx_holders) | [paper](https://www.nature.com/articles/s41596-021-00539-9), [GitHub page](https://github.com/nerf-common/chronic-neuropixels-protocol) | [paper](https://elifesciences.org/articles/65859), [Github link](https://buzsakilab.github.io/3d_print_designs/microdrives/microdrives/), [modified version for 2.0 probes](https://github.com/3Dneuro/R2np)|

*note that stability and implant yield will depend on the brain regions targeted and curation method.
  
Non recoverable implants:
- See [Steinmetz et al., 2019](https://www.science.org/doi/10.1126/science.abf4588)

## Data acquisition
- [SpikeGLX](https://billkarsh.github.io/SpikeGLX/)
- [Open Ephys GUI](https://open-ephys.org/gui)
- [Synchronizing data streams](https://open-ephys.github.io/gui-docs/Tutorials/Data-Synchronization.html), optional Arduino code for applying external sync pulses [here](https://github.com/cortex-lab/neuropixels/wiki/Synchronization).
- **Generating IMROs**:
   - [via webinterface](https://neuropixels-channelmap-generator.pni.princeton.edu/app)
   - via SpikeGLX [video 1](https://vimeo.com/781678605), [video 2](https://vimeo.com/783581937)
- [Some tips to reduce noise](https://github.com/Julie-Fabre/awesome-neuropixels/blob/main/Some_tips_to_reduce_noise.md)

## General frameworks that incorporate many of the steps below
- <img src="./images/python.svg" width="3%"> [SpikeInterface](https://github.com/SpikeInterface)
- <img src="./images/python.svg" width="3%"> [Allen Institute pipeline](https://github.com/AllenInstitute/ecephys_spike_sorting), [fork specifically tailored to spikeGLX data](https://github.com/jenniferColonell/ecephys_spike_sorting)
- <img src="./images/python.svg" width="3%"> + <img src="./images/matlab.svg" width="3%"> [Guido Meijer's PowerPixels pipeline](https://github.com/NeuroNetMem/PowerPixelsPipeline)

## Data preprocessing
- SpikeGLX:
  - <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [Functions to read outputs](https://github.com/jenniferColonell/SpikeGLX_Datafile_Tools)
  - <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [Getting a channel map for spike-sorting based on your IMRO](https://github.com/jenniferColonell/SGLXMetaToCoords)
- Open Ephys: <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [matlab](https://github.com/open-ephys/open-ephys-matlab-tools), [python](https://github.com/open-ephys/open-ephys-python-tools)
- Applying a phase shift to Neuropixels channels (to correct asynchronous sampling across ADCs):
  - details [here](https://billkarsh.github.io/SpikeGLX/help/catgt_tshift/catgt_tshift/)
  - <img src="./images/binary-file.svg" width="3%"> [code](https://github.com/billkarsh/CatGT)
- Common-average-referencing (gets rid of noise):
  - <img src="./images/binary-file.svg" width="3%"> [CatGT](https://github.com/billkarsh/CatGT)
  - <img src="./images/python.svg" width="3%"> [CAR](https://github.com/cortex-lab/spikes/blob/master/preprocessing/applyCARtoDat.m)
- Data compression/decompression:
  - <img src="./images/python.svg" width="3%"> [compression/decompression](https://github.com/int-brain-lab/mtscomp)
  - <img src="./images/matlab.svg" width="3%"> [decompression](https://github.com/Julie-Fabre/bombcell/blob/master/decompressData/bc_extractCbinData.m)
- Correcting motion artefacts:
  - DREDge: [paper](https://www.nature.com/articles/s41592-025-02614-5)

## Spike-sorting
- <img src="./images/python.svg" width="3%"> [Kilosort 4](https://github.com/MouseLand/Kilosort), [paper](https://www.nature.com/articles/s41592-024-02232-7)
- <img src="./images/matlab.svg" width="3%"> [Kilosort 1/2/2.5/3 (archived)](https://github.com/MouseLand/Kilosort/releases), [Kilosort 1 paper](https://www.biorxiv.org/content/10.1101/061481v1)
- <img src="./images/python.svg" width="3%"> [Python port of Kilosort 2.5](https://github.com/int-brain-lab/pykilosort) , [white paper](https://figshare.com/articles/online_resource/Spike_sorting_pipeline_for_the_International_Brain_Laboratory/19705522/3)
- Potential errors (spikes missing in chunks) with Kilosort versions before 09 April 2024, [github thread](https://github.com/MouseLand/Kilosort/issues/594).
- <img src="./images/python.svg" width="3%"> [SpikeAgent](https://github.com/SpikeAgent/SpikeAgent) (Spike sorting AI agent), [paper](https://doi.org/10.1101/2025.02.11.637754)

## Quality control
- <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [Bombcell: automated quality control and metrics](https://github.com/Julie-Fabre/bombcell), [wiki](https://github.com/Julie-Fabre/bombcell/wiki), [talk](https://www.youtube.com/watch?v=8Gauba3KzvM&list=PLfhWmWntvjl7kljKozClpjS29DoY8V5pB&index=12) at the annual Neuropixels course about quality control.
- <img src="./images/terminal.svg" width="5%"> Manual curation GUI: [Phy](https://github.com/cortex-lab/phy), [docs](https://phy.readthedocs.io/en/latest/). Example workflow [here](https://github.com/Julie-Fabre/bombcell/blob/main/docs/manualCurationPhyWorkflow.md), Video demo [here](https://www.youtube.com/watch?v=czdwIr-v5Yc&list=PLfhWmWntvjl64ti_a-MzHlwqwEU0ZlALb&index=11&ab_channel=MatteoCarandini).
- <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [IBL quality metrics](https://github.com/SteinmetzLab/qualityMetrics)
- [SpikeAgent](https://github.com/LiuLab-Bioelectronics-Harvard/SpikeAgent) (Spike sorting AI agent), [paper](https://doi.org/10.1101/2025.02.11.637754)
- Merging neurons:
  - <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [UnitMatch](https://github.com/EnnyvanBeest/UnitMatch), paper [here](https://www.nature.com/articles/s41592-024-02440-1)
  - <img src="./images/python.svg" width="3%"> [SLAy](https://github.com/saikoukunt/SLAy), paper [here](https://www.biorxiv.org/content/10.1101/2025.06.20.660590v1)
 

## Classifying cell types
- <img src="./images/python.svg" width="3%"> [Cerebellar cell types](https://doi.org/10.1016/j.cell.2025.01.041), [website](https://www.c4-database.com/)
- [NEMO](https://www.biorxiv.org/content/10.1101/2024.11.05.622159v2)
- [PhysMAP](https://www.biorxiv.org/content/10.1101/2025.07.24.666654v1.abstract)
- <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> Striatal cell types: [Bombcell](https://github.com/Julie-Fabre/bombcell), [wiki](https://github.com/Julie-Fabre/bombcell/wiki)
 - <img src="./images/python.svg" width="3%"> [BCIAgent](https://github.com/LiuLab-Bioelectronics-Harvard/BCI-Agent), [paper](https://www.biorxiv.org/10.1101/2025.09.11.675660v1)
   
## Tracking cells over days
- <img src="./images/matlab.svg" width="3%"> / <img src="./images/python.svg" width="3%"> [UnitMatch](https://github.com/EnnyvanBeest/UnitMatch), paper [here](https://www.nature.com/articles/s41592-024-02440-1)
- <img src="./images/matlab.svg" width="3%"> [Neuron_Tracking](https://github.com/AugustineY07/Neuron_Tracking), paper [here](https://www.biorxiv.org/content/10.1101/2023.08.03.551724v2.full.pdf)
- <img src="./images/python.svg" width="3%"> [AutoSort](https://github.com/LiuLab-Bioelectronics-Harvard/AutoSort), [paper](https://doi.org/10.1101/2024.10.14.618046)
  
## Loading and plotting data
- <img src="./images/python.svg" width="3%"> [NeuroPyxels](https://github.com/m-beau/NeuroPyxels)
- <img src="./images/matlab.svg" width="3%"> [Spikes](https://github.com/cortex-lab/spikes)
- <img src="./images/matlab.svg" width="3%"> [neuropixel-utils](https://github.com/djoshea/neuropixel-utils/)

## Trajectory planning
- 3D trajectory planning tools (
⚠️ Note that the 3D tools below use a scaled and tilted version of the Allen CCF, which isn't a stereotaxic atlas. More information and recommended values [here](https://github.com/Julie-Fabre/awesome_neuropixels/blob/main/AtlasScaling.md) ⚠️ )
  - <img src="./images/matlab.svg" width="3%"> [Neuropixels Trajectory Explorer](https://github.com/petersaj/neuropixels_trajectory_explorer)
  - <img src="./images/web.svg" width="3%"> [Pinpoint](https://github.com/VirtualBrainLab/Pinpoint)
  - <img src="./images/python.svg" width="3%"> [HERBS](https://github.com/Whitlock-Group/HERBS)

- <img src="./images/map.svg" width="3%"> atlases:
  - [Allen Brain Atlases - includes adult mouse, developing mouse, mouse spinal cord, adult human, and developing human](https://atlas.brain-map.org/)
  - [Allen CCFv3 in stereotaxic coordinates (bregma origin, in-skull MRI scaling and tilt)](https://github.com/Julie-Fabre/allen-ccf-stereotaxic/tree/main/atlas) - [details](https://github.com/Julie-Fabre/allen-ccf-stereotaxic)
  - Mouse (adult) Franklin & Paxinos [link: atlas+planning tool](https://labs.gaidi.ca/mouse-brain-atlas/) [link 2 : pdf alone](https://www.researchgate.net/profile/Eva_Troyano_Rodriguez/post/Could_someone_provide_me_with_the_mouse_brain_atlas_by_Paxinos_and_Franklin_please/attachment/59d62d7e79197b807798bc53/AS:350559606460416@1460591331585/download/The+mouse+brain+in+stereotaxic+coordinates.pdf)
  - [Mouse (adult) Allen + Franklin&Paxinos unified Atlas - Chon et al.](https://www.nature.com/articles/s41467-019-13057-w)
  - [Sprague Dawley rat (adult) Waxholm](https://www.nitrc.org/projects/whs-sd-atlas)
  - [Rat Paxinos & Watson](https://labs.gaidi.ca/rat-brain-atlas/)



## Histology
- <img src="./images/matlab.svg" width="3%"> For classical slice-by-slice histology (2D) [AP histology](https://github.com/petersaj/AP_histology)
- <img src="./images/python.svg" width="3%"> For 3D histology (cleared whole brains, brainsaw-ed brains) [Brainglobe](https://brainglobe.info/index.html)
- <img src="./images/python.svg" width="3%"> For 3D histology (cleared whole brains, brainsaw-ed brains)   and/or classical slice-by-slice histology (2D)  [DeepSlice](https://github.com/PolarBean/DeepSlice)
- <img src="./images/python.svg" width="3%"> [HERBS](https://github.com/Whitlock-Group/HERBS)













