# Norm Emergence as a Three-Phase Transition

## From Noise to Lock-In: Three-Phase Dynamics of Norm Emergence

---

## Preamble: Model Architecture at a Glance (1–2 slides)

### Setting

$N$ agents, anonymous random pairing, pure coordination game over $\{-1, +1\}$. Two Nash equilibria; no inherently "correct" option.

### Per-Round Information Flow

```
Memory sampling D_t --> DDM decision --> action a_t --> observed by opponent --> enters opponent's memory
     ^                                                                              |
     |          Slow bias delta_t <-- write rate alpha_t <-- volatility u_t          |
     |               |                                        ^                     |
     |               v                                   confidence c_t             |
     |          drift v_t = beta_D * D_t + beta_delta * delta_t                     |
     +------------------------------------------------------------------------------+
```

### Four Core Equations

| # | Equation | Role |
|---|----------|------|
| 1 | $D_t = (n_+ - n_-)/K$ | Sample $K = 7$ traces from memory to produce the current evidence signal |
| 2 | $v_t = \beta_D \cdot D_t + \beta_\delta \cdot \delta_t$ | Fast channel (memory) + slow channel (bias) compose the total drift |
| 3 | $X \leftarrow X + v_t\,\Delta\tau + \sigma\sqrt{\Delta\tau}\,\varepsilon$ | DDM evidence accumulation; commit upon hitting $\pm b$ |
| 4 | $\delta_{t+1} = (1 - \alpha_t)\,\delta_t + \alpha_t\,D_t$ | Adaptive EWMA update of the slow bias |

The write rate $\alpha_t$ is controlled by the **metacognitive channel**:

$$c_t = \max(0,\; 2\,\text{sigmoid}(\alpha_c\,a_t\,X_{\text{final}}) - 1) \;\longrightarrow\; e_t = c_t \cdot |D_t - \delta_t| \;\longrightarrow\; u_t = (1 - \eta_u)\,u_{t-1} + \eta_u\,e_t \;\longrightarrow\; \alpha_t = \alpha_1 \cdot u_t$$

---

## Central Thesis: A Three-Phase Transition

> **Norm emergence is not a uniform process. It is a three-phase transition with qualitative shifts. The dominant variable differs in each phase, and so does the mechanism that triggers the transition to the next.**

---

## Phase 1: Pure Noise — Symmetry Not Yet Broken ($p \approx 0.5$)

### What Happens in This Phase?

Both actions are equally prevalent. Each agent's memory sample $D_t$ fluctuates wildly around zero with no sustained direction.

### Key Variable States

| Variable | Formula / Source | Value | Interpretation |
|----------|-----------------|-------|----------------|
| $\mathbb{E}[D_t]$ | $2p - 1$ | $0$ | Memory evidence has no direction |
| $\text{SD}(D_t)$ | $\sqrt{4p(1-p)/K}$ | $0.378$ | But per-round fluctuations are large |
| $v_t$ | $\beta_D D_t + \beta_\delta \delta_t$ | $\approx 0 \pm 0.4$ | Drift is noise-dominated, direction random |
| $P(+1)$ | — | $0.50$ | Actions are equiprobable |
| $c_t$ | $\max(0, 2\,\text{sigmoid}(\alpha_c a_t X_f) - 1)$ | $\approx 0.54$ | Moderate — noise-driven decisions yield middling confidence |
| $e_t$ | $c_t \cdot \lvert D_t - \delta_t \rvert$ | $\approx 0.17$ | Moderate — deviation signal exists but has no direction |
| $u_t$ | EWMA of $e_t$ | $\approx 0.17$ | Moderate perceived volatility |
| $\alpha_t$ | $\alpha_1 \cdot u_t$ | $\approx 0.08$ | Write channel is **open** |
| **$\delta_t$** | EWMA of $D_t$ | **$\approx 0 \pm 0.08$** | **Very small — noise is being written in, but cancels out** |

### Core Feature

**The write channel is active ($\alpha_t \approx 0.08 \neq 0$), but what it writes has no direction — $\delta_t$ trembles around zero and cannot accumulate.**

In plain terms: the agent's "learning system" is always on, always writing, but the environment delivers white noise, and the EWMA averages the positive and negative signals away.

### The Bottleneck of This Phase

$$\boxed{\text{Bottleneck} = \mathbb{E}[D_t] = 0 \implies \delta_t \text{ cannot accumulate directionally}}$$

### What Breaks This Phase?

**Stochastic ignition of multi-agent positive feedback.** In some round, a majority of agents happen to choose $+1$ (purely due to DDM noise $\sigma$). Next round, agents who observed more $+1$ actions have a slightly positive $D_t$. They become slightly more likely to choose $+1$. This tilt propagates to more agents...

