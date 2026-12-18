
# Bird Species Classification for Aviation Safety

## Research Title

Deep Learning for Classifying Distant Bird Species and Assessment of Camera-to-Bird Range Threshold for Aviation Safety

## Authors

- Navya Sri Jagarlamudi
- Amina Dhaher
- Syed Arbab Mohd Shihab
- Rubén Del Rosario

Kent State University, Kent, Ohio, USA

## Overview

This research investigates deep learning-based bird species classification to support aviation safety and automated wildlife monitoring.

The study uses ResNet50V2 to evaluate how apparent bird-object size affects classification performance and to estimate the minimum visual representation required for reliable species identification.

A multiscale training approach is introduced to improve classification when birds occupy smaller regions of an image, particularly during long-distance camera observations.

## Dataset Overview

The dataset contains 24 bird categories and one aircraft category, resulting in 25 classification classes.

| Dataset Metric | Count |
|---|---:|
| Original images | 12,292 |
| Successfully processed source images | 12,198 |
| Classification classes | 25 |
| Retained bird-object area scales | 5 |
| Multiscale training images | 48,640 |
| Multiscale validation images | 6,085 |
| Multiscale test images | 6,265 |
| Total generated multiscale images | 60,990 |

The multiscale dataset was generated using five retained bird-object area percentages: 100%, 75%, 50%, 25%, and 1%.

Source-level partitioning was employed to prevent data leakage between training, validation, and test datasets.

## Classification Categories

| Category | Original Images |
|---|---:|
| American Crow | 310 |
| American Kestrel | 283 |
| American Robin | 240 |
| Bank Swallow | 300 |
| Barn-Cliff Swallow | 300 |
| Canada Goose | 469 |
| Chimney Swift | 280 |
| Common Nighthawk | 300 |
| Eastern Meadowlark | 240 |
| European Starling | 240 |
| Herring Gull | 415 |
| Killdeer | 276 |
| Laughing Gull | 445 |
| Mallard | 360 |
| Mourning Dove | 276 |
| Osprey | 543 |
| Peregrine | 502 |
| Red-winged Blackbird | 300 |
| Red-tailed Hawk | 475 |
| Rock Pigeon | 267 |
| Short-eared Owl | 289 |
| Tree Swallow | 300 |
| Turkey Vulture | 767 |
| Yellow-rumped Warbler | 300 |
| Aircraft | 3,815 |

## Research Methodology

- ResNet50V2-based image classification
- Balanced and unbalanced dataset comparison
- Scale-specific model training
- Multiscale model training
- Evaluation using accuracy, precision, recall, macro F1-score, and AUC
- Bird-object pixel threshold estimation
- Camera-to-bird distance and optical zoom analysis

## Key Research Findings

| Evaluation Metric | Result |
|---|---:|
| Baseline model pooled accuracy | 68.88% |
| Multiscale model pooled accuracy | 81.07% |
| Absolute accuracy improvement | 12.19 percentage points |
| Minimum mask-equivalent linear size | 43 pixels |
| Pooled accuracy at the threshold | 90.53% |
| Pooled macro F1-score at the threshold | 90.50% |
| Conservative estimated camera-to-bird distance | 30.66 m |

The estimated camera-to-bird distance was obtained through geometric extrapolation of Lighthouse Avionics camera observations. It is not a directly validated operational classification range.

## Repository Structure

    bird-species-classification-aviation-safety/
    ├── datasets/
    │   ├── dataset_512.zip
    │   └── multiscale_100_75_50_25_1_512.zip
    ├── .gitattributes
    ├── .gitignore
    ├── LICENSE-DATASET
    └── README.md

## Dataset Access

The dataset archives are managed using Git Large File Storage (Git LFS).

To download the repository and datasets:

    git lfs install
    git clone https://github.com/NavyaSriJagarlamudi/bird-species-classification-aviation-safety.git
    cd bird-species-classification-aviation-safety
    git lfs pull

Repository access is currently restricted to authorized collaborators.

## Dataset License

The dataset is intended to be distributed under the Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) license, to the extent that the research team holds the necessary licensing rights.

See [LICENSE-DATASET](LICENSE-DATASET) for the complete license terms.

Third-party materials, if any, remain subject to their respective rights and licenses.


## Citation

If you use this dataset in your research, academic publications,
or machine learning experiments, please cite our associated
research paper and provide appropriate attribution.

Jagarlamudi, N. S., Dhaher, A., Shihab, S. A. M.,
and Del Rosario, R. (2026).

*Deep Learning for Classifying Distant Bird Species and
Assessment of Camera-to-Bird Range Threshold for Aviation Safety.*

ResearchGate Preprint.

- [ResearchGate Publication](https://www.researchgate.net/publication/419361810_Deep_Learning_for_Classifying_Distant_Bird_Species_and_Assessment_of_Camera-to-Bird_Range_Threshold_for_Aviation_Safety)
- [DOI: 10.13140/RG.2.2.23744.57608](https://doi.org/10.13140/RG.2.2.23744.57608)


## Acknowledgments

The authors acknowledge Kent State University and Lighthouse Avionics for their contributions to the research and its aviation wildlife monitoring applications.
