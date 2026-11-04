---
layout: default
title: Research
permalink: /research.html
---
# Research

I develop computational methods to connect brain structure with function. My work combines topological modeling, diffusion MRI, electrophysiology, and biomedical image analysis, with the goal of understanding neurological disease and informing neurosurgical targeting.

## Structural and electrophysiological connectivity

<div class="research-row">
<div markdown="1">

At Stanford, I study whether diffusion MRI tractography can predict electrophysiological connectivity measured with intracranial recordings. My research integrates structural pathways with stereo-EEG data to examine the latency, propagation, and spectral signatures of evoked potentials in the human brain.

As a 2026 Wu Tsai Interdisciplinary Postdoctoral Scholar, I am developing an integrated structural and functional connectivity atlas with Jennifer A. McNab and Josef Parvizi. Using epilepsy as a model system, the project links diffusion MRI with electrical recordings to investigate how structural connections constrain neural signaling and could inform more precise neurosurgical targeting. [Project announcement](https://neuroscience.stanford.edu/news/announcing-2026-neurosciences-postdoctoral-scholars).

**Related manuscript:** *Diffusion MRI Tractography Predicts Electrophysiological Connectivity and Explains Spectral Signatures of Evoked Potentials in the Human Brain* (2026). Revision submitted to *Neuron*. [Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7467302).

**Related invention:** *Prediction of Electrophysiological Connectivity in the Human Brain Based on Non-invasive Diffusion MRI Tractography*. Patent application filed May 7, 2026, with Jennifer A. McNab, Josef Parvizi, Vivek P. Buch, and Karl Deisseroth. [Stanford technology overview](https://techfinder.stanford.edu/technology/non-invasive-brain-connectivity-mapping-guide-precision-neurosurgery).

</div>

<figure class="connectivity-figure">
<img src="{{ '/assets/images/structural-electrophysiological-connectivity.jpg' | relative_url }}" alt="Diagram comparing a direct pathway with an early evoked response and an indirect pathway through the thalamus with a later, oscillatory response" loading="lazy">
<figcaption>Structural pathways and electrophysiological responses.</figcaption>
</figure>
</div>

## Topological connectomics

<div class="research-row">
<div markdown="1">

My PhD thesis, *Reeb graphs for topological connectomics*, investigated graph-based descriptions of white matter pathways. Rather than representing a fiber bundle only as a collection of streamlines, this work captures its branching and merging structure using Reeb graphs. These representations support comparisons of pathway organization and tractography evaluation.

- **ReeBundle:** Topological modeling of white matter pathways. *IEEE Transactions on Medical Imaging*, 2023. [Paper](https://ieeexplore.ieee.org/abstract/document/10223239/).
- **ReTrace:** Evaluation of white matter tractography using Reeb graphs. CDMRI at MICCAI, 2023; highest-ranked paper in the workshop. [Paper](https://link.springer.com/chapter/10.1007/978-3-031-47292-3_16).
- **A computational geometry approach for modeling neuronal fiber pathways.** MICCAI, 2021. [Paper](https://link.springer.com/chapter/10.1007/978-3-030-87237-3_17).

</div>

<figure>
<img src="{{ '/assets/images/Reeboverview.png' | relative_url }}" alt="Overview of Reeb graph representations of white matter fiber pathways" loading="lazy">
<figcaption>Topological representations of white matter pathways from my doctoral research.</figcaption>
</figure>
</div>

## Quantitative imaging of normal pressure hydrocephalus

<div class="research-row">
<div markdown="1">

I developed AI-based methods to analyze pre- and post-shunt CT scans in idiopathic normal pressure hydrocephalus (iNPH). The work uses automated image analysis to quantify brain ventricular volume and study changes after treatment, complementing visual assessment of longitudinal scans.

**Related publication:** *Artificial Intelligence for Automatic Analysis of Shunt Treatment in Presurgery and Postsurgery Computed Tomography Brain Scans of Patients With Idiopathic Normal Pressure Hydrocephalus*. *Neurosurgery*, 2024. [Paper](https://journals.lww.com/neurosurgery/fulltext/9900/artificial_intelligence_for_automatic_analysis_of.1193.aspx).

</div>

<figure>
<img src="{{ '/assets/images/NPH_Overview.svg' | relative_url }}" alt="Workflow for AI-based analysis of CT scans before and after shunt treatment for normal pressure hydrocephalus" loading="lazy">
<figcaption>Longitudinal CT image analysis for assessing changes associated with shunt treatment.</figcaption>
</figure>
</div>

## Biomedical image segmentation and tracking

### Brain tumor segmentation

<div class="research-row">
<div markdown="1">

My earlier work explored patch-based convolutional neural networks, spatial information, and ensemble methods for segmenting tumors in MRI.

**Related publication:** *Improving patch-based Convolutional Neural Networks for MRI brain tumor segmentation by leveraging location information*. *Frontiers in Neuroscience*, 2020. [Paper](https://www.frontiersin.org/articles/10.3389/fnins.2019.01449/full).

</div>

<figure>
<img src="{{ '/assets/images/pipeline.jpg' | relative_url }}" alt="Pipeline for MRI brain tumor segmentation" loading="lazy">
<figcaption>Image analysis pipeline from my work on MRI brain tumor segmentation.</figcaption>
</figure>
</div>

### Cells and synapses

<div class="research-row">
<div markdown="1">

I have worked on semi-supervised segmentation and graph-based tracking of 3D nuclei in time-lapse microscopy, including boundary refinement and linking nuclei across frames. Related work extends to sub-cellular feature extraction and automated synapse analysis in electron microscopy.

- *Segmentation, tracking, and sub-cellular feature extraction in 3D time-lapse images*. *Scientific Reports*, 2023. [Paper](https://www.nature.com/articles/s41598-023-29149-z).
- *Automatic Detection and Neurotransmitter Prediction of Synapses in Electron Microscopy*. *Biological Imaging*, 2022. [Paper](https://doi.org/10.1017/S2633903X2200006X).
- *Semi supervised segmentation and graph-based tracking of 3D nuclei in time-lapse microscopy*. ISBI, 2021. [Paper](https://ieeexplore.ieee.org/abstract/document/9433831/).

</div>

<figure>
<img src="{{ '/assets/images/nuclei.png' | relative_url }}" alt="Microscopy images illustrating cell nuclei segmentation" loading="lazy">
<figcaption>Nuclei segmentation in microscopy imagery.</figcaption>
</figure>
</div>

## Topological modeling beyond neuroscience

I also study how topological methods can describe spatial trajectories. **ReeSPOT**, joint work with Bowen Zhang and collaborators, uses Reeb graph models to capture semantic patterns of normalcy in human trajectories. The work appeared at ICPR 2024, with equal contributions from Bowen Zhang and me. [Paper](https://link.springer.com/chapter/10.1007/978-3-031-78183-4_16).

[Complete publication list]({{ '/publications.html' | relative_url }}) · [Curriculum vitae]({{ '/CV.pdf' | relative_url }})
