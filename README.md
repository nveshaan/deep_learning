# Deep Learning

This repo contains a checklist of deep learning components implemented from first principles. These notebooks help you understand the actual components and how they come together to form state-of-the-art models. Detailed analysis with a hint of mechanistic interpretability is provided along with the code.

> For a better experience with notebooks, it is recommended to view the repository at
> https://nbviewer.org/github/nveshaan/deep_learning/tree/main/

## Architectures

**Core**
- [x] Neural Network
- [ ] Weights Initialization
- [ ] Activations <!-- + Kolmogorov-Arnold Networks -->
- [ ] Normalization
- [ ] Loss Functions
- [ ] Optimizers
- [ ] Skip Connections
- [ ] Regularization

**Inductive Bias**

*Grids & Sequences (Translation & Temporal Causality)*
- [ ] CNN: Convolutional Neural Network
- [ ] RNN: Recurrent Neural Network
- [ ] GRU: Gated Recurrent Unit
- [ ] LSTM: Long Short-Term Memory
- [ ] SSM: State Space Model <!-- Continuous-Time & Recurrent/Convolutional Duality -->

*Sets, Graphs & Higher Topologies (Permutation & Combinatorial Invariance)*
- [ ] Set Processing: Permutation-Invariant Networks <!-- Deep Sets, Set Transformer -->
- [ ] GNN: Graph Neural Network <!-- Graph Permutation Equivariance -->
- [ ] TNN: Topological Neural Network <!-- Simplicial/Cell Complexes, Hodge Laplacian -->

*Geometric Symmetries & Manifold Curvature (Lie Groups & Non-Euclidean Spaces)*
- [ ] Geometric ML: $SE(3) / SO(3)$ Equivariant Networks <!-- EGNN, Vector Neurons, Spherical CNNs -->
- [ ] Non-Euclidean: Hyperbolic Neural Networks & Poincaré Manifold Embeddings

*Continuous, Implicit & Functional Dynamics (Operator Learning & Fixed-Point Solvers)*
- [ ] Continuous-Time Models <!-- Neural ODEs, Liquid Neural Networks -->
- [ ] Implicit Representations <!-- SIREN, NeRF primitives -->
- [ ] Physics-Informed Neural Networks <!-- Hamiltonian/Lagrangian Neural Networks -->
- [ ] Neural Operators <!-- FNO, DeepONet -->
- [ ] Deep Equilibrium Models <!-- DEQ, Implicit Function Theorem -->

<!-- *Bio-Inspired & Emergent*
- [ ] SNN: Spiking Neural Network: Surrogate gradients, links to STE
- [ ] NCA: Neural Cellular Automata: Local rules, global structure -->

**Attention**
<!-- Associative Memory: Hopfield networks, modern Hopfield = attention -->
<!-- Memory-Augmented Networks: Neural Turing Machine, DNC -->
- [ ] Attention Mechanisms
- [ ] Tokenization & Positional Encodings
- [ ] Transformer

**Modulation**
- [ ] Conditional & Adaptive Normalization
- [ ] Hypernetworks
- [ ] Gating Mechanisms

## Model Paradigms

**Discriminative** 
- [ ] Masked Language Modeling <!-- BERT -->
- [ ] Masked Image Modeling <!-- MAE -->

**Generative**
- [ ] Autoregressive Modeling <!-- PixelCNN, GPT -->
- [ ] Variational Autoencoder <!-- also see VQ-VAE under Hacks -->
- [ ] Generative Adversarial Network <!-- GAN, WGAN -->
- [ ] Normalizing Flows <!-- RealNVP, Glow -->
- [ ] Energy-Based Models <!-- Hopfield, RBM, DBN -->
- [ ] Diffusion <!-- DDPM, DDIM, LDM, score-based SDEs, masked/discrete -->
- [ ] Flow Matching <!-- Conditional Flow Matching, Rectified Flow -->

**Joint Embedding**
- [ ] Deep Metric Learning <!-- SimCLR, MoCo, CLIP, SigLIP -->
- [ ] Self-Distillation <!-- BYOL, DINO -->
- [ ] Canonical Correlation Analysis <!-- Barlow Twins, VICReg -->
- [ ] JEPA: Joint-Embedding Predictive Architecture

## Training

**Strategies**
- [ ] Knowledge Distillation <!-- Soft targets, DistilBERT, self-distillation -->
- [ ] Domain Adaptation <!-- DANN, MMD, CORAL -->
- [ ] Transfer Learning <!-- Fine-tuning, linear probing, LoRA, adapters -->
<!-- Uncertainty Estimation: Bayesian neural networks, MC dropout, deep ensembles -->

**Hacks**
- [ ] Reparameterization Trick
- [ ] Gumbel-Softmax & Vector Quantization <!-- VQ-VAE, VQGAN, codebook & commitment loss -->
- [ ] Log-Derivative Trick
- [ ] Straight-Through Estimator (STE)
- [ ] Gradient Reversal Layer (GRL)
- [ ] Stop-Gradient (sg)
- [ ] Momentum Updates

<!--
core - math of nn, equivariance, andrej karpathy, colah
inductive - goodfellow, geometry, mit, rnn blog
attention - andrej's stanford video and blog, hopfield networks is all you need (ramsauer et al.)
generative - andrej's mingpt, mit, flowmatching, cs 182, deep unsupervised learning, murphy, song et al. (score-based sde)
joint - ssl, a cookbook of self-supervised learning (balestriero et al.) -->
