# Statistical Methods Research Prompt for ConjointSD

I'm working with a formal proof library (written in Lean 4) that formalizes consistency results for conjoint analysis in social science research. The project proves that empirical estimates of social status variation converge to true population values. I need help understanding the underlying statistical methodology.

## Project Context

**Research Problem**: The project addresses estimating population-level social status dispersion using a two-stage approach:

1. **Stage 1 (Identification)**: Use a randomized conjoint experiment to identify a status-assigning function from experimental data
2. **Stage 2 (Transport)**: Reweight an evaluation sample to match target population distributions, enabling predictions of population-level status dispersion

**Core Mathematical Result**: Under specific assumptions, the project proves that:
- The estimated model converges to the true status assignment function
- The predicted population standard deviation converges to the true population SD
- This holds for both total scores and decomposed block components

## Key Statistical Framework Components

### 1. Conjoint Experimental Design
- Randomized experiments assign independent attribute bundles to subjects
- Subjects provide bounded status judgments (0-100 scale)
- The design is assumed to be genuinely randomized with IID structure
- Formal assumption: `ConjointRandomizationStream` ensures profile assignments are independent of potential outcomes

### 2. Causal Score and Identification
- **gStar**: The true causal score function identified from experimental data
- **gPop**: The population-average score function (averaging over subjects)
- **Key assumption**: The model is "well-specified" - all relevant attributes are included with no meaningful interaction effects
- Uses an additive linear-in-terms model: `g(x) = α₀ + Σ_k main_k(x_k)`

### 3. OLS Estimation and Consistency
The proof establishes OLS consistency through:
- **Gram matrix convergence**: `X'X/n → population Gram matrix`
- **Cross-moment convergence**: `X'Y/n → population cross moments`
- **Full-rank condition**: The Gram matrix must be invertible (no collinearity)
- **Normal equations**: Used to identify the true parameter θ₀
- **Observation noise**: Assumed to have conditional mean zero and satisfy an LLN

### 4. Transport and Population Targets
- **ν_pop**: Target attribute distribution in the population
- **Evaluation sample**: Reweighted to match ν_pop
- **Key result**: Weighted sample moments converge to true population moments
- **Transport assumption**: Evaluation attributes are sampled IID from ν_pop

### 5. Standard Deviation Decomposition
The target estimand is:
```
SD_{A~ν_pop}(g_pop^b(A))
```
for each block b, where:
- Total score decomposes additively into block contributions
- Each block's SD can be estimated separately
- Block SDs aggregate to understand total variation

### 6. Sequential Consistency (Sample Splitting)
The proof uses a two-phase approach:
- **Training phase**: Fit OLS estimator θ̂ using m training observations
- **Evaluation phase**: Compute plug-in SD using n evaluation observations
- **Sequential convergence**: As m → ∞ then n → ∞, total error → 0

Key technical components:
- Plug-in mean convergence
- Plug-in second moment convergence
- Continuity of functionals at θ₀

### 7. Law of Large Numbers (LLN) Applications
Multiple LLN results are chained together:
- **Subject-level LLN**: Subject-average scores converge to gStar
- **Design-level LLN**: Experimental design moments converge
- **Evaluation-level LLN**: Evaluation sample moments converge to population values
- **Uniqueness of limits**: Used to derive gStar = gPop ν_pop-a.e.

## Core Assumptions Summary

The main theorem requires approximately 20 formal assumptions, including:

1. **ConjointRandomizationStream**: Genuine randomization of experimental profiles
2. **EvalAttrIID**: Evaluation attributes sampled IID
3. **SubjectSamplingIID**: Subjects drawn IID from target population
4. **PaperOLSDesignAssumptions**: Features and scores are measurable and bounded
5. **PaperOLSFullRankAssumptions**: Gram matrix is invertible
6. **MainEffectsRepresentable**: Model can represent true additive surface
7. **NoInteractions**: True causal score is additive (no interaction effects)
8. **EvalAttrLawEqPop**: Evaluation sample from target population
9. **SplitEvalAssumptionsBounded**: Evaluation scores are bounded
10. **ObservationNoiseAssumptions**: Noise has zero conditional mean and satisfies LLN

