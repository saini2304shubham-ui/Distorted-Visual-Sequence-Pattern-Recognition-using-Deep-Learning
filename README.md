Overview

This project focuses on recognizing and reconstructing text sequences from highly distorted grayscale images using Deep Learning. The challenge simulates real-world Optical Character Recognition (OCR) scenarios where text may be corrupted by noise, blur, overlapping characters, occlusion, deformation, and irregular alignment.
The objective is to build a robust model capable of accurately predicting the original character sequence from visually degraded images while minimizing Character Error Rate (CER).


Problem Statement

Traditional OCR systems often fail when text appears under challenging visual conditions. This project addresses the problem by training a deep learning-based sequence recognition model that can learn meaningful visual patterns and decode hidden text from noisy grayscale images.

Distortions Present in Dataset

1.Background noise
2.Overlapping characters
3.Blur and visual artifacts
4.Shape deformation
5.Occlusion and random patches
6.Irregular spacing
7.Misalignment of characters

Approach

The solution follows a Deep Learning OCR pipeline consisting of:

1. Image Preprocessing
Grayscale normalization
Image resizing
Noise reduction (if applicable)
Pixel value scaling
2. Data Augmentation

To improve robustness against unseen distortions:

Random rotation
Gaussian noise
Blur augmentation
Affine transformations
Brightness and contrast adjustments
3. Feature Extraction

A Convolutional Neural Network (CNN) is used to extract high-level visual features from distorted text images.

4. Sequence Modeling

Extracted features are converted into sequential representations and processed using:

Bidirectional LSTM (BiLSTM)
Recurrent sequence learning
5. Decoding

Connectionist Temporal Classification (CTC) decoding is used to generate the final text sequence without requiring explicit character segmentation.

model structure

Input Image
      |
CNN Feature Extractor
      |
Feature Map Sequence
      |
BiLSTM Layers
      |
Dense Layer
      |
CTC Loss / Decoder
      |
Predicted Text Sequence


Results

The proposed architecture successfully learns to:
Extract meaningful features from noisy images.
Handle overlapping and partially occluded characters.
Decode variable-length text sequences.
Generalize to unseen distortions.
Performance is evaluated using Character Error Rate (CER), with lower scores indicating better sequence reconstruction quality.

Future Improvements
->Transformer-based OCR architectures
->Vision Transformers (ViT)
->Attention-based decoders
->Ensemble models
->Self-supervised pretraining
->Advanced image enhancement techniques

Key Learnings
->Sequence recognition from distorted images is significantly more challenging than standard OCR.
->CNNs effectively capture spatial features, while BiLSTMs model character dependencies.
->CTC loss enables end-to-end training without character-level segmentation.
->Data augmentation plays a crucial role in improving robustness against unseen distortions.
