# Ternary Latent World Models

## — A world-modeling paradigm that treats undecidability as a first-class citizen, and its falsifiable agenda

**Ternary Latent World Models: Promoting Undecidability to a First-Class State**

| Item | Content |
|------|------|
| Document type | Position paper + formalization + falsifiable experimental design |
| Version | v2.0 (5 mathematical, 3 expository, and 4 bibliographic items corrected after second verification; see Appendix C) |
| Prior work | TEA (Ternary Extraction Architecture) and its validation on noisy pattern extraction |
| Companion artifact | `kaleidoscope/index.html` (an infinite ternary 3D kaleidoscope, an interactive sandbox for the semantics of this paper) |
| Reproduction | `verify/verify_twm.py` → `verify/verify_twm_results.json` (all values in Appendix C) |
| Keywords | world models; balanced ternary; uncertainty representation; undecidability; selective prediction; entropy-reducing computation |

---

## Abstract

World models exist to rehearse the future internally before acting in it. Contemporary approaches — joint-embedding predictive architectures (JEPA), probabilistic latent models (Dreamer), and causal world models — share a representational assumption: **the latent space is continuous, and uncertainty is a scalar attached to an otherwise determinate state**. This assumption collapses "I do not know" into a probability, a variance, or an entropy score, erasing at the level of representation a cognitive fact: **under the current observation, a feature may be neither supported nor refuted — merely undecidable.**

We argue that the latent space of a world model should be based on balanced ternary $\{-1, 0, +1\}$, with $0$ promoted to a first-class **undecidable** state rather than an approximation of some number. We recast world modeling as an **entropy-reduction process**: the environment enters as a mass of $0$-states (raw material), a sparse subset is refined into $\pm 1$ (actionable certainty) through evidence accumulation, and is **dissolved** back to $0$ when evidence reverses — matching the CRYSTALLIZE / ABSTAIN / DISSOLVE semantics of our prior TEA architecture.

The contribution of this paper is not the claim that ternary is faster than binary — on CMOS hardware that is almost certainly false — but four structural arguments testable at the representational level, each with a falsifiable prediction:

1. **Commitment penalty**: for a ternary latent variable, Fano's inequality gives an error lower bound $P_e \ge H(X\mid Y) - 1$ for any forced decoder. As soon as the conditional entropy exceeds 1 bit, forced decoding carries an error floor of $H-1$; under complete ignorance ($H=\log_2 3$) that floor is $0.585$, i.e. wrong more often than right. The binary/probabilistic paradigm converts this floor into "an error output with a confidence attached"; the ternary paradigm converts it into a loss of coverage.
2. **Bit economics (v2.0 correction)**: when the certainty density $\rho \ll 1$, **block coding** of a sparse source is $2.28\times$ cheaper than fixed-length "presence bit + sign bit" ($\rho = 7.8\%$). But the second verification shows this factor has nothing to do with the alphabet — $H_b(\rho)+\rho \equiv H_3(\rho)$, and a binary alphabet obtains it equally (Appendix C-B1). The deployable gain specific to ternary is only the $20.8\%$ of fixed-length packing, and §5.2 has been rewritten accordingly.
3. **Causal identifiability**: in the potential-outcomes framework, unobserved confounding is a parameter that sensitivity analysis must bracket. In a ternary latent space it is simply $0$ — not an estimated quantity but an explicitly marked "undecidable."
4. **Revocability**: DISSOLVE returns an already crystallized latent variable to $0$ under new evidence. This is not "lowering confidence" but retracting an assertion that was previously used as fact.

We also give the complete design of five executable experiments (environment, baselines, metrics, expectations, failure criteria) and state explicitly what this paper does **not** claim. The value of this agenda, we argue, lies not in providing a new predictor but in turning "honesty" from an after-the-fact framing into a structural property that can be computed, stored, and optimized.

---

## 1 Introduction

### 1.1 Three goals of a world model, and the tension among them

A world model must serve three goals at once:

| Goal | Requirement | The other goal it conflicts with |
|------|------|------------------|
| **Prediction** | Given $s_t, a_t$, produce the distribution of $s_{t+1}$ | Conflicts with "expressing uncertainty": the more precise the prediction, the more it tends toward a point estimate |
| **Explanation** | Say "why," i.e. give causal structure | Conflicts with "fitting": models with high goodness of fit often mistake correlation for causation |
| **Actionability** | Support the decision "what to do now" | Conflicts with "coverage": to act one must commit, and commitment can be wrong |

Existing paradigms strike different trade-offs among the three, but at the **representational layer** they share one decision: latents are continuous, and uncertainty is an additive quantity.

That decision is very natural, because it makes everything differentiable, trainable, and optimizable by gradient. But it has a cost: **the model has no place to express "I refuse to decide."** When a continuous latent takes the value $0.02$, is that $0.02$ "close to zero," or "evidence was insufficient and a regularizer pulled it near zero"? The representation cannot tell — unless one adds an uncertainty head, an ensemble, or a post-hoc threshold.

### 1.2 Two compressions

We argue that the binary/probabilistic paradigm performs two compressions on "unknown," and both lose structure:

**First compression: unknown → a number.** "This cannot be decided under current knowledge" is encoded as $P = 0.5$ or $\sigma = 1.0$. The problem is that $P=0.5$ is itself an **assertion** — it asserts that "both directions are equally likely." But genuine ignorance may be "I do not even know how many directions there are." Using one scalar to represent both "the coin is fair" and "I do not know whether this is a coin" forces two different epistemic states into an isomorphism.

**Second compression: number → decision.** To make the model actionable, continuous values must be discretized into actions. The common practice is to take the maximum (argmax) or apply a threshold. This step amplifies "the difference between $0.51$ and $0.49$" into "the difference between acting and not acting," whereas a $0.01$ posterior gap is noise at most realistic signal-to-noise ratios.

The combined result of the two compressions is: **the model is forced to commit along every dimension, and so noise is promoted to a conclusion.** This is not a tuning problem; it is the absence of a third state at the representational layer.

### 1.3 The claim of this paper

> **The latent space of a world model should be ternary; $0$ is not the numerical zero but the epistemic state "not yet crystallized"; and computation is not symbol manipulation but the entropy-reducing process of refining a few $\pm1$ out of a mass of $0$s.**

This claim has three layers that must be kept apart (the distinction is used repeatedly below):

| Layer | Claim | Position of this paper |
|------|------|----------|
| **Semantic** | The information structure of the world is indeed dominated by "undetermined," with "determined" a sparse exception; ternary semantics is isomorphic to this | **Claimed**, with formalization and argument |
| **Algorithmic** | A ternary latent space + LLR accumulation + crystallize/dissolve operators yield measurable gains on some tasks | **Advanced as a falsifiable hypothesis**, with experimental design |
| **Physical** | Ternary is cheaper/faster in hardware | **Not claimed.** CMOS is binary; ternary must be emulated, pure overhead |

Conflating these three layers is the most common way this direction fails. This paper argues only at the first two.

### 1.4 Relation to prior work

The prior work TEA gave a preliminary validation on the task of "extracting sparse determinate patterns from noisy signals": with $n=512$ and a true certainty fraction $\rho = 7.8\%$, dual-rail LLR + crystallization achieved precision $1.000$ (zero false positives within a budget of $T=40$), whereas pointwise hard-threshold decision achieved accuracy only $0.064$ with a false-positive rate $0.922$ (see the TEA paper and experimental data). **Erratum (v2.0 re-check)**: that "zero false positives" depends on the observation horizon $T=40$ and on a numerically saturating threshold; it is not a structural property. The corrected criterion and the full audit are in `TEA架构_基础理论.md` §4 and §9.

The boundary of this result must be emphasized: it was obtained under **IID Gaussian noise, static patterns, and a synthetic sparse distribution**; what it proves is that "when certainty is sparse, accumulation + crystallization beats forced commitment," not that "ternary suits every task." What this paper does is push that conclusion from "signal extraction" to "world models," and turn it into a set of predictions others can overturn.

---

## 2 Related work

### 2.1 The lineage of world models

