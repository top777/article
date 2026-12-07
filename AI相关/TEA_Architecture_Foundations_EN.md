# TEA: Foundation Theory of the Ternary Extraction Architecture

## — State Primitives, the Crystallization Operator, and the Sequential Validity of Evidence

| Item | Content |
|------|------|
| Document type | Foundation paper + formal proofs + implementation audit |
| Version | v2.0 |
| Supersedes | The formalization and statistical arguments of `TEA_信息提炼架构.md` (v1.0) §3.3, §5, §6.3, §8.1; where the two conflict, this document prevails, with item-by-item grounds in §9 |
| Upstream | Balanced ternary (Setun), SPRT, Chow's reject rule, selective prediction, e-values |
| Downstream | Ternary world models (`三进制世界模型_应用潜力.md`), TEA-TNN, TEA-llama.cpp, the Tri language |
| Keywords | balanced ternary; information extraction; sequential testing; crystallization threshold; reject cost; sparse certainty storage |
| Reproduction | `verify/verify_tea.py` → `verify/verify_results.json` (table values), `verify/audit_probe.py` (audit probes) |

---

## Abstract

TEA defines computation as "the entropy-reducing process that refines a small number of decided states $\pm1$ out of a mass of undecided states $0$," and proposes to build this semantics into the state space, the instruction set, and the storage hierarchy. As the foundation of an entire ternary stack, it must answer a question harder than "does it run": **when is the act of crystallization statistically legitimate?**

This paper gives a complete answer to that question and performs a second verification of the v1.0 formalization and implementation. There are four core results:

1. **Crystallization is a sequential test, and the v1.0 crystallization criterion is not sequentially valid.** When a fixed threshold $|L_t|\ge a$ is applied to an unnormalized accumulator, the null crossing probability increases monotonically toward $1$ with the observation horizon $T$ (Theorem 1). Measured: the false-positive rate is $0.000$ at $T=40$, $0.072$ at $T=400$, and $0.196$ at $T=800$, while precision falls from $1.000$ to $0.304$. Hence the core v1.0 claim that "zero false positives is a structural property" **does not hold** — it was an artifact of a finite horizon combined with numerical saturation.
2. **The correct criterion standardizes by $\sqrt{t}$: $|L_t|\ge z\sqrt{t}$.** The supremum distribution of this statistic is independent of the horizon (Theorem 2), because $\sup_{t\le T}|W_t|/\sqrt{t}\stackrel{d}{=}\sup_{0<u\le1}|W_u|/\sqrt{u}$. In measurement this turns the false-positive rate from something that diverges with $T$ into $0\to0\to0\to0\to10^{-4}\to10^{-4}$ ($T=10\ldots800$, an 80-fold horizon span). This is not parameter tuning; it is replacing the criterion with the correct functional of the random process.
3. **From this follow the sample complexity and the phase transition: $T^\ast=(z/\mathrm{SNR})^2$, $\mathrm{SNR}_c=z/\sqrt{T}$.** Calibrated at $n=512$, $\alpha=0.05$, we obtain $z=4.49$, predicting $\mathrm{SNR}_c=0.710$; in the original v1.0 sweep, output "lifts off from zero" somewhere between $\mathrm{SNR}=0.5$ and $0.7$. Measurement and the original experiment coincide at the same location — which simultaneously validates the functional form of Theorem 2 and exposes the miscalibration of the v1.0 threshold (it should have been $0.64$–$0.71$; the effective value corresponded to $5.80$ standard deviations).
4. **At the same budget the corrected criterion is strictly better.** At $T=40$, $F_1$ rises from $0.610$ to $0.940$ at $\mathrm{SNR}=0.9$ and from $0.015$ to $0.206$ at $\mathrm{SNR}=0.5$, with precision held at $1.000$.

At the same time, this paper corrects three conceptual misuses: **entropy** (the v1.0 "system normalized entropy" drops from $0.874$ to $0.320$ even when no true signal exists at all — it measures how far the accumulator has traveled from the origin, not the uncertainty of the data), **confidence** ($\sigma(|L_t|)$ is not standardized by $\sqrt{t}$, so "confidence" inflates monotonically with time), and **storage accounting** (the sparse index saves space relative to 2-bit packing only when $d<2.5\%$; the $93.2\%$ figure is measured against a 2 B/trit wide format).

This paper does not claim that ternary is faster on CMOS, nor does it invent a new statistic: the dual-rail LLR *is* log-domain Bayesian updating, and the crystallization threshold *is* Chow's reject rule made sequential. What TEA genuinely adds is **three engineering facts** — state primitives, asymmetric storage, and instruction-level semantics — and all three are falsifiably testable.

---

## 1 Introduction: the geology of this foundation

### 1.1 Three layers, only two of which can be claimed

The first mistake a ternary system is prone to make is to treat an insight at the semantic layer as an assertion at the physical layer. This paper adopts and sharpens the layering of v1.0:

**Table 1　Three layers of claims and the burden of proof**

| Layer | Claim | Falsifiable? | This paper's position |
|------|------|-----------|---------|
| **Semantic** | The information structure of the world is "mostly undetermined, with determination as a sparse exception"; $0$ should be a first-class citizen | Partly (requires an operational definition of "determined") | Accepted, with a metric demanded |
| **Algorithmic** | Organizing evidence around crystallization/dissolution yields properties binary cannot give in settings where false positives are costly | Yes, and this is what the paper tests | The provable part accepted, the unprovable part refuted |
| **Physical** | Ternary is faster on existing hardware | Yes, and negative evidence already exists (only 69%–75% of INT8) | **Not claimed** |

The value of a foundation paper lies not in discussing all three layers together but in **blocking slippage between them**. The most attackable point in v1.0 is precisely the slide from "$0$ is semantically correct" to "zero false positives is structural" — the former is a design orientation, the latter a statistical assertion, and at the time the latter had no proof.

### 1.2 Three specific problems this paper solves

1. **When is crystallization legitimate?** What is the exact statistical meaning of the threshold $\theta$? Does it control the error rate of a single decision, the family-wise error rate of $n$ simultaneous decisions, or something else?
2. **Is entropy reduction real?** If "computation is entropy reduction" can only be verified with an entropy one has defined oneself, it is circular. We need to distinguish: the information entropy of the data, the error probability of the estimator, and the drift magnitude of the accumulator.
3. **When should dissolution trigger?** v1.0 specifies that "if subsequent evidence strongly contradicts and the accumulation exceeds the revocation threshold, then $L\gets0$." Mathematically, this is not equivalent to any known optimal change-point detector.

### 1.3 Contributions

1. A **testable formalization** of TEA: a three-hypothesis evidence model, a standardized statistic, a crystallization predicate, and a three-operator state machine (§3).
2. Proofs of **Theorem 1** (fixed thresholds are not sequentially valid), **Theorem 2** (horizon-independence of the $\sqrt{t}$ criterion), and **Theorem 3** (sample complexity and phase transition), together with a numerical calibration procedure (§4).
3. Clarification that the **decision-theoretic semantics** of $\theta$ (reject cost) and its **multiple-testing semantics** (family-wise error rate) are two different things, which v1.0 conflates (§4.5–4.7).
4. Correction of the **entropy** and **confidence** metrics (§5), and the reconstruction of **dissolution** as CUSUM change-point detection with measured cost (§6).
5. A **six-item audit** of the v1.0 implementation, each item stating the assertion, the test method, the reproduced value, and the scope of impact (§9), plus a corrected table of main results.

---

## 2 Positioning: TEA is not a new statistical algorithm

Let us first make clear the most easily misunderstood point. All three core mechanisms of TEA already have names in statistics:

**Table 2　Correspondence between TEA mechanisms and existing statistical methods**

