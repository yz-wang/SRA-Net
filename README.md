# SRA-Net: Semantic-Guided Expert Routing and Cross-Frequency Adaptation for Image Dehazing

This is the official repository for **SRA-Net**, a semantic-guided routing and adaptation network for single-image dehazing.

## 📖 Overview

Restoration needs vary across regions of a hazy image. SRA-Net adapts to these local differences and coordinates the recovery of coarse structures and fine details across frequency bands.

SRA-Net separates a hazy image into low- and high-frequency wavelet subbands and restores them through dedicated branches. Semantic features from a frozen DINOv2 encoder guide both region-wise expert routing and cross-frequency modulation.

1. **Spatially Adaptive Frequency-aware Mixture of Experts (SAFMoE)** routes regions in the low-frequency branch to suitable restoration experts using semantic and spatial-frequency cues.
2. **Semantic-Conditioned Frequency Modulation (SCFM)** jointly adjusts the restored low- and high-frequency subbands before inverse wavelet reconstruction.
3. **Locality-Enhanced Mamba Bottleneck (LEMB)** adaptively fuses local convolutional features with long-range context modeled by Mamba to refine the low-frequency representation.

Experiments on synthetic and real-world dehazing benchmarks show that SRA-Net performs competitively in both settings.

## 📦 Release Status

This initial release includes the project utilities. The complete source code and pretrained models are planned for public release upon publication of the paper.

## 🎓 Citation

If you use SRA-Net in your research, please cite our paper. The BibTeX entry will be provided after publication.

## ✏️ Acknowledgements

We thank the authors of DINOv2 for their work and the authors of BasicSR and MMCV for the utilities used in this project. [DINOv2](https://github.com/facebookresearch/dinov2) · [BasicSR](https://github.com/XPixelGroup/BasicSR) · [MMCV](https://github.com/open-mmlab/mmcv) · [BasicSR license text
