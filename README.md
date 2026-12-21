# HybridChestNet

## Author

**Fariba Farhadi Birgani**  
Department of Radiology Technology, Shoushtar Faculty of Medical Sciences, Shoushtar, Iran  
Email: farhadi-f@shoushtarums.ac.ir  
ORCID: [0000-0002-2534-8623](https://orcid.org/0000-0002-2534-8623)


## Project Overview

This repository contains the notebooks for data preprocessing, model development, training, and evaluation. The model uses EfficientNetV2B0 and MobileNetV2 branches, feature fusion, a Convolutional Block Attention Module (CBAM), global average pooling, dropout, and a binary classification layer.

## Repository contents

- `notebooks/Data_Preprocessing.ipynb`: data acquisition, preprocessing, duplicate handling and partitioning.
- `notebooks/Model_Training_and_Evaluation.ipynb`: model training and evaluation.
- `data/tables/`: selected aggregate experimental result tables.
- `requirements.txt`: Python dependencies.
- `CITATION.cff`: software citation metadata.
- `LICENSE`: license for original project code.

## Workflow and reproducibility

Obtain authorized access to the source datasets. Run the preprocessing notebook before the training and evaluation notebook. Follow the notebooks' environment and path instructions. Preprocessing generates local manifests and other intermediate files needed for training.

The public release excludes image-level manifests, original images, preprocessed image shards and trained weights. The exact original split manifest is therefore not included. Recreating the original partition requires the original data versions and the same preprocessing environment; identical results are not guaranteed. Some datasets lack patient identifiers, so group-level splitting is not equivalent to patient-level splitting for those datasets.

## Source datasets

Obtain the original datasets from the providers below and follow their applicable licenses and terms of use. No original images or dataset archives are included in this repository. D1 and D2 are the CT and X-ray portions of the same Mendeley dataset.

| ID | Modality | Source |
|---|---|---|
| D1 | CT | [Extensive COVID-19 X-ray and CT chest images dataset, version 3](https://data.mendeley.com/datasets/8h65ywd2jr/3) |
| D2 | CXR | [Extensive COVID-19 X-ray and CT chest images dataset, version 3](https://data.mendeley.com/datasets/8h65ywd2jr/3) |
| D3 | CXR | [COVID-19 radiography database](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database) |
| D4 | CT | [Large COVID-19 CT scan slice dataset](https://www.kaggle.com/datasets/maedemaftouni/large-covid19-ct-slice-dataset) |
| D5 | CXR | [COVID19+PNEUMONIA+NORMAL chest X-ray image dataset](https://www.kaggle.com/datasets/sachinkumar413/covid-pneumonia-normal-chest-xray-images) |
| D6 | CT | [A large dataset of real patients CT scans for COVID-19 identification](https://doi.org/10.7910/DVN/SZDUQX) |

### Dataset references

- El-Shafai W, Abd El-Samie FE. Extensive COVID-19 X-ray and CT chest images dataset. Mendeley Data, version 3, 2020. [DOI](https://doi.org/10.17632/8h65ywd2jr.3).
- Rahman T, et al. COVID-19 radiography database. Kaggle, 2022. [Dataset](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database).
- Maftouni M. Large COVID-19 CT scan slice dataset. Kaggle, 2021. [Dataset](https://www.kaggle.com/datasets/maedemaftouni/large-covid19-ct-slice-dataset).
- Kumar S. COVID19+PNEUMONIA+NORMAL chest X-ray image dataset. Kaggle, 2022. [Dataset](https://www.kaggle.com/datasets/sachinkumar413/covid-pneumonia-normal-chest-xray-images).
- Soares E, Angelov P. A large dataset of real patients CT scans for COVID-19 identification. Harvard Dataverse, version 1, 2020. [DOI](https://doi.org/10.7910/DVN/SZDUQX).

## Experiments

| Experiment | Description |
|---|---|
| E1 | Pooled model trained on D1-D4 |
| E2 | Dataset-specific models |
| E3 | Leave-one-dataset-out |
| E4 | External evaluation of the E1 model on D5 and D6 |
| Ablation | EfficientNetV2B0 and MobileNetV2, each with and without CBAM, the dual backbone without CBAM, and the full HybridChestNet |

## Computational Environment

The source notebook runtime metadata recorded Python 3.13.18, TensorFlow 2.21.0, Keras 3.15.1, NumPy 2.4.6, and pandas 2.2.3. These versions are recorded from the original runtime and may not be mutually available on every operating system or package index. Other dependencies are listed in `requirements.txt`; versions not verified in the original runtime are not pinned. GPU support depends on the local TensorFlow/CUDA-compatible environment.

## Reproducibility

Reproduction requires authorized access to the source datasets and sufficient compute resources. Fixed random seeds do not guarantee bitwise-identical GPU results across different hardware and software environments. The notebooks have been cleared of saved cell outputs and execution counts; running them will generate new local outputs.

## Data and privacy

This release contains source code and aggregate result tables. Image-level manifests and local intermediate files are excluded. Running the notebooks may generate files containing paths or patient-related identifiers. Keep these files private and review them before sharing. The MIT license applies to original project code, not third-party datasets or pretrained weights.

## Citation

Please cite this software using `CITATION.cff` and cite the associated research article. A version-specific Zenodo DOI can be added after the release is archived.

## License

The original project code is distributed under the MIT License. This does not grant rights to third-party datasets, pretrained weights or externally licensed materials.

## DOI

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25499199.svg)](https://doi.org/10.5281/zenodo.25499199)

## Citation

If you use HybridChestNet in your research, please cite the following software release:

Farhadi Birgani, F. (2026). HybridChestNet (Version v1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25499199
