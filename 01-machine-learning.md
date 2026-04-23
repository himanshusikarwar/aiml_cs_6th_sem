# Machine Learning — MU Sem 6 AIML (CSC601)

> **Paper pattern:** 80 marks, 3 hrs. Q1 compulsory (5×4m, attempt any 4). Attempt any 3 of Q2-Q6 (20m each).
> **This file has:** Syllabus map + 30 most-repeated questions with model answers + 8 fully worked numericals + diagrams + cheat sheet.

---

## 0. Syllabus Snapshot (CSC601 Rev-2019)

| Module | Topic | Hours | Typical marks in paper |
|---|---|---|---|
| 1 | Introduction to ML | 4 | 4-10 |
| 2 | Learning with Regression & Trees (math foundations) | 8 | 10-20 |
| 3 | Learning with Classification (SVM, Bayes, kNN) | 8 | 10-20 |
| 4 | Learning with Clustering | 6 | 10-15 |
| 5 | Dimensionality Reduction | 4 | 5-10 |
| 6 | Neural Networks & Reinforcement Learning | 8 | 10-20 |

### Topics that appear EVERY YEAR (memorize these — 40+ marks guaranteed)

1. **Types of ML** + differences between Supervised/Unsupervised/Reinforcement — `[4m]`
2. **Steps in developing ML application** — `[4m]`
3. **Confusion matrix + Precision/Recall/F1** numerical — `[5-10m]`
4. **Decision Tree using ID3** — numerical `[10m]`
5. **SVM with kernel trick** — theory `[10m]`
6. **Naive Bayes classifier** numerical `[10m]`
7. **K-means clustering** numerical `[10m]`
8. **PCA** — theory + numerical `[10m]`
9. **Backpropagation** — derivation/example `[10m]`
10. **Bias-Variance tradeoff / Overfitting-Underfitting** `[5-10m]`

---

## Module 1 — Introduction to Machine Learning

### Q1.1 Define Machine Learning. Explain its types with examples. `[5m]` `[HOT]`

**Definition (Tom Mitchell, 1997):**
> "A computer program is said to learn from experience **E** with respect to some class of tasks **T** and performance measure **P**, if its performance at tasks in T, as measured by P, improves with experience E."

In simpler words, ML is the study of algorithms that improve automatically through experience and by the use of data, without being explicitly programmed.

**Types of Machine Learning:**

```
                    Machine Learning
                          |
        -------------------------------------------
        |            |              |             |
   Supervised   Unsupervised  Semi-Supervised  Reinforcement
   Learning      Learning        Learning        Learning
```

| Type | Data used | Goal | Example |
|---|---|---|---|
| **Supervised** | Labelled (X, Y) | Predict Y for new X | Spam detection, House price prediction |
| **Unsupervised** | Unlabelled (X only) | Find patterns/structure | Customer segmentation, Anomaly detection |
| **Semi-supervised** | Few labelled + many unlabelled | Use unlabelled to boost accuracy | Web page classification |
| **Reinforcement** | Agent + Environment + Reward | Maximize cumulative reward | Game playing (AlphaGo), Robotics |

**Examples (write one each):**

- *Supervised (Classification):* Email spam/ham — input: email text features; output: 0 or 1.
- *Supervised (Regression):* Predict house price from area, bedrooms, location.
- *Unsupervised (Clustering):* Group customers by purchase behavior (K-means).
- *Reinforcement:* A robot learning to walk — falls (negative reward) or walks (positive reward).

---

### Q1.2 List and explain the steps in designing a Machine Learning application/system. `[5-10m]` `[HOT]`

A well-structured ML pipeline has **7 steps**:

```
Data Collection → Data Preparation → Feature Selection → Model Selection
                                                              |
 Deployment ← Evaluation ← Training ←---------------------------
```

1. **Problem Definition / Data Collection**
   - Decide the task (classification/regression/clustering).
   - Gather data from sensors, databases, APIs, web scraping, etc.
   - Example: For spam detection, collect 10,000 emails labelled spam/ham.

2. **Data Preparation (Preprocessing)**
   - Handle missing values (mean/median imputation or drop).
   - Remove duplicates and outliers.
   - Encode categorical variables (one-hot encoding / label encoding).
   - Normalize/standardize numerical features (min-max or z-score).

3. **Feature Selection & Engineering**
   - Select the most informative attributes (e.g., using correlation, chi-square, info gain).
   - Create new features from existing ones (e.g., BMI from height+weight).
   - Dimensionality reduction (PCA, LDA) if features > 50.

4. **Choose a Model**
   - Based on problem: Linear/Logistic Regression, Decision Tree, SVM, Neural Network, etc.
   - Consider: data size, interpretability, training time, accuracy.

5. **Train the Model**
   - Split data into Training (70%), Validation (15%), Test (15%) sets.
   - Fit the model on training data; tune hyperparameters on validation set (Grid Search / Random Search / K-Fold CV).

6. **Evaluate the Model**
   - Classification: Accuracy, Precision, Recall, F1, ROC-AUC, Confusion Matrix.
   - Regression: MAE, MSE, RMSE, R².
   - Check for overfitting: compare train vs test error.

7. **Deploy & Monitor**
   - Serialize model (Pickle/ONNX), deploy as REST API / on-device.
   - Monitor for **data drift** and **concept drift**; retrain periodically.

---

### Q1.3 Explain the Confusion Matrix. Define Accuracy, Precision, Recall, F1-Score, and Specificity. Numerical. `[10m]` `[HOT]` `[NUM]`

**Confusion Matrix (Binary Classification):**

|                  | Predicted: Positive | Predicted: Negative |
|------------------|---------------------|---------------------|
| **Actual: Positive** | True Positive (TP)  | False Negative (FN) |
| **Actual: Negative** | False Positive (FP) | True Negative (TN)  |

**Formulas:**

\[
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}
\]

\[
\text{Precision} = \frac{TP}{TP + FP} \qquad \text{(Of all predicted positives, how many are correct?)}
\]

\[
\text{Recall (Sensitivity, TPR)} = \frac{TP}{TP + FN} \qquad \text{(Of all actual positives, how many did we catch?)}
\]

\[
\text{F1-Score} = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}} \qquad \text{(Harmonic mean)}
\]

\[
\text{Specificity (TNR)} = \frac{TN}{TN + FP}
\]

\[
\text{Error Rate} = 1 - \text{Accuracy}
\]

**Worked Numerical:**
A classifier tested on 200 samples gives the confusion matrix:

|          | Pred +ve | Pred -ve |
|----------|----------|----------|
| **Actual +ve** | 80 | 20 |
| **Actual -ve** | 10 | 90 |

