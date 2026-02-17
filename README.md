# 📘 Assignment-1  
## Learn Probability Density Functions using Roll-Number-Parameterized Non-Linear Model

---

## 📌 Objective
The objective of this assignment is to learn the parameters of a probability density function (PDF) after applying a roll-number-based non-linear transformation on real-world air quality data.

The NO₂ pollutant concentration is used as the feature variable and transformed into a new variable before fitting a Gaussian probability density function.

---

## 📂 Dataset
**India Air Quality Dataset (Kaggle)**  
https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data

Feature used:
- **NO₂ concentration (x)**

---

## ⚙️ Methodology

###  Step-1: Non-Linear Transformation

Each value of NO₂ (x) is transformed into a new variable \(z\) using:

z = Tr(x) = x + a_r sin(b_r x)

where:

a_r = 0.05 × (r mod 7)  
b_r = 0.3 × (r mod 5 + 1)

Here,
- r = University Roll Number
- mod = remainder operator

For this submission:

a_r = 0.1  
b_r = 1.5

---

###  Step-2: Probability Density Function Learning

The transformed variable z is modeled using a Gaussian-type probability density function:

p̂(z) = c * exp( -λ (z − μ)² )

where parameters to be learned are:

- μ → Mean of distribution  
- λ → Controls spread (related to variance)  
- c → Normalization constant

---

## 🧠 Parameter Estimation Technique

Parameters were estimated using **Maximum Likelihood Estimation (MLE)**.

For a Gaussian distribution:

μ = mean(z)

σ² = variance(z)

λ = 1 / (2σ²)

c = 1 / √(2πσ²)

This method provides a closed-form optimal solution without iterative optimization.

---

## 🛠️ Technologies Used

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib

---

## ▶️ How to Run

1. Open the notebook in Google Colab or Jupyter.
2. Download and load the dataset.
3. Run all cells sequentially.
4. Transformation and parameter estimation will execute automatically.
5. Final learned parameters will be printed.

---

## 📊 Output

The program computes:

- Transformed variable z
- Estimated parameters:
  - μ (mean)
  - λ (spread parameter)
  - c (normalization constant)

---

## 📊 Results obtained

Estimated Parameters:
- mu = 22.998973699706116
- lambda = 0.0016906264207699482
- c = 0.02319791162097553
