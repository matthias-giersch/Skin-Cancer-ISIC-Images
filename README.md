# Skin Cancer (ISIC Images)

## Overview

This project implements a deep learning pipeline for the classification of skin images into two categories:
- benign
- malignant

The goal is to create an accurate model capable of distinguishing between these two classes. For the implementation Tensorflow is used.
The data is available on Kaggle: https://www.kaggle.com/datasets/rm1000/skin-cancer-isic-images

## Project Steps

**Model Setup**

A pretrained DenseNet201 model from tf.keras.applications is used with ImageNet weights.
The model is modified for 4-class classification, adding a global average pooling layer, batch normalization, dropout, and dense layers.

**Training Strategy**

- Step 1: Feature Extraction

    All layers of the model are frozen. Only the top block, consisting of a dense layer and a dropout layer is trained on the dataset.

- Step 2: Fine-tuning

    For the fine-tuning conv_block5 of the base model is unfrozen to improve performance. The learning rate is reduced by factor 10 for stable fine-tuning.

**Evaluation & Visualization**

Classification metrics such as accuracy, precision, recall, F1-score and AUC are computed.
The results are visualized through a confusion matrix, an accuracy-loss plot and a ROC-curve.

|   class          |  Precision |  Recall | F1-Score | Support |
|:-----------------|:----------:|:-------:|:--------:|--------:|
| **benign**       | 0.81       |   0.91  |   0.86   |   270   |
| **malignant**    | 0.87       |   0.75  |   0.81   |   226   |
| **Accuracy**     |            |         |   0.84   |   496   |
| **Macro avg**    | 0.84       |   0.83  |   0.83   |   496   |
| **Weighted avg** | 0.84       |   0.84  |   0.84   |   496   |