Note: a single agent cannot accomplish this — one agent's action must become another agent's input. The ultimate source of symmetry breaking is $\sigma\sqrt{\Delta\tau}\,\varepsilon$ — the diffusion noise inside the DDM.

---

## Phase 2: Signal Emerges — The Slow Channel Gradually Joins ($p \approx 0.55\text{–}0.80$)

### What Happens in This Phase?

The population begins to tilt toward one side. The expectation of $D_t$ is no longer zero, and $\delta_t$ begins to drift directionally. But the signal is still fighting against noise.

### Key Variable States (at $p = 0.65$ and $p = 0.80$)

| Variable | $p = 0.65$ | $p = 0.80$ | Trend |
|----------|-----------|-----------|-------|
| $\mathbb{E}[D_t]$ | $0.30$ | $0.60$ | Signal strengthens |
| $\text{SD}(D_t)$ | $0.36$ | $0.30$ | Noise decreases ($p$ moves away from 0.5) |
| $\text{SNR}_\delta = \frac{\mathbb{E}[D_t]}{\text{SD}(D_t)}$ | $0.83$ | $\mathbf{2.0}$ | **Signal goes from disadvantage to dominance** |
| $\delta_t$ (EWMA fixed point) | $0.30$ | $0.60$ | Slow bias catches up to the signal |
| Fast channel $\beta_D D_t$ | $0.30$ | $0.60$ | — |
| Slow channel $\beta_\delta \delta_t$ | $0.45$ | $0.90$ | — |
| **Slow channel share** | **60%** | **60%** | **Slow channel is always the dominant contributor** |
| $v_t$ | $0.75$ | $1.50$ | — |
| $P(\text{correct})$ | $0.82$ | $\mathbf{0.95}$ | **From "probably right" to "almost certainly right"** |

### Fast Channel vs. Slow Channel: Who Drives?

This is a key insight. At the EWMA fixed point, the contribution ratio of the two channels is a constant:

$$\frac{\beta_\delta \cdot \delta_t}{\beta_D \cdot D_t} = \frac{\beta_\delta \cdot (2p - 1)}{\beta_D \cdot (2p - 1)} = \frac{\beta_\delta}{\beta_D} = \frac{1.5}{1.0} = 1.5$$

**The slow channel's contribution is always 1.5$\times$ that of the fast channel** (once $\delta_t$ has caught up). This means:

- $\delta_t$ does not merely "follow" $D_t$ — it is an **amplifier** that injects the directional signal from memory evidence into drift at 1.5$\times$ gain
- Without the slow channel ($\beta_\delta = 0$), total drift at 80% consensus would be only $0.60$, far below the SNR threshold of $1.47$
- **The slow channel is a necessary condition for the positive feedback loop to close**

### The Metacognitive Channel's Role in This Phase

$\delta_t$ is still catching up to $\mathbb{E}[D_t]$, so $|D_t - \delta_t|$ remains nonzero:

| $p$ | $\delta_t$ (catching up) | $\mathbb{E}[\lvert D_t - \delta_t \rvert]$ | $c_t$ | $e_t$ | $\alpha_t$ |
|-----|--------------------------|--------------------------------|--------|--------|------------|
| 0.55 | $\approx 0.05$ | $\approx 0.25$ | $0.60$ | $0.15$ | $0.06$ |
| 0.65 | $\approx 0.15$ | $\approx 0.22$ | $0.68$ | $0.15$ | $0.06$ |
| 0.80 | $\approx 0.40$ | $\approx 0.20$ | $0.80$ | $0.16$ | $0.06$ |

Notice: $e_t$ and $\alpha_t$ barely change across Phase 2! The reason is:
- Confidence $c_t$ is rising (larger drift means more confident decisions)
- But deviation $|D_t - \delta_t|$ is falling ($\delta_t$ is catching up to $D_t$)
- The two effects partially cancel

**The metacognitive channel maintains "moderate openness" throughout Phase 2 — neither locking bias down nor opening it wide, allowing $\delta_t$ to track the environment at a steady rate.**

### Signal-to-Noise Ratio in the $\delta_t$ Update — The Critical Transition

Whether $\delta_t$ can accumulate depends on whether the signal in the EWMA input can outrun the noise:

$$\text{SNR}_\delta = \frac{\mathbb{E}[D_t] - \delta_t}{\text{SD}(D_t)} = \frac{2p - 1 - \delta_t}{\sqrt{4p(1-p)/K}}$$

When $\delta_t$ has not yet caught up ($\delta_t \approx 0$):

