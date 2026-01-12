
Gen 1 Pokémon Image Classifier (TensorFlow)

This repository contains a Jupyter notebook that builds and trains an image classification model on a Generation 1 Pokémon image dataset using TensorFlow and Keras.
​

Notebook overview
The Pokemon_images_manual.ipynb notebook walks through the full pipeline:
​

GPU configuration for CUDA‑enabled systems using TensorFlow.
​

Loading images from the Gen 1 Pokemon directory using pathlib.
​

Counting images (around 29k .jpg files) and listing class folders (e.g. Abra, Arcanine, Articuno, Bulbasaur, etc.).
​

Preparing the data for training a convolutional neural network (CNN) with Keras.
​

Dataset
The notebook expects a folder named Gen 1 Pokemon in the project root.
​

Inside this folder, each Pokémon class has its own subdirectory, containing .jpg images, e.g.:
​

Gen 1 Pokemon/Abra/…

Gen 1 Pokemon/Arcanine/…

Gen 1 Pokemon/Articuno/…

Gen 1 Pokemon/Bulbasaur/…

The total image count printed in the notebook is 29108, suggesting a moderately large dataset suitable for deep learning experiments.
​

The dataset itself is not included in this repository; download it separately (https://www.kaggle.com/datasets/echometerhhwl/pokemon-gen-1-38914)

Requirements
The notebook uses the following main libraries:
​

TensorFlow / Keras for deep learning (tensorflow, tensorflow.keras).

NumPy and Pillow (PIL) for numerical operations and image handling.

Matplotlib for visualization.

Install dependencies (example):

bash
pip install tensorflow matplotlib numpy pillow
For GPU acceleration, install the GPU‑enabled TensorFlow build and appropriate CUDA/cuDNN drivers for your system.

How to run
Clone this repository and open it in VS Code or JupyterLab.

Download and extract the dataset into a folder named Gen 1 Pokemon in the project root, preserving the class‑subfolder structure.

Create a virtual environment (optional) and install the required packages.

Open Pokemon_images_manual.ipynb and run the cells in order:

GPU configuration and imports.
​

Dataset loading and inspection (count images, list class folders).
​

Model definition, training, and evaluation (later cells in the notebook).

Project goals and extensions
Train a baseline CNN to classify Gen 1 Pokémon images into their respective classes.
​

Experiment with:

Different image resolutions and data augmentation strategies.

Alternative architectures or transfer learning backbones.

Improved evaluation metrics and visualizations (confusion matrix, per‑class accuracy).

You can extend this notebook into a full project by adding scripts under src/, logging results to outputs/, and exporting the trained model for deployment.
