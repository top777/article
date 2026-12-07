# TEA：三进制信息提炼架构的基础理论

## ——状态原语、结晶算子与证据的序贯有效性

**Ternary Extraction Architecture: State Primitives, the Crystallization Operator, and Sequential Validity of Evidence**

| 项目 | 内容 |
|------|------|
| 文档性质 | 基础理论论文（foundation paper）+ 形式化证明 + 实现审计 |
| 版本 | v2.0 |
| 取代关系 | 形式化与统计论证部分取代 `TEA_信息提炼架构.md`（v1.0）§3.3、§5、§6.3、§8.1；冲突处以此文为准，逐条依据见 §9 |
| 上游 | 平衡三进制（Setun）、SPRT、Chow 拒绝规则、选择性预测、e-value |
| 下游 | 三进制世界模型（`三进制世界模型_应用潜力.md`）、TEA-TNN、TEA-llama.cpp、Tri 语言 |
| 关键词 | 平衡三进制；信息提炼；序贯检验；结晶阈值；拒绝代价；稀疏确定性存储 |
| 复现 | `verify/verify_tea.py` → `verify/verify_results.json`（表格数值）、`verify/audit_probe.py`（审计探针） |

---

## 摘要

TEA 把计算定义为"从大量不确定态 $0$ 中提炼少量确定态 $\pm1$ 的熵减过程"，并主张把这套语义做进状态空间、指令集与存储层次。作为整个三进制体系的地基，它必须回答一个比"跑得通"更硬的问题：**结晶这个动作，在统计上什么时候是合法的？**

本文给出这一问题的完整回答，并对 v1.0 的形式化与实现做二次验证。核心结论有四条：

1. **结晶是序贯检验，而 v1.0 的结晶判据不是序贯有效的。** 固定阈值 $|L_t|\ge a$ 施加在未归一化的累积证据上时，零假设下的越界概率随观测视界 $T$ 单调趋近 $1$（定理 1）。实测：$T=40$ 时误报率 $0.000$，$T=400$ 时 $0.072$，$T=800$ 时 $0.196$，精确率从 $1.000$ 跌到 $0.304$。因此"零误报是结构性属性"这一 v1.0 的核心论断**不成立**——它是有限视界加数值饱和造成的假象。
2. **正确的判据是按 $\sqrt{t}$ 标准化：$|L_t|\ge z\sqrt{t}$。** 该统计量的上确界分布与视界无关（定理 2），因为 $\sup_{t\le T}|W_t|/\sqrt{t}\stackrel{d}{=}\sup_{0<u\le1}|W_u|/\sqrt{u}$。实测把误报率从随 $T$ 发散变为 $0\to0\to0\to0\to10^{-4}\to10^{-4}$（$T=10\ldots800$，80 倍视界）。这不是调参，是把判据换成正确的随机过程泛函。
3. **由此得到样本复杂度与相变点：$T^\ast=(z/\mathrm{SNR})^2$，$\mathrm{SNR}_c=z/\sqrt{T}$。** 在 $n=512$、$\alpha=0.05$ 下定标得 $z=4.49$，预测 $\mathrm{SNR}_c=0.710$；v1.0 原始扫描中"产出恰好从 0 跃起"的位置在 $\mathrm{SNR}=0.5$ 与 $0.7$ 之间。实测与原实验在同一位置吻合——这同时验证了定理 2 的函数形式，并暴露出 v1.0 阈值定标错位（应 $0.64$–$0.71$，实际有效值折合 $5.80$ 个标准差）。
4. **同预算下修正判据严格更优。** $T=40$ 时 $\mathrm{SNR}=0.9$ 的 $F_1$ 从 $0.610$ 升至 $0.940$，$\mathrm{SNR}=0.5$ 从 $0.015$ 升至 $0.206$，精确率保持 $1.000$。

同时，本文修正三处概念误用：**熵**（v1.0 的"系统归一化熵"在无任何真实信号时照样从 $0.874$ 降到 $0.320$，它度量的是累加器离原点多远，不是数据的不确定性）、**置信度**（$\sigma(|L_t|)$ 未按 $\sqrt{t}$ 标准化，导致"置信度"随时间单调膨胀）、**损耗口径**（稀疏索引相对 2-bit 打包只在 $d<2.5\%$ 时省空间，$93.2\%$ 是对标 2 B/trit 宽格式的结果）。

本文不主张三进制在 CMOS 上更快，也不发明新的统计量：双轨 LLR 就是对数域贝叶斯更新，结晶阈值就是 Chow 拒绝规则的序贯版。TEA 真正新增的是**三件工程事实**——状态原语、非对称存储、指令级语义，而这三件恰好都是可被证伪地检验的。

---

## Abstract

TEA defines computation as entropy reduction: refining a sparse set of decided states $\pm1$ out of a mass of undecided $0$s, with that asymmetry built into the state space, the instruction set, and the storage hierarchy. As the foundation of an entire ternary stack, it must answer a harder question than "does it run": **when is the act of crystallization statistically legitimate?**

This paper answers that question and audits the formalization and implementation of v1.0.

(i) Crystallization is a sequential test, and the v1.0 criterion is not sequentially valid. A fixed threshold $|L_t|\ge a$ on an unnormalized accumulator has null crossing probability tending to one in the horizon $T$ (Theorem 1). Empirically the false-positive rate rises from $0.000$ at $T=40$ to $0.072$ at $T=400$ and $0.196$ at $T=800$, with precision collapsing from $1.000$ to $0.304$. The claim that "zero false positives is structural" is therefore false; it was an artifact of a finite horizon plus floating-point saturation.

(ii) The correct criterion standardizes by $\sqrt{t}$: $|L_t|\ge z\sqrt{t}$. Its supremum is distributionally horizon-free, since $\sup_{t\le T}|W_t|/\sqrt{t}\stackrel{d}{=}\sup_{0<u\le1}|W_u|/\sqrt{u}$ (Theorem 2). Across an 80× horizon sweep the false-positive rate stays at $0$ to $10^{-4}$.

(iii) This yields sample complexity $T^\ast=(z/\mathrm{SNR})^2$ and a phase transition at $\mathrm{SNR}_c=z/\sqrt{T}$. Calibrating $z=4.49$ for $n=512,\alpha=0.05$ predicts $\mathrm{SNR}_c=0.710$, which coincides with where the original sweep first produced any output.

We also correct three conceptual misuses — entropy, confidence, and storage accounting. We do not claim ternary arithmetic is faster on CMOS, and we invent no new statistic: the dual-rail LLR is log-domain Bayesian updating, and crystallization is Chow's reject rule made sequential. TEA's genuine novelty is three engineering facts, each of which is falsifiable.

---

## 1 引言：这部地基地质如何

### 1.1 三个层次，只有两层能主张

三进制体系容易犯的第一个错误，是把语义层的洞见当作物理层的断言。本文沿用并强化 v1.0 的分层：

**表 1　三层主张与举证责任的分层**

| 层次 | 主张 | 可否被证伪 | 本文态度 |
|------|------|-----------|---------|
| **语义层** | 世界的信息结构是"不确定为主、确定为稀"，$0$ 应当是一等公民 | 部分可（需定义"确定"的可操作含义） | 接受，并要求给出度量 |
| **算法层** | 以结晶/溶解组织证据，能在误报代价高的场景带来二进制给不了的性质 | 可，且是本文的检验对象 | 接受其中可证部分，推翻不可证部分 |
| **物理层** | 三进制在现有硬件上更快 | 可，且已有否定证据（INT8 对标仅 69%–75%） | **不主张** |

