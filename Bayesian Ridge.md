**Bayesian Ridge Regression** is an approach to linear regression that frames parameter estimation through the lens of Bayesian inference.

In standard Ordinary Least Squares (OLS) regression, the model searches for a single set of coefficients ($\mathbf{w}$) that minimizes the sum of squared residuals. If you have highly correlated features (like nearby CpG methylation sites), OLS becomes highly unstable, resulting in massive coefficient weights that overfit the training data. Standard Ridge regression solves this by introducing a fixed penalty parameter ($\alpha$) to shrink these weights.

Bayesian Ridge takes this a step further: instead of treating the model weights $\mathbf{w}$ and the regularization parameter as fixed, unknown constants, it treats them as **random variables drawn from probability distributions**.

---

### 1. The Mathematical Framework

Bayesian Ridge assumes that the target variable $y$ is wrapped in Gaussian noise:

$$y = \mathbf{w}^T X + \epsilon$$

Where the noise $\epsilon$ follows a normal distribution with a mean of zero and a variance controlled by a precision parameter $\beta$:

$$\epsilon \sim \mathcal{N}(0, \beta^{-1})$$

To find the weights, we introduce a **prior probability distribution** over $\mathbf{w}$. We assume the weights are drawn from a spherical Gaussian distribution centered at zero, controlled by a precision parameter $\alpha$:

$$p(\mathbf{w} \mid \alpha) = \mathcal{N}(\mathbf{w} \mid 0, \alpha^{-1}\mathbf{I})$$

Using **Bayes' Theorem**, the model combines this prior distribution with the likelihood of your observed training data to calculate the **posterior distribution** of the weights:

$$p(\mathbf{w} \mid y, \alpha, \beta) \propto p(y \mid \mathbf{w}, \beta) \, p(\mathbf{w} \mid \alpha)$$

Because both the prior and the likelihood are Gaussian, the posterior distribution is also Gaussian. Instead of outputting a single point estimate for each feature's weight, a Bayesian Ridge model estimates a **mean vector** (the most likely weight values) and a **covariance matrix** (which quantifies the model's uncertainty about those weights).

---

### 2. Hyperparameters and Dynamic Tuning

In classical Ridge regression, you have to find the optimal regularization penalty ($\alpha$) yourself using an iterative grid search or cross-validation (like `RidgeCV`).

Bayesian Ridge eliminates this manual search. It treats $\alpha$ (the precision of the weights) and $\beta$ (the precision of the noise) as parameters to be estimated directly from the data during training. It does this by assuming they are drawn from a **Gamma distribution**, which requires four hyperparameters (`alpha_1`, `alpha_2`, `lambda_1`, and `lambda_2`).

In your `pipeline_correct.py` script, you optimize these exact prior parameters inside your Optuna objective function:

Python

```
elif MODEL_TYPE == 'bayesian_ridge':
    alpha_1 = trial.suggest_float("alpha_1", 1e-8, 1e-3, log=True)
    lambda_1 = trial.suggest_float("lambda_1", 1e-8, 1e-3, log=True)
    model = BayesianRidge(alpha_1=alpha_1, lambda_1=lambda_1, max_iter=500)
```

- **`alpha_1` and `alpha_2` (Default: `1e-6`):** Shape and rate parameters for the Gamma prior over the regularizer $\alpha$.
    
- **`lambda_1` and `lambda_2` (Default: `1e-6`):** Shape and rate parameters for the Gamma prior over the noise precision $\beta$.
    

By setting these parameters to tiny values (like your log-uniform search from `1e-8` to `1e-3`), you are constructing **non-informative priors**. This tells the model: _"I don't have strong preconceived biases about how noisy the data is or how small the weights should be. Figure it out dynamically based on the dataset."_ During the fitting process, the algorithm iteratively updates $\alpha$ and $\beta$ until they maximize the log-marginal likelihood.

---

### 3. Advantages of Bayesian Ridge

- **Automatic Regularization:** It tunes its own regularization strength on the fly. If your data is highly noisy, $\alpha$ automatically increases to shrink the weights and prevent overfitting. If the data has a clean signal, $\alpha$ decreases to let the model capture subtler patterns.
    
- **Handles Multicollinearity Well:** Like standard Ridge regression, the Gaussian prior prevents coefficients from blowing up when features are highly correlated (a frequent challenge with high-dimensional data).
    
- **Quantifies Uncertainty:** Because it estimates a full posterior distribution for the weights, you can compute prediction intervals. This means the model doesn't just tell you a predicted output value—it can quantify _how certain_ it is about that specific prediction.
    

### 4. Comparison to Automatic Relevance Determination (ARD)

It is helpful to contrast this with **ARDRegression** (which you also have included as a configuration option in your script).

While Bayesian Ridge assumes all weights are drawn from a _single_ global distribution controlled by one parameter $\alpha$, ARD assigns a _unique_ $\alpha_i$ to every individual feature. This makes ARD behave more like a Bayesian version of **Lasso**, dropping uninformative features completely to enforce sparsity, whereas Bayesian Ridge keeps all features but shrinks their influence smoothly (behaving like **Ridge**).