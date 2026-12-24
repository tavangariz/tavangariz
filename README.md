<img src="https://capsule-render.vercel.app/api?type=waving&amp;height=190&amp;color=0:0B1D3A,100:2F81F7&amp;text=Zahed%20Tavangari&amp;fontSize=46&amp;fontColor=FFFFFF&amp;fontAlignY=34&amp;desc=Bioengineering%20%C2%B7%20Space%20Biomedicine%20%C2%B7%20Nanomedicine%20%C2%B7%20Computational%20Modelling&amp;descAlignY=53&amp;descSize=15&amp;animation=fadeIn" alt="Zahed Tavangari" width="100%" />

<p align="center">
  <a href="https://github.com/tavangariz">
    <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=500&amp;size=21&amp;duration=3600&amp;pause=900&amp;color=2F81F7&amp;center=true&amp;vCenter=true&amp;width=760&amp;height=48&amp;lines=Bioengineer+and+Medical+Physicist;PhD+Candidate%2C+University+of+Bari;Space+Biomedicine+%26+Retinal+Physiology;Nanomedicine+%26+Nanoparticle-Mediated+Therapy;Finite-Element+Modelling+%26+ML+Surrogates;Biomaterials%2C+Bioprinting+%26+Biomedical+Imaging;Reproducible+Scientific+Computing" alt="Research identity" />
  </a>
</p>

<p align="center">
  <a href="https://orcid.org/0000-0002-7361-9109"><img src="https://img.shields.io/badge/ORCID-0000--0002--7361--9109-A6CE39?style=for-the-badge&amp;logo=orcid&amp;logoColor=white" alt="ORCID"></a>
  <a href="https://scholar.google.com/citations?user=_u01Z-0AAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&amp;logo=googlescholar&amp;logoColor=white" alt="Google Scholar"></a>
  <a href="https://www.linkedin.com/in/zahed-tavangari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:z.tavangari@phd.uniba.it"><img src="https://img.shields.io/badge/Email-0B1D3A?style=for-the-badge&amp;logo=maildotru&amp;logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <sub><b>Department of Biosciences, Biotechnology and Environment (DBBA)</b> &nbsp;·&nbsp; University of Bari Aldo Moro, Italy</sub>
</p>

---

Bioengineer and medical physicist. I studied physics (B.Sc.) and medical physics (M.Sc.) and worked as a medical physicist in hospital radiotherapy. Now I do bioengineering research on how physical stimuli (radiation, heat, flow stress, ultrasound, gravitational unloading) damage living tissue and how to protect it, combining cell experiments with physical models.

My PhD at the University of Bari Aldo Moro is part of an Italian Space Agency project on the eye in spaceflight. Its main study asks whether melanin-like polydopamine particles protect retinal cells under radiation and gravitational unloading.

In parallel with the thesis I built a finite-element and machine-learning screen of bioprinting settings against cell damage, modelled ultrasound exposure of the eye during elastography, and reanalyse NASA single-cell data of the mouse eye after spaceflight.

In Tehran I planned radiotherapy treatments and ran quality control of the linear accelerators at The Cancer Institute, and contributed to in vivo dosimetry of intraoperative radiotherapy in 100 patients. For my M.Sc. I modelled nanoparticle photothermal therapy of tumours, which became my first-author paper.

## Research Focus

| Area | What I work on |
|---|---|
| **Space biomedicine** | Protection of retinal cells under radiation and gravitational unloading |
| **Computational biomechanics** | Finite-element modelling of non-Newtonian flow and cell-scale mechanical dose |
| **Nanomedicine and nanotheranostics** | Magneto-plasmonic and polymeric nanoparticles as therapeutic and imaging agents; predicting the dose they deliver |
| **Biomaterials and bioprinting** | Process windows for extrusion bioprinting; micropatterned scaffolds for retinal cell culture |
| **Machine learning for physical models** | Gaussian-process surrogates over expensive solver grids; deep-learning segmentation of assay images |
| **Biomedical imaging and image analysis** | Quantitative, batch-scale readouts from fluorescence and brightfield assays; MR relaxometry |
| **Radiation and photon transport** | Monte Carlo optical and particle transport; nanoparticle-mediated thermal and radiation therapy |

## Research Methods