一部地基论文的价值不在于把三层混着讲，而在于**把跨层的滑移堵住**。v1.0 最容易被攻击的地方，正是从"$0$ 是语义上正确的"滑到"零误报是结构性的"——前者是设计取向，后者是统计断言，而后者当时没有证明。

### 1.2 本文要解决的三个具体问题

1. **结晶何时合法？** 阈值 $\theta$ 的确切统计含义是什么？它控制的是单次判定的错误率、同时 $n$ 个判定的族错误率、还是别的什么？
2. **熵减是不是真的？** "计算即熵减"若只能用自己定义的熵来验证，就是循环论证。需要区分：数据的信息熵、估计量的误差概率、累加器的漂移幅度。
3. **溶解何时该触发？** v1.0 规定"后续证据强反且累积超过撤销阈值则 $L\gets0$"，这在数学上与任何已知最优变点检测都不等价。

### 1.3 贡献

1. 给出 TEA 的**可检验形式化**：三假设证据模型、标准化统计量、结晶谓词、三算子状态机（§3）。
2. 证明**定理 1**（固定阈值非序贯有效）、**定理 2**（$\sqrt{t}$ 判据的视界无关性）、**定理 3**（样本复杂度与相变点），并给出数值定标流程（§4）。
3. 澄清 $\theta$ 的**决策论语义**（拒绝代价）与**多重检验语义**（族错误率）是两件事，v1.0 把它们混为一谈（§4.5–4.7）。
4. 修正**熵**与**置信度**的度量（§5），把**溶解**重建为 CUSUM 变点检测并实测其代价（§6）。
5. 对 v1.0 的实现做**六项审计**，逐条给出断言、检验方法、复现数值与影响范围（§9）；给出修正后的主结果表。

---

## 2 定位：TEA 不是新统计算法

先把最容易误解的地方说清楚。TEA 的三个核心机制，在统计学里都已有名字：

**表 2　TEA 各机制与已有统计方法的对应关系**

| TEA 机制 | 统计学对应 | 差异在哪里 |
|---------|-----------|-----------|
| 双轨 LLR 累加（ACCUMULATE） | 对数域贝叶斯更新 / 因子图上的和积算法 [17,18] | 无差异。这是同一个东西 |
| 结晶（CRYSTALLIZE） | Chow 拒绝规则 [12] 的序贯版；SPRT [9,10] 的双侧形式 | 无本质差异。差异在"结晶后进入独立存储层" |
| 溶解（DISSOLVE） | CUSUM 变点检测 [27–29] | v1.0 的实现不等价于任何最优检测器；本文给出等价形式 |
| ABSTAIN | 选择性预测的拒绝选项 [13,14] | 无差异 |
| 稀疏确定性存储 | 稀疏编码 / 枚举编码 | 有差异：把"确定"当作要单独寻址的一等对象 |

同一张表里还应当放入那些"也表达不确定性、但不是状态原语"的范式，以便说清边界：模糊逻辑用 $[0,1]$ 隶属度表示程度，没有离散化的"结晶"目标 [25]；区间计算维护上下界，界是确定实数而非状态轨道 [26]；四值逻辑（Belnap）用"既真又假/既不真也不假"处理信息冲突，序是信息序而非真值序 [8]；随机计算用比特流密度表示概率，靠冗余换面积 [24]；三值权重网络（TNN / BitNet b1.58）里 $0$ 的语义是"该连接不重要"（剪枝），不是"该连接的确定性尚未提炼"（认知）[31]；概率编程把不确定性作为附加在确定值之上的元信息 [32]。

因此，本文**不**主张 TEA 提出了新的统计推断方法。任何声称"TEA 是一种新的不确定性推理框架"的表述都应被修正为：**TEA 是把一组已知的统计操作，提升为状态空间原语、指令和存储层次的一致架构。**

那么 TEA 剩下什么？三件可被证伪地检验的工程事实：

- **F1（状态原语）**：把"未定"编码为与 $\pm1$ 平权的状态，使得"拒绝作答"不需要外挂阈值，而是状态机的一个出口。
- **F2（非对称存储）**：确定性区与不确定区分层，前者索引化，后者压缩，读写路径不同。
- **F3（指令语义）**：CRYSTALLIZE/DISSOLVE 是**有副作用且不可交换**的指令，其执行顺序影响可观测行为，因此必须在 ISA 层显式表达，而不能作为库函数。

这三条都不是数学定理，而是设计命题，其检验方式是工程测量（§8、§10）。这一点必须写在论文里，否则整篇论证会建立在不存在的定理上。

---

## 3 形式化模型

### 3.1 状态空间与先验非对称

$$
S=\{-1,\,0,\,+1\},\qquad P(s=0)=1-\rho,\quad P(s=\pm1)=\rho/2
$$

$\rho$ 是**真实确定性密度**。现实任务中 $\rho\ll1$（传感器原始流、行情、语料），v1.0 实验取 $\rho=0.078$。

选择平衡三进制而非 $\{0,1\}$ 或 $\{0,1,2\}$ 的理由是算术性的（加减统一、无需补码、对称舍入），Shannon 1950 已给出对称记数法的优势分析 [2]，Setun 系列机器给出了工程实现 [3,4]。**本文不重述这些理由**——它们只解释"为什么是三值"，不解释"为什么 $0$ 该是一等状态"。后者才是 TEA 的论点。

关键的一点常被忽略：**$\rho$ 不是模型参数，而是世界的一个属性**。它决定了在任何给定错误预算下，"值得提炼的东西"有多少。因此产出率 $Y$ 永远要和 $\rho$ 对照读：$Y=\rho$ 且精确率 $1$ 才是"挖尽"；$Y>\rho$ 一定掺了假。

### 3.2 证据通道

对每个 trit $i$，第 $t$ 轮观测

$$
e_i^{(t)}=s_i^\ast\cdot \mathrm{SNR}+\varepsilon_i^{(t)},\qquad \varepsilon\sim\mathcal N(0,1)
$$

这个模型有三条必须明说的性质：

- 真实为 $0$ 的 trit，证据均值为 $0$——**不确定区域不提供方向线索**，这精确对应现实；
- 三个假设 $\{+1,0,-1\}$ 下 $e$ 的分布分别是 $\mathcal N(\pm\mathrm{SNR},1)$ 与 $\mathcal N(0,1)$，两两之间的 LLR 都可算；
- **噪声独立同分布**。这条在现实中很少成立（相关噪声、非平稳、对抗扰动），是本文全部定理的边界条件（§10）。

### 3.3 累积统计量与两个不同的"置信度"

v1.0 定义

$$
L_i^{(t)}=\sum_{k\le t}\lambda\,e_i^{(k)},\qquad c_i^{(t)}=\sigma\big(|L_i^{(t)}|\big)
$$

并称 $c$ 为置信度。这里有一个致命的量纲错误：**$L_t$ 的量级随 $t$ 增长**（真实信号 $\sim t\cdot\mathrm{SNR}$，纯噪声 $\sim\sqrt t$），而 $\sigma(\cdot)$ 的自变量区间是固定的。于是同一个 $\sigma$ 映射，在第 $10$ 轮和第 $400$ 轮含义完全不同——噪声也会被推成"高置信"。

正确的量是**标准化统计量**

$$
Z_i^{(t)}=\frac{L_i^{(t)}}{\sqrt t},\qquad c_i^{(t)}=\Phi\big(|Z_i^{(t)}|\big)\ \text{或}\ \sigma\big(|Z_i^{(t)}|\big)
$$

