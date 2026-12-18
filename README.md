# Reconstruction-Based Visual Anomaly Detection for Outdoor Maintenance Inspection

My Bachelor's Thesis in Computer Science at Sapienza University of Rome, entitled ***"Reconstruction-Based Visual Anomaly Detection for Outdoor Maintenance Inspection: An Evaluation on MIAD and InsPLAD"***.

<p align="center">
  <a href="https://github.com/VladGeek/BSc-Thesis/raw/main/src/thesis.pdf"><img src="https://img.shields.io/badge/Download%20the%20Thesis-PDF-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download the Thesis"></a>
  <a href="slides/presentation.pdf"><img src="https://img.shields.io/badge/Slides-PDF-555555?style=for-the-badge&logo=googleslides&logoColor=white" alt="Slides"></a>
</p>

<p align="center">
  <a href="#summary">Summary</a> ·
  <a href="#repository-structure">Structure</a> ·
  <a href="#build">Build</a> ·
  <a href="#citation">Citation</a> ·
  <a href="#author">Author</a>
</p>

<p align="center">
  <img src="assets/miad_qualitative.png" width="650" alt="Anomaly maps of DRAEM, Dinomaly, INP-Former and ULSAD on MIAD">
</p>

<p align="center"><sub>Input images and ground truth from MIAD (Bao et al., ICCV Workshops 2023), CC BY-NC-SA 4.0.</sub></p>

## Summary

Outdoor maintenance inspection checks equipment already in service, such as power lines, photovoltaic panels and wind turbines. Its images are taken from varying viewpoints, against cluttered backgrounds and on weathered surfaces, which makes anomaly detection considerably harder than on manufacturing datasets such as MVTec AD.

This thesis evaluates four reconstruction-based methods (DRAEM, Dinomaly, INP-Former and ULSAD) on MIAD under its original protocol, with one model per category, and checks on InsPLAD-fault, which contains real UAV images of power line components, whether the trends observed on the synthetic images of MIAD hold on real ones.

### Contributions

- A per-category evaluation on MIAD with image-level AUROC, Recall@1%FPR and AUPRO up to 30% and 5% FPR.
- A per-asset evaluation on InsPLAD-fault with image-level AUROC and recall at 1% and 5% FPR.
- A common evaluation pipeline: all metrics computed by the same scripts from each method's anomaly maps, at the same resolution and with the same image score rule, without selecting a checkpoint on the test set.

### Main findings

- Dinomaly and INP-Former are the best of the four methods on both datasets, so the main trend observed on synthetic images also holds on real ones.
- Compared with the original MIAD benchmark, Dinomaly and INP-Former reach a considerably higher Recall@1%FPR, while their AUROC and AUPRO are not clearly higher.
- The framework shared by Dinomaly and INP-Former, built around a frozen DINOv2 encoder, is the most likely source of their advantage.
- The image score rule changes the mean AUROC by at most 0.03 but the mean recall at 1% FPR by up to 0.09, so at a low false positive rate it can matter as much as the choice of method.
- On Witness Mark, every method is at chance level.
- Usefulness depends strongly on the equipment: some methods detect 90% or more of the anomalous images at 1% FPR on Photovoltaic Module and Wind Turbine, while on InsPLAD-fault the best result is 68% at 5% FPR, on Vari-grip.

## Repository Structure

```text
.
├── assets/                   # README image
├── slides/
│   └── presentation.pdf      # Thesis defense slides
├── src/
│   ├── chapters/             # One file per chapter
│   ├── resources/            # Figures, images and tables
│   ├── references.bib        # Bibliography
│   ├── sapienzalogo.pdf      # Logo used by the thesis class
│   ├── sapthesis.cls         # Sapienza thesis class
│   ├── thesis.pdf            # Compiled thesis
│   └── thesis.tex            # Main LaTeX file
├── LICENSE
└── README.md
```

## Build

Requires a TeX distribution with biber, such as TeX Live or MacTeX.

```bash
git clone https://github.com/VladGeek/BSc-Thesis.git
cd BSc-Thesis/src
latexmk -pdf thesis.tex
```

## Citation

If this work is useful to your research, please cite it as:

```bibtex
@misc{rybin2026reconstruction,
  author = {Rybin, Uladzislau},
  title  = {Reconstruction-Based Visual Anomaly Detection for Outdoor Maintenance Inspection: An Evaluation on MIAD and InsPLAD},
  year   = {2026},
  note   = {Bachelor's thesis, Sapienza University of Rome},
  url    = {https://github.com/VladGeek/BSc-Thesis}
}
```

## Author

**Uladzislau Rybin**<br>
Bachelor's Degree in Computer Science<br>
Faculty of Information Engineering, Computer Science and Statistics<br>
[vlad@vladgeek.com](mailto:vlad@vladgeek.com) · [vladgeek.com](https://vladgeek.com)

## License

Licensed under [CC BY-NC-SA 4.0](LICENSE).
