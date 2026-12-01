<div align="center">


# VACO

### Vertex-Aligned Decoding for Dense Hand Contact Estimation from a Single Image

[![Project Page](https://img.shields.io/badge/Project-Page-007ec6?style=for-the-badge)](https://vaco-contact.github.io/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.17755-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.17755)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-6aab00?style=for-the-badge)](https://arxiv.org/pdf/2611.17755)

[Overview](#overview) · [Highlights](#highlights) · [Code and Checkpoints](#code-and-checkpoints) · [Citation](#citation)

Binhong Ye<sup>1*</sup>, [Jin-Chuan Shi](https://chuan-10.github.io/)<sup>1*</sup>, Tao Liu<sup>1</sup>, Xin Wang<sup>1</sup>, [Hao Chen](https://stan-haochen.github.io/)<sup>1†</sup>, [Chunhua Shen](https://cshen.github.io/)<sup>1,2†</sup>

<sup>1</sup>State Key Lab of CAD & CG, Zhejiang University &nbsp; <sup>2</sup>Zhejiang University of Technology

<sup>*</sup>Equal contribution &nbsp; <sup>†</sup>Corresponding authors

**AAAI 2027**

</div>

## News

- **2026.11** The preprint is available on [arXiv](https://arxiv.org/abs/2611.17755).

## Overview

VACO predicts which vertices of a 3D hand mesh are in contact from a single RGB image. The decoder samples local image features at each projected MANO vertex, giving it spatial evidence to distinguish nearby hand surfaces. A shared backbone predicts the hand geometry and provides the image features used for contact estimation.

## Highlights

- **Vertex-aligned decoding.** A lightweight transformer combines local image features with information from the rest of the hand mesh to estimate contact at each vertex.
- **Joint reconstruction and contact training.** VACO fine-tunes a WiLoR backbone for both tasks and perturbs vertex projections during training to improve tolerance to pose errors.
- **Contact priors for reconstruction.** VACO estimates which vertices to constrain to the object surface in [AGILE](https://github.com/aim-uofa/AGILE). The contact prior reduces mean right-hand Chamfer distance from 23.11 mm to 12.46 mm across four HO3D-v3 test sequences.

## Code and Checkpoints

The source code and pretrained checkpoints are pending release.

## Citation

```bibtex
@article{ye2026vaco,
  title={VACO: Vertex-Aligned Decoding for Dense Hand Contact Estimation from a Single Image},
  author={Ye, Binhong and Shi, Jin-Chuan and Liu, Tao and Wang, Xin and Chen, Hao and Shen, Chunhua},
  journal={arXiv preprint arXiv:2611.17755},
  year={2026}
}
```