其中 $\Phi$ 是标准正态分布函数。$Z_t$ 在零假设下方差恒为 $1$（取 $\lambda=1$、噪声方差 $1$），于是 $c$ 才可能是一个与 $t$ 无关的概率量。

> **这不是记号洁癖。** §4 会证明：把阈值施加在 $L_t$ 上还是 $Z_t$ 上，决定了这个架构的误报率是随视界发散还是保持不变。v1.0 的全部"零误报"结论都源于这个量纲错误的数值副作用。

### 3.4 结晶谓词与三算子状态机

定义每个 trit 的状态：

$$
\sigma_i\in\{U,\,+,\,-\},\qquad U=\text{undecided}
$$

**结晶**（唯一的"写入确定性"动作）：

$$
\textsc{Crystallize}:\quad U\to\pm \iff |Z_i^{(t)}|\ge z,\quad \text{状态取}\operatorname{sgn}(L_i^{(t)})
$$

**弃权**（无动作，但对外可见）：

$$
\textsc{Abstain}:\quad U\to U,\quad \text{对外报告 "0"}
$$

**溶解**（唯一的"撤销"动作）：

$$
\textsc{Dissolve}:\quad \pm\to U \iff G_i^{(t)}>h
$$

其中 $G$ 是反向证据的 CUSUM 统计量（§6）。

这里必须补上 v1.0 缺失的一条语义：

> **锁存（Sustain）**：结晶后，状态**不随 $L$ 的符号变化而自动翻转**，直到被 DISSOLVE 显式撤销。

没有锁存，"确定性"就只是 $\operatorname{sgn}(L_t)$ 的别名，任何一轮噪声都能静默改口，而且系统不会留下任何"我曾断言过 A、现在断言 B"的记录。§9 会给出实测：v1.0 实现确实没有锁存。

三个算子的状态机：

```
        |Z|≥z                 G>h
   U ──────────► + / − ──────────► U
   ▲                │
   └────────────────┘
      (Dissolve 后可重新结晶)
```

**不变量**（可静态检查的实现约束）：

- I1：$\pm\to\pm$ 的转换只能经由 $U$，即"改口必须留下撤销事件"；
- I2：$U$ 态对外只报 $0$，不得报"低置信的 $\pm1$"；
- I3：任何结晶必须有对应的阈值判定记录（可审计）。

### 3.5 指标

$$
Y=\frac{|\{i:\sigma_i\neq U\}|}{n},\quad
\Pi=\frac{|\{\sigma_i=s_i^\ast\neq U\}|}{|\{\sigma_i\neq U\}|},\quad
R=\frac{|\{\sigma_i=s_i^\ast\neq U\}|}{|\{s_i^\ast\neq U\}|}
$$

$$
F=\frac{|\{\sigma_i\neq U,\ s_i^\ast=0\}|}{n}\quad\text{（误报率，分母是全体 trit）}
$$

$\Pi$ 与 $F$ 不可互相替代：v1.0 的"精确率 1.000"与"误报率 0.000"在 $T=800$ 时同时失真（表 9），因为前者分母只剩已结晶集合，后者分母是全体。

---

## 4 结晶的统计理论

### 4.1 引理 1：置信度与误差概率

**引理 1.** 设 $L$ 是两个等先验假设之间的真实对数似然比，则

$$
P(\text{判错}\mid L)=\sigma(-|L|)=1-\sigma(|L|)
$$

*证明.* 后验 $P(H_+\mid e)=\sigma(L)$。MAP 判决的错误概率为 $\min\{P(H_+\mid e),P(H_-\mid e)\}=\sigma(-|L|)$。∎

**推论.** 只有当 $L$ 是真实 LLR 时，$c=\sigma(|L|)$ 才等于"判决正确的概率"。而 §3.3 的累积量 $L_t=\sum e_k$ **不是** LLR——$e_k$ 的尺度由 $\mathrm{SNR}$ 决定，不是由似然比决定。因此 v1.0 中 $c=\sigma(|L_t|)$ 与"正确概率"没有定量关系。

真正的 LLR（$+1$ 对 $0$）是

$$
\ell_k=\mathrm{SNR}\cdot e_k-\frac{\mathrm{SNR}^2}{2}
$$

其单步期望：真实 $+1$ 时 $+\mathrm{SNR}^2/2$，真实 $0$ 时 $-\mathrm{SNR}^2/2$（超鞅）。这解释了为什么用 $\sum e_k$ 会系统性高估证据——它丢掉了 $-\mathrm{SNR}^2/2$ 这一项惩罚。

### 4.2 定理 1：固定阈值不是序贯有效的

**定理 1.** 设 $L_t=\sum_{k\le t}e_k$，$e_k$ 独立同分布 $\mathcal N(0,\sigma^2)$（真实为 $0$ 的 trit），$a>0$ 固定。则

$$
P\Big(\sup_{1\le t\le T}|L_t|\ge a\Big)\ \le\ 4\,\bar\Phi\!\left(\frac{a}{\sigma\sqrt T}\right)
$$

且当 $T\to\infty$ 时该概率 $\to1$。

*证明.* 上界：由对称连续增量的反射原理，$P(\max_{t\le T}L_t\ge a)=2P(L_T\ge a)=2\bar\Phi(a/(\sigma\sqrt T))$，对两侧取并集得 $4\bar\Phi(\cdot)$。

发散：只需看端点，$P(\sup_{t\le T}|L_t|\ge a)\ge P(|L_T|\ge a)=2\bar\Phi(a/(\sigma\sqrt T))$。令 $T\to\infty$，因 $a/(\sigma\sqrt T)\to0$，故 $\bar\Phi\to1/2$，下界趋于 $1$。∎

*注.* 上界 $4\bar\Phi$ 在 $T\to\infty$ 时趋于 $2$，本身不足以证明发散；发散由端点下界给出。这类尾部估计的通用工具是 Chernoff 界 [22]，但对高斯增量，反射原理给出的 $2\bar\Phi$ 更紧。

**这意味着什么.** 固定阈值等价于"随着观测变多，判定标准相对噪声越来越松"。$T=40$、$\sigma=1$、$a=36.7$ 时，上界 $4\bar\Phi(5.81)=1.3\times10^{-8}$，看起来完美；但 $T=800$ 时 $a/\sqrt T=1.30$，上界 $0.39$。**阈值本身没变，是噪声的尺度变了。**

**表 3　固定阈值 $a=36.73$ 的视界泄漏**（$\mathrm{SNR}=0.9$，$n=512$，20 种子；末列为定理 1 上界）

| $T$ | 误报率 $F$ | 精确率 $\Pi$ | 召回率 $R$ | 上界 $4\bar\Phi(a/\sqrt T)$ |
|---:|---:|---:|---:|---:|
| 10 | 0.0000 | — | 0.000 | $0$ |
| 40 | 0.0000 | 1.000 | 0.441 | $1.3\times10^{-8}$ |
| 100 | 0.0000 | 1.000 | 1.000 | $5\times10^{-4}$ |
| 200 | 0.0074 | 0.921 | 1.000 | 0.019 |
| 400 | 0.0717 | 0.545 | 1.000 | 0.133 |
| 800 | 0.1958 | 0.304 | 1.000 | 0.388 |

读法：召回率在 $T\ge100$ 后已饱和为 $1$（真实信号必然越界），此后**新增的产出全部是误报**。这是"零误报"随视界消失的完整机制。

### 4.3 定理 2：$\sqrt t$ 判据的视界无关性

