# Deep Learning Assessment Part 2

**Imperial College London**

**MSc Applied Computational Science and Engineering (ACSE)**

**Module:** Deep Learning (2024/25)

**Grade:** A

---

## Project Overview

This repository contains the coursework for the second part of the Deep Learning module. The objective of this assessment was to develop and train a Deep Learning model to recover missing measurements in a sequential weather dataset.

The project demonstrates the application of Recurrent Neural Networks (RNNs), specifically **Long Short-Term Memory (LSTM)** networks, to solve a real-world time-series imputation problem.

## The Challenge

We were provided with daily weather records for a European city spanning four decades. The data contained several variables:
*   `cloud_cover`
*   `sunshine`
*   `global_radiation`
*   `max_temp`
*   `mean_temp`
*   `min_temp`
*   `precipitation`
*   `pressure`

**The Problem:** The dataset was corrupted, resulting in missing daily measurements (gaps) across various features.
**The Goal:** Design a neural network architecture to accurately impute these missing values using the temporal dependencies present in the data.

## Model Architecture

To address this sequence-to-sequence problem, I implemented an **LSTM-based architecture** capable of capturing both short-term and long-term temporal dependencies in the weather data.

### Key Design Choices

1.  **LSTM Sequence-to-Sequence Model**:
    *   The core of the model is a multi-layer **LSTM (Long Short-Term Memory)** network. LSTMs are well-suited for this task due to their ability to mitigate the vanishing gradient problem and learn patterns over long sequences.
    *   The model processes sequences of weather data and outputs a reconstruction of the sequence, effectively "filling in the blanks".

2.  **Masked Loss Function**:
    *   A critical component of the training strategy was the implementation of a **Masked Mean Squared Error (MSE)** loss function.
    *   This custom loss function ensures that the model is penalized *only* for its predictions on the missing values (where the ground truth was known during training). This prevents the model from trivially learning to copy the existing non-missing values and forces it to learn the underlying generative process of the weather patterns.

3.  **Data Preprocessing & Augmentation**:
    *   **Sliding Window Approach**: Data was processed using a sliding window to create overlapping sequences (e.g., length 32), allowing the model to learn from local temporal contexts.
    *   **Normalization**: Min-Max scaling was applied to normalize all features to a [0, 1] range, facilitating stable and faster convergence.
    *   **Masking**: Missing values were explicitly marked (e.g., with a value of -1) and a binary mask was passed to the model to distinguish between valid and missing data.

## Implementation Details

*   **Framework**: PyTorch
*   **Data Handling**: Pandas, NumPy, PyTorch `DataLoader` and `TensorDataset`
*   **Optimization**: Adam Optimizer with weight decay for regularization.
*   **Scheduling**: `ReduceLROnPlateau` scheduler to adaptively adjust the learning rate based on validation loss.

## Results

The model successfully learned to reconstruct the missing weather variables. Visualizations in the notebook (`Assessment.ipynb`) demonstrate the model's ability to track trends and impute values that are consistent with the surrounding temporal context.

*   **Sunshine & Radiation**: The model showed strong performance in reconstructing these highly correlated variables.
*   **Temperature**: Daily temperature fluctuations were accurately captured.

## Repository Structure

*   `Assessment.ipynb`: The main Jupyter Notebook containing the full implementation: data loading, visualization, model definition, training loop, and evaluation.
*   `test_set_nogaps.csv`: The final output of the model, containing the test dataset with all missing values imputed.
*   `training_set/`: Folder containing the training data (corrupted and uncorrupted for decades 0-2).
*   `test_set.csv`: The original corrupted test data (decade 3).
*   `Instructions.md`: Original assessment instructions.
*   `References.md`: List of resources and references used during the project.

---
*This work was completed as part of the MSc in Applied Computational Science and Engineering at Imperial College London.*

