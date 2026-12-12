# Stony Brook ESE-670 Bayesian Deep Learning

# Syllabus

[__week01__](./Week01/) __Introduction__
- Probability Revision. 

[__week02__](./Week02/) __Bayesian Linear Regression__
- BLR

[__week03__](./Week03/) __Automatic Relevance Determination__
- ARD and Variational Lower Bound 

[__week04__](./Week04/) __Expectation Maximization (EM) Algorithm__
- Mixture of Gaussians and Probabilistic PCA

[__week05__](./Week05/) __Conjugate Priors__
- Exponential Families of Distributions, Sufficient Statistics

[__week06__](./Week06/) __Variational Auto-Encoder (VAE)__
- VAE, IWAE

[__week07__](./Week07/) __Gumbel Softmax Trick. Variational Drop-Out__
- Gumbel Softmax. Bernoulli, Gaussian, and Bayesian Drop-Out

[__week08__](./Week08/) __GANs__
- Generative Adversarial Networks

[__week09__](./Week09/) __Sampling__
- Markov Chains Monte Carlo, Hamiltonian Monte Carlo

[__week10__](./Week10/) __Diffusion Processes__
- Wiener Process, Kolmogorov's Equations

[__week11__](./Week11/) __DDPM__
- Denoising Diffusion Probabilistic Models

[__week12__](./Week12/) __Classifier Guidance. Flow Matching__
- Applications. Flow Matching

[__week13__](./Week13/) __Optimal Transport and Bridge Matching__
- Neural Optimal Transport and Bridge Matching  

[__Final Project Description__](Final_Project.md) 

[__GPU guide__](Jetstream2_GPU_Guide.md)

# ESE 670 Bayesian Deep Learning — Final Projects (Fall 2026)


## Multimodal policy learning on Push-T with DDPM and flow matching
**Rak Amonpetchsathapon** · [report](reports/Amonpetchsathapon_PushT_policies.pdf)

A robot end-effector (blue disc) must push a T-shaped block into the green target pose. Three policies share one FiLM-conditioned 1D U-Net and predict 16-step action chunks: deterministic MSE behavior cloning, conditional flow matching and DDPM.

![Push-T closed-loop rollouts on seed 10097](figs/pusht_seed_10097.gif)

*Closed-loop rollouts from the same initial state (seed 10097). MSE BC (1 network evaluation) averages between clockwise and counter-clockwise demonstrations and stalls; flow matching (8 evaluations) and DDPM (100 evaluations) commit to one mode and reach the target.*

| Policy | NFE | Success (100 episodes) | Replanning latency |
|---|---|---|---|
| MSE BC | 1 | 34% | 2.6 ms |
| Flow matching | 8 | 64% | 18 ms |
| DDPM | 100 | 69% | 230 ms |

## Sampling and generative modeling of the two-dimensional XY model
**Huijun Han** · [report](reports/Han_XY_model.pdf)

Eight Monte Carlo updates (Gibbs, Wolff, ULA, MALA, HMC and their Fourier-accelerated versions) are compared near the BKT transition, and a temperature-conditioned score model on the torus is trained on Wolff configurations and tested at held-out temperatures and on a larger lattice (20×20 → 50×50).

## Composing the unseen: compositional diffusion guidance
**Pei-Lin (Alex) Lu** · [report](reports/Lu_compositional_guidance.pdf)

On eight Gaussian clouds at the corners of a cube with one corner removed from training, the study separates what compositional guidance asks for, what the sampler delivers and what the network learns, and shows when the unseen combination can be reached.

## Under-learned mutual exclusion as a source of hallucination in diffusion models
**Guangying Wang**

Diffusion models sometimes generate samples that break a rule every training image obeys, such as two shapes where only one may appear. On the synthetic Simple Shapes dataset, where the generating rules and the exact posterior denoiser are known, the study traces these hallucinations to an imperfectly learned mutual exclusion: once one candidate shape is selected, the model fails to suppress the competing one. Hallucinated trajectories separate from valid ones early in sampling, and perturbation tests show the losing candidate stays overestimated; making the model more sensitive along the competition direction does not help. Fine-tuning for 500 steps with a direct preference optimization (DPO) loss on synthetic negative samples cuts the hallucination rate from 1.75% to 0.20%, increases valid novel samples, reduces memorization and partly restores the suppression.