| TEA mechanism | Statistical counterpart | Where the difference lies |
|---------|-----------|-----------|
| Dual-rail LLR accumulation (ACCUMULATE) | Log-domain Bayesian updating / sum-product on factor graphs [17,18] | No difference. It is the same thing |
| Crystallization (CRYSTALLIZE) | The sequential version of Chow's reject rule [12]; the two-sided form of SPRT [9,10] | No essential difference. The difference is "after crystallization, entry into a separate storage layer" |
| Dissolution (DISSOLVE) | CUSUM change-point detection [27–29] | The v1.0 implementation is not equivalent to any optimal detector; this paper gives the equivalent form |
| ABSTAIN | The reject option of selective prediction [13,14] | No difference |
| Sparse certainty storage | Sparse coding / enumerative coding | A difference: "determined" is treated as a first-class object to be addressed separately |

The same table should also include those paradigms that "express uncertainty but not as a state primitive," so as to delimit the boundary: fuzzy logic uses $[0,1]$ membership to express degree, with no discretized "crystallization" target [25]; interval arithmetic maintains lower and upper bounds, and those bounds are determinate reals rather than state trajectories [26]; four-valued logic (Belnap) handles conflicting information with "both true and false / neither true nor false," and its order is an information order rather than a truth order [8]; stochastic computing represents probability by bit-stream density, trading redundancy for area [24]; in ternary weight networks (TNN / BitNet b1.58) the semantics of $0$ is "this connection does not matter" (pruning), not "the certainty of this connection has yet to be refined" (epistemic) [31]; probabilistic programming attaches uncertainty to determinate values as meta-information [32].

Therefore this paper does **not** claim that TEA proposes a new method of statistical inference. Any statement of the form "TEA is a new framework for reasoning under uncertainty" should be corrected to: **TEA elevates a set of known statistical operations into a coherent architecture of state-space primitives, instructions, and storage hierarchy.**

So what is left of TEA? Three engineering facts that can be falsifiably tested:

- **F1 (state primitive)**: encoding "undecided" as a state on equal footing with $\pm1$, so that "refusing to answer" requires no external threshold but is an exit of the state machine itself.
- **F2 (asymmetric storage)**: the determined region and the undetermined region are layered, the former indexed, the latter compressed, with different read and write paths.
- **F3 (instruction semantics)**: CRYSTALLIZE/DISSOLVE are instructions that **have side effects and are not commutative**; their execution order affects observable behavior, and therefore they must be expressed explicitly at the ISA level rather than as library functions.

None of these three is a mathematical theorem; all are design propositions, and the way to test them is engineering measurement (§8, §10). This must be written into the paper, or the whole argument would rest on theorems that do not exist.

---

## 3 Formal model

### 3.1 State space and prior asymmetry

$$
S=\{-1,\,0,\,+1\},\qquad P(s=0)=1-\rho,\quad P(s=\pm1)=\rho/2
$$

$\rho$ is the **true certainty density**. In real tasks $\rho\ll1$ (raw sensor streams, market data, corpora); the v1.0 experiments take $\rho=0.078$.