Compute all metrics.

- TP = 80, FN = 20, FP = 10, TN = 90.
- Accuracy = (80+90)/200 = **170/200 = 0.85 (85%)**
- Precision = 80/(80+10) = **80/90 = 0.889 (88.9%)**
- Recall = 80/(80+20) = **80/100 = 0.80 (80%)**
- F1 = 2·(0.889·0.80)/(0.889+0.80) = 2·0.711/1.689 = **0.842 (84.2%)**
- Specificity = 90/(90+10) = **0.90 (90%)**
- Error Rate = 1 − 0.85 = **0.15**

**When to use which:**
- **Precision** matters when FP is costly (e.g., flagging a legitimate email as spam).
- **Recall** matters when FN is costly (e.g., missing a cancer diagnosis).
- **F1** when you need a balance and classes are imbalanced.

---

### Q1.4 Explain Bias, Variance, Underfitting and Overfitting. How to avoid overfitting? `[10m]` `[HOT]` `[DIA]`

**Definitions:**

- **Bias:** Error from erroneous assumptions. High-bias model is too simple and **underfits** (e.g., linear model on non-linear data).
- **Variance:** Error from sensitivity to small fluctuations in training data. High-variance model **overfits** (memorizes noise).

**The Bias-Variance Tradeoff:**

\[
\text{Total Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Error}
\]

```
Error
  |                                Total Error
  |  *                            /
  |   *                         *
  |    *      Variance        *
  |     *        /          *
  |      *      *         *
  |       *   *        *
  |         *       *
  |       *   *  *        Bias²
  |     *       *    *
  |__Bias²______Variance_______> Model Complexity
      (Simple)            (Complex)
     Underfit              Overfit
```

**Underfitting vs Overfitting:**

| Aspect | Underfitting | Overfitting |
|---|---|---|
| Training error | High | Very low |
| Test error | High | High |
| Model complexity | Too low | Too high |
| Bias | High | Low |
| Variance | Low | High |
| Remedy | Use richer model, add features | Regularization, more data, simpler model |

**Techniques to avoid overfitting:**

1. **More training data** — best cure.
2. **Cross-validation** (K-fold CV) to tune hyperparameters.
3. **Regularization**: L1 (Lasso) adds \(\lambda \sum |w_i|\), L2 (Ridge) adds \(\lambda \sum w_i^2\) to loss.
4. **Early stopping** in iterative algorithms (stop when validation error rises).
5. **Dropout** (in neural networks) — randomly zero out neurons during training.
6. **Pruning** (in decision trees) — chop low-info-gain branches.
7. **Ensemble methods** (Bagging, Random Forest) — average out variance.
8. **Reduce feature count** (PCA, feature selection).
9. **Data augmentation** (rotate/flip images, synonym-swap text).

---

### Q1.5 Issues / Challenges in Machine Learning. `[4-5m]`

1. **Insufficient training data** — ML needs huge amounts of data; quality/quantity matters.
2. **Poor quality data** — missing values, outliers, wrong labels corrupt learning.
3. **Non-representative training data** — sampling bias (e.g., training on one demographic).
4. **Irrelevant features** — "Garbage in, garbage out". Feature engineering is crucial.
5. **Overfitting / Underfitting** (explained above).
6. **Curse of dimensionality** — too many features → exponential data need.
7. **Model interpretability** — deep nets are "black boxes"; hard in healthcare/finance.
8. **Concept drift / Data drift** — real-world data distribution changes over time.
9. **Bias & Fairness** — models inherit bias from training data (e.g., COMPAS, facial recognition).
10. **Computational cost** — training deep models on GPU is expensive.

---

### Q1.6 Applications of Machine Learning. `[4m]`

- **Healthcare:** Cancer detection from MRI/X-ray (CNN), drug discovery.
- **Finance:** Fraud detection, credit scoring, algorithmic trading.
- **E-commerce:** Recommendation systems (Amazon, Netflix collaborative filtering).
- **NLP:** Sentiment analysis, translation (Google Translate), chatbots (GPT).
- **Vision:** Face recognition, self-driving cars (Tesla autopilot), OCR.
- **Speech:** Siri, Alexa, Google Assistant.
- **Gaming:** AlphaGo, DeepMind Atari agents.
- **Agriculture:** Crop disease detection, yield prediction.
- **Manufacturing:** Predictive maintenance.
- **Security:** Spam filtering, intrusion detection.

---

## Module 2 — Learning with Regression

### Q2.1 Explain Simple Linear Regression. Derive the Least Squares estimate. `[10m]` `[HOT]` `[DERIVE]`

**Definition:** Linear Regression models the relationship between a dependent variable \(y\) and one independent variable \(x\) as:

\[
\hat{y} = \beta_0 + \beta_1 x
\]

where \(\beta_0\) = intercept, \(\beta_1\) = slope.

**Goal:** Find \(\beta_0, \beta_1\) that minimize the **Sum of Squared Errors (SSE)**:

\[
J(\beta_0, \beta_1) = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 = \sum_{i=1}^{n}(y_i - \beta_0 - \beta_1 x_i)^2
\]

**Derivation (Ordinary Least Squares — OLS):**

Take partial derivatives and set to 0.

\[
\frac{\partial J}{\partial \beta_0} = -2 \sum (y_i - \beta_0 - \beta_1 x_i) = 0
\]

\[
\frac{\partial J}{\partial \beta_1} = -2 \sum x_i (y_i - \beta_0 - \beta_1 x_i) = 0
\]

Solving the two normal equations:

\[
\boxed{\beta_1 = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2} = \frac{\text{Cov}(x, y)}{\text{Var}(x)}}
\]

\[
\boxed{\beta_0 = \bar{y} - \beta_1 \bar{x}}
\]

**Worked numerical:**
Given: \(x = [1, 2, 3, 4, 5]\), \(y = [2, 4, 5, 4, 5]\). Find the regression line.

- \(\bar{x} = 3\), \(\bar{y} = 4\).
- \((x_i - \bar{x}): [-2, -1, 0, 1, 2]\)
- \((y_i - \bar{y}): [-2, 0, 1, 0, 1]\)
- Numerator = (-2)(-2) + (-1)(0) + (0)(1) + (1)(0) + (2)(1) = 4 + 0 + 0 + 0 + 2 = **6**
- Denominator = 4 + 1 + 0 + 1 + 4 = **10**
- \(\beta_1 = 6/10 = 0.6\)
- \(\beta_0 = 4 - 0.6 \cdot 3 = 2.2\)

**Regression line: \(\hat{y} = 2.2 + 0.6 x\)**

Predict for x=6: \(\hat{y} = 2.2 + 3.6 = 5.8\).