**定理 2.** 设 $Z_t=L_t/(\sigma\sqrt t)$，$e_k$ 独立同分布 $\mathcal N(0,\sigma^2)$。则对任意 $T$，

$$
\sup_{1\le t\le T}|Z_t|\ \stackrel{d}{=}\ \sup_{0<u\le1}\frac{|W_u|}{\sqrt u}
$$

其中 $W$ 是标准布朗运动。右端的分布**不依赖 $T$**。

*证明.* 把 $\{L_t\}$ 嵌入布朗运动：$L_t=\sigma W_t$（整数时刻取值）。对 $u=t/T$，布朗自相似性给出 $\{W_{t}\}_{t\le T}\stackrel{d}{=}\{\sqrt T\,W_{t/T}\}_{t\le T}$。于是

$$
\frac{|W_t|}{\sqrt t}\stackrel{d}{=}\frac{\sqrt T\,|W_{t/T}|}{\sqrt{T}\sqrt{t/T}}=\frac{|W_u|}{\sqrt u},\quad u=t/T\in(0,1].
$$

逐点上式成立，且为同一路径的连续变换，故上确界同分布。∎

**推论 2.1（序贯有效性）.** 取 $\tau_z=\inf\{t:|Z_t|\ge z\}$，则 $P(\tau_z\le T)\le p(z)$ 对**所有** $T$ 成立，其中 $p(z)=P(\sup_{0<u\le1}|W_u|/\sqrt u\ge z)$。这就是 Ville 不等式所刻画的那类"任意时刻有效"性质 [21]，也是现代 e-value / 安全检验的语言 [16]：阈值不随视界调整，错误率也不随视界增长。

**推论 2.2（$p(z)$ 没有初等闭式）.** 因为 $W_u/\sqrt u\to\mathcal N(0,1)$（$u\downarrow0$），有 $p(z)\ge2\bar\Phi(z)$；但路径上确界会额外累积尾部质量。实测 $p(4.06)=6.0\times10^{-4}$，而 $4\bar\Phi(4.06)=9.8\times10^{-5}$——解析式低估约 $6$ 倍。**因此 $z$ 必须用数值定标，不能靠 $4\bar\Phi$ 反解。**

本文的定标流程（`z_empirical`）：模拟 $2\times10^6$ 条长度 $T=40$ 的标准化游走，取 $\sup|Z_t|$ 的 $1-\alpha/n$ 分位数。$n=512,\alpha=0.05$ 得

$$
z^\ast=4.4907,\qquad \text{实测尾部概率 }9.80\times10^{-5}=\alpha/n
$$

**表 4　两种判据在 80 倍视界跨度上的误报率对比**（同一数据生成，20 种子）

| $T$ | 固定阈值 $a=36.73$ | $\sqrt t$ 判据 $z=4.49$ |
|---:|---:|---:|
| 10 | 0.0000 | 0.0000 |
| 40 | 0.0000 | 0.0000 |
| 100 | 0.0000 | 0.0000 |
| 200 | 0.0074 | 0.0000 |
| 400 | 0.0717 | 0.0001 |
| 800 | 0.1958 | 0.0001 |

同一阈值、同一数据，唯一差别是分母有没有 $\sqrt t$。误报率在左列随 $T$ 单调上升（定理 1），在右列基本恒定（定理 2）。这不是"更保守换来更稳"，因为在 $T=40$ 时 $\sqrt t$ 判据的召回反而更高（表 10）。

### 4.4 定理 3：样本复杂度与相变点

**定理 3.** 在 §3.2 模型下，真实为 $\pm1$ 的 trit 满足 $Z_t\sim\mathcal N(\mathrm{SNR}\sqrt t,1)$。取阈值 $z$，则

$$
P\big(Z_t\ge z\mid s^\ast=+1\big)=\bar\Phi\big(z-\mathrm{SNR}\sqrt t\big)
$$

由于 $\{\tau_z\le t\}\supseteq\{Z_t\ge z\}$，取 $t=(z/\mathrm{SNR})^2$ 得

$$
P(\tau_z\le T)\ \ge\ \bar\Phi(0)=\tfrac12\quad\Longleftrightarrow\quad T\ge\left(\frac{z}{\mathrm{SNR}}\right)^2
$$

即**中位首达时间不超过** $T_{50\%}=(z/\mathrm{SNR})^2$；同理 $T_{99\%}=\big((z+2.33)/\mathrm{SNR}\big)^2$ 给出 $99\%$ 分位的上界。固定 $T$ 时存在相变点 $\mathrm{SNR}_c=z/\sqrt T$：低于它绝大多数 trit 提不出来，略高于它成批固化。

*证明.* $L_t\sim\mathcal N(t\,\mathrm{SNR},t)$，故 $Z_t=L_t/\sqrt t\sim\mathcal N(\mathrm{SNR}\sqrt t,1)$；$Z_t\ge z$ 的概率为 $\bar\Phi(z-\mathrm{SNR}\sqrt t)$，令其为 $1/2$ 即得。注意这是**边际**概率给出的**上界**（首达可更早发生），并非等式；§4.4 末尾的实测显示该上界在本场景下几乎取等。∎

**与原始实验的对照.** $z^\ast=4.49$、$T=40$ 给出 $\mathrm{SNR}_c=0.710$；v1.0 的 SNR 扫描在 $0.5$ 时产出为 $0$、$0.7$ 时产出 $0.002$、$0.9$ 时跳到 $0.037$——相变位置与预测一致（区间 $(0.5,0.7)$ 覆盖 $0.710$ 的邻域）。

更尖锐的验证：$T_{50\%}(0.7)=(4.49/0.7)^2=41.2\approx T=40$，定理预测此时召回率约 $1/2$；实测 $0.511$（表 10）。$T_{50\%}(0.9)=24.9<40$，预测召回接近 $1$；实测 $0.889$。

> 一条公式同时命中两个独立观测点，且中间没有拟合参数——这是本文对定理 3 的主要经验支持。

### 4.5 $\theta$ 的两种语义，v1.0 混用了它们

**命题 1（决策论语义）.** 设拒绝（弃权）的代价为 $\lambda_r$，错误判决的代价为 $1$。则风险最小化的判定规则是

$$
\text{判决}\iff P(\text{错})\le\lambda_r \iff |Z|\ge \Phi^{-1}(1-\lambda_r)
$$

若用真实 LLR，则等价于 $|L|\ge\ln\frac{1-\lambda_r}{\lambda_r}$，即 $\theta=\sigma(|L|)$ 与 $\lambda_r$ 一一对应：$\theta=0.90\iff\lambda_r=0.1\iff|L|\ge2.197$。

**命题 2（多重检验语义）.** TEA 同时判定 $n$ 个 trit，控制的是**族错误率** FWER $=\alpha$：

$$
P(\exists i:\ \text{误结晶})\le\alpha \iff p(z)\le\alpha/n
$$

两者相差数量级：$n=512,\alpha=0.05$ 时 $z^\ast=4.49$ 对应**单次**判定错误率 $\bar\Phi(4.49)=3.6\times10^{-6}$，而不是 $0.1$。

v1.0 的错误在于：用命题 1 的语言（"$\theta$ 是置信度阈值"）解释了一套实际由命题 2 决定的行为（"零误报"），于是 $\theta=0.90$ 既被当作"允许 10% 错误"，又被当作"零误报的保证"。这两件事不可能同时成立。

### 4.6 与 Chow 规则、SPRT 的精确关系