| Paradigm | Representative | Latent representation | How uncertainty enters |
|------|------|-----------|----------------|
| Recurrent world models | Ha & Schmidhuber (2018) | Deterministic RNN hidden state + VAE | Implicitly, via sampling |
| Probabilistic latents | Dreamer / DreamerV3 / Dreamer (Nature 2025) | Gaussian latents (mixed discrete and continuous) | Explicitly, as distribution variance |
| Joint-embedding prediction | JEPA / I-JEPA / V-JEPA | Continuous embeddings, predicting target representations | No explicit uncertainty; relies on ensembles or post-processing |
| Causal world models | Structural causal models + sequence models | Variables + causal graph | Potential-outcomes framework / sensitivity analysis |
| Neuro-symbolic | Logic rules + soft logic | Logical atoms + probabilities | Probabilistic soft logic |

All these paradigms are advancing rapidly on the **prediction** goal (the Dreamer line has matched or exceeded specialized methods on a range of control tasks). This paper does not compete with them on predictive accuracy; it points at a representational gap they all leave open: **no latent variable can take the value "I do not decide."**

### 2.2 Representing uncertainty: four existing solutions

| Solution | Approach | Relation to ternary |
|------|------|-------------|
| Bayesian / probabilistic | Posterior distribution | Ternary LLR accumulation is a **state-machine implementation** of log-domain Bayesian updating (see the equivalence note in §4.4) |
| Deep ensembles | Variance across models | Buys uncertainty with compute; expensive but effective |
| MC Dropout / temperature scaling | Approximate posterior | Post-hoc calibration; does not change the representation |
| Selective prediction / conformal | Learn "when not to answer," with coverage guarantees | **Functionally overlaps with ABSTAIN**; see the direct comparison in §6.2 |

The fourth class matters most, because it is this paper's strongest opponent: if all that is needed is "refuse to answer when one should" on a static distribution, conformal prediction provides a **distribution-free coverage guarantee** that TEA cannot give. This paper must be honest on that point (§9.2).

### 2.3 Three-valued logic and ternary computation

Three-valued logic is not new: Łukasiewicz (1920) and Kleene (1938) both introduced a "third value" (the latter is often cited as §64 of the 1952 textbook, which is only a restatement; the original source is the six-page 1938 paper [13]). Ternary hardware also really existed: the Soviet Setun (1958) and Setun-70 ran on balanced ternary for over a decade.

But the three-valued logic tradition deals with **truth** (true / false / unknown-as-truth-value), not with **epistemic state** (decided / undecided). This paper's $0$ and Kleene's $U$ are algebraically isomorphic and semantically different: Kleene's $U$ is "absence of a truth value," whereas this paper's $0$ is "raw material awaiting refinement," and can therefore be given operations that a purely logical system does not have — "enrichment," "exploration priority," "crystallization rate."

Recent ternary weight networks (TNN / BitNet b1.58) make $\{-1,0,+1\}$ practically realistic again, but one must be clear that the semantics of their $0$ is "this connection does not matter" (weight-pruning semantics), not "the certainty of this connection has not yet been refined" (epistemic semantics). That difference decides that TNN's $0$ is a compression trick while TEA's $0$ is a state primitive.

---

## 3 Restating the problem: what a world model actually has to represent

### 3.1 Three kinds of "not knowing"

To make "undecidable" a first-class citizen, it must first be separated from its two close relatives:

| Type | Meaning | Representation in the probabilistic paradigm | Representation in the ternary paradigm |
|------|------|--------------|--------------|
| **A. Gradual uncertainty** | A clear directional tendency, but insufficient evidence | $P = 0.7$ | $0$ (LLR below threshold) |
| **B. Structural uncertainty** | This dimension is **simply unobservable** under current observation | Forced to a value (usually the prior) | $0$, with $\partial e/\partial \text{obs} = 0$ (observation channel closed) |
| **C. Conflictual uncertainty** | Positive and negative evidence coexist and nearly cancel | $P \approx 0.5$ | $0$, but the dual-rail components $(L^+, L^-)$ are readable |

TEA's dual-rail design has a benefit here that nothing else has: **type-C uncertainty is readable**. When positive evidence has accumulated to $7.2$, negative evidence to $6.8$, and the net difference $0.4$ has not crossed the threshold, the model can say not only "I am unsure" but "I see 7.2 for and 6.8 against." In a probabilistic representation this information is flattened into a number near $0.5$, losing the fact that "the conflict is intense."

### 3.2 What a world model really needs is not "accurate prediction"

A frequently overlooked fact: the error of a world model is not equivalent to the error of a decision. In most control tasks, **being right on the critical dimensions and abstaining on the irrelevant ones** is better than **being roughly right on all dimensions**.

Consider a simple cost structure: the state has $n$ dimensions, decisions depend on only $k \ll n$ of them; a wrong decision on a dimension costs $c$, and abstaining costs $c_a \ll c$. The optimal policy is then obviously to pursue certainty on those $k$ dimensions and abstain on the rest. A probabilistic world model cannot do "structural abstention" — every dimension must emit a value, differing only in variance; and variance does not tell the downstream whether "this dimension should enter the decision."

This is the paper's **first operational argument**: what a ternary latent space provides is not better prediction but **decision-relevant selectivity**.

---

## 4 Formalization: the ternary latent world model (T-WM)

### 4.1 State space and prior

Define the latent state space

$$\mathcal{Z} = \{-1, 0, +1\}^{n}, \qquad z_i \in \{+1, 0, -1\}$$

where $+1$ is "the feature tends to be present," $-1$ "tends to be absent," and $0$ "undecidable." The prior is asymmetric:

$$P(z_i = 0) \gg P(z_i = \pm 1), \qquad \rho \triangleq P(z_i \neq 0) \ll 1$$

$\rho$ is called the **certainty density**. Every economic argument in this paper rests on the empirical assumption $\rho \ll 1$; as $\rho \to 1$ the ternary representation degenerates into an ordinary sign representation and the advantage vanishes (see §9).

### 4.2 The confidence trit

A discrete ternary value cannot express "converging." Attach a continuous confidence to each dimension:

$$\tau_i = (z_i, c_i), \qquad c_i = \sigma\!\left(|L_i|\right) = \frac{1}{1 + e^{-|L_i|}}$$

$L_i$ is the **dual-rail log-likelihood ratio** (LLR): $L_i > 0$ means evidence favors $+1$, $L_i < 0$ favors $-1$, and $|L_i|$ measures the strength of evidence. The **crystallization** criterion:

$$\text{Decided}(\tau_i) \iff |L_i| \ge \theta \iff c_i \ge \sigma(\theta)$$