**Goodness of fit — R² (coefficient of determination):**

\[
R^2 = 1 - \frac{SS_{res}}{SS_{tot}}, \quad R^2 \in [0, 1]
\]

R² = 1 → perfect fit; R² = 0 → model no better than mean.

---

### Q2.2 Explain Logistic Regression. How does it differ from Linear Regression? `[10m]` `[HOT]`

**Definition:** Logistic Regression is a **classification** algorithm that models the probability that an input belongs to class 1 using the **sigmoid function**.

\[
P(y=1 \mid x) = \sigma(z) = \frac{1}{1 + e^{-z}}, \quad \text{where } z = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n
\]

**Sigmoid curve:**

```
   P(y=1)
    1 |           . ─ ─ ─ ─ ─ ─
      |        .
  0.5 |─ ─ ─ .─ ─ ─ ─ ─ ─ ─ ─ ─ (threshold)
      |     .
    0 |_ _._______________________ z
         (z=0 → P=0.5)
```

**Decision rule:** Predict class 1 if \(P(y=1) \geq 0.5\) (i.e., \(z \geq 0\)).

**Loss function: Binary Cross-Entropy**

\[
J(\beta) = -\frac{1}{n}\sum_{i=1}^{n} \left[ y_i \log(\hat{p}_i) + (1 - y_i) \log(1 - \hat{p}_i) \right]
\]

Trained using **Gradient Descent** (no closed form).

**Differences:**

| Linear Regression | Logistic Regression |
|---|---|
| Output: continuous value | Output: probability [0,1] → class |
| Used for regression | Used for classification |
| Cost: MSE | Cost: Cross-entropy (log loss) |
| No activation | Sigmoid activation |
| Assumes linearity between x and y | Assumes linearity between x and log-odds |
| Sensitive to outliers | Less sensitive |

**Log-odds (logit):**

\[
\log\!\left(\frac{p}{1-p}\right) = \beta_0 + \beta_1 x_1 + \dots + \beta_n x_n
\]

---

### Q2.3 Explain Gradient Descent. Compare Batch, Stochastic, and Mini-Batch GD. `[10m]`

**Gradient Descent** is an iterative optimization algorithm to find the minimum of a differentiable cost function \(J(\beta)\) by moving in the direction of the **negative gradient**.

**Update rule:**

\[
\beta_j := \beta_j - \alpha \frac{\partial J(\beta)}{\partial \beta_j}
\]

where \(\alpha\) = **learning rate** (hyperparameter).

**Algorithm:**
1. Initialize weights randomly (or zeros).
2. Compute gradient of cost w.r.t. each weight.
3. Update weights using the formula.
4. Repeat until convergence (gradient ≈ 0 or max iterations reached).

**Visualization:**

```
J(β)
  |
  |   *
  |     *
  |       *     ← Start
  |         *
  |       .   *
  |      ·      *
  |     ·    Gradient descent
  |    ·         *
  |   ·            *
  |______ ↓ __________→ β
       Minimum
```

**Variants:**

| Type | Data per update | Pros | Cons |
|---|---|---|---|
| **Batch GD** | All n samples | Stable, true gradient | Slow on big data |
| **Stochastic GD (SGD)** | 1 sample | Very fast, escapes local min | Noisy, unstable |
| **Mini-Batch GD** | m samples (32, 64, 128) | Fast + stable | Must tune m |

**Learning rate tuning:**
- Too small → slow convergence.
- Too large → overshoots, may diverge.
- Best practice: start 0.01, use learning-rate decay.

**Advanced optimizers:** Momentum, AdaGrad, RMSProp, **Adam** (combines momentum + adaptive LR).

---

## Module 3 — Learning with Trees (Decision Trees & Ensembles)

### Q3.1 Decision Tree using ID3 algorithm. Build a tree for the PlayTennis dataset. `[10m]` `[HOT]` `[NUM]`

**ID3 (Iterative Dichotomiser 3)** uses **Information Gain** (based on Entropy) to split nodes.

**Entropy** measures impurity:

\[
H(S) = -\sum_{i=1}^{c} p_i \log_2 p_i
\]

**Information Gain** of attribute A on set S:

\[
IG(S, A) = H(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} H(S_v)
\]

**Algorithm:**
1. Compute entropy of entire dataset S.
2. For each attribute, compute IG.
3. Select attribute with **highest IG** as root.
4. Split data on that attribute; recurse on each branch.
5. Stop when all samples in a node belong to one class (pure) or no more attributes.

**Numerical — PlayTennis dataset (14 samples):**

| Day | Outlook  | Temp | Humidity | Wind   | Play |
|-----|----------|------|----------|--------|------|
| 1   | Sunny    | Hot  | High     | Weak   | No   |
| 2   | Sunny    | Hot  | High     | Strong | No   |
| 3   | Overcast | Hot  | High     | Weak   | Yes  |
| 4   | Rain     | Mild | High     | Weak   | Yes  |
| 5   | Rain     | Cool | Normal   | Weak   | Yes  |
| 6   | Rain     | Cool | Normal   | Strong | No   |
| 7   | Overcast | Cool | Normal   | Strong | Yes  |
| 8   | Sunny    | Mild | High     | Weak   | No   |
| 9   | Sunny    | Cool | Normal   | Weak   | Yes  |
| 10  | Rain     | Mild | Normal   | Weak   | Yes  |
| 11  | Sunny    | Mild | Normal   | Strong | Yes  |
| 12  | Overcast | Mild | High     | Strong | Yes  |
| 13  | Overcast | Hot  | Normal   | Weak   | Yes  |
| 14  | Rain     | Mild | High     | Strong | No   |

**Step 1 — Entropy of target (Play):** Yes=9, No=5.

\[
H(S) = -\frac{9}{14}\log_2\frac{9}{14} - \frac{5}{14}\log_2\frac{5}{14} = 0.940
\]

**Step 2 — IG(Outlook):**
- Sunny (5 samples): 2 Yes, 3 No. \(H = -\frac{2}{5}\log_2\frac{2}{5} - \frac{3}{5}\log_2\frac{3}{5} = 0.971\)
- Overcast (4 samples): 4 Yes, 0 No. \(H = 0\) (pure!)
- Rain (5 samples): 3 Yes, 2 No. \(H = 0.971\)

\[
IG(\text{Outlook}) = 0.940 - \left[\frac{5}{14}(0.971) + \frac{4}{14}(0) + \frac{5}{14}(0.971)\right] = 0.940 - 0.694 = \mathbf{0.246}
\]

**Step 3 — Repeat for other attributes:**
- IG(Humidity) = 0.151
- IG(Wind) = 0.048
- IG(Temperature) = 0.029

