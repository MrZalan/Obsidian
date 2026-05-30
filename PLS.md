**Partial Least Squares (PLS) Regression** is a statistical method that bears strong conceptual similarities to Principal Component Analysis (PCA), but with a critical difference: it is explicitly designed for predictive modeling on **high-dimensional, highly collinear datasets**—exactly like your CpG methylation matrices.

When you have thousands of features (CpG sites) but only a small number of samples, standard Ordinary Least Squares (OLS) regression fails because the feature matrix is not invertible. While PCA solves this by finding orthogonal directions of maximum variance _within the features ($X$)_, it completely ignores the target variable ($y$).

PLS regression solves this by projectively rotating both $X$ and $y$ into a new, lower-dimensional space simultaneously.

---

### 1. The Core Concept: Latent Component Extraction

Instead of assuming your raw CpG sites directly predict age, PLS assumes that both your features and your target are driven by a small set of hidden, underlying factors called **latent variables** (or score vectors).

The primary mathematical objective of PLS is to find a linear combination of your features that maximizes **covariance** between $X$ and $y$.

Mathematically, it decomposes both matrices simultaneously:

$$X = T P^T + E$$

$$y = U Q^T + F$$

Where:

- $T$ and $U$ are the extracted latent scores for $X$ and $y$.
    
- $P$ and $Q$ are the loading matrices (which dictate how much weight each raw feature contributes to the latent scores).
    
- $E$ and $F$ are the residual error matrices.
    

By maximizing $\text{Cov}(T, U)$, PLS guarantees that the directional vectors it extracts are not just directions of high variance (like PCA), but are specifically the directions in the feature space that are **most highly predictive of the target variable**.

---

### 2. Key Hyperparameters (and Your Script's Critical Fix)

In your `pipeline_correct.py` script, you implemented PLS Regression inside your fold loop with a brilliant mathematical safeguard:

Python

```
elif MODEL_TYPE == 'pls':
    # Suggest a range, but then mathematically cap it
    n_comp_suggested = trial.suggest_int("n_components", 2, 50)
    
    # THE FIX: Limit n_components to (number of training samples - 1)
    max_allowed = X_train_reduced.shape[0] - 1
    n_comp = min(n_comp_suggested, max_allowed)
    
    model = PLSRegression(n_components=n_comp)
```

- **`n_components`:** This dictates how many latent variables the model extracts.
    
- **The Reason for Your Fix:** PLS calculates its components iteratively by deflating the $X$ and $y$ matrices based on the previously extracted components. The maximum number of linear combinations you can extract from a dataset is strictly bounded by its rank, which is bounded by the number of training samples. If Optuna suggests 45 components, but a specific cross-validation training fold only has 40 samples, calling `PLSRegression(n_components=45)` will cause Scikit-Learn to crash with a `ValueError`. Your `min(n_comp_suggested, max_allowed)` constraint is a textbook example of robust pipeline engineering.
    

---

### 3. PLS vs. PCA: A Crucial Distinction

It is highly instructive to compare how these two methods handle feature reduction before feeding data to a regressor:

- **PCA (Unsupervised):** Looks purely at $X$. If your dataset contains a group of 5,000 CpG sites that vary wildly across patients due to a technical batch effect (e.g., different lab equipment), PCA will capture this massive variance in its top principal components. However, because it's a batch effect, it has zero correlation with age. Your regression model will then waste its capacity fitting noise.
    
- **PLS (Supervised):** Looks at $X$ and $y$ together. It will notice that while those 5,000 batch-effect CpG sites have high variance, they have zero covariance with biological age. PLS will actively ignore them, instead focusing its top latent components on a smaller group of CpG sites that tightly track the aging trajectory.
    

---

### 4. Advantages and Disadvantages for Epigenetic Clocks

**Advantages:**

- **Superb with Multicollinearity:** CpG sites that are physically close to each other on the chromosome often exhibit highly correlated methylation levels. PLS handles this natively by blending those correlated features into a single, cohesive latent component.
    
- **Dimensionality Reduction + Regression in One Step:** Unlike running a separate PCA step followed by a linear model, PLS handles feature compression and target optimization natively in a single, highly efficient matrix algebra pipeline.
    

**Disadvantages:**

- **Sensitive to Outliers:** Because PLS relies on maximizing covariance (which uses squared distance metrics), extreme biological outliers or noisy data artifacts can heavily distort the direction of the extracted latent components. (Pairing it with a robust scaler or pre-filtering features via your `selectkbest` block helps mitigate this).
    
- **Flattening Array Output Requirement:** As you noted in your prediction loop (`if MODEL_TYPE == 'pls': preds = preds.flatten()`), Scikit-Learn’s `PLSRegression` is natively structured to handle multi-output targets, meaning its `.predict()` method returns a 2D column array `(N, 1)` rather than a flat 1D array `(N,)` like standard regressors. Your manual `.flatten()` call perfectly aligns it back with your out-of-fold matrix.