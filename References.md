# References & Inspirations

## Personal Projects

- **Flakkari**: server-authoritative architecture, dynamic packets — inspiration for the optimized network protocol

---

## Referenced Technologies

- **Quake/Source Engine**: client-side prediction, rollback, reconciliation
- **NVIDIA GPUDirect**: HPC, high-frequency trading
- **OpenBCI**: open-source brain-computer interface
- **liblsl / BrainFlow**: EEG acquisition and Lab Streaming Layer transport (integrated as `bci/` dependencies, packaged in the official xmake-repo)
- **Eigen**: linear algebra for covariance / Riemannian geometry in `bci/`
- **NeRF** (Neural Radiance Fields): photorealistic rendering without meshes

---

## Academic Research

- **Turing Prize**: Thompson & Ritchie (C/Unix), Patterson & Hennessy (RISC)
- **Conferences**: NeurIPS, ICLR (AI), HotOS (Systems), GDC (Games)

---

## BCI & Neuroscience

### Implemented and cited in `bci/`

- **Schumacher J. et al.** (2015). *Closed-loop control of gait using Brain-Computer Interfaces: a manifold regularization approach.* — Source of the $R(t)$ muscle tension metric (40–70 Hz band power).

- **Moakher M.** (2005). *A Differential Geometric Approach to the Arithmetic Mean of Symmetric Positive-Definite Matrices.* SIAM Journal on Matrix Analysis and Applications, 26(3), 735–747. — Riemannian framework for SPD matrices.

- **Arsigny V., Fillard P., Pennec X., Ayache N.** (2006). *Log-Euclidean Metrics for Fast and Simple Calculus on Diffusion Tensors.* Magnetic Resonance in Medicine, 56(2), 411–421. — Log-Euclidean geometry; basis for the affine-invariant $\delta_R$.

- **Blankertz B., Lemm S., Treder M., Haufe S., Müller K.-R.** (2011). *Single-trial analysis and classification of ERP components — a tutorial.* NeuroImage, 56(2), 814–825. — Covariance-based single-trial EEG classification; motivation for `compute_covariance()` + $\delta_R$.

### Additional BCI context

- **Sollfrank T. et al.** (2016). *The effect of multimodal and enriched feedback on SMR-BCI performance.* Clinical Neurophysiology, 127(1), 490–498. — Closed-loop multimodal feedback; motivation for the adaptive feedback loop.

- **OpenBCI** — open-source EEG/EMG hardware platform. https://openbci.com

- **Inria SEAMLESS** — Stage offer 2026-09753: *Innovative Feedback for Motor Imagery-based Brain-Computer Interfaces.*

---

← [[Lessons Learned|Lessons-Learned]] | [[🏠 Home|Home]]