- **Chow 规则** [12]：对每个样本，若最大后验概率低于 $1-\lambda_r$ 则拒识。TEA 的 ABSTAIN 就是它。
- **SPRT** [9,10]：两个简单假设间累积 LLR，双边阈值 $A=\ln\frac{1-\beta}{\alpha}$、$B=\ln\frac{\beta}{1-\alpha}$，在相同错误率下期望样本量最小 [11]。
- **TEA 的结晶**：$n$ 个并行 SPRT，但阈值由**族错误率**而非单检验错误率决定，且判定后进入独立存储层。

**因此 TEA 的正确自我描述是**：把 Chow 的拒识规则做成并行 SPRT，并把"已判决"从计算路径搬到存储路径。它不是新统计量，而是一种**把统计判决实体化为状态的系统设计**。

### 4.7 为什么不直接用 FDR

FWER 控制在 $n$ 大时过于保守（$z^\ast$ 随 $\sqrt{\log n}$ 增长）。若任务允许"一批结论中错一小部分"，应改用 Benjamini–Hochberg [30] 控制 FDR。代价是：FDR 是**集合性质**，不保证每一个结晶都可靠；而 TEA 的卖点正是"每一个 $\pm1$ 都可单独采信"。**两者不可兼得，必须显式选择**——这一点 v1.0 完全没提。

---

## 5 熵：修正一个误用

### 5.1 v1.0 的熵到底是什么

v1.0 定义 $H(\tau)=-c\log_2c-(1-c)\log_2(1-c)$，$\bar H=\frac1n\sum H$，并断言 $\bar H$ 单调下降，以此论证"计算即熵减"。信息熵的定义与运算性质见 [19]；三值变量上的误差下界（Fano 型）见 [20]。

问题有三层：

1. **单位错**：写的是"nats/trit"，算的是以 $2$ 为底（bits）。
2. **单调性不成立**：实测 v1.0 主实验熵曲线 $0.8668\to0.2537$ 但**非单调**（`entropy_monotone=False`）。噪声游走会让 $|L|$ 上下摆动，$H$ 随之非单调。
3. **更根本的**：这个量度量的是"累加器离原点多远"，**不是数据的不确定性**。

### 5.2 反例：没有信号，熵照样"减"

取 $s^\ast\equiv0$（**全部真实为不确定**），只注入纯噪声 $e\sim\mathcal N(0,1)$，跑 40 轮，用 v1.0 的熵定义：

$$
\bar H:\ 0.8739\ \longrightarrow\ 0.3205,\qquad Y=0,\ \text{精确率无定义}
$$

熵降了 $63\%$，而系统没有提炼出任何真实确定性。**"熵减"在此完全是 $|L_t|\sim\sqrt t$ 的算术后果。**

### 5.3 正确的度量

**命题 3.** 若 $L$ 是真实 LLR，则 $H(\tau)=h_2(P_{\text{err}})$，即边距熵等于误差熵。此时"熵减"才等价于"误差概率下降"。

**推论.** 用未标准化的 $L_t$ 计算的 $\bar H$，其下降不能作为提炼成功的证据。可行的替代度量是三条**外部**指标：

**表 5　可替代"系统熵"的三条外部度量**

| 度量 | 定义 | 为什么不可自欺 |
|------|------|---------------|
| 风险–覆盖率曲线 | $(Y,\ 1-\Pi)$ 平面上的轨迹 | 需要真实标签，无法由模型自证 |
| 校准误差 | $\big|\hat P_{\text{err}}-\bar\Phi(|Z|)\big|$ | 直接检验置信度是否名副其实 |
| 诚实率 | 无可靠证据时 $Y=0$ 的比例 | 用"拒绝产出"的时机衡量，而非产出的量 |

