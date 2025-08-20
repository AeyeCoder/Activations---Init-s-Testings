Activation Functions & Neural Network Experiments

This repository explores how different activation functions, weight initializations, and normalization strategies affect the training and performance of deep neural networks. The experiments are designed to provide practical intuition rather than just theory.

Overview

Modern neural networks rely heavily on proper combinations of activation functions, initialization schemes, and normalization layers to converge quickly and generalize well. Through this repo, you’ll see:

Practical implementations of ReLU, LeakyReLU, GELU, Swish, Mish, and SELU.

Effects of initialization: He normal/uniform, Glorot/Xavier, LeCun normal.

How Batch Normalization (BN) interacts with different activations.

Correct vs incorrect combinations for optimal training stability.

Experiments

ReLU & He Initialization

Works well with deep networks.

Pairing with BN is optional but often improves convergence.

Common issue: “dead neurons” if learning rate is too high.

Swish & Mish

Smooth activations that can outperform ReLU in some tasks.

Best paired with He initialization for hidden layers.

BN helps but is not strictly required.

GELU

Often used in Transformers and NLP tasks.

Works best with Xavier/Glorot initialization.

Incorrect pairing with He initialization may slow convergence or lead to instability.

SELU

Self-normalizing activation; requires LeCun normal initialization.

Dropout must be replaced with AlphaDropout to preserve self-normalization.

Pairing with BN is not recommended.

Key Takeaways

Activation + Initialization pairing matters. Using the wrong initializer can prevent convergence even with the correct activation.

Batch Normalization can stabilize training for most activations, except SELU.

Experiments show that smooth activations (Swish, Mish, GELU) can provide marginal gains, but proper initialization is crucial.

Always monitor training and validation curves to detect saturation, vanishing/exploding gradients, or slow learning.

Learning Outcomes
By running these experiments, you will understand:

How different activation functions behave in practice.

Why some initializations pair better with certain activations.

How normalization layers affect training dynamics.

How to make informed choices when designing new network architectures.
