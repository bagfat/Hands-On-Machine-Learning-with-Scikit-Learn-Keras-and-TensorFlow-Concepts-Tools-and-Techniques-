# Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Keras](https://img.shields.io/badge/Keras-API-red)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-yellow)

## 📌 Student Information
* **Name:** [Your Full Name]
* **Student ID:** [Your Student ID / NIM]
* **Class:** [Your Class Name]
* **University:** Telkom University

---

## 📖 Project Overview
This repository contains the submission for the **Enrichment Task for Machine Learning and Deep Learning Classes**. The main objective is to deepen the understanding of core Machine Learning concepts through **Code Reproduction** and **Theoretical Deep-Dive**.

The primary reference for this work is the book:
> **"Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems"** by Aurélien Géron (O’Reilly).

Each folder/notebook in this repository corresponds to a chapter in the book, containing:
1.  **Code Reproduction:** Re-implementation of the code snippets provided in the book.
2.  **Theoretical Explanations:** Summaries and deep-dives into the concepts discussed in each chapter.

---

## 📂 Repository Structure & Chapter Summaries

The content is divided into two main parts as structured in the book.

### Part I: The Fundamentals of Machine Learning

* **[Chapter 1: The Machine Learning Landscape](./Chapter_01_The_Machine_Learning_Landscape.ipynb)**
    * An overview of Machine Learning, distinguishing between supervised, unsupervised, and reinforcement learning. It covers the main challenges in ML (e.g., overfitting, underfitting, data mismatch) and the workflow of testing and validation.

* **[Chapter 2: End-to-End Machine Learning Project](./Chapter_02_End_to_End_Machine_Learning_Project.ipynb)**
    * A walkthrough of a complete ML project using California Housing data. It covers the entire pipeline: fetching data, EDA (Exploratory Data Analysis), data cleaning, pipeline creation, model selection, fine-tuning, and deployment.

* **[Chapter 3: Classification](./Chapter_03_Classification.ipynb)**
    * Focuses on classification tasks using the MNIST dataset. Topics include binary vs. multiclass classification, performance measures (Precision, Recall, F1 Score, ROC Curve), and error analysis.

* **[Chapter 4: Training Models](./Chapter_04_Training_Models.ipynb)**
    * A deep dive into the math behind training. It covers Linear Regression (Normal Equation, Gradient Descent), Polynomial Regression, Learning Curves (Bias/Variance trade-off), and Regularization (Ridge, Lasso, Elastic Net).

* **[Chapter 5: Support Vector Machines](./Chapter_05_Support_Vector_Machines.ipynb)**
    * Explains SVMs for classification and regression. Key concepts include Large Margin Classification, Soft vs. Hard Margins, and the Kernel Trick (Polynomial, RBF) for nonlinear data.

* **[Chapter 6: Decision Trees](./Chapter_06_Decision_Trees.ipynb)**
    * Covers the training and visualization of Decision Trees using the CART algorithm. It discusses Gini Impurity vs. Entropy, regularization hyperparameters, and their instability.

* **[Chapter 7: Ensemble Learning and Random Forests](./Chapter_07_Ensemble_Learning_and_Random_Forests.ipynb)**
    * Explores how to combine multiple models to improve performance. Techniques include Voting Classifiers, Bagging, Pasting, Random Forests, Boosting (AdaBoost, Gradient Boosting), and Stacking.

* **[Chapter 8: Dimensionality Reduction](./Chapter_08_Dimensionality_Reduction.ipynb)**
    * Discusses the Curse of Dimensionality. It implements projection techniques like PCA (Principal Component Analysis) and its variants, as well as Manifold Learning techniques like LLE (Locally Linear Embedding).

* **[Chapter 9: Unsupervised Learning Techniques](./Chapter_09_Unsupervised_Learning_Techniques.ipynb)**
    * Focuses on Clustering (K-Means, DBSCAN) and Density Estimation (Gaussian Mixtures). It also covers anomaly detection and selecting the optimal number of clusters.

### Part II: Neural Networks and Deep Learning

