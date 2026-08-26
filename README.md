
# ⚠️ Repository Status — Work in Progress

This repository is currently being updated and refined alongside the ongoing development and revision of the associated research work. Some code, documentation, experiment configurations, and reproduction instructions may be incomplete or subject to change. The repository will be updated progressively as the implementation and documentation are finalized.
# EnCoNet: Lightweight Ensemble 1D CNNs for Synthetic Speech Attribution

This repository contains the official implementation of EnCoNet, a lightweight ensemble framework of 1D convolutional neural networks for synthetic speech attribution, including semi-supervised fine-tuning for improved robustness under severe distortions.

## Paper

This repository contains the implementation associated with:

**EnCoNet: Lightweight Ensemble 1D CNNs for Synthetic Speech Attribution**

Authors: Imtiaz Ahmed, Utsab Saha, Md Boktiar Mahbub Murad, Tasnim Nishat Islam, Swojan Datta, Tahsina Farah Sanam, Hafiz Imtiaz

## Overview

EnCoNet is a lightweight ensemble framework designed for synthetic speech attribution in an open-set classification setting. The framework combines multiple 1D CNN architectures to capture complementary characteristics of speech signals.

The proposed framework incorporates:

- ResNet-style 1D CNN
- EfficientNet-style 1D CNN
- VGG-style 1D CNN
- ConvNeXt-style 1D CNN
- InceptionNet-style 1D CNN
- Majority-voting ensemble learning
- Semi-supervised fine-tuning using pseudo-labels
- Evaluation under weakly and strongly distorted conditions

## Results

On the IEEE SP Cup 2022 evaluation datasets, the best-performing ensemble configurations achieved:

| Evaluation Part | Best Configuration | Accuracy |
|---|---|---:|
| Part 1 | Res-Vgg-CNext | 96.4% |
| Part 2 | Res-Eff-CNext | 97.6% |
| Part 3 | Res-Eff-CNext | 50.4% |

Semi-supervised fine-tuning further improved the EfficientNet-style 1D CNN performance on the highly distorted evaluation dataset from 44.1% to 50.9%.

On the custom synthetic classes derived from ASVspoof 2019, the proposed model achieved an evaluation score of 98%.

## Repository Structure

EnCoNet/
├── models/          # Proposed 1D CNN architectures
├── ensemble/        # Ensemble and majority-voting implementation
├── training/        # Training and fine-tuning scripts
├── evaluation/      # Evaluation and analysis scripts
├── configs/         # Experiment configurations
├── notebooks/       # Example notebooks
├── requirements.txt # Python dependencies
├── train.py         # Training entry point
├── evaluate.py      # Evaluation entry point
└── README.md

## Datasets

The experiments use the following publicly available datasets:

- IEEE Signal Processing Cup 2022 dataset: https://www.kaggle.com/datasets/dduongtrandai/spcup2022
- ASVspoof 2019: https://datashare.ed.ac.uk/items/31074a11-b6f6-4e92-a4ad-07093f8c0c45
- LibriSpeech: https://www.openslr.org/12

Please obtain the datasets from their respective official sources and follow their individual terms of use.

The expected directory structure and preprocessing steps are described below.

## Installation

Clone the repository:

git clone <YOUR-REPOSITORY-URL>
cd EnCoNet

Install dependencies:

pip install -r requirements.txt

## Reproducing the Results

<This portion will be added soon!!!>

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Third-Party Resources

This repository may use third-party datasets, pretrained models, and software packages that are subject to their respective licenses and terms of use. The MIT License applies only to the original code in this repository.