**Step 4 — Outlook has highest IG → root node.**

Branches:
- **Overcast** → pure "Yes" (leaf node).
- **Sunny** → recurse on {D1, D2, D8, D9, D11}.
- **Rain** → recurse on {D4, D5, D6, D10, D14}.

**For Sunny subset** (2 Yes, 3 No → H=0.971):
- IG(Humidity) = 0.971 (pure split: High→No, Normal→Yes) → **highest**, pick Humidity.

**For Rain subset** (3 Yes, 2 No → H=0.971):
- IG(Wind) = 0.971 (Weak→Yes, Strong→No) → pick Wind.

**Final tree:**

```
                  Outlook
                /    |    \
            Sunny  Overcast  Rain
             |       |        |
         Humidity   YES      Wind
          /   \             /    \
       High  Normal      Weak  Strong
        |      |          |      |
        NO    YES         YES    NO
```

---

### Q3.2 Difference between ID3, C4.5 and CART. `[5m]`

| Feature | ID3 | C4.5 | CART |
|---|---|---|---|
| Splitting criterion | Information Gain | **Gain Ratio** | **Gini Index** |
| Data types | Categorical only | Both | Both |
| Handles missing values | No | Yes | Yes |
| Output | Multi-way tree | Multi-way tree | **Binary** tree |
| Pruning | No | Error-based pruning | Cost-complexity pruning |
| Regression? | No | No | **Yes** (regression trees) |

**Gini Index (used by CART):**

\[
Gini(S) = 1 - \sum_{i=1}^{c} p_i^2
\]

**Gain Ratio (used by C4.5):**

\[
\text{GainRatio}(S, A) = \frac{IG(S, A)}{\text{SplitInfo}(S, A)}
\]