| $p$ | Signal | Noise | $\text{SNR}_\delta$ | Meaning |
|-----|--------|-------|---------------------|---------|
| 0.55 | 0.10 | 0.38 | 0.27 | Signal drowned out |
| 0.60 | 0.20 | 0.37 | 0.54 | Signal faintly visible |
| **0.65** | **0.30** | **0.36** | **0.83** | **Signal becomes discernible** |
| **0.70** | **0.40** | **0.35** | **1.16** | **Signal overtakes noise** |
| 0.80 | 0.60 | 0.30 | 2.00 | Signal dominates |

**Around $p \approx 0.65\text{–}0.70$, $\text{SNR}_\delta > 1$, and $\delta_t$ begins to accumulate reliably in one direction.**

### Two Noise Sources Move in Opposite Directions

A subtle but important point: as $p$ moves away from $0.5$, the binomial sampling noise $\text{SD}(D_t) = \sqrt{4p(1-p)/K}$ **itself decreases**:

$$p = 0.5 \implies \text{SD} = 0.378 \qquad p = 0.8 \implies \text{SD} = 0.302 \qquad p = 1.0 \implies \text{SD} = 0$$

This means the SNR improvement is **doubly accelerating** — the numerator (signal) is growing while the denominator (noise) is shrinking.

### What Pushes This Phase into Phase 3?

**DDM accuracy reaches a critical threshold.** When $P(\text{correct}) \geq 0.95$ ($p \approx 0.80$), 95+ out of every 100 agents choose the majority action. The remaining minority agents observe $D_t$ almost entirely composed of majority actions $\to$ their $\delta_t$ begins to flip as well.

---

## Phase 3: Self-Locking — Positive Feedback Becomes Irreversible ($p \gtrsim 0.80$)

### What Happens in This Phase?

Once the SNR condition is met, the positive feedback loop becomes self-reinforcing. Nearly all agents choose the majority action, $D_t \to \pm 1$, $\delta_t \to \pm 1$. Simultaneously, the metacognitive channel **spontaneously shuts down**, freezing the bias.

### Key Variable States

| Variable | $p = 0.80$ | $p = 0.95$ | $p \to 1.0$ | Trend |
|----------|-----------|-----------|-------------|-------|
| $\mathbb{E}[D_t]$ | $0.60$ | $0.90$ | $1.0$ | $\to$ saturation |
| $\text{SD}(D_t)$ | $0.30$ | $0.17$ | **$0$** | $\to$ **noise vanishes** |
| $\delta_t$ | $0.60$ | $0.90$ | $\to 1.0$ | $\to$ saturation |
| $v_t$ | $1.50$ | $2.25$ | $2.50$ | $\to$ very large drift |
| $P(\text{correct})$ | $0.95$ | $0.989$ | $\to 1.0$ | $\to$ near certainty |
| $c_t$ | $0.80$ | $0.88$ | $\to 0.90$ | $\to$ high confidence |
| $\lvert D_t - \delta_t \rvert$ | $0.20$ | $0.05$ | **$\to 0$** | $\to$ **deviation vanishes** |
| $e_t = c_t \cdot \lvert D_t - \delta_t \rvert$ | $0.16$ | $0.04$ | **$\to 0$** | $\to$ **change signal vanishes** |
| $u_t$ | $0.12$ | $0.03$ | **$\to 0$** | $\to$ **volatility drops to zero** |
| $\alpha_t$ | $0.06$ | $0.015$ | **$\to 0$** | $\to$ **write channel closes** |

### The Mechanism of Self-Locking: Structural Confirmation Bias

Once $\delta_t$ catches up to $D_t$, the metacognitive channel undergoes a qualitative shift:

1. $D_t \approx \delta_t$ $\to$ deviation signal $|D_t - \delta_t| \to 0$
2. At the same time, $c_t$ is high (large drift means confident decisions)
3. But $e_t = c_t \times 0 \approx 0$ $\to$ no matter how high confidence is, the change signal is zero
4. $u_t \to 0$ $\to$ $\alpha_t \to 0$ $\to$ **write channel spontaneously closes**
5. $\delta_t$ is frozen $\to$ drift is locked $\to$ actions are locked $\to$ observations are locked $\to$ ...

**This is structural confirmation bias (Rollwage et al., 2020):** once bias is established, evidence accumulates in a self-consistent direction $\to$ high confidence + low deviation = zero change signal $\to$ bias is protected from revision.

It is not an external force that locks down the norm — the **cognitive architecture itself produces the locking effect**.

### Why Must $e_t$ Have the Structure $c_t \cdot |D_t - \delta_t|$?

