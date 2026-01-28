# MDLID

**MDLID**: Multi-Technical Decision Layers for Image Denoising using deep learning and adaptive histogram equalization.  
This repository provides reproducible code, configurations, and figures for training and evaluating an image denoising pipeline that integrates CNN-based decision layers with adaptive histogram equalization techniques.

## Image Denoising with Deep Learning and Adaptive Histogram Equalization
This repository contains the implementation associated with our research paper:

**“Multi-Technical Decision Layers for Image Denoising: A Deep Learning Approach Integrating Adaptive Histogram Equalization”**  
(revised and resubmitted).

## Overview
MDLID addresses the challenge of image denoising in scenarios where noise characteristics vary across images and standard preprocessing techniques may not generalize effectively. The proposed framework combines adaptive histogram equalization with convolutional neural networks through a multi-technical decision layer, allowing the denoising process to adapt based on extracted image features.

The approach is designed to operate as a preprocessing stage and can be applied to both natural and medical images. The model supports multiple processing configurations, including standard, guided, and post-CLAHE strategies, enabling comparative evaluation under different noise conditions.

## Features
- Multi-technical decision layer for adaptive denoising
- Integration of CLAHE with CNN-based feature extraction
- Support for standard, guided, and post-CLAHE processing strategies
- Quantitative evaluation using PSNR and MSE metrics
- Reproducible experimental pipeline

## Dataset
Experiments are conducted using the **CSIQ (Categorical Subjective Image Quality)** dataset.  
The dataset includes multiple distortion types applied at different severity levels and is commonly used for benchmarking image quality and denoising algorithms.

## Requirements
Tested with:
- Python 3.12  
- TensorFlow / Keras  
- NumPy  
- OpenCV  
- Matplotlib  

**Note:** The numerical results reported in the paper were obtained on a separate system. This repository enables reproducibility of the full pipeline; minor numerical variations may occur due to differences in hardware, random initialization, or library versions.

## Results
The repository includes scripts for reproducing the evaluation results reported in the manuscript, along with exported charts and figures used in the revised results section. The updated experiments reflect reconfigured model parameters and expanded comparative analysis with recent deep learning-based denoising methods.

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.

## Citation
If you use this code in your research, please cite our paper.  
(BibTeX information will be added upon publication.)