Gain Ratio penalizes attributes with many values (fixes ID3's bias toward attributes like "Day ID").

---

### Q3.3 Explain Random Forest. `[5-10m]`

**Random Forest** = ensemble of Decision Trees trained via **Bagging** with extra randomness.

**Algorithm:**
1. Draw N bootstrap samples (random sampling with replacement) from training data.
2. For each sample, train a decision tree, but at each split, consider only a **random subset of features** (typically \(\sqrt{p}\) for classification, \(p/3\) for regression).
3. Combine predictions:
   - Classification → **majority vote**.
   - Regression → **average**.

**Advantages:**
- Reduces overfitting (averages high-variance trees).
- Handles missing values and categorical features.
- Gives feature importance scores.
- Works well without much tuning.

**Disadvantages:**
- Less interpretable than a single tree.
- Slow on very large datasets.

---

### Q3.4 Explain AdaBoost algorithm. `[10m]`

**AdaBoost (Adaptive Boosting)** combines many **weak learners** (usually decision stumps — 1-level trees) sequentially, each focusing on the mistakes of the previous one.

**Algorithm:**

1. Initialize weights \(w_i = 1/n\) for each sample.
2. For t = 1 to T:
   a. Train weak learner \(h_t\) on weighted data.
   b. Compute weighted error: \(\epsilon_t = \sum w_i \cdot \mathbb{1}[h_t(x_i) \neq y_i]\).
   c. Compute classifier weight: \(\alpha_t = \frac{1}{2} \ln\!\left(\frac{1 - \epsilon_t}{\epsilon_t}\right)\).
   d. Update weights:
      - Misclassified: \(w_i \leftarrow w_i \cdot e^{\alpha_t}\) (↑)
      - Correctly classified: \(w_i \leftarrow w_i \cdot e^{-\alpha_t}\) (↓)
   e. Normalize weights so they sum to 1.
3. Final classifier: \(H(x) = \text{sign}\left(\sum_t \alpha_t h_t(x)\right)\).

**Intuition:** Misclassified points get more attention; subsequent learners try harder on them.

**Bagging vs Boosting:**

| Bagging (Random Forest) | Boosting (AdaBoost, XGBoost) |
|---|---|
| Parallel training | Sequential training |
| Equal vote for each tree | Weighted vote |
| Reduces variance | Reduces bias |
| Base learners: high-variance (deep trees) | Base learners: weak (stumps) |

---

## Module 4 — Learning with Classification

### Q4.1 Support Vector Machine (SVM). Explain hyperplane, margin, and kernel trick. `[10m]` `[HOT]` `[DIA]`

**Goal:** Find a hyperplane that **maximally separates** classes with the largest **margin**.

**Hyperplane** in n-dimensional space:
\[
\mathbf{w} \cdot \mathbf{x} + b = 0
\]

**Support Vectors** = closest points to the hyperplane. Margin = 2/‖w‖.

```
   Class +1
    o   o
      o     .─── margin ───.
         o                   .
 - - - - - - - - - - - - - - - - -   ← hyperplane  w·x + b = 0
         x                    .
        x    x              .
      x                   .
   Class -1         ← support vectors (on dashed lines)
```

**Optimization (Hard Margin):**

\[
\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|^2 \quad \text{subject to} \quad y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \geq 1, \, \forall i
\]

**Soft Margin** (allows some misclassification with slack \(\xi_i\)):

\[
\min \frac{1}{2}\|\mathbf{w}\|^2 + C \sum \xi_i, \quad y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \geq 1 - \xi_i
\]

**C** = regularization. Large C → less misclassification allowed (may overfit). Small C → wider margin (may underfit).

**Kernel Trick:**
When data is not linearly separable, map it to higher-dimensional space using \(\phi(x)\). We don't compute \(\phi\) explicitly — we use a **kernel function** \(K(x_i, x_j) = \phi(x_i) \cdot \phi(x_j)\).

| Kernel | Formula | When to use |
|---|---|---|
| Linear | \(K(x_i, x_j) = x_i \cdot x_j\) | Linearly separable |
| Polynomial | \((x_i \cdot x_j + c)^d\) | Image processing |
| RBF (Gaussian) | \(\exp(-\gamma \|x_i - x_j\|^2)\) | Default, most flexible |
| Sigmoid | \(\tanh(\alpha x_i \cdot x_j + c)\) | Neural net-like |

**Advantages:** Effective in high dimensions, memory efficient (only SVs), versatile (kernels).
**Disadvantages:** Slow on large datasets, hard to tune C and γ, no probabilities natively.

---

### Q4.2 Naive Bayes classifier — theory + numerical. `[10m]` `[HOT]` `[NUM]`

**Bayes' Theorem:**

\[
P(C \mid X) = \frac{P(X \mid C) \cdot P(C)}{P(X)}
\]

**"Naive" assumption:** All features are conditionally independent given the class.

\[
P(C \mid x_1, x_2, \dots, x_n) \propto P(C) \prod_{i=1}^n P(x_i \mid C)
\]

**Classification rule:**
\[
\hat{C} = \arg\max_C P(C) \prod_i P(x_i \mid C)
\]

**Numerical (PlayTennis):**
Predict if we should Play on a new day: Outlook=Sunny, Temp=Cool, Humidity=High, Wind=Strong.

From the 14-sample dataset (9 Yes, 5 No):

- P(Yes) = 9/14 = 0.643
- P(No) = 5/14 = 0.357

**Conditional probabilities (for "Yes"):**
- P(Sunny | Yes) = 2/9
- P(Cool | Yes) = 3/9
- P(High | Yes) = 3/9
- P(Strong | Yes) = 3/9

**For "No":**
- P(Sunny | No) = 3/5
- P(Cool | No) = 1/5
- P(High | No) = 4/5
- P(Strong | No) = 3/5

**Multiply:**

\[
P(\text{Yes} \mid X) \propto 0.643 \times \tfrac{2}{9} \times \tfrac{3}{9} \times \tfrac{3}{9} \times \tfrac{3}{9} = 0.643 \times 0.00823 = 0.00529
\]

\[
P(\text{No} \mid X) \propto 0.357 \times \tfrac{3}{5} \times \tfrac{1}{5} \times \tfrac{4}{5} \times \tfrac{3}{5} = 0.357 \times 0.0576 = 0.02057
\]

**Since P(No|X) > P(Yes|X) → predict "No" (Don't Play).**

Normalize if probabilities needed:
- P(Yes|X) = 0.00529/(0.00529+0.02057) = **20.5%**
- P(No|X) = 0.02057/0.02586 = **79.5%**

**Laplace Smoothing** (to avoid P=0 when a feature value is unseen):

\[
P(x_i \mid C) = \frac{\text{count}(x_i, C) + 1}{\text{count}(C) + k}
\]

where k = number of distinct values of that feature.

**Advantages:** Fast, works with small data, handles many features, good for text (spam, sentiment).
**Disadvantages:** Independence assumption rarely holds, poorly calibrated probabilities.

---

### Q4.3 k-Nearest Neighbors (KNN). `[5-10m]`

**Algorithm:**
1. Store all training samples (lazy learner — no training step).
2. For a new point x, compute distance to every training point.
3. Pick the **k** closest points.
4. Classification → majority vote. Regression → mean.

**Distance metrics:**

| Metric | Formula |
|---|---|
| Euclidean | \(\sqrt{\sum (x_i - y_i)^2}\) |
| Manhattan | \(\sum |x_i - y_i|\) |
| Minkowski | \((\sum |x_i - y_i|^p)^{1/p}\) |
| Cosine | \(1 - \frac{x \cdot y}{\|x\|\|y\|}\) |
| Hamming | # differing positions (categorical) |

**Choosing k:**
- Small k → sensitive to noise, overfits.
- Large k → smooths, may underfit.
- Rule of thumb: \(k = \sqrt{n}\), choose **odd k** for binary classification to avoid ties.

**Pros:** Simple, no training, non-parametric, works with multi-class.
**Cons:** Slow at prediction (O(n·d)), memory heavy, sensitive to irrelevant features and scale → always normalize features first.

**Numerical:**
Train set:
- A(2, 3) → Class 1
- B(5, 4) → Class 2
- C(9, 6) → Class 2
- D(4, 7) → Class 1
- E(8, 1) → Class 2

Classify new point P(5, 5) with k=3 (Euclidean).

Distances:
- d(P,A) = √(9+4) = 3.61
- d(P,B) = √(0+1) = 1.00
- d(P,C) = √(16+1) = 4.12
- d(P,D) = √(1+4) = 2.24
- d(P,E) = √(9+16) = 5.00

3 nearest: B(1.00, class 2), D(2.24, class 1), A(3.61, class 1).
Majority: Class 1 (2 votes). **Predict Class 1.**

---

## Module 5 — Learning with Clustering

### Q5.1 K-Means Clustering algorithm. Numerical. `[10m]` `[HOT]` `[NUM]`

**Algorithm:**
1. Choose k (number of clusters).
2. Randomly initialize k centroids \(\mu_1, \mu_2, \dots, \mu_k\).
3. **Assignment step:** Assign each point to nearest centroid.
4. **Update step:** Recompute each centroid as mean of assigned points.
5. Repeat 3-4 until centroids don't move (convergence).

**Objective function (to minimize):**

\[
J = \sum_{j=1}^k \sum_{x \in C_j} \|x - \mu_j\|^2 \quad \text{(Within-Cluster Sum of Squares)}
\]

**Numerical:** Cluster points A(2,10), B(2,5), C(8,4), D(5,8), E(7,5), F(6,4), G(1,2), H(4,9) into k=3 clusters. Initial centroids: m1=A, m2=D, m3=G.

**Iteration 1:**
Distances from each point to each centroid (Euclidean):

| Pt | d(m1=A) | d(m2=D) | d(m3=G) | Cluster |
|---|---|---|---|---|
| A(2,10) | 0    | 3.61 | 8.06 | C1 |
| B(2,5)  | 5.00 | 4.24 | 3.16 | C3 |
| C(8,4)  | 8.49 | 5.00 | 7.28 | C2 |
| D(5,8)  | 3.61 | 0    | 7.21 | C2 |
| E(7,5)  | 7.07 | 3.61 | 6.71 | C2 |
| F(6,4)  | 7.21 | 4.12 | 5.39 | C2 |
| G(1,2)  | 8.06 | 7.21 | 0    | C3 |
| H(4,9)  | 2.24 | 1.41 | 7.62 | C2 |

After iter 1:
- C1 = {A}
- C2 = {C, D, E, F, H}
- C3 = {B, G}

**Update centroids:**
- m1 = A = (2, 10)
- m2 = mean(C,D,E,F,H) = ((8+5+7+6+4)/5, (4+8+5+4+9)/5) = (6, 6)
- m3 = mean(B,G) = ((2+1)/2, (5+2)/2) = (1.5, 3.5)

**Iteration 2:**

| Pt | d(m1) | d(m2) | d(m3) | Cluster |
|---|---|---|---|---|
| A(2,10) | 0    | 5.66 | 6.52 | C1 |
| B(2,5)  | 5.00 | 4.12 | 1.58 | C3 |
| C(8,4)  | 8.49 | 2.83 | 6.52 | C2 |
| D(5,8)  | 3.61 | 2.24 | 5.70 | C2 |
| E(7,5)  | 7.07 | 1.41 | 5.70 | C2 |
| F(6,4)  | 7.21 | 2.00 | 4.53 | C2 |
| G(1,2)  | 8.06 | 6.40 | 1.58 | C3 |
| H(4,9)  | 2.24 | 3.61 | 6.04 | C1 |

- C1 = {A, H}, C2 = {C, D, E, F}, C3 = {B, G}

**New centroids:**
- m1 = ((2+4)/2, (10+9)/2) = (3, 9.5)
- m2 = ((8+5+7+6)/4, (4+8+5+4)/4) = (6.5, 5.25)
- m3 = (1.5, 3.5) (unchanged)

**Iteration 3:** Reassignment gives same clusters → **converged**.

**Final clusters:** C1={A, H}, C2={C, D, E, F}, C3={B, G}

**How to choose k — Elbow Method:**
Plot WCSS vs k. The "elbow" (point of diminishing returns) is the optimal k.

**K-means limitations:**
- Needs k upfront.
- Sensitive to initialization → use **K-means++**.
- Assumes spherical clusters.
- Sensitive to outliers → use **K-medoids (PAM)**.

---

### Q5.2 Hierarchical Clustering (Agglomerative vs Divisive). `[10m]` `[DIA]`

**Agglomerative (Bottom-Up) — most common:**
1. Start with each point as its own cluster (n clusters).
2. Merge the two closest clusters.
3. Repeat until one cluster remains (or k clusters).

**Divisive (Top-Down):**
1. Start with all points in one cluster.
2. Split the cluster with highest diameter/variance.
3. Repeat until each point is alone (or k clusters).

**Linkage methods (how to measure distance between clusters):**

| Linkage | Distance |
|---|---|
| Single (MIN) | min distance between any two points |
| Complete (MAX) | max distance between any two points |
| Average | average of all pairwise distances |
| Ward | minimizes variance after merge |

**Dendrogram** — tree showing merge order. Cut at desired height for k clusters.

```
      ________
     |        |
   __|__     _|_
  |    |   |   |
 _|_  _|_  A   B
|  | |  |
C  D E  F
```

**Agglomerative Example:**
Points: A, B, C, D, E with distance matrix → merge AB (closest), then merge CD, then AB with CD, finally E → single cluster.

**Pros:** No need to specify k upfront, dendrogram is interpretable.
**Cons:** O(n³) time, O(n²) space — slow for large n. Cannot undo merges.

---

### Q5.3 DBSCAN. `[5-10m]`

**DBSCAN** = Density-Based Spatial Clustering of Applications with Noise.

**Parameters:**
- **ε (eps):** Neighborhood radius.
- **MinPts:** Minimum points within ε to form a dense region.

**Point types:**
- **Core point:** Has ≥ MinPts within ε.
- **Border point:** Within ε of a core point but has < MinPts itself.
- **Noise:** Neither.

**Algorithm:**
1. For each unvisited point:
   - If it's a core point, form a new cluster; recursively add all density-reachable points.
   - Else mark as noise (may later become border).

**Pros:**
- No need to specify k.
- Finds arbitrary-shape clusters (not just spherical).
- Handles outliers naturally.

**Cons:**
- Sensitive to ε and MinPts.
- Struggles with varying-density clusters.
- Curse of dimensionality (distances less meaningful in high d).

**K-means vs DBSCAN:**

| K-Means | DBSCAN |
|---|---|
| k must be specified | No k needed |
| Spherical clusters | Any shape |
| No noise handling | Marks outliers |
| Fast O(n) | Slower O(n log n) with index |

---

### Q5.4 Expectation Maximization (EM) algorithm. `[10m]`

**EM** is an iterative algorithm for **maximum likelihood estimation** when data has latent/hidden variables. Used in **Gaussian Mixture Models (GMM)**.

**Two steps:**

1. **E-step (Expectation):** Given current parameters, compute the expected value of the log-likelihood (i.e., soft-assign each point to each cluster probabilistically).

   \[
   \gamma_{ij} = \frac{\pi_j \mathcal{N}(x_i \mid \mu_j, \Sigma_j)}{\sum_k \pi_k \mathcal{N}(x_i \mid \mu_k, \Sigma_k)}
   \]

2. **M-step (Maximization):** Update parameters to maximize the expected log-likelihood.

   \[
   \mu_j = \frac{\sum_i \gamma_{ij} x_i}{\sum_i \gamma_{ij}}, \quad \pi_j = \frac{1}{n}\sum_i \gamma_{ij}
   \]

Repeat E-M until convergence (log-likelihood stops increasing).

**EM vs K-means:**
- K-means: hard assignment; assumes equal spherical clusters.
- EM/GMM: soft assignment; clusters can be elliptical (full covariance).
- K-means is a special case of EM with equal spherical Gaussians.

---

## Module 6 — Dimensionality Reduction, Neural Networks & RL

### Q6.1 PCA (Principal Component Analysis) — theory + steps. `[10m]` `[HOT]`

**PCA** is a linear dimensionality reduction technique that projects data onto directions of **maximum variance** (principal components).

**Goal:** Reduce d features to k (k << d) while preserving as much variance as possible.

**Steps:**

1. **Standardize** the data (zero mean, unit variance) — essential if features have different scales.
   \[
   z_i = (x_i - \mu)/\sigma
   \]

2. Compute the **covariance matrix** \(\Sigma\) (d × d):
   \[
   \Sigma = \frac{1}{n-1} X^T X
   \]

3. Compute **eigenvalues** \(\lambda_i\) and **eigenvectors** \(\mathbf{v}_i\) of \(\Sigma\).

4. Sort eigenvectors by eigenvalues (descending). Keep top k.

5. Form projection matrix \(W\) (d × k) from top k eigenvectors.

6. Project: \(X_{new} = X \cdot W\) (n × k).

**Explained variance ratio** for component i:

\[
EVR_i = \frac{\lambda_i}{\sum_j \lambda_j}
\]

Choose k such that cumulative EVR ≥ 0.95 (95% variance retained).

**Numerical — Compute PCA for 2D data:**
X = [(2,3), (3,4), (4,5), (5,6), (6,7)]

Mean: (4, 5). Centered:
X' = [(-2,-2), (-1,-1), (0,0), (1,1), (2,2)]

Cov matrix:
- Var(x) = (4+1+0+1+4)/4 = 2.5
- Var(y) = 2.5
- Cov(x,y) = (4+1+0+1+4)/4 = 2.5

\[
\Sigma = \begin{bmatrix} 2.5 & 2.5 \\ 2.5 & 2.5 \end{bmatrix}
\]

**Eigenvalues:** \(\det(\Sigma - \lambda I) = 0 \Rightarrow (2.5-\lambda)^2 - 2.5^2 = 0 \Rightarrow \lambda = 5, 0\).

**Eigenvectors:**
- For λ=5: \(\mathbf{v}_1 = \frac{1}{\sqrt{2}}(1, 1)^T\)
- For λ=0: \(\mathbf{v}_2 = \frac{1}{\sqrt{2}}(1, -1)^T\)

**PC1** = (1,1)/√2 captures 100% variance. PC2 captures 0%. So 2D data actually lies on a 1D line — perfect reduction.

**Applications of PCA:**
- Image compression (eigenfaces).
- Visualization of high-D data (project to 2D).
- Noise reduction.
- Pre-processing for ML models.

---

### Q6.2 LDA (Linear Discriminant Analysis) vs PCA. `[5m]`

| PCA | LDA |
|---|---|
| **Unsupervised** — ignores labels | **Supervised** — uses class labels |
| Maximizes variance | Maximizes between-class / within-class separation |
| Components are uncorrelated | Components (discriminants) best separate classes |
| Good for visualization, compression | Good for classification preprocessing |

**LDA objective:** Maximize Fisher's criterion
\[
J(W) = \frac{W^T S_B W}{W^T S_W W}
\]
where \(S_B\) = between-class scatter, \(S_W\) = within-class scatter.

---

### Q6.3 Artificial Neural Network — Perceptron, MLP, Activation functions. `[10m]` `[DIA]`

**Perceptron** (single neuron, binary classifier):

\[
y = f\!\left(\sum_{i=1}^n w_i x_i + b\right)
\]

```
 x1 ─w1─→┐
 x2 ─w2─→├─[Σ]──[activation f]──→ y
 x3 ─w3─→┘         ↑ bias b
```

**Limitation:** Can only separate linearly separable data (XOR problem fails).

**Multi-Layer Perceptron (MLP):** Input layer → Hidden layer(s) → Output layer. Can approximate any continuous function (**Universal Approximation Theorem**).

```
  Input        Hidden        Output
   x1 ──┐  ┌──→ h1 ──┐  ┌──→ y1
   x2 ──┼──┼──→ h2 ──┼──┼──→ y2
   x3 ──┘  └──→ h3 ──┘  └──
        fully connected (weights)
```

**Common Activation Functions:**

| Function | Formula | Range | Used in |
|---|---|---|---|
| Sigmoid | \(\frac{1}{1+e^{-z}}\) | (0,1) | Output (binary cls), old hidden layers |
| Tanh | \(\tanh(z)\) | (-1,1) | Hidden layers (older) |
| ReLU | \(\max(0, z)\) | [0,∞) | Default for hidden layers |
| Leaky ReLU | \(\max(0.01z, z)\) | ℝ | Fixes dying ReLU |
| Softmax | \(e^{z_i}/\sum e^{z_j}\) | [0,1], sums to 1 | Output (multi-class) |

**Why ReLU?**
- Avoids vanishing gradient (gradient = 1 for z>0).
- Computationally cheap.
- Introduces sparsity.

---

### Q6.4 Backpropagation algorithm. Derive or explain with example. `[10m]` `[HOT]` `[DERIVE]`

**Backpropagation** = algorithm to compute gradients of loss w.r.t. weights in an MLP by the chain rule, applied from output layer backwards.

**Steps:**

1. **Forward Pass:** Compute activations layer-by-layer.
   - \(z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}\)
   - \(a^{(l)} = f(z^{(l)})\)

2. **Compute Loss:** e.g., MSE: \(L = \frac{1}{2}(y - \hat{y})^2\).

3. **Backward Pass:**
   - Output layer error: \(\delta^{(L)} = (a^{(L)} - y) \odot f'(z^{(L)})\)
   - Hidden layer error: \(\delta^{(l)} = (W^{(l+1)^T} \delta^{(l+1)}) \odot f'(z^{(l)})\)
   - Gradients: \(\frac{\partial L}{\partial W^{(l)}} = \delta^{(l)} a^{(l-1)^T}, \quad \frac{\partial L}{\partial b^{(l)}} = \delta^{(l)}\)

4. **Update Weights:** \(W^{(l)} \leftarrow W^{(l)} - \eta \frac{\partial L}{\partial W^{(l)}}\)

**Numerical Example:**
Simple 1-hidden-unit network:
- Input: x = 1
- Weight: w1 = 0.5, w2 = 0.3 (hidden → output)
- Bias: 0 for simplicity. Activation: sigmoid.
- Target: y = 1. Learning rate η = 0.1.

**Forward:**
- z1 = 0.5 · 1 = 0.5. a1 = σ(0.5) = 0.622.
- z2 = 0.3 · 0.622 = 0.187. ŷ = σ(0.187) = 0.547.
- Loss = ½(1 − 0.547)² = 0.103.

**Backward:**
- δ2 = (ŷ − y) · ŷ(1 − ŷ) = (0.547 − 1) · 0.547 · 0.453 = −0.112
- ∂L/∂w2 = δ2 · a1 = −0.112 · 0.622 = −0.0697
- δ1 = δ2 · w2 · a1(1 − a1) = −0.112 · 0.3 · 0.622 · 0.378 = −0.00789
- ∂L/∂w1 = δ1 · x = −0.00789

**Update:**
- w2 := 0.3 − 0.1·(−0.0697) = 0.307
- w1 := 0.5 − 0.1·(−0.00789) = 0.5008

**Vanishing gradient problem:** In deep networks with sigmoid/tanh, gradients shrink exponentially → early layers learn very slowly. Fix: use **ReLU**, **batch norm**, **residual connections** (ResNet).

---

### Q6.5 Reinforcement Learning — MDP, Q-Learning. `[10m]` `[HOT]`

**RL setup:** An **agent** takes **actions** in an **environment**, receives **rewards**, and aims to learn a **policy** that maximizes cumulative reward.

```
    ┌──────────┐   action a_t    ┌─────────────┐
    │          │ ──────────────→ │             │
    │  Agent   │                 │ Environment │
    │          │ ←────────────── │             │
    └──────────┘  state s_t+1,   └─────────────┘
                  reward r_t+1
```

**Markov Decision Process (MDP):** tuple \((S, A, P, R, \gamma)\)
- S = set of states
- A = set of actions
- P(s'|s,a) = transition probability
- R(s,a) = reward
- γ ∈ [0,1] = discount factor (future reward weight)

**Policy** π(a|s): probability of taking action a in state s.

**Value function** V^π(s) = expected cumulative discounted reward from s following π:
\[
V^\pi(s) = \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t r_t \mid s_0 = s, \pi\right]
\]

**Q-function** Q^π(s,a): same but conditioned on first action a.

**Bellman Optimality Equation:**
\[
Q^*(s, a) = R(s, a) + \gamma \max_{a'} Q^*(s', a')
\]

**Q-Learning (off-policy, model-free):**

\[
Q(s, a) \leftarrow Q(s, a) + \alpha \left[r + \gamma \max_{a'} Q(s', a') - Q(s, a)\right]
\]

**Algorithm:**
1. Initialize Q-table Q(s,a) = 0.
2. For each episode:
   a. Start in state s.
   b. Repeat:
      - Choose action a using **ε-greedy** policy (explore with prob ε, exploit otherwise).
      - Take action, observe reward r and next state s'.
      - Update Q(s,a) using Bellman rule.
      - s := s'.
3. After enough episodes, Q converges to optimal Q*.

**Exploration vs Exploitation:**
- Exploitation: pick best-known action.
- Exploration: try new actions (to discover better ones).
- ε-greedy: pick random action with prob ε, best with prob 1-ε. Decay ε over time.

**Applications:** Game playing (AlphaGo, Dota-2 OpenAI Five), robotics, trading, self-driving cars.

---

## Numerical Bank (Practice these!)

### N1. Simple Linear Regression
Given x=[1,2,3,4,5], y=[1.2, 1.9, 3.2, 4.1, 5.1]. Find regression line.
**Solution:** Mean x=3, y=3.1. Cov=(−2)(−1.9)+(−1)(−1.2)+0+1(1.0)+2(2.0)=10.8. Var(x)=10. β1=1.08, β0=3.1-1.08·3=-0.14. **ŷ = -0.14 + 1.08x**

### N2. Find entropy & IG for a 4-sample dataset
x=Tall/Short, y=Yes/No. 4 Tall→3Yes1No, 2 Short→1Yes1No.
H(S) = -(4/6)log(4/6) - (2/6)log(2/6) = 0.918. H(Tall) = -(3/4)log(3/4) - (1/4)log(1/4) = 0.811. H(Short)=1.0. IG = 0.918 − (4/6·0.811 + 2/6·1.0) = 0.918 − 0.874 = **0.044**.

### N3. Gini Index
Node with [6 Yes, 4 No]. Gini = 1 − (0.6² + 0.4²) = 1 − 0.52 = **0.48**.

### N4. KNN prediction (given earlier as Q4.3).

### N5. Naive Bayes (given earlier as Q4.2).

### N6. K-Means (given earlier as Q5.1).

### N7. Backprop (given earlier as Q6.4).

### N8. PCA (given earlier as Q6.1).

### N9. AdaBoost weights update
3 samples, all weight 1/3. Weak learner misclassifies sample 2. ε = 1/3. α = ½ ln((1-1/3)/(1/3)) = ½ ln 2 = 0.347. Update: w2 · e^0.347 = 0.333 · 1.414 = 0.471. Others: 0.333 · e^−0.347 = 0.236. Normalize: divide by sum (0.943). Final: [0.25, 0.50, 0.25].

---

## Diagrams to memorize

1. **ML pipeline** (7 boxes).
2. **Bias-Variance tradeoff** curve.
3. **Decision tree** (PlayTennis).
4. **Sigmoid** curve.
5. **SVM hyperplane + margin**.
6. **K-means iteration** (before/after).
7. **MLP architecture** (input → hidden → output).
8. **RL agent-environment loop**.
9. **ROC curve** (TPR vs FPR).
10. **Dendrogram** for hierarchical clustering.

---

## Last-Minute Cheat Sheet (1 page)

### Key Formulas

| Topic | Formula |
|---|---|
| Linear Regression | \(\beta_1 = \text{Cov}(x,y)/\text{Var}(x);\, \beta_0 = \bar{y} - \beta_1\bar{x}\) |
| Logistic Regression | \(P(y=1) = 1/(1+e^{-z})\) |
| Gradient Descent | \(\theta := \theta - \alpha \nabla J\) |
| Entropy | \(H = -\sum p_i \log_2 p_i\) |
| Info Gain | \(IG = H(S) - \sum (|S_v|/|S|)H(S_v)\) |
| Gini | \(Gini = 1 - \sum p_i^2\) |
| Naive Bayes | \(P(C|X) \propto P(C)\prod P(x_i|C)\) |
| Euclidean | \(\sqrt{\sum (x_i-y_i)^2}\) |
| K-means obj | \(\sum_j \sum_{x \in C_j} \|x - \mu_j\|^2\) |
| Sigmoid derivative | \(\sigma'(z) = \sigma(z)(1-\sigma(z))\) |
| Q-Learning | \(Q(s,a) \leftarrow Q + \alpha[r+\gamma\max_{a'}Q(s',a')-Q]\) |
| Accuracy | (TP+TN)/(TP+TN+FP+FN) |
| Precision | TP/(TP+FP) |
| Recall | TP/(TP+FN) |
| F1 | 2·P·R/(P+R) |

### Quick differences

- **Classification vs Regression:** categorical vs continuous output.
- **Bagging vs Boosting:** parallel-independent vs sequential-dependent; variance vs bias.
- **PCA vs LDA:** unsupervised vs supervised; variance vs class separation.
- **K-means vs DBSCAN:** spherical/need k vs any-shape/no k.
- **Parametric (LR, Log-R, NB) vs Non-parametric (KNN, DT):** fixed vs flexible # params.

### Must-draw diagrams
Bias-Variance curve, Sigmoid, SVM margin, ROC, Neural net, Agent-Env loop.

### Common pitfalls
- Don't confuse Precision and Recall direction.
- Always normalize features before KNN/K-means/PCA/SVM.
- ID3 uses IG; CART uses Gini; C4.5 uses Gain Ratio.
- Softmax for multi-class output, Sigmoid for binary.

---

## Viva / Oral Questions

1. What is ML? Types?
2. Supervised vs Unsupervised — example of each.
3. Difference between classification and regression.
4. What is overfitting? How to prevent?
5. Why do we split data into train/val/test?
6. What is cross-validation?
7. What are ROC and AUC?
8. Explain confusion matrix.
9. How does a decision tree choose the best split?
10. Why is KNN called lazy learner?
11. What is the kernel trick in SVM?
12. Why is Naive Bayes "naive"?
13. How does K-means decide k?
14. What is PCA trying to maximize?
15. What is an activation function? Why ReLU?
16. What is backpropagation?
17. Difference between MDP and RL.
18. What is Q-learning? Why off-policy?
19. Bagging vs Boosting.
20. What is the curse of dimensionality?

---

**You're done with Machine Learning.** Re-do the numericals on paper tomorrow. Next file: `04-cryptography-system-security.md`.