The code and data of my bioprinting study are public in
[l8-myoblast-bioprinting-fem](https://github.com/tavangariz/l8-myoblast-bioprinting-fem). The rest of my
doctoral work is described here by method. I am glad to discuss any of it.

### Physics-based modelling of the stresses cells actually experience

<p>
  <img src="https://img.shields.io/badge/FEniCSx%20/%20DOLFINx-0B1D3A?style=flat-square" alt="FEniCSx / DOLFINx">
  <img src="https://img.shields.io/badge/Monte%20Carlo%20transport-2F81F7?style=flat-square" alt="Monte Carlo transport">
  <img src="https://img.shields.io/badge/Reaction%E2%80%93diffusion-475569?style=flat-square" alt="Reaction-diffusion">
</p>

The quantities that decide whether a cell survives a process are usually the ones nobody can
measure while the process is running: the shear accumulated in a confined flow, the fraction of
incident light absorbed a few micrometres into a sample, the concentration of a reactive species at
the moment a probe reports it. I build continuum and transport models of those quantities, from
non-Newtonian finite-element flow through printing geometries to Monte Carlo photon transport
through layered culture systems and the reaction-diffusion chemistry that follows. Each model is
written to be checked against an independent measurement, and the comparison is reported whether or
not it agrees.

### Nanoparticle-mediated therapy, from characterisation to predicted dose

<p>
  <img src="https://img.shields.io/badge/Magneto%E2%80%91plasmonic%20nanoparticles-0B1D3A?style=flat-square" alt="Magneto%E2%80%91plasmonic nanoparticles">
  <img src="https://img.shields.io/badge/Photothermal%20modelling-2F81F7?style=flat-square" alt="Photothermal modelling">
  <img src="https://img.shields.io/badge/MR%20relaxometry-475569?style=flat-square" alt="MR relaxometry">
</p>

A nanoparticle becomes a therapeutic only when the dose it delivers can be predicted somewhere
other than a cuvette. My published work in this area runs from the physico-chemical and MR
relaxometry characterisation of coated magneto-plasmonic particles, through three-dimensional
modelling of the heat they deposit in vivo under MRI guidance, to how nanoparticle-mediated
hyperthermia combines with chemo- and radiotherapy. The same requirement carries into the work I
do now: a particle proposed as a countermeasure has to be modelled as an optical and chemical
object in its own right, not only assayed as a treatment.

### Surrogate models over expensive simulations

<p>
  <img src="https://img.shields.io/badge/Gaussian%20processes-0B1D3A?style=flat-square" alt="Gaussian processes">
  <img src="https://img.shields.io/badge/Cross%E2%80%91validation-2F81F7?style=flat-square" alt="Cross-validation">
  <img src="https://img.shields.io/badge/Pareto%20optimisation-475569?style=flat-square" alt="Pareto optimisation">
</p>

A solver accurate enough to trust is usually too slow to explore, which leaves the design question
unanswered even after the physics is solved. I fit Gaussian-process surrogates to structured solver
grids, validate them by cross-validation rather than by eye, and use them to map the trade-off
surface an experimentalist actually faces: how much of one objective a given level of another
costs. The result is a predicted operating window instead of a parameter search at the bench.

### Quantitative image analysis for experimental readouts

<p>
  <img src="https://img.shields.io/badge/Cellpose-0B1D3A?style=flat-square" alt="Cellpose">
  <img src="https://img.shields.io/badge/OpenCV-2F81F7?style=flat-square" alt="OpenCV">
  <img src="https://img.shields.io/badge/HPC%20batch-475569?style=flat-square" alt="HPC batch">
</p>

Assay images scored by hand are slow and move with the observer, which caps how many conditions a
study can carry. I build pipelines that use a deep-learning model for the step it is good at,
object detection, and classical measurement for the step that has to stay interpretable, then run
them as batch command-line tools on HPC so the readout scales to whole experiments and returns
per-object tables alongside figures for inspection.

## Technical Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,bash,linux,docker,git,github,anaconda,sklearn,opencv" alt="Python, C++, Bash, Linux, Docker, Git, GitHub, Anaconda, scikit-learn, OpenCV" />
</p>

| Layer | Tools |
|---|---|
| **Scientific computing** | Python, NumPy, SciPy, pandas, Matplotlib, Jupyter |
| **Numerical modelling** | FEniCSx / DOLFINx (finite elements), Gmsh (meshing), MPI via mpi4py, Monte Carlo photon transport (MCML), Geant4 / Geant4-DNA |
| **Machine learning** | scikit-learn (Gaussian-process regression, cross-validation), Cellpose |
| **Imaging and image analysis** | OpenCV, fluorescence and brightfield assay pipelines |
| **Reproducibility and infrastructure** | Docker, Git, conda/mamba, Make, HPC batch scheduling (HTCondor, ReCaS) |

## Research Workflow

These are the practices my project repositories are built around.

- **One canonical dataset per study.** Every reported number and every figure is read from a single
  versioned table, so a manuscript, a talk, and a notebook cannot quietly diverge onto different
  fits of the same data.
- **Builders that refuse to write.** The script that produces that table re-derives its reference
  rows, checks mesh convergence and analytical closure, and exits without writing if any gate fails.
- **A fresh clone reproduces the figures.** Paths are repository-relative and the environment is
  pinned in a container, so the figures rebuild from committed results without re-running the solver.
- **Validation against published measurements, with disagreements left visible.** Where my results
  match an independent dataset I say by how much; where they do not, the discrepancy is recorded as
  open rather than narrated away.
- **One directory per run.** Solver output is written to dated, self-contained run directories, never
  to a shared "latest" folder that overwrites its own history.

## Publications

Author lists as published or accepted; my name in bold.

1. **Tavangari, Z.**, Maghami, A., Papangelo, A., Genchi, G. G. *Computational screening of nozzle diameter and applied pressure for extrusion bioprinting of L8 skeletal myoblasts in alginate hydrogel.*
   Biomedical Materials Science, accepted for publication, 2026.
   [Preprint (earlier version)](https://doi.org/10.64898/2026.10.19.760174) ·
   [Code and data](https://doi.org/10.5281/zenodo.23469526)

2. **Tavangari, Z.**, Asadi, M., Irajirad, R., Sarikhani, A., Alamzadeh, Z., Ghaznavi, H., Khoei, S.
   *3D modeling of in vivo MRI-guided nano-photothermal therapy mediated by magneto-plasmonic
   nanohybrids.* BioMedical Engineering OnLine, 2023.
   [10.1186/s12938-023-01131-w](https://doi.org/10.1186/s12938-023-01131-w)

3. Shirvalilou, S., **Tavangari, Z.**, Parsaei, M. H., Sargazi, S., Sheervalilou, R., Shirvaliloo, M.,
   Ghaznavi, H., Khoei, S. *The future opportunities and remaining challenges in the application of
   nanoparticle-mediated hyperthermia combined with chemo-radiotherapy in cancer.*
   WIREs Nanomedicine and Nanobiotechnology, 2023.
   [10.1002/wnan.1922](https://doi.org/10.1002/wnan.1922)

4. Adel, M., Keyhanvar, P., Zahmatkeshan, M., **Tavangari, Z.**, Keyhanvar, N. *A comparative
   simulation study of piezoelectric properties in zigzag and armchair boron nitride nanotubes: by
   discovering a pioneering protocol.*
   Journal of Mathematical Chemistry, 2024.
   [10.1007/s10910-024-01635-3](https://doi.org/10.1007/s10910-024-01635-3)

5. Alipanah-poor, K., Sheervalilou, R., Irajirad, R., Sarikhani, A., **Tavangari, Z.**, Alamzadeh, Z.,
   Ghaznavi, H., Khoei, S. *Physico-chemical and MR relaxometry study of bovine serum albumin-coated
   magneto-plasmonic nanoparticles designed for potential use in cancer nanotheranostics.*
   Magnetic Resonance Imaging, 2023.
   [10.1016/j.mri.2023.06.013](https://doi.org/10.1016/j.mri.2023.06.013)

6. Adel, M., Keyhanvar, P., Zare, I., **Tavangari, Z.**, Akbarzadeh, A., Zahmatkeshan, M.
   *Nanodiamonds for tissue engineering and regeneration.* Journal of Drug Delivery Science and
   Technology, 2023.
   [10.1016/j.jddst.2023.105130](https://doi.org/10.1016/j.jddst.2023.105130)

Complete list: [ORCID](https://orcid.org/0000-0002-7361-9109) · [Google Scholar](https://scholar.google.com/citations?user=_u01Z-0AAAAJ)

## Conference Contributions

| Contribution | Venue | Type |
|---|---|---|
| Preserving Myoblast Viability in Extrusion Bioprinting: FEM-Driven ML Surrogate | ESB35, Antwerp, September 2026 | Oral |
| Polydopamine NPs Attenuate Oxidative DNA Damage in a Biomimetic Retinal Model under Simulated Spaceflight Conditions | COSPAR 2026, Florence, August 2026 | Oral |
| Optimized 2PP Strategies for Large, High-Density Micropatterned Scaffolds for Retinal Cell Culture | EMMC20, Florence, May 2026 | Oral, co-author (presented by N. Forghani) |

## Contact

I am interested in collaborations that put modelling and experiment on the same problem:
mechanical and radiation stress in tissue models, space-relevant biology, and surrogate models
that make an expensive simulation usable at the bench.

- **Email:** [z.tavangari@phd.uniba.it](mailto:z.tavangari@phd.uniba.it)
- **ORCID:** [0000-0002-7361-9109](https://orcid.org/0000-0002-7361-9109)
- **Google Scholar:** [profile](https://scholar.google.com/citations?user=_u01Z-0AAAAJ)
- **LinkedIn:** [zahed-tavangari](https://www.linkedin.com/in/zahed-tavangari/)

<p align="center">
  <sub>University of Bari Aldo Moro &nbsp;·&nbsp; Bioengineering &nbsp;·&nbsp; Space Biomedicine &nbsp;·&nbsp; Nanomedicine</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;section=footer&amp;height=110&amp;color=0:2F81F7,100:0B1D3A" alt="" width="100%" />
