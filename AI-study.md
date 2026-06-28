# Systematic Deep Learning Roadmap (For Math & CS Foundations)

This roadmap is designed for individuals who already have a strong foundation in mathematics (linear algebra, multivariate calculus, probability) and computer science (algorithms, data structures). It bypasses superficial API tutorials to focus directly on underlying computational graphs, optimization landscapes, and architectural mechanics.

---

## Phase 1: Demystify the Computational Graph (From Scratch)

Do not start with high-level frameworks like TensorFlow or PyTorch. Start by implementing the core math in raw Python and NumPy. This ensures you understand exactly how data flows and how gradients are calculated.

### Key Concepts to Master
* **Forward and Backward Propagation:** Understand how the chain rule of calculus is applied systematically across a computational graph.
* **Vectorization:** Matrix multiplying entire batches of data efficiently instead of using nested `for` loops.
* **Optimization:** Implement Stochastic Gradient Descent (SGD) from scratch and understand the math behind adaptive optimizers like Adam.

### Core Resources
* **Andrej Karpathy's "Neural Networks: Zero to Hero" Playlist:** You will build a micro-autograd engine and a language model from scratch. This is the single best bridge for a CS/Math mind.

---

## Phase 2: Framework Mastery & Classical Architectures

Once you understand how the engine works under the hood, transition to an industry-standard framework. **PyTorch** is highly recommended due to its Pythonic nature and dominance in research.

### Key Concepts to Master
* **PyTorch Mechanics:** Tensors, `torch.nn`, autograd, and writing custom datasets/training loops.
* **Convolutional Neural Networks (CNNs):** Learn how spatial invariance is achieved through convolution and pooling layers (essential for computer vision).
* **Sequence Models (RNNs/LSTMs):** Understand how state is maintained across time steps, and mathematically why they suffer from exploding or vanishing gradients.

### Core Resources
* **Stanford's CS231n (Convolutional Neural Networks for Visual Recognition):** Even if you aren't strictly focused on computer vision, this course teaches the best core engineering practices for configuring, debugging, and training deep networks.

---

## Phase 3: The Modern Era (Transformers & Attention)

Almost all state-of-the-art AI today—from Large Language Models (LLMs) to multi-modal systems—is built on the Transformer architecture. 

### Key Concepts to Master
* **Attention Mechanisms:** Deeply analyze why "Attention is All You Need" changed the field, focusing specifically on self-attention and multi-head attention math.
* **Positional Encodings:** How transformers process sequential data simultaneously without relying on recurrence.
* **Normalization Techniques:** LayerNorm vs. BatchNorm, residual connections, and why they matter for training stability.

### Core Resources
* **Foundational Paper:** Read the original paper *"Attention Is All You Need"* (Vaswani et al.) and implement a minimal Transformer block from scratch in PyTorch.
* **Stanford's CS224n (Natural Language Processing with Deep Learning):** Excellent depth on modern NLP, attention mechanisms, and large language models.

---

## Phase 4: Rigorous Theory & Textbooks

Solidify your practical intuition into mathematical certainty using definitive literature.

### Core Resources
* **Dive into Deep Learning (d2l.ai):** An incredible, interactive textbook that contains the math, the explanation, and the exact PyTorch/JAX code side-by-side for every single concept.
* **Deep Learning (Goodfellow, Bengio, and Courville):** Often called the "Bible of Deep Learning." Focus on *Part II: Deep Networks: Modern Practices* to deeply understand regularization, optimization algorithms, and structural design choices.

---

## Recommended Execution Strategy

| Week / Stage | Focus | Practical Deliverable |
| :--- | :--- | :--- |
| **Weeks 1–3** | Math to Code (Karpathy style) | Build a custom autograd engine and Multi-Layer Perceptron (MLP) using only NumPy. |
| **Weeks 4–6** | PyTorch & CNNs | Implement a classic architecture (like ResNet) from scratch and train it on the CIFAR-10 dataset. |
| **Weeks 7–10** | Transformers & NLP | Build a small, character-level GPT model from scratch and train it on a text dataset (e.g., Shakespeare). |
| **Ongoing** | Paper Reproduction | Pick a foundational paper from the last 2–3 years and attempt to completely reproduce its core results. |