v1.0 提出的"诚实率"概念是好的，但它把 $Y=0$ 本身当作诚实，忽略了"该产出时不产出"也是一种不诚实。正确形式应为：$\text{Honesty}=\dfrac{\#\{\text{证据不足且未产出}\}}{\#\{\text{证据不足}\}}$。

---

## 6 溶解：从"重置"到"变点检测"

### 6.1 v1.0 的 DISSOLVE 不是变点检测

v1.0 规定：后续证据反向且累积超过撤销阈值时，$L_i\gets0$、退回 $U$。这有三个数学缺陷：

1. **无记忆**：清零丢弃了"曾经有多少证据支持旧结论"这一信息，导致撤销后重新提炼要从零开始，代价被严重低估（§6.3 实测：重提炼比直接等符号翻转更慢）。
2. **无尺度**：与定理 1 同病——固定撤销阈值在长视界下必然被噪声触发。
3. **无最优性**：它不对应任何已知最优检测器，因此无法回答"这个撤销是不是太晚/太早"。

### 6.2 CUSUM 形式化

对已结晶的 trit（断言 $+1$），监测"与断言相反"的证据流 $x_t=-e_t$。CUSUM 统计量

$$
G_t=\max\Big(0,\ G_{t-1}+x_t-k\Big),\qquad k=\frac{\mu}{2}
$$

$G_t>h$ 时撤销。$k$ 是参考值（对 $\mu\to-\mu$ 的最敏感点），$h$ 控制平均运行长度。

**定理 4（引用）.** 在固定误报率下，CUSUM 对给定突变的最小平均检测延迟是最优的（Moustakides [29]；Lorden [28] 给出下界）。因此 CUSUM 不是启发式，而是这一问题的解。

### 6.3 实测：撤销延迟与重提炼代价

设计：单 trit，$\mu=0.9$，$T=240$，第 $60$ 轮世界真值翻转；$400$ 次重复。三种策略：

**表 6　三种溶解策略的撤销延迟与重提炼代价**（$\mu=0.9$，第 60 轮翻转，$T=240$，400 次重复）

| 策略 | 含义 | 撤销延迟（中位/p90） | 重新断言延迟（中位） |
|------|------|---------------------|-------------------|
| P0 | 跟随符号（v1.0 实际行为） | $61.0/77.0$（静默） | $61.5$ |
| P1 | 锁存（v1.0 规范声称） | 永不（$0.75\%$ 情形例外） | 永不 |
| P2 | 锁存 + CUSUM 撤销 | $\mathbf{26.0}/43.0$ | $69.5$ |

读法有三层：

1. **P0 的"61 轮"不是响应快，而是 $L$ 自己爬过零点的时间**——在这 61 轮里，系统一直在断言一个已经错了的结论，且不留任何事件记录。这是"静默改口"。
2. **P1 是规范字面意思**（"结晶后不再参与常规演化"）：一旦错了就永远错。$0.75\%$ 的"撤销"是初始未锁存时的边界情形。
3. **P2 把撤销提前到 26 轮**（快 $2.3\times$），代价是重新断言慢 $13\%$——因为清零后要从头累积。

**因此正确的工程建议是**：撤销时不要清零，而应以 CUSUM 统计量**重新播种** $L$（保留反向量级的 $h$ 作为新断言的部分证据）。这样撤销与重提炼不互相拖累。这是本文对 TEA 规范的一处实质性修改建议。

稳态误撤销率：$400$ 次无翻转运行中 $0$ 次误撤销（$h=12$）。但这只是单点测量，真实系统需按 ARL0 标定 $h$。

---

## 7 指令集与语义一致性

### 7.1 提炼指令（修正版）

**表 7　提炼指令集（v2.0 修正版）**

| 指令 | 语义 | 形式化 | 副作用 | 可交换 |
|------|------|--------|--------|--------|
| `SPLIT` | 不确定态展开双轨 | $0\to(+,-)$ | 分配两个累加器 | 否 |
| `OBSERVE` | 注入单条证据 | $L\mathrel{+}=\lambda e$ | 改变 $L$ | 是 |
| `ACCUMULATE` | 批量证据 | $L\mathrel{+}=\lambda E$ | 同上 | 是 |
| `CRYSTALLIZE` | 越阈固化 | $\vert Z\vert\ge z\Rightarrow\pm$ | **写确定性区** | 否 |
| `SUSTAIN` | 锁存（新增） | 状态不随 $\operatorname{sgn}L$ 变 | 阻止静默改口 | 否 |
| `DISSOLVE` | CUSUM 撤销 | $G>h\Rightarrow U$ | **写撤销日志** | 否 |
| `ABSTAIN` | 报告 0 | $U\to U$ | 无 | — |
| `YIELD` | 查询产出率 | $\mathrm{return}\ Y$ | 无 | — |
| `REWEIGH` | 重标定 $\sqrt t$ | $Z=L/\sqrt t$ | 无 | 是 |

`SUSTAIN` 与 `REWEIGH` 是本文相对 v1.0 新增的两条。前者补语义漏洞，后者把 §3.3 的量纲修正落到指令层。

`SPLIT` 的双轨形式来自异步电路的自定时实现 [23]：那里用两根线 $(0,0)$ 表示"传输未完成"，是一种握手协议而非计算语义。TEA 借用其"两轨共同表示一个逻辑量"的形式，但把 $(0,0)$ 的含义从"无效"改成"未定"——这一改动是语义层的，不是电路层的，两者不可互相援引为证据。

### 7.2 命题 4：证据合并必须用加法，不能用 MIN/MAX

v1.0 写"三值逻辑指令可直接用于多源证据的合并：MIN → 保守合并，MAX → 激进合并"。这在**逻辑判决**层面成立，在**证据**层面不成立。

**命题 4.** 设两个独立源对同一 trit 给出真实 LLR $\ell_1,\ell_2$。则 $\ell_1+\ell_2$ 是该 trit 的充分统计量合并；$\min(\ell_1,\ell_2)$ 与 $\max(\ell_1,\ell_2)$ 均非充分，且严格损失信息。

*证明.* 独立观测的联合似然比等于各自似然比之积，取对数即相加，故和为充分统计量（因子图上的和积算法 [18]）。反例：$\ell_1=\ell_2=1$，和给出 $P_{\text{err}}=\sigma(-2)=0.119$，而 MIN/MAX 保留 $1$，给出 $0.269$——两者都丢掉了另一个源提供的证据。∎

**修正表述**：MIN/MAX 是**判决合并**（Kleene 强三值逻辑的合取/析取在 $F<U<T$ 序下确为 $\min/\max$ [5,6,7]），适用于"多条件同时成立"的布尔查询；证据合并必须走 LLR 加法。二者不可混用。

### 7.3 为什么 CRYSTALLIZE 必须是指令

一条设计论证（非定理）：若结晶是库函数，编译器无法知道某个值已进入确定性区，也就无法为它选择稀疏存储路径、无法保证 I1 不变量、无法做跨过程的数据流优化。**把"状态迁移"暴露给编译器，是这一架构能获得非对称存储收益的前提。** 这是 F1 与 F3 的耦合点，也是 TEA 与"用概率库实现同样语义"的真正区别。

---

## 8 存储层次与信息论下界

### 8.1 三种口径

$n=512$，索引格式为 $5$ 字节/条（4 B 索引 + 1 B 值）加 $n/8$ 掩码。

**表 8　四种存储口径与信息论下界**（$n=512$）

| 确定性数 $k$ | 密度 $d$ | 索引格式 | 2-bit 打包 | $\log_2 3$ 打包 | 宽格式 2 B/trit | 枚举下界 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.20% | **70 B** | 128 B | 101 B | 1024 B | 1.2 B |
| 10 | 1.95% | **115 B** | 128 B | 101 B | 1024 B | 9.8 B |
| 22 | 4.30% | 175 B | **128 B** | **101 B** | 1024 B | 18.7 B |
| 40 | 7.81% | 265 B | **128 B** | **101 B** | 1024 B | 29.8 B |

**交叉点.** 索引格式优于 2-bit 打包的条件是 $5dn+n/8<n/4$，即

$$
5d+\tfrac18<\tfrac14\ \Longrightarrow\ d<d^\ast=\frac{1/4-1/8}{5}=2.5\%
$$

相对 $\log_2 3$ 打包（$0.198\,$B/trit）的交叉点为 $d^\ast=(0.198-0.125)/5=1.46\%$。

### 8.2 v1.0 的 $93.2\%$ 是什么

$93.2\%$ 是 $70\,\mathrm{B}$ 相对 $1024\,\mathrm{B}$（**2 B/trit 宽格式**）的节省。但宽格式是三进制 tryte 的寄存器表示，**不是**"稠密比特"的合理基线。同口径比较：

- 相对 2-bit 打包：省 $45.3\%$（仅在 $d=0.2\%$ 时）；
- 在 $\rho=7.8\%$ 的真实工作点：索引格式比 2-bit 打包**多占 $107\%$**。

**结论.** "稀疏确定性存储节省 93.2% 空间"这一表述必须限定为"相对宽格式"，且只在 $d<2.5\%$ 时成立。v1.0 §10.1 已自行承认"比 2-bit 稠密格式更占空间"，但正文表格未同步——这是口径未统一的遗留问题。

### 8.3 枚举下界与改进方向

给定 $k$ 与 $n$，确定性集合的最小描述长度是

$$
L_{\min}=\log_2\binom{n}{k}+k\ \text{bits}
$$

在 $n=512,k=40$ 时为 $29.8$ B，比索引格式（$265$ B）小 $8.9\times$。差距来自索引格式的两个浪费：固定 $32$ 位索引、以及忽略"位置集合"本身的组合结构。

工程上可行的三步改进（按收益/成本排序）：

1. **差值编码 + varint**：有序索引的间隔服从几何分布，平均间隔 $n/k=12.8$，用 $4$–$8$ 位即可编码，索引体积降 $4$–$8\times$；
2. **分层位图**（roaring bitmap 风格）：对 $d<2\%$ 优于差值编码；
3. **算术编码**：逼近枚举下界，但随机访问代价高，只适合归档。

---

## 9 二次验证：六项审计

本节是全文的诚实核心。所有数值来自 `verify/verify_tea.py`，可一条命令复现。

### 9.1 审计表

**表 9　六项审计：断言、检验、结果**

| # | v1.0 断言 | 检验方法 | 实测结果 | 判定 |
|---|-----------|---------|---------|------|
| A1 | "$\theta$ 是架构的核心旋钮"，$\theta$ 扫描改变召回率 | 固定种子与 SNR，仅改 $\theta\in\{0.1,0.5,0.9,0.99\}$ | 四种 $\theta$ 输出**完全相同**（$k=22$、$\Pi=1.000$、$R=0.550$） | **推翻**：$\theta$ 在实现中失效 |
| A2 | 零误报是结构性属性 | 固定阈值，拉长视界 $T$ | $T=200$: $\Pi=0.921$；$T=400$: $0.545$；$T=800$: $0.304$ | **推翻**：见定理 1 |
| A3 | 系统归一化熵单调下降 | 检查主实验熵曲线逐轮差 | $0.8668\to0.2537$ 但**非单调** | **推翻**（弱）：端点值对，单调性错 |
| A4 | "计算即熵减"可由 $\bar H$ 验证 | $s^\ast\equiv0$，只注入噪声 | $\bar H$ 仍从 $0.874$ 降到 $0.320$ | **推翻**：度量的不是信息 |
| A5 | 稀疏存储省 $93.2\%$ | 重算三种基线 | 相对 2 B/trit 省 $93.2\%$；相对 2-bit 打包在 $d=7.8\%$ 时**多占 $107\%$** | **限定**：口径须声明 |
| A6 | 结晶后"不再参与常规演化" | 读 `tea_core.crystallize()` | 每轮对全部 trit 重算 `state=sign(L)`，**无锁存** | **推翻**：实现与规范不一致 |

### 9.2 A1 的根因

`ConfTrit.is_decided()` 的实现是

```python
return self.state != 0 and self.conf >= 1.0
```

判据是 `conf >= 1.0`，而 $\sigma(|L|)<1$ 恒成立；浮点下 $\sigma(x)=1.0$ 当且仅当 $x>36.7$。故：

- $\theta$ 从未被读取，有效阈值被硬编码为 $|L|>36.73$；
- 折合 $\theta_{\text{eff}}=1-1.1\times10^{-16}$，等价于**拒绝代价 $\lambda_r=1.1\times10^{-16}$**——即"弃权比错判贵 $10^{16}$ 倍"；
- 这解释了为什么精确率恰好 $1.000$ 而召回只有 $0.025$–$0.475$：系统被设置成"几乎不许说话"。

**反证**：若按规范（`conf >= theta`）实现，同数据同阈值 $\theta=0.9$ 会结晶 $383/512$ 个 trit，精确率 $0.104$、误报率 $0.670$。v1.0 论文表 3 中"$\theta$ 从 $0.5$ 扫到 $0.99$ 精确率恒为 $1.000$"的模式，只在 $\theta$ 失效时才能出现。

### 9.3 修正后的主结果

同一数据生成、同一预算（$T=40$，$n=512$，20 种子）：

**表 10　修正后的主结果**（$T=40$，$n=512$，20 种子均值）

| 判据 | SNR | $Y$ | $\Pi$ | $R$ | $F_1$ | 误报率 |
|------|----:|---:|---:|---:|---:|---:|
| 硬阈值（二值范式） | 0.9 | 1.000 | 0.064 | — | — | 0.922 |
| v1.0 实现（$a=36.7$ 固定） | 0.5 | 0.001 | 0.250 | 0.008 | 0.015 | 0.000 |
| v1.0 实现 | 0.9 | 0.035 | 1.000 | 0.442 | 0.610 | 0.000 |
| $\sqrt t$ 判据（$z=4.49$） | 0.5 | 0.009 | 0.950 | 0.117 | 0.206 | 0.000 |
| $\sqrt t$ 判据 | 0.9 | 0.069 | 1.000 | 0.889 | **0.940** | 0.000 |
| $\sqrt t$ 判据 | 1.2 | 0.078 | 1.000 | 1.000 | **1.000** | 0.000 |

三点读法：

- **零误报得以保留**，但理由完全不同——不是"阈值高到噪声越不过"，而是"标准化后噪声的上确界分布不随时间漂移"；
- **召回显著提高**（$0.442\to0.889$，同预算），因为修正后不再把阈值误设在 $5.8\sigma$；
- **低信噪区不再"交白卷"**：$\mathrm{SNR}=0.5$ 时 $F_1=0.206$，而不是 $0.015$。v1.0 把"拒绝产出"美化为"诚实"，但定理 3 表明那只是阈值定错：$T_{50\%}(0.5)=80.6$ 轮，而实验只跑了 $40$ 轮——**在证据本来就不够时产出为 0 是必然，不是美德**。

### 9.4 哪些结论存活

**表 11　v1.0 各条结论的存亡**

| 结论 | 状态 |
|------|------|
| $0$ 作为一等状态在语义上必要 | **存活**（设计命题，未被检验动摇） |
| 双轨 LLR 省一半计算 | **存活**（有符号累加器，代数事实） |
| 结晶/溶解状态机可实现且有副作用 | **存活**（§7.3） |
| 稀疏确定性存储有场景优势 | **存活但收窄**：$d<2.5\%$ |
| "零误报是结构性属性" | **推翻** |
| "$\theta$ 是核心旋钮" | **推翻**（实现层面），重建为 §4.5 的双语义 |
| "计算即熵减"（以 $\bar H$ 为证） | **推翻**：度量无效 |
| "DISSOLVE 赋予可修正性" | **部分存活**：概念成立，v1.0 的实现形式低效（§6.3） |

---

## 10 适用边界

### 10.1 不适用

**表 12　明确不适用的场景**

| 场景 | 原因 |
|------|------|
| 通用算术、图形渲染 | 三进制需模拟，无原生加速 |
| 硬实时 | 结晶时刻依赖证据累积，最坏延迟无界（定理 3 只给分位上界） |
| 输入本身无噪声 | $\rho\to1$ 时提炼无对象，纯开销 |
| 需要精确概率的场景 | 三态 + 阈值给不出校准概率（除非另建校准层 [15]） |
| 需要最优决策序 | TEA 只做"敢不敢答"，不做"该选哪个"；无期望效用公理 |

### 10.2 定理的边界条件

全部定理依赖三条假设，任何一条破裂都会使结论失效：

1. **噪声独立同分布**：相关噪声下 $Z_t$ 的方差不再是 $1$，$\sqrt t$ 标准化失效，需用 HAC 估计或块重抽样重新标准化；
2. **平稳性**：非平稳下"真值"会在观察期内改变，此时结晶的定义本身需要重写（这正是 DISSOLVE 存在的原因，也是 §6 只做了单点突变的原因）；
3. **真实 LLR 可算**：现实中 $e_t$ 的尺度往往未知，"$\mathrm{SNR}$"是估计量，阈值定标会引入二次误差。

### 10.3 一条容易被忽略的边界

TEA 的收益全部来自"$\rho\ll1$"。若 $\rho\to1$（大多数 trit 都该结晶），ABSTAIN 无意义、稀疏存储无优势、结晶门控纯属延迟。**因此 TEA 不是通用范式，而是稀疏确定性场景的专用架构。** 任何把它包装成通用计算模型的表述都应被拒绝。

---

## 11 可证伪的实验议程

按"最可能证伪本文"排序。每条都写明失败判据。

**表 13　实验议程（按"最可能证伪本文"排序）**

| 编号 | 实验 | 预测 | 失败判据 |
|------|------|------|---------|
| **E1** | 相关噪声下的 $\sqrt t$ 判据 | 误报率显著高于 $\alpha/n$（方差被低估） | 若误报率仍 $\le\alpha/n$，说明相关性不构成威胁，§10.2 的警告过强 |
| **E2** | 非平稳（多突变）下的 DISSOLVE | CUSUM 的撤销延迟 $\propto\log(1/\alpha_{\text{FA}})$，且重新播种使 $T_{\text{reassert}}$ 降 $\ge30\%$ | 若重新播种不改善，§6.3 的建议无效 |
| **E3** | $\rho$ 从 $0.078$ 扫到 $0.5$ | 存储优势在 $\rho>0.03$ 消失；结晶门控延迟成为主要成本 | 若仍有优势，$d^\ast=2.5\%$ 的推导有误（需检查索引格式） |
| **E4** | 与 Chow + SPRT 的直接对比 | 在相同 FWER 下 $F_1$ 差异 $<5\%$ | 若无差异，则 TEA 在算法层**没有**独立价值，只剩系统工程价值（这是本文愿意接受的结论） |
| **E5** | 真实数据（非构造）：传感器流 / 行情 | 精确率从 $1.000$ 降到 $0.7$–$0.95$ 区间 | 若仍为 $1.000$，说明数据构造仍带有人工稀疏性，未触及真实分布 |

E4 是本文的自我否证条款：**如果 TEA 在统计性能上不能超过"Chow 规则 + 并行 SPRT"，那么它的全部价值必须由 F1–F3（状态原语、非对称存储、指令语义）承担。** 把这句话写在论文里，是因为不写就会有人替我们写。

---

## 12 结论

TEA 的地基原来有两处裂缝，都在"从语义滑向统计"的那一步。

**第一处是量纲。** 置信度 $c=\sigma(|L_t|)$ 用了未标准化的累积量，于是"置信"随时间单调膨胀，噪声也被推成高置信。修正为 $|Z_t|=|L_t|/\sqrt t$ 之后，结晶判据获得了一个干净的统计身份：**并行 SPRT 的标准化阈值**，其错误率与观测视界无关（定理 2），其检出时间有闭式（定理 3）。

**第二处是口径。** v1.0 用"$\theta$ 扫描下精确率恒为 1.000"证明零误报是结构性的，但该现象的真实原因是 `conf >= 1.0` 这个浮点饱和——$\theta$ 根本没被读到。同一份数据按规范实现，$\theta=0.9$ 会结晶 $75\%$ 的 trit、精确率 $0.104$。这不是细节，它决定了 v1.0 最重要的那个卖点是否成立：**答案是当时不成立，现在以另一种方式成立了**——零误报来自标准化统计量的视界无关性，而不是来自把阈值调高。

修正之后，架构的主张反而更窄、更硬：

- 它不发明统计量。结晶是 Chow 的拒识规则做成了并行 SPRT，双轨 LLR 是对数域贝叶斯更新。
- 它的收益绑定在 $\rho\ll1$ 与 $d<2.5\%$ 上，越界即失效。
- 它真正新增的是三件工程事实：$0$ 作为状态原语、确定性/不确定性的非对称存储、以及把"改口"变成一条必须留下日志的指令。

一部地基的强度不取决于它承诺了多少，而取决于它把多少承诺换成了可以被算错的东西。本文把"零误报"从一个形容词换成了一个阈值 $z^\ast=4.49$、一条公式 $T^\ast=(z/\mathrm{SNR})^2$、和一张会随 $T$ 崩掉的表。这三样东西都可能错，因此这篇论文是可被推翻的——这是它唯一值得存在的理由。

---

## 附录 A 证明汇编

**A.1 引理 1.** 见 §4.1。

**A.2 定理 1.** 见 §4.2。补充：上界 $4\bar\Phi(a/(\sigma\sqrt T))$ 对离散时间高斯游走是保守的（反射原理给单侧精确值 $2\bar\Phi$，双侧取并集）。实测 $T=800$ 时为 $0.196$ vs 上界 $0.388$，符合保守性。

**A.3 定理 2.** 见 §4.3。要点是布朗自相似性使 $\sup_{t\le T}|W_t|/\sqrt t$ 的分布与 $T$ 无关；这是"标准化"而非"归一化"的关键——除以 $\sqrt t$ 保留了随机波动的尺度，除以 $t$ 则会把信号也压掉。

**A.4 定理 3.** 见 §4.4。注意 $T_{50\%}$ 与 $T_{99\%}$ 的差别只在一项 $+2.33$，但在低 SNR 区放大明显：$\mathrm{SNR}=0.5$ 时 $T_{50\%}=80.6$、$T_{99\%}=186$，相差 $2.3\times$。这解释了 v1.0 在 $\mathrm{SNR}\le0.5$ 时"产出为 0"——实验只跑了 $40$ 轮。

**A.5 命题 4.** 见 §7.2。

**A.6 存储交叉点.** $5dn+n/8<n/4\Rightarrow d<2.5\%$；对 $\log_2 3$ 打包（$0.198$ B/trit）为 $d<1.46\%$。

---

## 附录 B 符号表

**表 14　符号表**

| 符号 | 含义 | 本文取值 |
|------|------|---------|
| $n$ | trit 数 | 512 |
| $\rho$ | 真实确定性密度 | 0.078 |
| $\mathrm{SNR}$ | 单条证据信噪比 | 0.2–2.0 |
| $T$ | 观测视界 | 10–800 |
| $L_t$ | 未标准化累积证据 | — |
| $Z_t$ | 标准化统计量 $L_t/\sqrt t$ | — |
| $z$ | 结晶阈值（作用于 $Z$） | 4.49 |
| $z^\ast$ | 数值定标后的阈值（$\alpha=0.05$） | 4.4907 |
| $\theta$ | v1.0 的置信度阈值（已废弃，见 §4.5） | — |
| $\alpha$ | 族错误率 | 0.05 |
| $G_t$ | 反向证据 CUSUM | — |
| $h$ | 撤销阈值 | 12 |
| $Y,\Pi,R,F$ | 产出率、精确率、召回率、误报率 | — |

---

## 附录 C 复现说明

```bash
# 依赖：numpy
python verify/verify_tea.py     # 产出 verify/verify_results.json
```

脚本包含八组实验（V1 复现 / V2 $\theta$ 有效性 / V3 视界泄漏 / V3b 视界稳定性 /
V4 三种判据对照 / V5 族错误率定标 / V6 存储口径 / V7 溶解策略），
全部使用固定种子，单机约 3 分钟。

关键定标值（可独立核对）：

```
z_analytic  = 4.0612      # 4*Phi(-z)=alpha/n 的反解（低估尾部约 6 倍）
z_empirical = 4.4907      # 2e6 次模拟的 1-alpha/n 分位数
SNR_c(T=40) = 0.710
T_50%(SNR=0.9) = 24.9
```

---

## 参考文献

> 全部条目已逐条核对卷期页码与 DOI；与 v1.0 不一致处以本表为准（见文末勘误）。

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

## 勘误：v1.0 参考文献的二次核对结果

**表 15　参考文献二次核对结果**

| v1.0 条目 | 原文 | 核对结果 | 处理 |
|-----------|------|---------|------|
| [6] David/Ginosar/Yoeli | 41(1): **2–12** | IEEE Xplore 与 DOI 10.1109/12.123377 均为 **2–11** | 已更正（本文 [23]） |
| [5] Kleene 1952 "§64 三值逻辑" | 指向 *Introduction to Metamathematics* §64 | 三值逻辑的原始出处是 1938 年 *JSL* 3(4) 一文；1952 年书为系统整理，具体节号不宜作为定位依据 | 改为并引 [5][6]，删除节号 |
| [9] Brusentsov "Ternary Computers. 1999" | 年份与出处含糊 | 实际为 SoRuCom 2006 会议论文，2011 年 Springer 出版，pp. 74–80 | 已补全 [3] |
| [7] Gaines 1969 | 卷 2, 37–172 | 核对一致 | 保留 [24] |
| [8] Bayes 1763 | 53: 370–418 | 核对一致 | 保留 |

*核对方式*：IEEE Xplore / DOI 解析 / HAL 开放档案，逐条比对卷、期、页与 DOI。凡无法从两个独立来源确认的条目，不进入本文参考文献。

---

*v2.0 · 2026-12-07。本文的每一条否定性结论都附了可复现脚本；读者若在自己的数据上跑出相反结果，那正是本文希望发生的事。*
