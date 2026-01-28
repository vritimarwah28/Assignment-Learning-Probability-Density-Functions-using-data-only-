# Assignment-2 
# Learning Probability Density Functions using GANs

## Overview
This repository contains the solution for the assignment **“Learning Probability Density Functions using data only”**.  
The objective of this assignment is to learn an **unknown probability density function** of a transformed random variable using a **Generative Adversarial Network (GAN)**.

---

## Dataset
- **Feature used:** NO₂ (Nitrogen Dioxide) concentration  
- **Dataset:** India Air Quality Dataset (Kaggle)  
- **File used:** `data.csv`  
- Only the `no2` column is used for this assignment.

---

## Data Transformation
Each NO₂ value \( x \) is transformed using the following equation:

\[
z = x + a_r \sin(b_r x)
\]

Where:
- \( a_r = 0.5 \times (r \mod 7) \)
- \( b_r = 0.3 \times (r \mod 5 + 1) \)
- \( r \) is the university roll number

This transformation introduces non-linearity, making the probability distribution of \( z \) unknown.

---

## Methodology

### Step 1: Data Preprocessing
- The dataset is loaded using pandas.
- Non-numeric and missing values are removed.
- The transformation function is applied directly to NO₂ values.

---

### Step 2: GAN Architecture

#### Generator
- Input: Random noise sampled from \( N(0,1) \)
- Fully connected layers with LeakyReLU activation
- Output: Generated samples \( z_f \)

#### Discriminator
- Input: Real samples \( z \) and generated samples \( z_f \)
- Fully connected layers with LeakyReLU activation
- Sigmoid output to classify real and fake samples

---

### Step 3: Training Process
- Binary Cross Entropy loss is used.
- Adam optimizer is used for both generator and discriminator.
- The generator and discriminator are trained alternately.
- No parametric probability distribution is assumed.

---

### Step 4: PDF Approximation
- After training, a large number of samples are generated from the generator.
- The probability density function is estimated using:
  - Histogram density estimation
  - Kernel Density Estimation (KDE)

---

## Results

### Result Table

| Component | Description |
|--------|------------|
| Real Data | Transformed variable \( z \) |
| Generated Data | GAN generated samples |
| PDF Estimation | Histogram and KDE comparison |

---

### Result Graph
- Histogram represents the density of real transformed samples.
- KDE curve represents the density learned by the GAN.
- The generated distribution closely follows the real data distribution.

(The plot can be seen in the notebook output.)

---

## Observations
- The GAN captures the major modes of the real data distribution.
- Minor deviations are observed near the tails.
- Training remains stable with expected fluctuations in loss values.
- Loss values vary across runs due to random initialization and noise input.

---

## How to Run
1. Open the notebook in Google Colab
2. Upload the dataset file (`data.csv`)
3. Run all cells sequentially
4. Observe the training output and final PDF plot

---

## Conclusion
This assignment demonstrates that a GAN can successfully learn an unknown probability density function using only sample data, without assuming any predefined analytical form.

---

## Author
- Name: Vriti Marwaha
- Roll Number: 102313063