This product structure is the key to producing self-locking. Compare two alternative designs:

| Design | Phase 3 behavior | Problem |
|--------|-----------------|---------|
| $e_t = \lvert D_t - \delta_t \rvert$ (no confidence weighting) | $e_t \to 0$, still self-locks | In Phase 2, low-confidence noisy deviations also trigger the change signal $\to$ instability |
| $e_t = c_t \cdot D_t$ (no deviation comparison) | $e_t \to 0.9$, does not self-lock | **Write channel stays open forever** $\to$ bias is constantly modified $\to$ cannot lock |
| **$e_t = c_t \cdot \lvert D_t - \delta_t \rvert$** | **$e_t \to 0$, self-locks** | **Filters noisy deviations in Phase 2; spontaneously closes in Phase 3** $\checkmark$ |

This design simultaneously solves two requirements:
- **Phase 2 needs robustness**: low-confidence deviations are filtered ($c_t$ small $\to$ $e_t$ small); only reliable deviations are written
- **Phase 3 needs locking**: high confidence but zero deviation $\to$ $e_t = 0$ $\to$ channel closes

### What Does It Take to Break the Norm at This Point?

A one-time shock is not enough. Suppose a locked-in agent ($\delta_t = 0.9$) encounters one round of reversed evidence ($D_t = -5/7$):

$$e_t = c_t \cdot |D_t - \delta_t| = 0.8 \times |{-}0.714 - 0.9| = 0.8 \times 1.614 = 1.29$$

$e_t$ is very large! But $u_t$ is an EWMA ($\eta_u = 0.2$); a one-round shock is smoothed:

$$u_t = 0.8 \times 0.03 + 0.2 \times 1.29 = 0.282 \implies \alpha_t = 0.14$$

$$\Delta\delta = 0.14 \times (-0.714 - 0.9) = -0.23$$

$\delta_t$ drops from $0.9$ to $0.67$. If the next round returns to normal ($D_t \approx 0.9$):

- $e_t$ falls $\to$ $u_t$ decays rapidly $\to$ $\alpha_t$ closes $\to$ $\delta_t$ stalls near $\approx 0.67$
- The slow channel still contributes $1.5 \times 0.67 = 1.0$; combined with the fast channel, sufficient to sustain the norm
- $\delta_t$ gradually recovers

**A single shock is absorbed.** Only **sustained** reversed evidence (e.g., injection of committed agents) can keep $u_t$ elevated $\to$ $\alpha_t$ persistently open $\to$ $\delta_t$ rewritten $\to$ old norm dissolves.

---

## Global Picture: Variable Comparison Across Three Phases

### Core Variables as a Function of Consensus Level $p$

| Variable | Phase 1 ($p = 0.5$) | Phase 2 ($p = 0.7$) | Phase 3 ($p = 0.95$) | Role |
|----------|---------------------|---------------------|----------------------|------|
| $\mathbb{E}[D_t]$ | $0$ | $0.40$ | $0.90$ | Input signal |
| $\text{SD}(D_t)$ | $0.378$ | $0.346$ | $0.166$ | Input noise |
| $\text{SNR}_\delta$ | $0$ | $1.16$ | $5.4$ | Signal / noise |
| $\delta_t$ | $0 \pm 0.08$ | $\to 0.40$ | $\to 0.90$ | Slow bias |
| $v_t$ | $0 \pm 0.4$ | $1.0$ | $2.25$ | Total drift |
| $P(\text{correct})$ | $0.50$ | $0.88$ | $0.989$ | Decision accuracy |
| $c_t$ | $0.54$ | $0.72$ | $0.88$ | Confidence |
| $\lvert D_t - \delta_t \rvert$ | $0.31$ | $0.20$ | $0.05$ | Deviation |
| $e_t$ | $0.17$ | $0.14$ | $0.04$ | Change signal |
| $\alpha_t$ | $0.08$ | $0.06$ | $0.015$ | Write rate |

### Handoff of the Dominant Force

```
Phase 1                     Phase 2                       Phase 3
p ~ 0.5                     p ~ 0.55-0.80                 p > 0.80
----------------------------------------------------------------------

Dominant force:             Dominant force:                Dominant force:
sigma (DDM diffusion noise) D_t (memory signal)            delta_t (slow bias)
                            + delta_t gradually joins
                              as amplifier

delta_t ~ 0 (trembling)    delta_t grows directionally    delta_t -> +/-1 (locked)
alpha_t ~ 0.08 (open)      alpha_t ~ 0.06 (steady)       alpha_t -> 0 (closed)

SNR_delta < 1               SNR_delta crosses 1            SNR_delta >> 1
(noise drowns signal)       (signal surfaces)              (signal overwhelms noise)

P(correct) ~ 0.5            P(correct): 0.7 -> 0.95       P(correct) -> 1.0
(random)                    (increasingly reliable)        (near certain)

Trigger for next phase:     Trigger for next phase:        Terminal state:
Multi-agent noise coupling  SNR condition met              Structural confirmation bias
produces symmetry breaking  (P > 0.95 @ p = 0.8)          spontaneous lock-in
```