## Mathematical Proof Flow

```
Randomization
  → Identification (conjoint design recovers true function)
  → OLS Training (θ̂ → θ₀ as m → ∞)
  → Design-to-Population Bridge (experimental moments → population moments)
  → Evaluation Phase (plug-in SD converges as n → ∞)
  → Target Equivalence (targets equal population quantities)
  → Sequential Consistency (total error → 0)
  → Block Decomposition (extends to block-level SDs)
```

## Questions for the Research LLM

Please help me understand the following aspects of this statistical methodology:

### A. Conjoint Analysis Fundamentals
1. What is conjoint analysis and how does it work in social science research?
2. Why is randomization of attribute bundles important for identification?
3. What are "profile-level" vs "subject-level" effects in conjoint designs?
4. How do conjoint experiments differ from standard survey experiments?

### B. Identification and Causal Inference
5. What does "identification" mean in this context? How does randomization ensure it?
6. Why is the "no interactions" assumption critical for the additive model?
7. What is the relationship between gStar (experimental estimand) and gPop (population parameter)?
8. How does the well-specification assumption differ from standard regression assumptions?

### C. OLS Consistency Theory
9. What are the key conditions for OLS consistency in this setting?
10. How do Gram matrix and cross-moment convergence lead to parameter consistency?
11. Why is the full-rank/invertibility condition necessary?
12. How does the observation noise assumption (conditional mean zero + LLN) differ from classical homoskedasticity assumptions?

### D. Transport and External Validity
13. What does "transport" mean in this statistical framework?
14. How does reweighting an evaluation sample achieve population inference?
15. What's the relationship between the design distribution and the target population distribution?
16. Why is it necessary to assume the evaluation sample is IID from ν_pop?

### E. Sample Splitting and Sequential Consistency
17. Why use sample splitting (separate training and evaluation samples)?
18. What is "sequential consistency" and how does it differ from standard consistency?
19. How do the convergence rates interact when m → ∞ then n → ∞?
20. What role does the plug-in principle play in the evaluation phase?

### F. Standard Deviation Estimation
21. Why focus on standard deviation as the target estimand rather than mean or variance?
22. How does SD decomposition work for additive models?
23. What makes block-level SD estimation possible in this framework?
24. What are the practical implications of estimating status dispersion?

### G. Probability Theory Foundations
25. What role do measure-theoretic concepts play in this formalization?
26. Why are almost-everywhere (a.e.) statements used instead of pointwise results?
27. How do different LLN results chain together in the proof?
28. What is the significance of boundedness assumptions for convergence?

### H. Connections to Standard Statistical Theory
29. How does this framework relate to classical survey sampling theory?
30. What are the connections to propensity score methods and inverse probability weighting?
31. How does this approach compare to hierarchical/multilevel modeling for conjoint data?
32. What are the key differences from standard asymptotic theory for regression?

## Additional Context

**Formalization Details**:
- The proof is written in Lean 4, a proof assistant with dependent types
- Uses Mathlib's probability theory and measure theory libraries
- Approximately 5,400 lines of formal Lean code across 30 files
- ~150 KB of human-readable documentation

**Documentation Available**:
- Main theorem narrative with step-by-step derivations
- 90+ glossary entries defining technical terms
- Detailed assumption descriptions with intuitions
- Proven theorems with their full assumption sets

**Research Application**:
The framework is designed to estimate social status dispersion in populations - understanding how much variation exists in status assignments based on observable attributes like education, occupation, ethnicity, etc.

---

**Request**: Please provide detailed explanations of these statistical methods, focusing on intuition, assumptions, and how the pieces fit together. I'm particularly interested in understanding:
- Why each assumption is necessary
- How the two-stage design solves the inference problem
- What could go wrong if assumptions are violated
- Connections to related statistical methodologies

Please explain concepts at a graduate-level statistics understanding, but provide intuitive explanations alongside technical details.
