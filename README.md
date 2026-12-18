# Reconstruction-Based Visual Anomaly Detection for Outdoor Maintenance Inspection

My Bachelor's Thesis in Computer Science at Sapienza University of Rome, entitled ***"Reconstruction-Based Visual Anomaly Detection for Outdoor Maintenance Inspection: An Evaluation on MIAD and InsPLAD"***.

<p align="center">
  <a href="https://github.com/VladGeek/BSc-Thesis/raw/main/thesis.pdf">
    <img src="https://img.shields.io/badge/Download%20the%20Thesis-PDF-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download the Thesis">
  </a>
  <a href="slides/presentation.pdf">
    <img src="https://img.shields.io/badge/Slides-PDF-555555?style=for-the-badge&logo=googleslides&logoColor=white" alt="Slides">
  </a>
</p>

<p align="center">
  <img src="assets/miad_qualitative.png" width="650" alt="Anomaly maps of DRAEM, Dinomaly, INP-Former and ULSAD on MIAD">
</p>

<p align="center"><sub>Input images and ground truth from MIAD (Bao et al., ICCV Workshops 2023), CC BY-NC-SA 4.0.</sub></p>

## Summary

This thesis evaluates four reconstruction-based anomaly detection methods (DRAEM, Dinomaly, INP-Former and ULSAD) on MIAD, a synthetic dataset for outdoor maintenance inspection, under its original protocol, with one model per category. The evaluation is then extended to InsPLAD-fault, which contains real UAV images of power line components, to check whether the trends observed on MIAD hold on real images. All metrics are computed by one common pipeline, and no checkpoint is selected on the test set.

Dinomaly and INP-Former are the best of the four methods on both datasets. At a low false positive rate, the image score rule can matter as much as the choice of the method, and recall stays limited on several MIAD categories and on InsPLAD-fault, where even the best method detects on average less than half of the faulty assets at 5% FPR.

## Build

```bash
latexmk -pdf thesis.tex
```

## License

Licensed under [CC BY-NC-SA 4.0](LICENSE).