### Three Qualitative Transition Points

1. **$p \approx 0.65$: $\text{SNR}_\delta > 1$** — Directional accumulation of $\delta_t$ first outpaces sampling noise
2. **$p \approx 0.80$: $P(\text{correct}) > 0.95$** — DDM decision reliability reaches the self-locking threshold for positive feedback
3. **$p \to 1.0$: $\alpha_t \to 0$** — The metacognitive channel spontaneously closes; bias is frozen

### Two Acceleration Mechanisms Stack

The accumulation of $\delta_t$ is not uniform — it is **doubly accelerating**:

$$\underbrace{\text{Signal} \uparrow}_{\mathbb{E}[D_t] = 2p - 1 \text{ grows}} \quad \times \quad \underbrace{\text{Noise} \downarrow}_{\text{SD}(D_t) = \sqrt{4p(1-p)/K} \text{ shrinks}}$$

Combined with the slow channel's **1.5$\times$ amplification**:

$$v_t = D_t + 1.5\,\delta_t \quad\implies\quad \text{Slow channel's share of drift} = \frac{1.5}{2.5} = 60\%$$

Together, these three effects transform the linear growth of Phase 2 into the super-linear acceleration of Phase 3.

---

## The Other Side of the Coin: Norm Dissolution

Phase 3 lock-in is not absolute — it can be reversed by **sustained external shocks**. Dissolution is essentially Phase 3 $\to$ Phase 2 $\to$ Phase 1 $\to$ Phase 2 (reversed) $\to$ Phase 3 (reversed).

### Necessary Condition for Dissolution

$\alpha_t$ must be reopened. This requires $e_t = c_t \cdot |D_t - \delta_t|$ to remain **persistently** large.

- Single shock: $u_t$ spikes then rapidly decays ($\eta_u = 0.2$, returns to baseline in $\sim$5 rounds) $\to$ $\alpha_t$ closes $\to$ shock absorbed
- Sustained shock: $u_t$ **accumulates** without decaying via the EWMA $\to$ $\alpha_t$ stays open $\to$ $\delta_t$ is rewritten

### The Asymmetry of Dissolution

Note a critical asymmetry:

| Process | Initial $\alpha_t$ | Distance $\delta_t$ must travel | Confidence |
|---------|--------------------|---------------------------------|------------|
| Formation ($0 \to 0.9$) | $\approx 0.08$ (open) | 0.9 | Low $\to$ high |
| Dissolution ($0.9 \to -0.9$) | $\approx 0$ (closed) | 1.8 | Starts high |

**Dissolution is harder than formation:**
1. $\alpha_t$ starts near zero and must first be "pried open"
2. $\delta_t$ must travel twice the distance as during formation
3. However, high confidence amplifies the deviation signal ($e_t = c_t \cdot |D_t - \delta_t|$, with $c_t$ high), partially offsetting the locking effect

This is precisely the **hysteresis effect** in norm theory — once established, a norm resists change and requires a stronger force to overthrow than was needed to create it.

---

## Summary Slide

### One Sentence

> **Norm emergence is a three-phase transition: symmetry is broken by multi-agent noise coupling (Phase 1), the signal outpaces noise through the slow-bias amplifier (Phase 2), and the metacognitive channel spontaneously closes to achieve lock-in (Phase 3).**

### Why Each Design Choice Is Necessary

| Design Choice | What Happens If Removed | Which Phase Collapses |
|---------------|------------------------|-----------------------|
| Finite sampling $K = 7$ | $D_t$ becomes the population mean with no fluctuation $\to$ Phase 1 cannot initiate symmetry breaking | Phase 1 |
| Slow channel $\beta_\delta = 1.5$ | $v_t$ at 80% consensus is only 0.6, far below the SNR threshold of 1.47 | Phase 2 $\to$ 3 transition cannot occur |
| Metacognitive channel $e_t = c_t \cdot \lvert D_t - \delta_t \rvert$ | Either $\alpha_t$ is always large (bias unstable) or always small (cannot adapt to change) | Phase 3 lock-in or the possibility of dissolution |

Every component plays an irreplaceable functional role.
