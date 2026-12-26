# EnCoNet: Lightweight Ensemble 1D CNNs for Synthetic Speech Attribution

> **Repository Status: Work in Progress**
>
> This repository is under active development alongside the associated research work. Code, experiment configurations, documentation, and reproduction instructions are being progressively organized and updated. Some components may be incomplete or subject to change.

## Overview

EnCoNet is an ensemble-based framework for synthetic speech attribution using multiple one-dimensional convolutional neural network (1D CNN) architectures.

The framework combines complementary 1D CNN architectures through majority-voting ensemble learning and incorporates semi-supervised fine-tuning using pseudo-labels to improve performance under challenging speech distortion conditions.

The proposed framework explores the following components:

- ResNet-style 1D CNN
- EfficientNet-style 1D CNN
- VGG-style 1D CNN
- ConvNeXt-style 1D CNN
- InceptionNet-style 1D CNN
- Majority-voting ensemble learning
- Semi-supervised fine-tuning using pseudo-labels
- Evaluation under varying levels of speech distortion

## Paper

This repository contains the implementation associated with the following research paper:

**EnCoNet: An Ensemble-based Synthetic Speech Attribution Scheme with Convolutional Neural Networks**

**Authors:** Imtiaz Ahmed, Utsab Saha, Md Boktiar Mahbub Murad, Tasnim Nishat Islam, Swojan Datta, Tahsina Farah Sanam, and Hafiz Imtiaz.

**Publication:** Heliyon

**DOI:** To be added.

## Experimental Results

### IEEE Signal Processing Cup 2022

The best-performing ensemble configurations reported in the paper achieved the following classification accuracies:

| Evaluation Part | Best Ensemble Configuration | Accuracy |
|---|---|---:|
| Part 1 | Res-Vgg-CNext | 96.4% |
| Part 2 | Res-Eff-CNext | 97.6% |
| Part 3 | Res-Eff-CNext | 50.4% |

### Semi-Supervised Fine-Tuning

For the highly distorted Evaluation Part 3 dataset, semi-supervised fine-tuning improved the EfficientNet-style 1D CNN accuracy from **44.1% to 50.9%**.

### ASVspoof 2019

The models were additionally evaluated using a custom synthetic speech classification setting derived from ASVspoof 2019. The best reported classification accuracy was **98.0% under the evaluation condition without added noise**.

For detailed experimental settings, evaluation conditions, and results, please refer to the associated paper.

## Repository Structure

The repository is being organized into the following components:

```text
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
```

*Note: The repository structure and implementation are being updated. Some components may not yet be available.*

## Datasets

The experiments use the following publicly available datasets:

- **IEEE Signal Processing Cup 2022:** [Dataset on Kaggle](https://www.kaggle.com/datasets/dduongtrandai/spcup2022)
- **ASVspoof 2019:** [Official dataset repository](https://datashare.ed.ac.uk/items/31074a11-b6f6-4e92-a4ad-07093f8c0c45)
- **LibriSpeech:** [OpenSLR](https://www.openslr.org/12)

Please obtain the datasets from their respective sources and comply with their individual licenses and terms of use.

Dataset organization, preprocessing procedures, and expected directory structures will be documented as the reproduction pipeline is finalized.

## Installation

Clone the repository:

```bash
git clone https://github.com/imtiaz114/EnCoNet.git
cd EnCoNet
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Reproducing the Results

Detailed instructions for dataset preparation, preprocessing, model training, ensemble evaluation, and semi-supervised fine-tuning are currently being prepared.

This section will be updated as the implementation and experiment configurations are finalized.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

The MIT License applies only to the original code distributed in this repository.

## Third-Party Resources

This project may use third-party datasets, pretrained models, and software packages that are subject to their respective licenses and terms of use. Users are responsible for complying with the applicable licensing and usage requirements of these resources.

## Citation

If you use this repository in your research, please cite the associated paper:

[ To be added.]

*Note: Please update the BibTeX entry with the final publication year, volume, article number, and DOI when the publication details become available.*