* **[Chapter 10: Introduction to Artificial Neural Networks with Keras](./Chapter_10_Introduction_to_ANN_with_Keras.ipynb)**
    * Introduction to the history of ANNs and the Perceptron. It demonstrates how to build, train, and evaluate Multilayer Perceptrons (MLPs) for classification and regression using the Keras Sequential, Functional, and Subclassing APIs.

* **[Chapter 11: Training Deep Neural Networks](./Chapter_11_Training_Deep_Neural_Networks.ipynb)**
    * Addresses the challenges of deep networks (Vanishing/Exploding Gradients). Solutions covered include Weight Initialization (He/Glorot), Activation Functions (ELU, SELU), Batch Normalization, fast Optimizers, and Regularization (Dropout).

* **[Chapter 12: Custom Models and Training with TensorFlow](./Chapter_12_Custom_Models_and_Training_with_TensorFlow.ipynb)**
    * A deep dive into TensorFlow's lower-level API. It covers Tensors, custom loss functions, custom metrics, custom layers, and writing custom training loops from scratch using `GradientTape`.

* **[Chapter 13: Loading and Preprocessing Data with TensorFlow](./Chapter_13_Loading_and_Preprocessing_Data.ipynb)**
    * Focuses on the Data API (`tf.data`) for building efficient input pipelines. It covers the TFRecord format, preprocessing layers, and using TensorFlow Datasets (TFDS).

* **[Chapter 14: Deep Computer Vision Using CNNs](./Chapter_14_Deep_Computer_Vision_with_CNNs.ipynb)**
    * Explores Convolutional Neural Networks (CNNs). It covers architecture basics (Conv layers, Pooling) and implements famous architectures (ResNet, GoogLeNet, Xception) for classification, object detection (YOLO), and segmentation.

* **[Chapter 15: Processing Sequences Using RNNs and CNNs](./Chapter_15_Processing_Sequences_RNN_CNN.ipynb)**
    * Introduction to Recurrent Neural Networks (RNNs) for time series and sequential data. It covers simple RNNs, LSTMs, GRUs, and using 1D Convolutional layers (WaveNet) for sequence processing.

* **[Chapter 16: NLP with RNNs and Attention](./Chapter_16_NLP_with_RNNs_and_Attention.ipynb)**
    * Applies Deep Learning to Natural Language Processing. Topics include Char-RNN, Embeddings, Encoder-Decoder networks for translation, Attention Mechanisms, and the Transformer architecture (BERT, GPT).

* **[Chapter 17: Autoencoders and GANs](./Chapter_17_Autoencoders_and_GANs.ipynb)**
    * Explores representation learning and generative models. It covers Stacked Autoencoders, Denoising/Sparse Autoencoders, Variational Autoencoders (VAEs), and Generative Adversarial Networks (GANs).

* **[Chapter 18: Reinforcement Learning](./Chapter_18_Reinforcement_Learning.ipynb)**
    * Introduction to RL concepts (Agents, Environments, Rewards). It covers Policy Gradients, Markov Decision Processes (MDPs), Q-Learning, and Deep Q-Networks (DQN) using the TF-Agents library.

* **[Chapter 19: Training and Deploying TensorFlow Models at Scale](./Chapter_19_Training_and_Deploying_at_Scale.ipynb)**
    * Focuses on MLOps and production. Topics include TensorFlow Serving, deploying to mobile (TFLite), using GPUs/TPUs, and distributed training strategies.

---

## 🛠️ Installation & Usage

1.  Clone this repository:
    ```bash
    git clone [https://github.com/](https://github.com/)[your-username]/Hands-On-Machine-Learning-with-Scikit-Learn-Keras-and-TensorFlow.git
    ```
2.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: Ensure you have TensorFlow 2.0+ installed)*
3.  Open the notebooks using Jupyter Lab or Jupyter Notebook:
    ```bash
    jupyter lab
    ```

---

## 📚 Reference

* Géron, A. (2019). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* (2nd ed.). O'Reilly Media.

---
**Disclaimer:** This repository is for educational purposes as part of an academic assignment. All code is based on the reference book but adapted and summarized for learning verification.