The reasons for choosing balanced ternary rather than $\{0,1\}$ or $\{0,1,2\}$ are arithmetic (unified addition and subtraction, no two's complement, symmetric rounding); Shannon 1950 gave the analysis of symmetric notation [2], and the Setun machines gave the engineering realization [3,4]. **This paper does not restate those reasons** — they explain only "why three values," not "why $0$ should be a first-class state." The latter is TEA's actual thesis.

One crucial point is often overlooked: **$\rho$ is not a model parameter but a property of the world.** It determines how much there is "worth extracting" under any given error budget. The yield $Y$ must therefore always be read against $\rho$: $Y=\rho$ with precision $1$ is "fully mined"; $Y>\rho$ necessarily means adulteration.

### 3.2 Evidence channel

For each trit $i$, the observation at round $t$ is

$$
e_i^{(t)}=s_i^\ast\cdot \mathrm{SNR}+\varepsilon_i^{(t)},\qquad \varepsilon\sim\mathcal N(0,1)
$$

This model has three properties that must be stated explicitly:

- For a trit whose truth is $0$, the evidence has mean $0$ — **the undetermined region provides no directional cue**, which corresponds exactly to reality;
- Under the three hypotheses $\{+1,0,-1\}$, the distributions of $e$ are $\mathcal N(\pm\mathrm{SNR},1)$ and $\mathcal N(0,1)$ respectively, and the pairwise LLRs are all computable;
- **The noise is independent and identically distributed.** This rarely holds in reality (correlated noise, non-stationarity, adversarial perturbation) and is the boundary condition of every theorem in this paper (§10).

### 3.3 The accumulated statistic and two different "confidences"

v1.0 defines

$$
L_i^{(t)}=\sum_{k\le t}\lambda\,e_i^{(k)},\qquad c_i^{(t)}=\sigma\big(|L_i^{(t)}|\big)
$$

and calls $c$ the confidence. There is a fatal dimensional error here: **the magnitude of $L_t$ grows with $t$** (true signal $\sim t\cdot\mathrm{SNR}$, pure noise $\sim\sqrt t$), whereas the argument range of $\sigma(\cdot)$ is fixed. The same $\sigma$ mapping therefore means completely different things at round $10$ and at round $400$ — noise, too, gets pushed to "high confidence."

The correct quantity is the **standardized statistic**

$$
Z_i^{(t)}=\frac{L_i^{(t)}}{\sqrt t},\qquad c_i^{(t)}=\Phi\big(|Z_i^{(t)}|\big)\ \text{or}\ \sigma\big(|Z_i^{(t)}|\big)
$$

where $\Phi$ is the standard normal CDF. Under the null hypothesis $Z_t$ has variance exactly $1$ (taking $\lambda=1$ and unit noise variance), and only then can $c$ be a probability-like quantity independent of $t$.

> **This is not notational pedantry.** §4 proves that whether the threshold is applied to $L_t$ or to $Z_t$ decides whether the false-positive rate of this architecture diverges with the horizon or stays constant. Every "zero false positive" conclusion of v1.0 stems from the numerical side effect of this dimensional error.

### 3.4 The crystallization predicate and the three-operator state machine

Define the state of each trit:

$$
\sigma_i\in\{U,\,+,\,-\},\qquad U=\text{undecided}
$$

**Crystallize** (the only "write certainty" action):

$$
\textsc{Crystallize}:\quad U\to\pm \iff |Z_i^{(t)}|\ge z,\quad \text{state takes }\operatorname{sgn}(L_i^{(t)})
$$

**Abstain** (no action, but externally visible):

$$
\textsc{Abstain}:\quad U\to U,\quad \text{report "0" externally}
$$

**Dissolve** (the only "revoke" action):

$$
\textsc{Dissolve}:\quad \pm\to U \iff G_i^{(t)}>h
$$

where $G$ is the CUSUM statistic of contrary evidence (§6).

One piece of semantics missing from v1.0 must be supplied here:

> **Sustain (latch)**: after crystallization, the state **does not flip automatically with the sign of $L$** until it is explicitly revoked by DISSOLVE.

Without latching, "certainty" is merely an alias for $\operatorname{sgn}(L_t)$; any round of noise can silently change the answer, and the system keeps no record that "I once asserted A and now assert B." §9 gives the measurement: the v1.0 implementation indeed has no latching.

The state machine of the three operators:

```
        |Z|≥z                 G>h
   U ──────────► + / − ──────────► U
   ▲                │
   └────────────────┘
      (may re-crystallize after Dissolve)
```

**Invariants** (implementation constraints that can be checked statically):

- I1: a $\pm\to\pm$ transition can only pass through $U$, i.e. "changing the answer must leave a revocation event";
- I2: in state $U$ the system reports only $0$ externally, never a "low-confidence $\pm1$";
- I3: every crystallization must have a corresponding threshold-decision record (auditable).

### 3.5 Metrics

$$
Y=\frac{|\{i:\sigma_i\neq U\}|}{n},\quad
\Pi=\frac{|\{\sigma_i=s_i^\ast\neq U\}|}{|\{\sigma_i\neq U\}|},\quad
R=\frac{|\{\sigma_i=s_i^\ast\neq U\}|}{|\{s_i^\ast\neq U\}|}
$$

$$
F=\frac{|\{\sigma_i\neq U,\ s_i^\ast=0\}|}{n}\quad\text{(false-positive rate; denominator is all trits)}
$$

$\Pi$ and $F$ are not substitutes for each other: v1.0's "precision 1.000" and "false-positive rate 0.000" are both distorted at $T=800$ (Table 9), because the denominator of the former is the crystallized set only, while that of the latter is all trits.

---

## 4 The statistical theory of crystallization

### 4.1 Lemma 1: confidence and error probability

**Lemma 1.** Let $L$ be the true log-likelihood ratio between two equally likely hypotheses. Then

$$
P(\text{wrong decision}\mid L)=\sigma(-|L|)=1-\sigma(|L|)
$$

*Proof.* The posterior is $P(H_+\mid e)=\sigma(L)$. The error probability of the MAP decision is $\min\{P(H_+\mid e),P(H_-\mid e)\}=\sigma(-|L|)$. ∎

**Corollary.** Only when $L$ is the true LLR does $c=\sigma(|L|)$ equal "the probability of a correct decision." But the accumulated quantity of §3.3, $L_t=\sum e_k$, is **not** an LLR — the scale of $e_k$ is set by $\mathrm{SNR}$, not by the likelihood ratio. Hence in v1.0, $c=\sigma(|L_t|)$ bears no quantitative relation to "the probability of being correct."

The true LLR ($+1$ versus $0$) is

$$
\ell_k=\mathrm{SNR}\cdot e_k-\frac{\mathrm{SNR}^2}{2}
$$

with one-step expectation $+\mathrm{SNR}^2/2$ when the truth is $+1$ and $-\mathrm{SNR}^2/2$ when the truth is $0$ (a supermartingale). This explains why using $\sum e_k$ systematically overestimates evidence: it drops the penalty term $-\mathrm{SNR}^2/2$.

### 4.2 Theorem 1: a fixed threshold is not sequentially valid

**Theorem 1.** Let $L_t=\sum_{k\le t}e_k$ with $e_k$ i.i.d. $\mathcal N(0,\sigma^2)$ (a trit whose truth is $0$), and let $a>0$ be fixed. Then

$$
P\Big(\sup_{1\le t\le T}|L_t|\ge a\Big)\ \le\ 4\,\bar\Phi\!\left(\frac{a}{\sigma\sqrt T}\right)
$$

and as $T\to\infty$ this probability $\to1$.

*Proof.* Upper bound: by the reflection principle for symmetric continuous increments, $P(\max_{t\le T}L_t\ge a)=2P(L_T\ge a)=2\bar\Phi(a/(\sigma\sqrt T))$; taking the union over both sides gives $4\bar\Phi(\cdot)$.

Divergence: it suffices to look at the endpoint, $P(\sup_{t\le T}|L_t|\ge a)\ge P(|L_T|\ge a)=2\bar\Phi(a/(\sigma\sqrt T))$. As $T\to\infty$, since $a/(\sigma\sqrt T)\to0$, we have $\bar\Phi\to1/2$, so the lower bound tends to $1$. ∎

*Remark.* The upper bound $4\bar\Phi$ tends to $2$ as $T\to\infty$ and is by itself insufficient to prove divergence; the divergence comes from the endpoint lower bound. The general tool for such tail estimates is the Chernoff bound [22], but for Gaussian increments the reflection principle gives a tighter $2\bar\Phi$.

**What this means.** A fixed threshold is equivalent to "as observations accumulate, the decision standard becomes looser and looser relative to the noise." At $T=40$, $\sigma=1$, $a=36.7$, the upper bound is $4\bar\Phi(5.81)=1.3\times10^{-8}$, which looks perfect; but at $T=800$, $a/\sqrt T=1.30$ and the upper bound is $0.39$. **The threshold did not change; the scale of the noise did.**

**Table 3　Horizon leakage of a fixed threshold $a=36.73$** ($\mathrm{SNR}=0.9$, $n=512$, 20 seeds; last column is the Theorem 1 upper bound)

| $T$ | False-positive rate $F$ | Precision $\Pi$ | Recall $R$ | Upper bound $4\bar\Phi(a/\sqrt T)$ |
|---:|---:|---:|---:|---:|
| 10 | 0.0000 | — | 0.000 | $0$ |
| 40 | 0.0000 | 1.000 | 0.441 | $1.3\times10^{-8}$ |
| 100 | 0.0000 | 1.000 | 1.000 | $5\times10^{-4}$ |
| 200 | 0.0074 | 0.921 | 1.000 | 0.019 |
| 400 | 0.0717 | 0.545 | 1.000 | 0.133 |
| 800 | 0.1958 | 0.304 | 1.000 | 0.388 |

How to read it: recall saturates at $1$ once $T\ge100$ (true signal must eventually cross), and from then on **all new output consists of false positives**. This is the full mechanism by which "zero false positives" disappears as the horizon lengthens.

### 4.3 Theorem 2: horizon-independence of the $\sqrt t$ criterion

**Theorem 2.** Let $Z_t=L_t/(\sigma\sqrt t)$ with $e_k$ i.i.d. $\mathcal N(0,\sigma^2)$. Then for any $T$,

$$
\sup_{1\le t\le T}|Z_t|\ \stackrel{d}{=}\ \sup_{0<u\le1}\frac{|W_u|}{\sqrt u}
$$

where $W$ is standard Brownian motion. The distribution on the right **does not depend on $T$**.

*Proof.* Embed $\{L_t\}$ in Brownian motion: $L_t=\sigma W_t$ (values at integer times). For $u=t/T$, Brownian self-similarity gives $\{W_{t}\}_{t\le T}\stackrel{d}{=}\{\sqrt T\,W_{t/T}\}_{t\le T}$. Hence

$$
\frac{|W_t|}{\sqrt t}\stackrel{d}{=}\frac{\sqrt T\,|W_{t/T}|}{\sqrt{T}\sqrt{t/T}}=\frac{|W_u|}{\sqrt u},\quad u=t/T\in(0,1].
$$

The identity holds pointwise and is a continuous transformation of the same path, so the suprema are identically distributed. ∎

**Corollary 2.1 (sequential validity).** Let $\tau_z=\inf\{t:|Z_t|\ge z\}$. Then $P(\tau_z\le T)\le p(z)$ holds for **all** $T$, where $p(z)=P(\sup_{0<u\le1}|W_u|/\sqrt u\ge z)$. This is the "valid at any time" property characterized by Ville's inequality [21], and also the language of modern e-values / safe testing [16]: the threshold does not adjust with the horizon, and the error rate does not grow with the horizon.

**Corollary 2.2 ($p(z)$ has no elementary closed form).** Because $W_u/\sqrt u\to\mathcal N(0,1)$ as $u\downarrow0$, we have $p(z)\ge2\bar\Phi(z)$; but the path supremum accumulates additional tail mass. Measured, $p(4.06)=6.0\times10^{-4}$, whereas $4\bar\Phi(4.06)=9.8\times10^{-5}$ — the analytic formula underestimates by about $6\times$. **Hence $z$ must be calibrated numerically; it cannot be back-solved from $4\bar\Phi$.**

The calibration procedure used here (`z_empirical`): simulate $2\times10^6$ standardized walks of length $T=40$ and take the $1-\alpha/n$ quantile of $\sup|Z_t|$. With $n=512,\alpha=0.05$ this gives

$$
z^\ast=4.4907,\qquad \text{empirical tail probability }9.80\times10^{-5}=\alpha/n
$$

**Table 4　False-positive rates of the two criteria over an 80-fold horizon span** (same data generation, 20 seeds)

| $T$ | Fixed threshold $a=36.73$ | $\sqrt t$ criterion $z=4.49$ |
|---:|---:|---:|
| 10 | 0.0000 | 0.0000 |
| 40 | 0.0000 | 0.0000 |
| 100 | 0.0000 | 0.0000 |
| 200 | 0.0074 | 0.0000 |
| 400 | 0.0717 | 0.0001 |
| 800 | 0.1958 | 0.0001 |

Same threshold, same data; the only difference is whether the denominator contains $\sqrt t$. The false-positive rate rises monotonically with $T$ in the left column (Theorem 1) and is essentially constant in the right column (Theorem 2). This is not "more conservatism buys more stability," because at $T=40$ the $\sqrt t$ criterion has *higher* recall (Table 10).

### 4.4 Theorem 3: sample complexity and the phase transition

**Theorem 3.** Under the model of §3.2, a trit whose truth is $\pm1$ satisfies $Z_t\sim\mathcal N(\mathrm{SNR}\sqrt t,1)$. With threshold $z$,

$$
P\big(Z_t\ge z\mid s^\ast=+1\big)=\bar\Phi\big(z-\mathrm{SNR}\sqrt t\big)
$$

Since $\{\tau_z\le t\}\supseteq\{Z_t\ge z\}$, taking $t=(z/\mathrm{SNR})^2$ gives

$$
P(\tau_z\le T)\ \ge\ \bar\Phi(0)=\tfrac12\quad\Longleftrightarrow\quad T\ge\left(\frac{z}{\mathrm{SNR}}\right)^2
$$

that is, the **median first-passage time is at most** $T_{50\%}=(z/\mathrm{SNR})^2$; similarly $T_{99\%}=\big((z+2.33)/\mathrm{SNR}\big)^2$ gives an upper bound on the $99\%$ quantile. For fixed $T$ there is a phase transition at $\mathrm{SNR}_c=z/\sqrt T$: below it the great majority of trits cannot be extracted, slightly above it they crystallize in batches.

*Proof.* $L_t\sim\mathcal N(t\,\mathrm{SNR},t)$, so $Z_t=L_t/\sqrt t\sim\mathcal N(\mathrm{SNR}\sqrt t,1)$; the probability that $Z_t\ge z$ is $\bar\Phi(z-\mathrm{SNR}\sqrt t)$, and setting it to $1/2$ gives the result. Note that this is an **upper bound** derived from the **marginal** probability (first passage can occur earlier), not an equality; the measurement at the end of §4.4 shows that in this setting the bound is nearly attained. ∎

**Comparison with the original experiment.** With $z^\ast=4.49$ and $T=40$, $\mathrm{SNR}_c=0.710$; the v1.0 SNR sweep gives yield $0$ at $0.5$, $0.002$ at $0.7$, and a jump to $0.037$ at $0.9$ — the phase transition is where predicted (the interval $(0.5,0.7)$ covers a neighborhood of $0.710$).

A sharper test: $T_{50\%}(0.7)=(4.49/0.7)^2=41.2\approx T=40$, so the theorem predicts a recall of about $1/2$; measured $0.511$ (Table 10). And $T_{50\%}(0.9)=24.9<40$, predicting recall near $1$; measured $0.889$.

> One formula hits two independent observation points with no fitted parameter in between — this is the main empirical support for Theorem 3 in this paper.

### 4.5 The two semantics of $\theta$, which v1.0 conflated

**Proposition 1 (decision-theoretic semantics).** Let the cost of rejecting (abstaining) be $\lambda_r$ and the cost of a wrong decision be $1$. The risk-minimizing decision rule is

$$
\text{decide}\iff P(\text{wrong})\le\lambda_r \iff |Z|\ge \Phi^{-1}(1-\lambda_r)
$$

With a true LLR this is equivalent to $|L|\ge\ln\frac{1-\lambda_r}{\lambda_r}$, i.e. $\theta=\sigma(|L|)$ corresponds one-to-one with $\lambda_r$: $\theta=0.90\iff\lambda_r=0.1\iff|L|\ge2.197$.

**Proposition 2 (multiple-testing semantics).** TEA decides $n$ trits simultaneously and controls the **family-wise error rate** FWER $=\alpha$:

$$
P(\exists i:\ \text{false crystallization})\le\alpha \iff p(z)\le\alpha/n
$$

The two differ by orders of magnitude: at $n=512,\alpha=0.05$, $z^\ast=4.49$ corresponds to a **single-decision** error rate of $\bar\Phi(4.49)=3.6\times10^{-6}$, not $0.1$.

v1.0's error was to explain, in the language of Proposition 1 ("$\theta$ is a confidence threshold"), a behavior that was in fact determined by Proposition 2 ("zero false positives"). Thus $\theta=0.90$ was taken both as "10% error is tolerated" and as "a guarantee of zero false positives." These two cannot hold at the same time.

### 4.6 Exact relation to Chow's rule and SPRT

- **Chow's rule** [12]: for each sample, reject if the maximum posterior probability is below $1-\lambda_r$. TEA's ABSTAIN is exactly this.
- **SPRT** [9,10]: accumulate the LLR between two simple hypotheses with two-sided thresholds $A=\ln\frac{1-\beta}{\alpha}$ and $B=\ln\frac{\beta}{1-\alpha}$; for given error rates this minimizes expected sample size [11].
- **TEA's crystallization**: $n$ parallel SPRTs, but the threshold is set by the **family-wise error rate** rather than the per-test error rate, and after the decision the result moves into a separate storage layer.

**The correct self-description of TEA is therefore**: Chow's reject rule made into parallel SPRTs, with "already decided" moved off the computation path onto the storage path. It is not a new statistic; it is a **system design that reifies statistical decisions as state.**

### 4.7 Why not just use FDR

FWER control is too conservative when $n$ is large ($z^\ast$ grows like $\sqrt{\log n}$). If a task can tolerate "a small fraction of a batch of conclusions being wrong," Benjamini–Hochberg [30] should be used to control the FDR instead. The cost is that FDR is a **set-level property** and does not guarantee that each individual crystallization is reliable — whereas TEA's selling point is precisely that "every $\pm1$ can be trusted individually." **The two cannot be had at once, and the choice must be explicit** — a point v1.0 never raised.

---

## 5 Entropy: correcting a misuse

### 5.1 What the v1.0 entropy actually is

v1.0 defines $H(\tau)=-c\log_2c-(1-c)\log_2(1-c)$, $\bar H=\frac1n\sum H$, asserts that $\bar H$ decreases monotonically, and uses this to argue that "computation is entropy reduction." For the definition and operational properties of information entropy see [19]; for error lower bounds (Fano type) on ternary variables see [20].

There are three layers of problems:

1. **Unit error**: the text says "nats/trit" but the computation uses base $2$ (bits).
2. **Monotonicity does not hold**: measured, the v1.0 main-experiment entropy curve goes $0.8668\to0.2537$ but is **not monotone** (`entropy_monotone=False`). A noise walk makes $|L|$ oscillate up and down, and $H$ with it.
3. **More fundamentally**: this quantity measures "how far the accumulator has traveled from the origin," **not the uncertainty of the data**.

### 5.2 Counterexample: no signal, and entropy still "falls"

Take $s^\ast\equiv0$ (**everything is truly undetermined**) and inject pure noise $e\sim\mathcal N(0,1)$ for 40 rounds, using the v1.0 entropy definition:

$$
\bar H:\ 0.8739\ \longrightarrow\ 0.3205,\qquad Y=0,\ \text{precision undefined}
$$

Entropy fell by $63\%$, yet the system extracted no true certainty whatsoever. **The "entropy reduction" here is entirely an arithmetic consequence of $|L_t|\sim\sqrt t$.**

### 5.3 The correct metric

**Proposition 3.** If $L$ is the true LLR, then $H(\tau)=h_2(P_{\text{err}})$, i.e. the margin entropy equals the error entropy. Only then is "entropy reduction" equivalent to "a decrease in error probability."

**Corollary.** The decline of $\bar H$ computed from the unstandardized $L_t$ cannot serve as evidence of successful extraction. The workable substitutes are three **external** metrics:

**Table 5　Three external metrics that can replace the "system entropy"**

| Metric | Definition | Why it cannot fool itself |
|------|------|---------------|
| Risk–coverage curve | The trajectory in the $(Y,\ 1-\Pi)$ plane | Requires ground-truth labels; the model cannot certify it itself |
| Calibration error | $\big|\hat P_{\text{err}}-\bar\Phi(|Z|)\big|$ | Directly tests whether the confidence lives up to its name |
| Honesty rate | The proportion of $Y=0$ when reliable evidence is absent | Measures the timing of "refusing to produce," not the amount produced |

The concept of "honesty rate" proposed in v1.0 is good, but it treats $Y=0$ itself as honesty and ignores that "not producing when one should" is also a form of dishonesty. The correct form should be: $\text{Honesty}=\dfrac{\#\{\text{insufficient evidence and nothing produced}\}}{\#\{\text{insufficient evidence}\}}$.

---

## 6 Dissolution: from "reset" to "change-point detection"

### 6.1 v1.0's DISSOLVE is not change-point detection

v1.0 specifies: when subsequent evidence runs contrary and the accumulation exceeds the revocation threshold, $L_i\gets0$ and the state returns to $U$. This has three mathematical defects:

1. **Memoryless**: zeroing discards the information "how much evidence once supported the old conclusion," so that re-extraction after revocation must start from scratch, and the cost is severely underestimated (§6.3 measurement: re-extraction is slower than simply waiting for the sign to flip).
2. **Scaleless**: the same disease as Theorem 1 — a fixed revocation threshold will necessarily be triggered by noise over a long horizon.
3. **Non-optimal**: it corresponds to no known optimal detector, so it cannot answer "is this revocation too late / too early."

### 6.2 CUSUM formalization

For a crystallized trit (assertion $+1$), monitor the "contrary to the assertion" evidence stream $x_t=-e_t$. The CUSUM statistic is

$$
G_t=\max\Big(0,\ G_{t-1}+x_t-k\Big),\qquad k=\frac{\mu}{2}
$$

Revoke when $G_t>h$. Here $k$ is the reference value (the point of maximum sensitivity to $\mu\to-\mu$) and $h$ controls the average run length.

**Theorem 4 (cited).** At a fixed false-alarm rate, CUSUM minimizes the mean detection delay for a given change (Moustakides [29]; Lorden [28] gives the lower bound). CUSUM is therefore not a heuristic but the solution to this problem.

### 6.3 Measurement: revocation delay and re-extraction cost

Design: a single trit, $\mu=0.9$, $T=240$, the world's truth flips at round $60$; $400$ repetitions. Three policies:

**Table 6　Revocation delay and re-extraction cost of three dissolution policies** ($\mu=0.9$, flip at round 60, $T=240$, 400 repetitions)

| Policy | Meaning | Revocation delay (median/p90) | Re-assertion delay (median) |
|------|------|---------------------|-------------------|
| P0 | Follow the sign (v1.0's actual behavior) | $61.0/77.0$ (silent) | $61.5$ |
| P1 | Latch (what the v1.0 spec claims) | Never ($0.75\%$ of cases excepted) | Never |
| P2 | Latch + CUSUM revocation | $\mathbf{26.0}/43.0$ | $69.5$ |

Three layers of reading:

1. **P0's "61 rounds" is not fast response but the time for $L$ itself to crawl across zero** — during those 61 rounds the system keeps asserting a conclusion that is already wrong, and leaves no event record. This is a "silent change of answer."
2. **P1 is the literal reading of the spec** ("after crystallization, no longer participates in normal evolution"): once wrong, wrong forever. The $0.75\%$ "revocations" are boundary cases where latching had not yet occurred.
3. **P2 advances revocation to round 26** ($2.3\times$ faster), at the cost of a $13\%$ slower re-assertion — because after zeroing, accumulation must start over.

**The correct engineering recommendation is therefore**: do not zero on revocation; instead **reseed** $L$ with the CUSUM statistic (keeping part of the contrary evidence of magnitude $h$ as evidence for the new assertion). This way revocation and re-extraction do not drag on each other. This is a substantive modification this paper proposes to the TEA specification.

Steady-state false revocation rate: $0$ false revocations in $400$ runs without a flip ($h=12$). But this is a single-point measurement; a real system needs $h$ calibrated to a target ARL0.

---

## 7 Instruction set and semantic consistency

### 7.1 The extraction instructions (corrected)

**Table 7　The extraction instruction set (v2.0 corrected)**

| Instruction | Semantics | Formalization | Side effect | Commutative |
|------|------|--------|--------|--------|
| `SPLIT` | Expand an undecided state into two rails | $0\to(+,-)$ | Allocates two accumulators | No |
| `OBSERVE` | Inject a single piece of evidence | $L\mathrel{+}=\lambda e$ | Changes $L$ | Yes |
| `ACCUMULATE` | Batch evidence | $L\mathrel{+}=\lambda E$ | As above | Yes |
| `CRYSTALLIZE` | Fix on crossing the threshold | $\vert Z\vert\ge z\Rightarrow\pm$ | **Writes to the certainty region** | No |
| `SUSTAIN` | Latch (new) | State does not follow $\operatorname{sgn}L$ | Prevents silent changes of answer | No |
| `DISSOLVE` | CUSUM revocation | $G>h\Rightarrow U$ | **Writes the revocation log** | No |
| `ABSTAIN` | Report 0 | $U\to U$ | None | — |
| `YIELD` | Query the yield rate | $\mathrm{return}\ Y$ | None | — |
| `REWEIGH` | Re-standardize by $\sqrt t$ | $Z=L/\sqrt t$ | None | Yes |

`SUSTAIN` and `REWEIGH` are the two instructions this paper adds relative to v1.0. The first closes a semantic hole; the second carries the dimensional correction of §3.3 down to the instruction level.

The dual-rail form of `SPLIT` comes from self-timed implementations of asynchronous circuits [23]: there two wires in state $(0,0)$ signify "transmission not yet complete," a handshake protocol rather than a computational semantics. TEA borrows the form — "two rails jointly denoting one logical quantity" — but changes the meaning of $(0,0)$ from "invalid" to "undecided." That change is at the semantic layer, not the circuit layer, and neither can be cited as evidence for the other.

### 7.2 Proposition 4: evidence must be combined by addition, not by MIN/MAX

v1.0 writes that "ternary logic instructions can be used directly to combine multi-source evidence: MIN → conservative combination, MAX → aggressive combination." This holds at the level of **logical decisions** and fails at the level of **evidence**.

**Proposition 4.** Let two independent sources give true LLRs $\ell_1,\ell_2$ for the same trit. Then $\ell_1+\ell_2$ is the sufficient-statistic combination for that trit; $\min(\ell_1,\ell_2)$ and $\max(\ell_1,\ell_2)$ are both insufficient and strictly lose information.

*Proof.* The joint likelihood ratio of independent observations is the product of the individual likelihood ratios, and the logarithm of a product is a sum, so the sum is sufficient (sum-product on factor graphs [18]). Counterexample: $\ell_1=\ell_2=1$; the sum gives $P_{\text{err}}=\sigma(-2)=0.119$, whereas MIN/MAX keeps $1$ and gives $0.269$ — both discard the evidence supplied by the other source. ∎

**Corrected statement**: MIN/MAX are **decision combinators** (the conjunction/disjunction of Kleene's strong three-valued logic is indeed $\min/\max$ under the order $F<U<T$ [5,6,7]) and apply to Boolean queries of the form "several conditions hold simultaneously"; evidence combination must go through LLR addition. The two must not be mixed.

### 7.3 Why CRYSTALLIZE must be an instruction

A design argument (not a theorem): if crystallization is a library function, the compiler cannot know that a value has entered the certainty region, and therefore cannot choose the sparse storage path for it, cannot enforce invariant I1, and cannot perform interprocedural data-flow optimization. **Exposing "state transition" to the compiler is the precondition for this architecture to obtain its asymmetric-storage benefit.** This is the coupling point of F1 and F3, and the real difference between TEA and "implementing the same semantics with a probability library."

---

## 8 Storage hierarchy and information-theoretic lower bounds

### 8.1 Three accounting conventions

With $n=512$, the index format is $5$ bytes per entry (4 B index + 1 B value) plus an $n/8$ mask.

**Table 8　Four storage conventions and the information-theoretic lower bound** ($n=512$)

| Number of certainties $k$ | Density $d$ | Index format | 2-bit packing | $\log_2 3$ packing | Wide format 2 B/trit | Enumerative lower bound |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.20% | **70 B** | 128 B | 101 B | 1024 B | 1.2 B |
| 10 | 1.95% | **115 B** | 128 B | 101 B | 1024 B | 9.8 B |
| 22 | 4.30% | 175 B | **128 B** | **101 B** | 1024 B | 18.7 B |
| 40 | 7.81% | 265 B | **128 B** | **101 B** | 1024 B | 29.8 B |

**Crossover.** The index format beats 2-bit packing when $5dn+n/8<n/4$, i.e.

$$
5d+\tfrac18<\tfrac14\ \Longrightarrow\ d<d^\ast=\frac{1/4-1/8}{5}=2.5\%
$$

Relative to $\log_2 3$ packing ($0.198\,$B/trit) the crossover is $d^\ast=(0.198-0.125)/5=1.46\%$.

### 8.2 What the v1.0 $93.2\%$ figure is

$93.2\%$ is the saving of $70\,\mathrm{B}$ relative to $1024\,\mathrm{B}$ (**2 B/trit wide format**). But the wide format is the register representation of ternary trytes and is **not** a reasonable baseline for "dense bits." Comparing on equal terms:

- Relative to 2-bit packing: saves $45.3\%$ (only at $d=0.2\%$);
- At the realistic operating point $\rho=7.8\%$: the index format occupies **$107\%$ more** than 2-bit packing.

**Conclusion.** The statement "sparse certainty storage saves 93.2% of space" must be qualified as "relative to the wide format," and holds only for $d<2.5\%$. v1.0 §10.1 already concedes that it "occupies more space than a 2-bit dense format," but the main table was not updated accordingly — a legacy of inconsistent accounting.

### 8.3 The enumerative lower bound and directions for improvement

Given $k$ and $n$, the minimum description length of the certainty set is

$$
L_{\min}=\log_2\binom{n}{k}+k\ \text{bits}
$$

which at $n=512,k=40$ is $29.8$ B, $8.9\times$ smaller than the index format ($265$ B). The gap comes from two waste in the index format: a fixed 32-bit index, and ignoring the combinatorial structure of the position set itself.

Three engineering improvements, ordered by benefit/cost:

1. **Delta coding + varint**: the gaps between sorted indices follow a geometric distribution with mean $n/k=12.8$, encodable in $4$–$8$ bits; index volume drops $4$–$8\times$;
2. **Layered bitmaps** (roaring-bitmap style): better than delta coding for $d<2\%$;
3. **Arithmetic coding**: approaches the enumerative bound, but random access is expensive; suitable for archiving only.

---

## 9 Second verification: six audits

This section is the honest core of the paper. All values come from `verify/verify_tea.py` and can be reproduced with one command.

### 9.1 The audit table

**Table 9　Six audits: assertion, test, result**

| # | v1.0 assertion | Test method | Measured result | Verdict |
|---|-----------|---------|---------|------|
| A1 | "$\theta$ is the core knob of the architecture"; sweeping $\theta$ changes recall | Fix the seed and SNR, vary only $\theta\in\{0.1,0.5,0.9,0.99\}$ | The four $\theta$ values give **identical** output ($k=22$, $\Pi=1.000$, $R=0.550$) | **Refuted**: $\theta$ is inert in the implementation |
| A2 | Zero false positives is a structural property | Fix the threshold, lengthen the horizon $T$ | $T=200$: $\Pi=0.921$; $T=400$: $0.545$; $T=800$: $0.304$ | **Refuted**: see Theorem 1 |
| A3 | The system's normalized entropy decreases monotonically | Inspect round-to-round differences of the main-experiment entropy curve | $0.8668\to0.2537$ but **not monotone** | **Refuted** (weakly): endpoints right, monotonicity wrong |
| A4 | "Computation is entropy reduction" can be verified by $\bar H$ | $s^\ast\equiv0$, inject noise only | $\bar H$ still falls from $0.874$ to $0.320$ | **Refuted**: the metric does not measure information |
| A5 | Sparse storage saves $93.2\%$ | Recompute against three baselines | $93.2\%$ vs 2 B/trit; vs 2-bit packing at $d=7.8\%$ it occupies **$107\%$ more** | **Qualified**: the convention must be stated |
| A6 | After crystallization a trit "no longer participates in normal evolution" | Read `tea_core.crystallize()` | Every round recomputes `state=sign(L)` for all trits; **no latching** | **Refuted**: implementation contradicts spec |

### 9.2 The root cause of A1

The implementation of `ConfTrit.is_decided()` is

```python
return self.state != 0 and self.conf >= 1.0
```

The criterion is `conf >= 1.0`, but $\sigma(|L|)<1$ always; in floating point $\sigma(x)=1.0$ if and only if $x>36.7$. Hence:

- $\theta$ is never read, and the effective threshold is hard-coded to $|L|>36.73$;
- this corresponds to $\theta_{\text{eff}}=1-1.1\times10^{-16}$, equivalently a **reject cost $\lambda_r=1.1\times10^{-16}$** — that is, "abstaining is $10^{16}$ times more expensive than deciding wrongly";
- this explains why precision is exactly $1.000$ while recall is only $0.025$–$0.475$: the system is configured to "almost never speak."

**Counter-check**: implementing to spec (`conf >= theta`) on the same data with the same threshold $\theta=0.9$ crystallizes $383/512$ trits, with precision $0.104$ and false-positive rate $0.670$. The pattern reported in the v1.0 paper's Table 3 — "precision is constantly $1.000$ as $\theta$ sweeps from $0.5$ to $0.99$" — can occur only when $\theta$ is inert.

### 9.3 The corrected main results

Same data generation, same budget ($T=40$, $n=512$, 20 seeds):

**Table 10　Corrected main results** ($T=40$, $n=512$, mean over 20 seeds)

| Criterion | SNR | $Y$ | $\Pi$ | $R$ | $F_1$ | False-positive rate |
|------|----:|---:|---:|---:|---:|---:|
| Hard threshold (binary paradigm) | 0.9 | 1.000 | 0.064 | — | — | 0.922 |
| v1.0 implementation ($a=36.7$ fixed) | 0.5 | 0.001 | 0.250 | 0.008 | 0.015 | 0.000 |
| v1.0 implementation | 0.9 | 0.035 | 1.000 | 0.442 | 0.610 | 0.000 |
| $\sqrt t$ criterion ($z=4.49$) | 0.5 | 0.009 | 0.950 | 0.117 | 0.206 | 0.000 |
| $\sqrt t$ criterion | 0.9 | 0.069 | 1.000 | 0.889 | **0.940** | 0.000 |
| $\sqrt t$ criterion | 1.2 | 0.078 | 1.000 | 1.000 | **1.000** | 0.000 |

Three readings:

- **Zero false positives survives**, but for an entirely different reason — not "the threshold is high enough that noise cannot cross it," but "after standardization the supremum distribution of noise does not drift with time";
- **Recall rises substantially** ($0.442\to0.889$ at the same budget), because the corrected criterion no longer misplaces the threshold at $5.8\sigma$;
- **The low-SNR region no longer "hands in a blank sheet"**: at $\mathrm{SNR}=0.5$, $F_1=0.206$ instead of $0.015$. v1.0 dressed "refusing to produce" as "honesty," but Theorem 3 shows this was simply a miscalibrated threshold: $T_{50\%}(0.5)=80.6$ rounds while the experiment ran only $40$ — **producing nothing when the evidence was never sufficient is a necessity, not a virtue**.

### 9.4 Which conclusions survive

**Table 11　Survival of the v1.0 conclusions**

| Conclusion | Status |
|------|------|
| $0$ as a first-class state is semantically necessary | **Survives** (design proposition, untouched by the audit) |
| Dual-rail LLR halves the computation | **Survives** (signed accumulator; algebraic fact) |
| The crystallize/dissolve state machine is implementable and has side effects | **Survives** (§7.3) |
| Sparse certainty storage has a scenario advantage | **Survives but narrows**: $d<2.5\%$ |
| "Zero false positives is a structural property" | **Refuted** |
| "$\theta$ is the core knob" | **Refuted** (at the implementation level); rebuilt as the dual semantics of §4.5 |
| "Computation is entropy reduction" (evidenced by $\bar H$) | **Refuted**: the metric is invalid |
| "DISSOLVE confers correctability" | **Partly survives**: the concept holds, the v1.0 implementation is inefficient (§6.3) |

---

## 10 Scope and boundaries

### 10.1 Not applicable

**Table 12　Scenarios where the architecture is explicitly inapplicable**

| Scenario | Reason |
|------|------|
| General-purpose arithmetic, graphics rendering | Ternary must be emulated; no native acceleration |
| Hard real-time | The crystallization instant depends on evidence accumulation; worst-case latency is unbounded (Theorem 3 gives only a quantile bound) |
| Inputs that are themselves noise-free | As $\rho\to1$ extraction has no object; pure overhead |
| Settings requiring exact probabilities | Three states + a threshold cannot yield calibrated probabilities (unless a separate calibration layer is built [15]) |
| Settings requiring an optimal decision order | TEA decides only "dare I answer," not "which should I choose"; it has no expected-utility axioms |

### 10.2 Boundary conditions of the theorems

All theorems rely on three assumptions; the failure of any one invalidates the conclusions:

1. **IID noise**: under correlated noise the variance of $Z_t$ is no longer $1$, $\sqrt t$ standardization fails, and HAC estimation or block resampling must be used to re-standardize;
2. **Stationarity**: under non-stationarity the "truth" changes within the observation window, and the definition of crystallization itself must be rewritten (this is precisely why DISSOLVE exists, and why §6 models only a single abrupt change);
3. **The true LLR is computable**: in reality the scale of $e_t$ is usually unknown; "$\mathrm{SNR}$" is an estimator, and threshold calibration introduces second-order error.

### 10.3 One easily overlooked boundary

All of TEA's benefits come from "$\rho\ll1$." If $\rho\to1$ (most trits should crystallize), ABSTAIN is meaningless, sparse storage has no advantage, and crystallization gating is pure latency. **TEA is therefore not a general paradigm but a specialized architecture for sparse-certainty settings.** Any framing of it as a general computational model should be rejected.

---

## 11 A falsifiable experimental agenda

Ordered by "most likely to falsify this paper." Each item states its failure criterion.

**Table 13　Experimental agenda (ordered by "most likely to falsify this paper")**

| ID | Experiment | Prediction | Failure criterion |
|------|------|------|---------|
| **E1** | The $\sqrt t$ criterion under correlated noise | The false-positive rate is significantly above $\alpha/n$ (variance underestimated) | If the rate stays $\le\alpha/n$, correlation poses no threat and the warning in §10.2 is too strong |
| **E2** | DISSOLVE under non-stationarity (multiple changes) | CUSUM revocation delay $\propto\log(1/\alpha_{\text{FA}})$, and reseeding cuts $T_{\text{reassert}}$ by $\ge30\%$ | If reseeding does not help, the recommendation in §6.3 is void |
| **E3** | Sweep $\rho$ from $0.078$ to $0.5$ | The storage advantage disappears for $\rho>0.03$; crystallization-gating latency becomes the dominant cost | If an advantage remains, the derivation of $d^\ast=2.5\%$ is wrong (check the index format) |
| **E4** | Direct comparison against Chow + SPRT | $F_1$ differs by $<5\%$ at the same FWER | If there is no difference, TEA has **no** independent value at the algorithmic layer and only systems-engineering value remains (a conclusion this paper is willing to accept) |
| **E5** | Real data (non-synthetic): sensor streams / market data | Precision falls from $1.000$ into the $0.7$–$0.95$ range | If it stays at $1.000$, the data construction still carries artificial sparsity and has not touched a real distribution |

E4 is this paper's self-refutation clause: **if TEA cannot beat "Chow's rule + parallel SPRTs" on statistical performance, then its entire value must be carried by F1–F3 (state primitives, asymmetric storage, instruction semantics).** This sentence is in the paper because if it were not, someone else would write it for us.

---

## 12 Conclusion

The foundation of TEA originally had two cracks, both at the step from semantics to statistics.

**The first is dimensional.** The confidence $c=\sigma(|L_t|)$ used the unstandardized accumulated quantity, so "confidence" inflated monotonically with time and noise was pushed to high confidence as well. Once corrected to $|Z_t|=|L_t|/\sqrt t$, the crystallization criterion acquires a clean statistical identity: **the standardized threshold of parallel SPRTs**, whose error rate is independent of the observation horizon (Theorem 2) and whose detection time has a closed form (Theorem 3).

**The second is accounting.** v1.0 used "precision is constantly 1.000 as $\theta$ sweeps" to prove that zero false positives is structural, but the true cause of that phenomenon is the floating-point saturation `conf >= 1.0` — $\theta$ was never read at all. Implemented to spec on the same data, $\theta=0.9$ crystallizes $75\%$ of the trits with precision $0.104$. This is not a detail: it decides whether v1.0's most important selling point holds. **The answer is that it did not hold then, and holds now in a different way** — zero false positives comes from the horizon-independence of a standardized statistic, not from raising the threshold.

After correction, the architecture's claims become narrower and harder:

- It invents no statistic. Crystallization is Chow's reject rule made into parallel SPRTs; the dual-rail LLR is log-domain Bayesian updating.
- Its benefits are tied to $\rho\ll1$ and $d<2.5\%$; outside those bounds it fails.
- What it genuinely adds is three engineering facts: $0$ as a state primitive, asymmetric storage of certainty versus uncertainty, and turning "changing one's answer" into an instruction that must leave a log.

The strength of a foundation does not depend on how much it promises but on how much of what it promises has been converted into something that can be computed wrong. This paper converts "zero false positives" from an adjective into a threshold $z^\ast=4.49$, a formula $T^\ast=(z/\mathrm{SNR})^2$, and a table that collapses as $T$ grows. All three can be wrong, and therefore this paper can be overturned — which is the only reason it deserves to exist.

---

## Appendix A　Collected proofs

**A.1 Lemma 1.** See §4.1.

**A.2 Theorem 1.** See §4.2. Additional note: the bound $4\bar\Phi(a/(\sigma\sqrt T))$ is conservative for a discrete-time Gaussian walk (the reflection principle gives the exact one-sided value $2\bar\Phi$; the two-sided case takes the union). Measured at $T=800$: $0.196$ against a bound of $0.388$, consistent with conservatism.

**A.3 Theorem 2.** See §4.3. The point is that Brownian self-similarity makes the distribution of $\sup_{t\le T}|W_t|/\sqrt t$ independent of $T$; this is the crux of "standardizing" rather than "normalizing" — dividing by $\sqrt t$ preserves the scale of random fluctuation, whereas dividing by $t$ would flatten the signal too.

**A.4 Theorem 3.** See §4.4. Note that $T_{50\%}$ and $T_{99\%}$ differ by only one term, $+2.33$, but the gap amplifies markedly at low SNR: at $\mathrm{SNR}=0.5$, $T_{50\%}=80.6$ and $T_{99\%}=186$, a factor of $2.3\times$. This explains why v1.0 produced "zero output" for $\mathrm{SNR}\le0.5$ — the experiment ran only $40$ rounds.

**A.5 Proposition 4.** See §7.2.

**A.6 Storage crossover.** $5dn+n/8<n/4\Rightarrow d<2.5\%$; for $\log_2 3$ packing ($0.198$ B/trit) it is $d<1.46\%$.

---

## Appendix B　Notation

**Table 14　Notation**

| Symbol | Meaning | Value in this paper |
|------|------|---------|
| $n$ | Number of trits | 512 |
| $\rho$ | True certainty density | 0.078 |
| $\mathrm{SNR}$ | Signal-to-noise ratio of a single piece of evidence | 0.2–2.0 |
| $T$ | Observation horizon | 10–800 |
| $L_t$ | Unstandardized accumulated evidence | — |
| $Z_t$ | Standardized statistic $L_t/\sqrt t$ | — |
| $z$ | Crystallization threshold (acting on $Z$) | 4.49 |
| $z^\ast$ | Threshold after numerical calibration ($\alpha=0.05$) | 4.4907 |
| $\theta$ | v1.0's confidence threshold (deprecated; see §4.5) | — |
| $\alpha$ | Family-wise error rate | 0.05 |
| $G_t$ | CUSUM of contrary evidence | — |
| $h$ | Revocation threshold | 12 |
| $Y,\Pi,R,F$ | Yield, precision, recall, false-positive rate | — |

---

## Appendix C　Reproduction

```bash
# Dependencies: numpy
python verify/verify_tea.py     # produces verify/verify_results.json
```

The script contains eight experiment groups (V1 reproduction / V2 validity of $\theta$ / V3 horizon leakage / V3b horizon stability /
V4 comparison of three criteria / V5 family-wise calibration / V6 storage accounting / V7 dissolution policies),
all with fixed seeds; about 3 minutes on a single machine.

Key calibrated values (independently checkable):

```
z_analytic  = 4.0612      # back-solution of 4*Phi(-z)=alpha/n (underestimates the tail by ~6x)
z_empirical = 4.4907      # 1-alpha/n quantile from 2e6 simulations
SNR_c(T=40) = 0.710
T_50%(SNR=0.9) = 24.9
```

---

## References

> Every entry has been checked against its volume, issue, pages, and DOI; where it differs from v1.0, this table prevails (see the erratum at the end).

[1] Shannon C E. A Mathematical Theory of Communication. *Bell System Technical Journal*, 1948, 27(3): 379–423.

[2] Shannon C E. A Symmetrical Notation for Numbers. *American Mathematical Monthly*, 1950, 57(2): 90–93. DOI: 10.2307/2304993.

[3] Brusentsov N P, Ramil Alvarez J. Ternary Computers: The Setun and the Setun 70. In: *Perspectives on Soviet and Russian Computing* (SoRuCom 2006), IFIP AICT 357. Springer, 2011: 74–80. DOI: 10.1007/978-3-642-22816-2_10.

[4] Brusentsov N P, Vladimirova J S. Ternary Dialectical Informatics. In: 同上卷, 2011: 81–88.

[5] Kleene S C. On Notation for Ordinal Numbers. *Journal of Symbolic Logic*, 1938, 3(4): 150–155.

[6] Kleene S C. *Introduction to Metamathematics*. North-Holland, 1952.

[7] Łukasiewicz J. O logice trójwartościowej. *Ruch Filozoficzny*, 1920, 5: 170–171.

[8] Belnap N D. A Useful Four-Valued Logic. In: Dunn J M, Epstein G (eds.), *Modern Uses of Multiple-Valued Logic*. Reidel, 1977: 8–37.

[9] Wald A. Sequential Tests of Statistical Hypotheses. *Annals of Mathematical Statistics*, 1945, 16(2): 117–186.

[10] Wald A. *Sequential Analysis*. Wiley, 1947.

[11] Wald A, Wolfowitz J. Optimum Character of the Sequential Probability Ratio Test. *Annals of Mathematical Statistics*, 1948, 19(3): 326–339.

[12] Chow C K. On Optimum Recognition Error and Reject Tradeoff. *IEEE Transactions on Information Theory*, 1970, 16(1): 41–46. DOI: 10.1109/TIT.1970.1054406.

[13] El-Yaniv R, Wiener Y. On the Foundations of Noise-Free Selective Classification. *Journal of Machine Learning Research*, 2010, 11: 1605–1641.

[14] Geifman Y, El-Yaniv R. Selective Classification for Deep Neural Networks. *NeurIPS*, 2017.

[15] Angelopoulos A N, Bates S. Conformal Prediction: A Gentle Introduction. *Foundations and Trends in Machine Learning*, 2023, 16(4): 494–591. DOI: 10.1561/2200000101.

[16] Grünwald P, de Heide R, Koolen W. Safe Testing. *Journal of the Royal Statistical Society: Series B*, 2024, 86(5): 1091–1128. DOI: 10.1093/jrsssb/qkae011.

[17] MacKay D J C. *Information Theory, Inference, and Learning Algorithms*. Cambridge University Press, 2003.

[18] Kschischang F R, Frey B J, Loeliger H-A. Factor Graphs and the Sum-Product Algorithm. *IEEE Transactions on Information Theory*, 2001, 47(2): 498–519.

[19] Cover T M, Thomas J A. *Elements of Information Theory*. 2nd ed. Wiley, 2006.

[20] Fano R M. *Class Notes for Transmission of Information*. MIT, 1952.

[21] Ville J. *Étude critique de la notion de collectif*. Gauthier-Villars, 1939.

[22] Chernoff H. A Measure of Asymptotic Efficiency for Tests of a Hypothesis Based on the Sum of Observations. *Annals of Mathematical Statistics*, 1952, 23(4): 493–507.

[23] David I, Ginosar R, Yoeli M. An Efficient Implementation of Boolean Functions as Self-Timed Circuits. *IEEE Transactions on Computers*, 1992, 41(1): **2–11**. DOI: 10.1109/12.123377.

[24] Gaines B R. Stochastic Computing Systems. *Advances in Information Systems Science*, 1969, 2: 37–172.

[25] Zadeh L A. Fuzzy Sets. *Information and Control*, 1965, 8(3): 338–353.

[26] Moore R E. *Interval Analysis*. Prentice-Hall, 1966.

[27] Page E S. Continuous Inspection Schemes. *Biometrika*, 1954, 41(1/2): 100–115.

[28] Lorden G. Procedures for Reacting to a Change in Distribution. *Annals of Mathematical Statistics*, 1971, 42(6): 1897–1908.

[29] Moustakides G V. Optimal Stopping Times for Detecting Changes in Distributions. *Annals of Statistics*, 1986, 14(4): 1379–1387.

[30] Benjamini Y, Hochberg Y. Controlling the False Discovery Rate. *Journal of the Royal Statistical Society: Series B*, 1995, 57(1): 289–300.

[31] Ma S, Wang H, Ma L, et al. The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits. arXiv:2402.17764, 2024.

[32] Ghahramani Z. Probabilistic Machine Learning and Artificial Intelligence. *Nature*, 2015, 521: 452–459.

---

## Erratum: second check of the v1.0 references

**Table 15　Second check of the references**

| v1.0 entry | As printed | Check result | Action |
|-----------|------|---------|------|
| [6] David/Ginosar/Yoeli | 41(1): **2–12** | IEEE Xplore and DOI 10.1109/12.123377 both give **2–11** | Corrected (now [23]) |
| [5] Kleene 1952 "§64 three-valued logic" | Points to *Introduction to Metamathematics* §64 | The original source of three-valued logic is the 1938 *JSL* 3(4) paper; the 1952 book is a systematic treatment, and a section number is not a sound locator | Changed to citing [5][6] jointly; section number removed |
| [9] Brusentsov "Ternary Computers. 1999" | Vague year and venue | In fact a SoRuCom 2006 conference paper, published by Springer in 2011, pp. 74–80 | Completed as [3] |
| [7] Gaines 1969 | Vol. 2, 37–172 | Consistent | Retained as [24] |
| [8] Bayes 1763 | 53: 370–418 | Consistent | Retained |

*Method of checking*: IEEE Xplore / DOI resolution / the HAL open archive, comparing volume, issue, pages, and DOI item by item. Entries that could not be confirmed from two independent sources were excluded from the reference list.

---

*v2.0 · 2026-12-07. Every negative conclusion in this paper comes with a reproducible script; if a reader obtains the opposite result on their own data, that is exactly what this paper hopes will happen.*