$\theta$ is the only core knob in the architecture (in the companion kaleidoscope demo, $\theta$ is exactly the parameter modulated in real time by the low and high frequency bands of the audio). **But beware that it has two mutually incompatible semantics**: it can be "the cost of refusing to answer" (Chow's $c_r$), or "the tolerated family-wise error rate" (the $\alpha$ of multiple testing), and the two differ by orders of magnitude; TEA v1.0 conflated them, and in its implementation $\theta$ was never read at all (see `TEA架构_基础理论.md` §9.2). Wherever this paper says $\theta$, it means the family-wise error rate reading, i.e. the criterion should be written

$$
|L_i| \ge z\sqrt{t},\qquad z \text{ calibrated so that } \Phi(-z)\le \alpha/n
$$

rather than $|L_i|\ge a$ (a fixed threshold). The reason is in `TEA架构_基础理论.md` §4.2: under a fixed threshold the crossing probability tends to $1$ as the observation lengthens.

### 4.3 Transition operators: ternary dynamics and "two kinds of zero"

The core of a world model is the transition $z_t \to z_{t+1}$. The most easily misunderstood point about ternary transitions is that **they are not merely "quantizing a continuous value"**; they provide two different "zeros":

| Transition | Semantics | Can the binary/probabilistic paradigm distinguish it? |
|------|------|--------------------|
| $+1 \to +1$ | **Persist**: the feature stably exists; no state transition | Yes (the value is unchanged) |
| $+1 \to 0$ | **Suspend**: the evidence that supported it is gone; back to undecidable | **Hard**: confused with "the value got smaller" |
| $0 \to +1$ | **Crystallize**: new evidence fixes the feature | Yes (but cannot distinguish "it truly appeared" from "it crossed a threshold") |
| $+1 \to -1$ | **Flip**: the previous conclusion is overturned | Yes (but with no intermediate state; the flip is a jump) |
| $0 \to 0$ | **Unchanged** (neither new evidence nor crystallization) | **No**: cannot be distinguished from "persistently uncertain" or "not observed" |

The last row is the key. In a continuous latent space, "$0 \to 0$" may be "this dimension was not observed today," or "it was observed but yielded no information," or "it was observed and the evidence cancelled." The three have completely different meanings for downstream planning (the first should trigger active perception, the second should down-weight the dimension, the third should request disambiguating evidence), yet in the representation they are the same number.

**Honest statement**: it must be conceded that the ternary alphabet alone is **not sufficient** to distinguish these cases — what distinguishes them is the transition structure (whether an observation occurred) and the readability of the dual-rail components, not the symbol $0$. The argument of this section is therefore that "ternary + dual rail + observation mask" beats "continuous value + variance," not that "ternary alone beats everything."

### 4.4 The observation operator: evidence injection and equivalence

Given observation $o_t$, the evidence increment for each dimension is

$$e_i^{(t)} = \log \frac{p(o_t \mid z_i = +1)}{p(o_t \mid z_i = -1)}, \qquad L_i \leftarrow \lambda L_i + e_i^{(t)}$$

$\lambda < 1$ is a forgetting factor (indispensable in non-stationary environments).

**Equivalence statement (which must be spelled out)**: the accumulation above is mathematically equivalent to log-domain Bayesian updating. But **do not** say "at $\lambda=1$ it is SPRT": Wald's SPRT has two-sided thresholds $A,B$ plus a stopping rule, whereas TEA has a single threshold plus state latching; they are in the same family but not equivalent (Appendix C-D). This paper does **not** invent a new statistical algorithm. Its claim is that elevating this existing algorithm into a coherent architecture of **state primitives + instructions + storage hierarchy** makes "refusing to decide" part of the model's output rather than post-processing.

The difference is real, and limited: it is an engineering and semantic contribution, not a statistical one.

### 4.5 The decision operator: crystallization gating

The output of a world model is not a state but an action. Define a ternary policy:

$$\pi(a \mid \tau) = \begin{cases}
\pi_{\text{act}}(a \mid z) & \text{if } \text{Decided}(\tau) \\
a_{\text{info}} & \text{if } |L| < \theta \ \text{and information is valuable} \\
a_{\text{safe}} & \text{if } |L| < \theta \ \text{and information is not valuable}
\end{cases}$$

That is: **act if you can decide, buy information if you cannot, and be conservative if information cannot be bought.** This differs essentially from $\varepsilon$-greedy exploration: $\varepsilon$-greedy perturbs randomly around "the known optimum," whereas ternary gating invests systematically in "the unknown" — the former is noise, the latter is investment.

### 4.6 Relation to POMDPs

The belief state $b_t$ of a POMDP is a continuous distribution; a ternary latent space can be seen as its **projection**: projecting the belief onto three regions by threshold. The projection of course loses information — but what it loses is "the fine shape of the belief" and what it keeps is "whether to act."

In the language of the information bottleneck: the ternary projection is a quantizer of extremely low capacity. Its benefit comes from **matching quantization error to decision loss** — when decisions depend only on "sign + whether it is credible," preserving the fine shape of the belief is waste. This argument holds provided the decision structure really is coarse (which is true of most control tasks); once decisions need fine probabilities (expected-utility maximization, risk pricing), ternary is not enough (§9.1).

---

## 5 Four structural arguments

This section is the core of the paper. Each argument follows the same format: **proposition → argument → boundary → falsifiable prediction**.

### 5.1 Argument one: the commitment penalty (a Fano bound)

**Proposition 1.** Let the latent variable be $X \in \{-1,0,+1\}$ with observation $Y$. Any **forced-to-answer** deterministic decoder $\hat{X}(Y)$ satisfies the exact Fano relation

$$H_b(P_e) + P_e \ \ge\ H(X \mid Y)$$

and hence $P_e \ \ge\ H(X \mid Y) - 1$.

**Proof.** Fano's inequality: $H(X\mid Y) \le H_b(P_e) + P_e \log_2(|X|-1)$. Here $|X| = 3$, so $\log_2(|X|-1) = 1$, which gives the first inequality. Applying $H_b(P_e)\le 1$ then gives the second — note that this step is a **relaxation**, not a sharpening; what is lost is discussed below. $\square$

**Meaning.** The maximum conditional entropy of a ternary variable is $\log_2 3 = 1.585$ bit. When the conditional entropy $H(X\mid Y)$ exceeds $1$ bit, **any decoder that must answer** has error at least $H-1$.

One misreading must be blocked here: $H>1$ does **not** mean "almost no idea which of the three to pick." Solving $q=(a,\frac{1-a}{2},\frac{1-a}{2})$ for $H=1$ gives $a=0.773$ — the maximum posterior is already $0.77$, a fairly confident state, and $H-1=0$, so the bound is exactly vacuous (Appendix C-A4). The linear form has force only as $H\to\log_2 3$, where it gives $0.585$.

**The exact form is far more useful than the linear one.** The first inequality, $H_b(P_e)+P_e \ge H$, can be inverted: given $H$, solve $H_b(p)+p=H$ for the error floor $p^\ast(H)$. At the uniform point $p^\ast(\log_2 3) = 2/3$ **exactly**, because $H_b(2/3)+2/3 = \log_2 3$; the linear form gives only $0.585$, gratuitously losing $0.082$. Over $H\in(1,\log_2 3)$ the maximum gap between the two is $0.218$ (Appendix C-A2). Wherever the text below says "commitment penalty," it means $p^\ast(H)$; $H-1$ is used only for intuition.

(It is worth recording why $2/3$ matters: it says that **under complete ignorance the optimal strategy for a three-way classification is to guess, and the chance of guessing wrong is $2/3$** — no "confidence" can lower that number. The essence of the commitment penalty is not "the model is not good enough" but "the information is not enough.")

**This is exactly where the structural defect of the binary/probabilistic paradigm comes from**: it has no "do not answer" action, so it can only output this unavoidable error rate as "some answer + a confidence." And from the downstream point of view, an answer with a confidence is nearly indistinguishable from a real answer — unless one trains a calibrator.

**Boundaries (which must be conceded).**
- The bound holds for **any decoder that must answer**. That qualifier is not rhetorical: a decoder allowed to abstain can break $H-1$ **on its answered set** — in the counterexample of Appendix C-A3, $H-1=0.457$ while the error rate on the answered set after abstention is $0.4$. If abstentions are counted as errors, the bound is restored ($0.64 \ge 0.457$). The benefit of ternary can therefore only be **higher coverage at a given error rate**, or a lower error rate at a given coverage — a difference of position on the risk–coverage curve, not a reduction of $P_e$. v1.0 wrote "any decoder" here and went on to claim "ternary does not reduce $P_e$," which its own counterexample refutes.
- If the task itself has $H(X\mid Y) < 1$ bit (observation is informative enough), ternary has no advantage at all and is pure overhead.
- For $H \le 1$, $P_e \ge H-1$ gives a non-positive bound; it is vacuous.

**Falsifiable prediction P1 (tightened in v2.0).** In a partially observable environment, replace the output head of the same backbone with (a) a softmax three-way classifier and (b) ternary LLR + crystallization gating, and compare on the same risk–coverage curve.

v1.0 predicted here that (b) would "strictly dominate for coverage $>50\%$," **which directly conflicts with the Chow optimality conceded in §6.2**: if the posteriors of (a) are calibrated, thresholding them is the Bayes-optimal selective rule, and any rule based on the same posterior (including (b)) can only lie on the same curve. The numerical demonstration in Appendix C-C1 supports this — the Chow rule gives risk $0.035/0.102/0.161/0.217/0.272$ at coverage $0.1/0.3/0.5/0.7/0.9$, all strictly below the random subset's $0.300$, and coincides with random at coverage $=1$.

Strict dominance of (b) can therefore **only** come from one of three sources: ① the probability head of (a) is uncalibrated; ② (b) uses information (a) does not have (observation mask, dual-rail conflict); ③ revocation across time is needed. The prediction becomes: **in regimes where ① or ③ holds, (b) has lower AURC; in regimes where (a) is calibrated and the task is static, the two curves should coincide.** If (b) does not dominate even in the former regime, the engineering value of Proposition 1 is false.

### 5.2 Argument two: bit economics (v2.0 corrected)

> **Why it changed.** v1.0 attributed "sparse ternary coding is $2.28\times$ cheaper than presence bit + sign bit" to the ternary alphabet. The second verification (Appendix C-B1–B5) shows that attribution does not hold: the factor comes entirely from "block coding versus fixed-length coding," which a binary alphabet obtains equally. This section is rewritten according to the verification; the claimable bit benefit drops from $2.28\times$ to $20.8\%$, and it is made explicit that this comes from **packing**, not from **representation**.

**Proposition 2 (corrected).** In the information-theoretic sense, the ternary alphabet has **no** bit advantage over the binary representation "presence bit + sign bit"; the only deployable advantage is the $20.8\%$ of fixed-length dense packing (5 trits in 8 bits, i.e. $1.6$ vs $2.0$ bits/trit).

**Why $2.28\times$ is not ternary's doing.** Let $\Pr(z=0)=1-\rho$ and $\Pr(z=\pm1)=\rho/2$. The zeroth-order ternary entropy is

$$
H_3(\rho) = -(1-\rho)\log_2(1-\rho) - \rho\log_2\frac{\rho}{2}
$$

and the entropy of encoding the same variable as "presence bit + sign bit" is $H_b(\rho) + \rho$. The two are **identical**, because $-\rho\log_2\rho+\rho = -\rho\log_2(\rho/2)$:

$$
H_b(\rho) + \rho \;\equiv\; H_3(\rho)
$$

Numerical check: over $4000$ points of $\rho$ in $(0,1)$, the maximum deviation is $4.4\times10^{-16}$. That is, as long as block coding is allowed, the binary and ternary representations reach **the same code length**. The $2.28\times$ is the gap between "entropy coding and fixed-length coding," and has nothing to do with the alphabet.

**Four conventions, measured** ($\rho=0.078$, $n=512$, $k=40$)

| Encoding | Block coding allowed | bits/trit | Relative to $H_3$ |
|---|:---:|---:|---:|
| Ternary enumerative code ($k=40$ of $n=512$) | Yes | 0.466 | 0.99× |
| Binary + arithmetic coding (presence bit + sign bit) | Yes | 0.473 | 1.00× |
| Ternary per-symbol Huffman | No | 1.078 | 2.28× |
| Presence bit + sign bit (fixed length) | No | 1.078 | 2.28× |
| Dense ternary (5 trit / 8 bit) | — | 1.600 | 3.38× |
| Dense binary (2 bit storing $\{-1,0,+1\}$) | — | 2.000 | 4.23× |
| TEA sparse index (5 B/nonzero $+$ 1/8 B/trit) | — | 4.141 | 8.75× |

Three readings, none of them flattering:

1. **Under per-symbol coding, ternary has no benefit at all.** The Huffman code length over $\{0,\pm1\}$ is exactly $(1,2,2)$, with expectation $1+\rho$ — bit for bit the same as "presence bit + sign bit." The reason is that a single-symbol code has a 1-bit floor, and for $\rho\ll1$ that floor is set by "is it zero," so the sign bit cannot be saved. At $\rho=0.005$ per-symbol ternary is $1.005$ bits/trit while $H_3=0.050$ — a factor of 20.
2. **Under block coding, the two are the same length.** The figure $0.473$ is available to binary as well; it is precisely the "enumerative lower bound" column of Table 8 in the TEA paper, and that column holds for both alphabets.
3. **In a deployable format, ternary is actually more expensive.** TEA's index format at $\rho=7.8\%$ is $4.14$ bits/trit, $2.07\times$ that of 2-bit packing ($265$ B vs $128$ B). The index format wins only for $\rho<2.5\%$ — the crossover is correct ($5d+\frac18<\frac14 \Rightarrow d<2.5\%$), but it means "only if $\rho$ is below $2.5\%$" is there a gain.

**So what is left.** What the ternary alphabet really buys is **addressing locality**: one value per position, "empty" and "sign" at the same address, no extra mask plane. A binary sparse representation either uses a separate mask bit (two memory accesses for random access) or uses indices (which is more expensive at $\rho=7.8\%$). The benefit of ternary is therefore **engineering complexity and the number of memory accesses**, not the number of bits; the entire bit-level benefit is the $20.8\%$ of fixed-length packing.

This conclusion is **weakening but not fatal** for the paper's position: as long as the latent space is stored densely, ternary has a certain $20.8\%$ gain; but to reach the $H_3$ tier one must give up random access, which directly conflicts with the requirement that "latent variables be indexable by dimension downstream." **The real upper bound on the benefit is set by the access pattern, not by the alphabet.**

**Boundaries.**
- The $20.8\%$ is a fixed-length comparison of "5 trit / 8 bit" against "2 bit." If the baseline uses a different packing (e.g. 3 trit / 5 bit, i.e. $1.667$ bits/trit), the number changes.
- For $\rho>2.5\%$ the index format fails (TEA paper §8); for $\rho>30\%$ even the $20.8\%$ is overtaken by the gain from entropy coding, and the ternary representation should fall back to "binary + entropy coding."
- Theoretical code length is not actual code length: alignment, SIMD friendliness, and random access all consume some of it, and TEA's measurements consumed all of it.

**Falsifiable prediction P2 (corrected).** Measure $\rho$ and the memory access pattern on the actual latents of a world model. If $\rho>0.3$, or if the downstream is dominated by sequential scanning (block codes usable), the bit benefit of ternary goes to zero and one should fall back to binary + entropy coding; if $\rho<2.5\%$ and random access is required, the index format's benefit is measurable. **What this prediction can now falsify is the $20.8\%$ gain, not the $2.28\times$ gain — a downgrade this paper is willing to accept.**

---

### 5.3 Argument three: causal identifiability

**Proposition 3.** In the potential-outcomes framework, unobserved confounding is a free parameter that sensitivity analysis must bracket; in a ternary latent space it can simply take $0$, whose semantics is "this path is undecidable," not "the strength of this path is zero."

**Argument.** The core difficulty of causal inference is that the difference between $P(y \mid do(x))$ and $P(y \mid x)$ is determined by unobserved confounding $U$, which is unobservable. Traditional practice comes in two kinds:
1. **Assume no confounding** (an identifiability assumption) — yielding a point estimate that may be severely biased;
2. **Sensitivity analysis** — giving bounds of the form "if the confounding strength is $\gamma$, the conclusion would flip," outsourcing the uncertainty to the reader's judgment.

The ternary representation offers a third path: encode $U$ explicitly as a $0$-state variable. The proposition "$X$ has a causal effect on $Y$" then takes values in $\{+1, 0, -1\}$, where $0$ means precisely "under current observation this effect is not identifiable." A downstream planner seeing $0$ does not read it as "the effect is zero" but as "this causal edge should not be used for counterfactual reasoning."

**There is a real and subtle benefit here**: in the probabilistic paradigm, "the effect is zero" and "the effect is unidentifiable" both appear as "the posterior concentrates near 0," differing only in variance; and variance is uninterpretable to the downstream — a wide posterior may come from "few samples" or from "unobserved confounding," and the two require completely different responses (more samples versus a different experimental design).

**Boundaries.**
- This claim does **not** solve the causal discovery problem itself. It only makes "unidentifiable" a state that can be propagated, stored, and read by the downstream.
- If observation is sufficient (no confounding, enough samples), the ternary causal model should degenerate into an ordinary causal model; the $0$ state then disappears and the architecture brings no benefit.
- Formalizing "unobserved confounding = 0" requires extending structural causal models to the ternary domain; this paper gives only the direction, not complete semantics (see §9.3).

**Falsifiable prediction P3.** On synthetic SCMs with unobserved confounding, compare (a) standard causal discovery + sensitivity bounds with (b) ternary constraint propagation. Prediction: (b) is no worse than (a) in the precision of edge-orientation decisions, and on the set of edges **explicitly marked undecidable**, its true "orientation error rate" is significantly lower than that of the edges (a) forced into an orientation. If (b)'s undecidable set is indistinguishable from a random subset, the ternary marking carries no information.

### 5.4 Argument four: revocability (DISSOLVE)

**Proposition 4.** For non-stationary environments, "retracting an already crystallized assertion" and "lowering the confidence of an assertion" are two different operations, and the former cannot be equivalently implemented by continuously adjusting the latter.

**Argument.** Suppose a latent variable crystallizes to $+1$ at $t_1$, the downstream acts on it with action $a$, and receives feedback. At $t_2$, new evidence shows the feature does not in fact exist. Then:

- **Probabilistic model**: update the posterior $P \to 0.1$. This is a **new judgment**, but it does not tell the downstream "the action you took earlier on the basis of $+1$ was wrong." The correction must be performed by an external mechanism (replay, backpropagation, explicit rollback).
- **Ternary model**: DISSOLVE sets $z_i$ from $+1$ back to $0$, and (optionally) records a dissolution event. This is a **state transition** that the downstream can listen to as an event, thereby triggering re-planning.

In other words: the probabilistic model provides "a current snapshot of belief," the ternary model provides "the life cycle of belief." For static tasks the two are equivalent; for online learning, streaming sensing, and multi-turn dialogue — settings in which **beliefs expire** — the life cycle is indispensable.

**Boundaries (the strongest in this paper).**
- DISSOLVE cannot prevent errors; it can only make them **traceable**. A model that crystallizes wrongly and has DISSOLVE is still a wrong model, just a better-documented one.
- TEA's static experiments **have never triggered DISSOLVE** — this is a completely untested mechanism, whose cost (jitter from frequent flipping) and benefit (speed of adaptation) are both unmeasured. This is the highest-priority gap in the agenda, and the one most likely to falsify this paper.
- If the forgetting factor $\lambda$ is small enough (fast forgetting), a probabilistic model can also approximately implement "expiry," and the independent value of DISSOLVE declines.

**Falsifiable prediction P4.** In non-stationary environments where patterns drift over time, compare (a) a probabilistic model with a tuned $\lambda$ and (b) ternary + DISSOLVE. Prediction: (b) has a shorter adaptation delay at drift points (steps from drift to re-crystallization), with jitter (the false flip rate during drift-free periods) not significantly higher. If (a) is simultaneously better than (b) in both adaptation delay and jitter for any $\lambda$, DISSOLVE has no independent value.

---

## 6 Information-theoretic and decision-theoretic analysis

### 6.1 Three metrics

The TEA framework characterizes the quality of "extraction" with three quantities, transplanted here to world models:

$$\text{Yield } Y = \frac{1}{n}\sum_i \mathbb{1}[|L_i| \ge \theta] \qquad \text{(fraction answered)}$$

$$\text{Precision } \Pi = \Pr(z_i \text{ correct} \mid |L_i| \ge \theta) \qquad \text{(probability of being right when answering)}$$

$$\text{Honesty } \mathrm{Hon} = \Pr(\text{not answering} \mid \text{truly undecidable}) \qquad \text{(does it abstain when it should)}$$

The third metric is unique to TEA. Traditional evaluation looks only at accuracy, so a model that forces an answer under insufficient evidence scores the same as one that honestly abstains — or even higher (because its coverage is $100\%$). This creates a systematic incentive to "manufacture an answer." **Introducing honesty is, in essence, changing the incentive structure of evaluation**, which matters more than any specific algorithm.

### 6.2 A direct comparison with reject-option decision theory

The reject option is sixty years old. Chow (1970) gave the optimal reject rule: for a $K$-class problem, reject when the maximum posterior $\max_k P(k\mid x) < 1 - c_r$ (where $c_r$ is the reject cost relative to the misclassification cost).

**It must be conceded**: if the posterior is accurate, Chow's rule is optimal and ternary gating cannot beat it. The difference lies elsewhere:

| Dimension | Chow / selective prediction / conformal | Ternary gating (TEA) |
|------|---------------------------|---------------|
| Source of posterior | Requires an explicit probability head, usually needing calibration | LLR accumulation, no separate probability head |
| Meaning of the threshold | A calibration parameter, tuned on a validation set | A structural parameter $\theta$, coupled to evidence accumulation |
| Form of rejection | An external gate (`if conf < τ: escalate`) | An internal model state |
| Coverage guarantee | Conformal provides a **distribution-free** guarantee | **No guarantee**; empirical only |
| Ability to correct | Independent for each call | DISSOLVE can retract |
| Readability of conflict | The posterior is flattened | The dual-rail components expose conflict strength |

The conclusion is clear: **for the goal of "reliable abstention on a static distribution," conformal prediction is strictly better than this scheme**, because it gives a guarantee and this paper does not. The paper's argument must therefore rest on three other things: the architectural simplicity of having no separate probability head, the revocability of DISSOLVE, and the readability of conflict.

### 6.3 Cost-sensitive analysis

Let the cost of a false positive (deciding $\pm1$ when the truth is $0$) be $c_{FP}$, the cost of a miss (deciding $0$ when the truth is $\pm1$) be $c_{FN}$, and the cost of the abstention action itself (querying, computing, escalating to a human) be $c_a$. Let $Y=\Pr(\text{decided})$ be the answer rate. The three cost terms do not overlap: $c_{FP}$ is paid only when "answered and wrong"; $c_{FN}$ only when "abstained but could have decided" (opportunity loss); $c_a$ on every abstention (action cost). The expected cost is

$$\mathbb{E}[C] = c_{FP}\,\Pr(\text{decided}\wedge\text{wrong}) + c_{FN}\,\Pr(\text{abstain}\wedge\text{was decidable}) + c_a\,(1-Y)$$

**v1.0 wrote $c_a\cdot Y'$ here and never defined $Y'$**, which amounts to recording the abstention rate as the answer rate — the sign and the dimension are both inverted. Corrected.

The optimal policy sets $\theta$ where "the marginal benefit of further accumulation $=$ the marginal cost of waiting"; this is decision-theoretic common sense rather than a theorem of this paper, and is not proved here. When $c_{FP} \gg c_{FN}$, $\theta$ rises (more conservative); otherwise it falls.

**The source of zero false positives (v2.0 corrected)**: true $\pm1$ have linearly drifting evidence, so after standardization $|Z_t|$ tends almost surely to $\infty$ (note: "tends to," not "increases monotonically"); true $0$ have a supremum of $|Z_t|$ whose distribution is independent of the horizon. Once the threshold $z$ is calibrated by $\Phi(-z)\le\alpha/n$, the two classes are separated in $Z$-space and the false-positive rate does not rise as observation lengthens. **Note**: if the threshold is applied to the unstandardized $L_t$ (as TEA v1.0 did), the null crossing probability tends to $1$ with $T$ and "zero false positives" promptly disappears; the v1.0 phenomenon that "precision is constantly $1.000$ as $\theta$ sweeps from $0.5$ to $0.99$" was in fact caused by that parameter being inert in the implementation. See `TEA架构_基础理论.md` §4.2–4.3 and §9.2.

This property is exactly what a world model most wants: **it means that "conservative" need not be paid for with "unreliable."**

---

## 7 Experimental design

The five experiments below are ordered by "most likely to falsify this paper." Each states a failure criterion — if it is not met, the corresponding argument should be withdrawn.

### 7.1 Experiment A: object permanence under occlusion

| Item | Content |
|----|------|
| Environment | A 2D grid world where several objects can be fully hidden by occluders; during occlusion there is no observation channel at all |
| Task | Predict the occupancy of each cell $k$ steps ahead |
| Baseline | (a) A binary occupancy grid (log-odds); (b) ternary latent space + LLR |
| Metrics | **False-absence rate** (fraction where the object is still there but predicted "empty"), **false-presence rate**, coverage |
| Expectation | (b) outputs $0$ in the occluded region rather than $-1$; (a), having no observation, decays occupancy probability below $0.5$ and declares "empty," giving a much higher false-absence rate |
| Failure criterion | If (a)'s probabilistic representation has a false-absence rate no higher than (b)'s at equal coverage, argument one fails on the object-permanence task |

This is the experiment that most directly exhibits "the difference between $-1$ and $0$": when an object is occluded, the correct answer is "undecidable," not "absent."

### 7.2 Experiment B: DISSOLVE under non-stationary drift

| Item | Content |
|----|------|
| Environment | A hidden pattern flips sign every $T$ steps with probability $p_{\text{drift}}$ |
| Baseline | (a) A probabilistic model + optimal $\lambda$ (grid search); (b) ternary + DISSOLVE |
| Metrics | **Adaptation delay** (steps from drift to re-crystallization), **jitter rate** (false flip rate during drift-free periods), AUC |
| Expectation | (b) has a shorter adaptation delay with no significantly higher jitter; (b)'s dissolution events align in time with the true drift points |
| Failure criterion | If some $\lambda$ makes (a) no worse than (b) in both delay and jitter, DISSOLVE has no independent value and argument four is withdrawn |

**This is the most critical experiment in the agenda**, because TEA's DISSOLVE has never been triggered in any experiment. A mechanism that has never fired has its very existence as an open question.

### 7.3 Experiment C: "undecidable" in causal discovery

| Item | Content |
|----|------|
| Data | Synthetic SCMs (with known ground-truth graphs), deliberately including unobserved confounding; supplemented by real data (e.g. gene-expression perturbation data) |
| Baseline | (a) PC / GES + sensitivity analysis; (b) ternary constraint propagation |
| Metrics | Precision of oriented edges; **orientation error rate on the undecidable edge set** (lower is better); coverage |
| Expectation | In (b)'s undecidable set, the true orientation error rate is significantly lower than among edges forced into an orientation |
| Failure criterion | If (b)'s undecidable set shows no statistical difference from a random subset in error rate, the ternary marking carries no information and argument three is withdrawn |

### 7.4 Experiment D: ternary latent space vs Gaussian latent space

| Item | Content |
|----|------|
| Environment | Partially observable continuous control tasks (e.g. visual control with occlusion, Crafter-like open worlds) |
| Baseline | A Dreamer-style Gaussian latent world model (same backbone, same parameter order of magnitude) |
| Control | Add "entropy-threshold abstention" (a post-hoc gate) to Dreamer |
| Metrics | Return, sample efficiency, **risk–coverage curve / AURC**, bits per step, inference FLOPs |
| Expectation | Absolute return may be comparable or slightly lower (ternary quantization loses information); on the risk–coverage curve **no worse than** the baseline, and better where the baseline posterior is uncalibrated or revocation is needed (per the tightened P1 of §5.1) |
| Failure criterion | If the ternary version is dominated on AURC by "Gaussian + posterior thresholding," the engineering value of argument one fails |

This experiment must declare up front that it "does not pursue absolute return," or it will inevitably be misread as "ternary beats Dreamer."

### 7.5 Experiment E: abstention in embodied decision-making

| Item | Content |
|----|------|
| Environment | Safety-critical action selection (autonomous-driving takeover, robotic grasping of uncertain objects) |
| Metrics | **Mistaken-action rate / number of severe errors** (primary), takeover rate, task completion rate |
| Expectation | At an equal task completion rate, ternary gating has significantly fewer severe errors |
| Failure criterion | If at an equal takeover rate the number of severe errors does not differ, ABSTAIN has merely converted errors into human labor cost |

### 7.6 Metric summary and reporting standard

Any experiment claiming to validate this paper must report all of:

1. **The complete risk–coverage curve**, not a single point. A single-point comparison can be gamed at any location.
2. **Honesty rate** and **yield**, not accuracy alone.
3. Comparison with **baselines of the same parameter order of magnitude**, not with models of different scale.
4. **The concrete form of failure cases** (which dimensions were abstained on, and why), not only aggregate numbers.

If any one is missing, the conclusion cannot be trusted.

---

## 8 Engineering feasibility

### 8.1 The cost of emulating ternary on binary hardware

CMOS is binary. Ternary operations must be emulated with two or more bits, or approximated with fixed-point numbers quantized to $\{-1,0,+1\}$. This means:

- **Arithmetic** (add, multiply) has no native acceleration in the ternary domain and is pure overhead on a general-purpose CPU;
- **Storage** can benefit (§5.2), because packing is possible;
- **Logic** (MIN/MAX implementing ternary AND/OR) can be implemented cheaply via lookup tables.

Conclusion: the benefit of ternary **can only lie at the "representation and storage" layer, not at the "arithmetic throughput" layer**. This is consistent with the explicitly inapplicable boundaries of the TEA paper (general arithmetic, graphics rendering, and hard real-time are all pure overhead).

### 8.2 The state of ternary networks

Work such as BitNet b1.58 has made inference with $\{-1,0,+1\}$ weights usable, but its $0$ means "the weight is unimportant" (pruning semantics), which differs from this paper's "undecidable" semantics. Existing measurements (recorded in the TEA discussion notes, **with no script and no paper — not used as a basis for any claim here**) indicate that on a general-purpose x86 CPU, native SIMD ternary decoding reaches only $69\%\sim75\%$ of INT8 AVX2 and never exceeds it — a ceiling set by the ratio of VPSHUFB decode instructions to vector ALU work, not an implementation problem.

The engineering recommendation of this paper is therefore a **hybrid architecture**, not a "fully ternary world model":

```
┌──────────────────────────────────────────┐
│  Continuous/probabilistic backbone        │
│  (vision encoding, dynamics)              │
│  FP16/FP8, standard GPU training          │
├──────────────────────────────────────────┤
│  Ternary decision head (this paper's      │
│  contribution)                            │
│  Dual-rail LLR accumulation +             │
│  crystallization gating + DISSOLVE        │
│  Sparse storage, indexable, auditable     │
└──────────────────────────────────────────┘
```

The reason for this layering: **uncertainty is only valuable at the decision point.** Intermediate feature maps do not need "undecidable"; the final action choice does. Putting ternary in the right place maximizes the benefit and minimizes the cost.

### 8.3 A semantic sandbox: the infinite ternary 3D kaleidoscope

The companion interactive demo (`kaleidoscope/index.html`, a single-file WebGL2 implementation) is not decoration but a **semantic sandbox**: it turns the formalization of this paper into something that can be seen directly.

| Concept in this paper | Counterpart in the demo |
|---------|--------------|
| Evidence field $e(p)$ | Spatial density field + three audio bands + observer light cone |
| LLR accumulation | The field value itself is the accumulated log-likelihood ratio |
| Crystallization threshold $\theta$ | A single real-time knob, modulated by low frequencies (pushing toward crystallization) and high frequencies (pushing toward collapse) |
| $+1$ CRYSTALLIZE | A solid, glowing crystal |
| $0$ ABSTAIN | A translucent shell / suspended mirror |
| $-1$ DISSOLVE | The crystal collapses into a dark hole (it genuinely disappears geometrically) |
| Dual-rail conflict | Positive and negative field components tug at the same location, showing as color flickering between cyan and magenta |
| Sparse certainty | The three-state proportions on the HUD (typical values: crystallized $3\%$, suspended $96\%$, collapsed $1\%$) |

This sandbox lets one see directly something that is not obvious in the formulas: **when $\theta$ rises slightly, most of the world falls back to $0$ while the already crystallized part barely changes** — precisely the visual rendering of "precision is insensitive to $\theta$; $\theta$ only regulates the yield."

---

## 9 Limitations and boundaries of applicability

This section is the most important in the paper. A proposal that does not state its boundaries does not deserve to be called a proposal.

### 9.1 Explicitly inapplicable

| Scenario | Verdict | Reason |
|------|------|------|
| Settings requiring fine probabilities (insurance pricing, risk measurement) | ❌ | Three-level granularity is insufficient; expected utility needs continuous probabilities |
| General arithmetic / graphics rendering / hard real-time | ❌ | Emulation overhead is unpredictable and yields nothing |
| Latent spaces with high certainty density ($\rho > 0.3$) | ❌ | The sparsity advantage disappears and ternary degenerates into a sign representation |
| Control requiring a proof of mathematical optimality | ⚠️ | The axiomatic system of ternary policies has not been established; optimality cannot be proved |
| Supervised tasks with sufficient observation | ❌ | If the input is noise-free there is nothing to extract; pure overhead |

### 9.2 The four objections most unfavorable to this paper

**(1) "This is just selective prediction repackaged."**
Partly true. If the goal is only "reliable abstention on a static distribution, with guarantees," conformal prediction is better and this paper should not be used. The paper's footing must rest on revocability across time (DISSOLVE) and on the readability of conflict — and **neither yet has experimental evidence**.

**(2) "A continuous latent plus a threshold achieves the same effect."**
True for static tasks. The benefit of ternary must come from "structure that does not permit vagueness": a probabilistic model can always output $0.501$ and never be questioned; a ternary model cannot. This is **the auditability imposed by a constraint**, and its value is engineering and social rather than statistical. This paper should not dress it up as an accuracy advantage.

**(3) "The Fano bound holds for both sides; ternary does not change it."**
Entirely correct. Ternary does not reduce the error; it changes the **form** of the error (from "confident mistakes" to "explicit abstention"). If the downstream cannot use "explicit abstention" (e.g. no human takeover channel, no information-seeking action), ternary is worthless. **This is the most vulnerable point in the paper**, and the reason Experiment E exists.

**(4) "Your DISSOLVE has never been triggered."**
This cannot be rebutted; only experiments can answer it (§7.2). Until then, argument four should be regarded as a **hypothesis**, not a conclusion.

### 9.3 Formalization gaps

- **Ternary structural causal models**: this paper gives only the intuition "unobserved confounding = 0," not complete do-calculus semantics over the ternary domain. This is an open problem.
- **An axiomatic system for ternary policies**: VNM-style expected utility has complete axioms (von Neumann–Morgenstern); ternary gating has none. The absence of axioms means one cannot prove that "crystallization gating is optimal," only that "it matches a certain intuition."
- **Multivariate coupling**: all discussion in this paper is dimension-wise independent. Real latents are highly correlated, and the combinatorial explosion of joint ternary states and the consistency constraints (e.g. "A implies B") are unaddressed.

### 9.4 Empirical gaps

| Gap | Status |
|------|------|
| Non-stationary environments | Completely open; DISSOLVE never triggered |
| Direct comparison with probabilistic / particle filtering | Not done |
| Real data (non-synthetic distributions) | Not done |
| Large latent spaces ($n \gg 512$) | Not done |
| Fair comparison with conformal prediction | Not done |

---

## 10 Conclusion and research agenda

### 10.1 Conclusion

The core claim of this paper compresses into three sentences:

1. **At the representational layer**: the latent space of a world model should allow "undecidable" to exist as a state, rather than compressing it into a number. The $0$ of balanced ternary provides that position, and its semantics (raw material awaiting refinement) is closer to the needs of world models than Kleene's $U$ (absence of a truth value).
2. **At the computational layer**: world modeling can be restated as entropy reduction — refining a sparse set of $\pm1$ out of a mass of $0$s, and dissolving them back to $0$ when evidence reverses. This definition promotes "how many credible conclusions were extracted" to the primary metric and demotes "how fast it computes" to a secondary one.
3. **Methodologically**: the value of this proposal does not depend on whether it is faster but on whether it is more **honest** — and honesty must be computable, storable, auditable, and falsifiable, or it is merely rhetoric.

### 10.2 Agenda

Ordered by "most likely to falsify this paper":

| Priority | Task | Decision criterion | Consequence if it fails |
|--------|------|---------|-------------|
| High | Experiment B: non-stationary DISSOLVE | Shorter adaptation delay, no higher jitter | Argument four withdrawn; the paper retreats to a static framework |
| High | Experiment A: object permanence under occlusion | Significantly lower false-absence rate | Argument one loses its most intuitive illustration |
| High | Experiment D: risk–coverage vs Gaussian | AURC no worse, and better where calibration fails or revocation is needed | Argument one retains only theoretical significance |
| Medium | Experiment C: ternary causal marking | Lower error rate on the undecidable set | Argument three is downgraded to a conjecture |
| Medium | Experiment E: embodied abstention | Fewer severe errors | ABSTAIN merely shifts cost |
| Medium | An axiomatic system for ternary policies | Degeneration conditions can be proved | Optimality cannot be claimed |
| Low | Large-scale latent-space engineering | Measurability of the $20.8\%$ packing gain | The economic argument remains on paper |

### 10.3 A one-sentence positioning

> **The value of ternary world models is not "predicting the world more accurately" but "more honestly admitting what one does not know" — and turning that honesty into a structure that can be stored, transmitted, read by the downstream, and revoked by new evidence.**

If this holds, it is not "another implementation" but a redefinition of what a world model should output: from "predict as precisely as possible" to "clearly distinguish what can be determined from what cannot." And the latter is precisely the capability any system that must answer for its own behavior requires.

---

## References

[1] Ha D, Schmidhuber J. Recurrent World Models Facilitate Policy Evolution. NeurIPS, 2018.

[2] Hafner D, Lillicrap T, Ba J, Norouzi M. Dream to Control: Learning Behaviors by Latent Imagination. ICLR, 2020.

[3] Hafner D, Pasukonis J, Ba J, Lillicrap T. Mastering Diverse Control Tasks through World Models. Nature, 2025, 640(8059): 647-653.

[4] LeCun Y. A Path Towards Autonomous Machine Intelligence. OpenReview, 2022.

[5] Assran M, Duquenne P-A, Caron M, et al. Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture. CVPR, 2023.（arXiv:2301.08243；会议页码未取到，故不列）

[6] Bardes A, Garrido Q, Ponce J, et al. Revisiting Feature Prediction for Learning Visual Representations from Video (V-JEPA). arXiv:2404.08471, 2024.

[7] Kaelbling L P, Littman M L, Cassandra A R. Planning and Acting in Partially Observable Stochastic Domains. Artificial Intelligence, 1998, 101: 99-134.

[8] Shannon C E. A Mathematical Theory of Communication. Bell System Technical Journal, 1948, 27(3): 379-423.

[9] Fano R M. Transmission of Information: A Statistical Theory of Communications. MIT Press, 1961.

[10] Chow C K. On Optimum Recognition Error and Reject Tradeoff. IEEE Transactions on Information Theory, 1970, 16(1): 41-46.

[11] Geifman Y, El-Yaniv R. Selective Classification for Deep Neural Networks. NeurIPS, 2017.

[12] Angelopoulos A N, Bates S. Conformal Prediction: A Gentle Introduction. Foundations and Trends in Machine Learning, 2023, 16(4): 494-591.（预印本 arXiv:2107.07511）

[13] Kleene S C. On Notation for Ordinal Numbers. Journal of Symbolic Logic, 1938, 3(4): 150-155.（三值逻辑原始文献；教科书复述见 Introduction to Metamathematics, North-Holland, 1952, §64）

[14] Łukasiewicz J. O logice trójwartościowej. Ruch Filozoficzny, 1920, 5: 170-171.

[15] Brusentsov N P, Ramil Alvarez J. Ternary Computers: The Setun and the Setun 70. In: Impagliazzo J, Proydakov E (eds). Perspectives on Soviet and Russian Computing (SoRuCom 2006). IFIP AICT 357. Springer, 2011: 74-80.

[16] Ma S, Wang H, Ma L, et al. The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits. arXiv:2402.17764, 2024.

[17] Wang H, Ma S, Xia L, et al. BitNet: Scaling 1-bit Transformers for Large Language Models. arXiv:2310.11453, 2023.

[18] Pearl J. Causality: Models, Reasoning, and Inference. 2nd ed. Cambridge University Press, 2009.

[19] Sutton R S, Barto A G. Reinforcement Learning: An Introduction. 2nd ed. MIT Press, 2018.

[20] MacKay D J C. Information Theory, Inference, and Learning Algorithms. Cambridge University Press, 2003.（LLR 与置信传播）

[21] Wald A. Sequential Tests of Statistical Hypotheses. Annals of Mathematical Statistics, 1945, 16(2): 117-186.（SPRT，双轨累积的统计原型）

[22] Sutton R S. The Bitter Lesson. 2019.（作为反方观点列入：算力倾向于压倒手工设计的状态空间）

---

## Appendix A　Notation

| Symbol | Meaning |
|------|------|
| $z_i$ | The $i$-th latent variable, valued in $\{-1,0,+1\}$ |
| $\tau_i = (z_i, c_i)$ | The confidence trit |
| $L_i$ | Dual-rail log-likelihood ratio (LLR) |
| $\theta$ | Crystallization threshold |
| $\rho$ | Certainty density $P(z \neq 0)$ |
| $Y$, $\Pi$, $\mathrm{Hon}$ | Yield, precision, honesty |
| $\lambda$ | Forgetting factor |
| $H(X\mid Y)$ | Conditional entropy (bit) |

## Appendix B　Boundary between this paper and the prior TEA work

| Item | Prior TEA work | This paper |
|------|-------------|------|
| Object | Sparse patterns in static signals | Latent states in sequential decision-making |
| Validated | Noisy pattern extraction ($n=512$, $\rho=7.8\%$) | **Not validated**; only design and criteria given |
| Core additions | Dual-rail LLR, crystallize/dissolve, sparse storage | World-model formalization, the Fano argument, bit economics (downgraded to $20.8\%$ in v2.0), risk–coverage analysis |
| Honest boundaries | Explicitly listed (no time-varying case, no direct comparison) | Explicitly listed (DISSOLVE never triggered, no coverage guarantee, axioms missing) |

## Appendix C　Second verification (v2.0)

This section records the independent recomputation of the paper's mathematical assertions and references. All numbers are produced by `verify/verify_twm.py` (`verify/verify_twm_results.json`) with fixed random seeds and can be rerun with one command. There are only three verdicts: holds, qualified, fails.

**Table C1　Recomputation of the mathematical assertions**

| ID | Assertion | Method | Result | Verdict |
|---|---|---|---|---|
| A1 | $P_e \ge H(X\mid Y)-1$ ($|X|=3$) | Enumerate $240\,028$ channels over the posterior simplex (any channel is equivalent to a set of posteriors $+$ weights, so there is no grid error) | Minimum slack $0$; no violations | **Holds** |
| A2 | Gap between the linear form $H-1$ and the exact form $H_b(P_e)+P_e=H$ | Back-solve by bisection | Exact solution at the uniform point $=2/3$ ($H_b(2/3)+2/3=\log_2 3$), linear form $0.585$; maximum gap $0.218$ | The exact form is better; **adopted** |
| A3 | "The bound holds for any decoder" | Construct a counterexample: $H-1=0.457$, error rate on the answered set after abstention $0.4$ | Counterexample holds; counting abstentions as errors restores it ($0.64\ge0.457$) | **The original wording is false; corrected** |
| A4 | "$H>1$ is equivalent to having almost no idea which to pick" | Solve $q=(a,\frac{1-a}{2},\frac{1-a}{2})$ for $H=1$ | $a=0.773$; the maximum posterior is already $0.77$ | **The original reading is false; corrected** |
| B1 | Ternary has a bit advantage over binary | Algebraic identity $+$ $4000$-point numerical check | $H_b(\rho)+\rho\equiv H_3(\rho)$, deviation $4.4\times10^{-16}$ | **Fails; argument two rewritten** |
| B2 | Original table values $0.473/1.078/1.585/2.000$; $2.28/3.35/4.23$ | Direct computation | All correct | Arithmetic correct, **attribution wrong** |
| B3 | Can per-symbol coding approach $H_3$? | Huffman over $\{0,\pm1\}$ | Code length is exactly $1+\rho$; at $\rho=0.005$, $1.005$ vs $H_3=0.050$ | No; **block codes required** |
| B4 | The convention behind $0.473$ | Enumerate $\binom{512}{40}2^{40}$ | $0.466$ bits/trit | It is a **block-code** figure |
| B5 | Overhead of a deployable format | TEA Table 8 $+$ bit conversion | $\rho=7.8\%$: $4.141$ bits/trit, $2.07\times$ 2-bit packing | $8.75\times$ away from $H_3$ |
| B6 | Crossover $d^\ast=2.5\%$ | $5d+\frac18<\frac14$ | $d^\ast=0.025$ | **Holds** |
| C1 | Can (b) strictly dominate (a)? | Calibrated posteriors $+$ Chow frontier vs random subsets | Coverage $0.1/0.3/0.5/0.7/0.9$: $0.035/0.102/0.161/0.217/0.272$, all below random $0.300$ | **No; P1 tightened** |

**Table C2　Reference check**

| ID | v1.0 entry | Check result | Action |
|---|---|---|---|
| [3] | Nature, 2025 | 640(8059): 647–653 | Volume/issue/pages added |
| [5] | CVPR, 2023 | Conference paper, preprint arXiv:2301.08243; page numbers not obtained | arXiv added; pages omitted rather than guessed |
| [6] | V-JEPA, 2024 | arXiv:2404.08471 (2024-02-15) | Identifier added |
| [12] | arXiv:2107.07511, 2021 | Formal version: FnT ML 16(4): 494–591, 2023 | Now cites the journal version |
| [13] | Kleene 1952, §64 | Original source is JSL 3(4): 150–155, 1938 | Original source added |
| [15] | "Ternary Computers: Setun and After. In: Ternary Computers, 1999" | Title, venue, year, and authors all wrong. In fact Brusentsov & Ramil Alvarez, SoRuCom 2006, IFIP AICT 357, Springer 2011, 74–80 | **Entry rewritten** |
| [10] | Chow 1970, 16(1): 41–46 | Correct | Retained |
| [14] | Łukasiewicz 1920, 5: 170–171 | Page numbers correct | Retained |
| [7] | Kaelbling 1998, 101: 99–134 | Correct | Retained |

**Table C3　Textual consistency**

| Location | Assertion | Check |
|---|---|---|
| §1.4 | Hard-threshold accuracy $0.064$, false positives $0.922$ | Consistent with TEA Table 10 (at $100\%$ coverage, accuracy $=$ precision) |
| §1.4 | Dual-rail LLR precision $1.000$ | Consistent, but only at $T=40$; it falls to $0.304$ for $T\ge800$ (erratum added) |
| §4.2 | $\theta$ is the only core knob | Needs qualification: in the v1.0 implementation $\theta$ is never read, and it has two semantics differing by orders of magnitude (note added) |
| §4.4 | $\lambda=1$ is standard SPRT | Too strong: two-sided stopping vs single-threshold latching (corrected) |
| §8.2 | SIMD ternary decoding $69\%\sim75\%$ of INT8 | Found only in the TEA discussion notes; no script, no paper (noted as not a basis for any claim) |
| §9.3 | "JEV-style expected utility" | Typo; should be VNM (the same paragraph already writes von Neumann–Morgenstern) |

**C.4　Unresolved gaps**

- The $69\%\sim75\%$ in §8.2 cannot be reproduced within this repository and can only be marked as an internal record.
- The claim in §6.3 that "the optimal threshold satisfies a marginal condition" is not proved; it is a citation of decision-theoretic common sense and does not constitute a theorem of this paper.
- The conference page numbers for [5] were not obtained — better absent than guessed.
- The downgrade in argument two is substantive: $2.28\times\to20.8\%$. If a reader remembers only one number, remember $20.8\%$.

---

*This is a position paper. Everything marked "expected," "falsifiable prediction," or "to be verified" is not experimentally established and should not be the sole basis for an engineering decision. The TEA experimental data cited here are limited to the constructive conditions under which they were declared ($n=512$, IID Gaussian noise, static patterns). All changes in v2.0 were forced by the second verification and are itemized in Appendix C; conclusions not modified are retained as originally stated.*
