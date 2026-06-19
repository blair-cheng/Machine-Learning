# Machine-Learning

**Language:** Python · NumPy only (no sklearn for core implementations)  
**Assignments:** 4 · **Lines:** ~6,900 (including instructor scaffolding and tests)
Set as a private repository per Northwestern professor's policy. Please reach out for access (current students excluded).

The mathematical core. Every ML algorithm — KNN, polynomial regression, Naive Bayes, EM, neural networks, reinforcement learning — implemented from scratch using only NumPy. No `sklearn.fit()`, no autograd, no black boxes. This means deriving gradients by hand, implementing backpropagation via the chain rule, computing Bayesian posteriors in log-space to avoid underflow, and writing the Bellman equation as working code.

**Highlights:**
- Expectation-Maximization algorithm for semi-supervised learning on political speech data, with numerically stable softmax and log-sum-exp
- Complete neural network framework from scratch: forward/backward propagation, activation layers (Sigmoid, ReLU), loss functions (BCE, Squared Error), Xavier initialization
- ML fairness analysis throughout: Demographic Parity, Equalized Odds, Gender Shades intersectional analysis, predictive policing ethics
