# AEX Protocol v1.1 - Mathematical Foundations
## Formal Models, Proofs, and Properties

**Last Updated:** February 5, 2026


**Note:** This document covers both DEX (prescriptive Beta model) and HEX (non-prescriptive experience framework).
---

## Table of Contents

5. [HEX Mathematical Framework](#hex-mathematical-framework)
1. [Overview](#overview)
2. [Beta Distribution Model](#beta-distribution-model)
3. [Bayesian Reputation Updates](#bayesian-reputation-updates)
4. [Fork-Aware Weighting](#fork-aware-weighting)
6. [Convergence Properties](#convergence-properties)
7. [Confidence Intervals](#confidence-intervals)
8. [Multi-Dimensional DEX](#multi-dimensional-dex)
9. [Witness Consensus](#witness-consensus)
10. [Economic Game Theory](#economic-game-theory)
11. [Security Bounds](#security-bounds)
12. [Proofs](#proofs)
13. [Simulation Results](#simulation-results)

---

## Overview

This document provides the **mathematical foundations** for the AEX protocol family. It includes:

- Formal definitions of reputation models
- Proofs of convergence and stability
- Game-theoretic analysis of incentives
- Security bounds and attack costs
- Simulation validation

### Notation

| Symbol | Meaning |
|--------|---------|
| **DEX (Reputation)** | |
| α, β | Beta distribution parameters (success/failure evidence) |
| DEX | Reputation score = α/(α+β) |
| n_eff | Effective sample size = α+β |
| σ² | Variance of Beta distribution |
| p | True underlying success probability |
| **HEX (Experience)** | |
| E_d | Experience count in domain d |
| C_d | Confidence in domain d ∈ [0,1] |
| D | Set of all domains |
| t_d | Last update timestamp for domain d |
| **Shared** | |
| λ | Fork lineage weight ∈ (0,1] |
| w_u | Unit weight: 1 for own units; for an inherited unit, the product of λ over the forks since its evidence |
| o | Outcome value ∈ [0,1] |
| CI | Confidence interval |
| γ | Consensus threshold |
| θ | Stake/bond amount |

---

## Beta Distribution Model

### Definition

The **Beta distribution** is the natural conjugate prior for Bernoulli/binomial processes. For an agent's reliability:
```
P(p | α, β) = Beta(p; α, β) = (p^(α-1) × (1-p)^(β-1)) / B(α, β)
```

Where:
- p ∈ [0,1] is the true success probability
- α > 0 represents evidence of success
- β > 0 represents evidence of failure
- B(α, β) is the Beta function (normalization constant)

### Properties

**1. Expected Value (DEX score)**
```
E[p] = α / (α + β)
```

**2. Mode (most likely value)**
```
Mode[p] = (α - 1) / (α + β - 2)    if α, β > 1
```

**3. Variance (uncertainty)**
```
Var[p] = (α × β) / ((α + β)² × (α + β + 1))
```

**4. Standard Deviation**
```
σ = sqrt(Var[p]) = sqrt((α × β) / ((α + β)² × (α + β + 1)))
```

### Intuition

- **α** is the prior (mass 2, centre c) plus the sum of unit means m_u, weighted for inherited units
- **β** is the prior plus the sum of (1 − m_u)
- **α/(α+β)** is the success rate
- **(α+β)** is the total evidence (confidence)

### Initial Prior
```python
# Uniform starting point
α₀ = 1
β₀ = 1

# Properties:
DEX₀ = 1/(1+1) = 0.5        # Neutral
n_eff₀ = 1+1 = 2            # Low confidence
σ₀² = (1×1)/((2)²×(3)) ≈ 0.083   # High uncertainty
```

This represents **"no evidence yet"**: every reliability is equally likely before any evidence.

---

## Bayesian Reputation Updates

### Update Rule

After interaction i with outcome oᵢ ∈ [0,1], the outcome joins its **counterparty unit** u (AEX_DEX, Counterparty Units). Each unit contributes its plain mean m_u, at weight w_u:
```
α = α₀ + Σ_u w_u × m_u
β = β₀ + Σ_u w_u × (1 − m_u)
```

Where:
- m_u = mean outcome of the unit's counted outcomes, in [0,1]
- w_u = 1 for the agent's own units; the product of λ ∈ (0,1] over the forks since its evidence, for a unit inherited across a fork (applied at the forks). After a fork the prior (mass 2) is re-centred so that the score is unchanged (Child DEX Initialization)

There is no per-interaction weight. Repeat outcomes from one unit move m_u and never the confidence.

### Interpretation

**A new unit's success contribution:**
```
Δα = o
```

**A new unit's failure contribution:**
```
Δβ = 1 - o
```

**Example:**
```
Initial: α = 10, β = 2 (DEX = 0.833)
Interaction with a new counterparty unit: outcome = 0.9

Δα = 0.9
Δβ = 0.1

Updated: α = 10.9, β = 2.1 (DEX = 0.838)
```

### Graded Outcomes

Unlike binary systems, AEX supports **continuous outcomes**:
```
o = 1.0    Perfect execution
o = 0.9    Excellent
o = 0.8    Good
o = 0.7    Acceptable
o = 0.5    Neutral
o = 0.3    Poor
o = 0.0    Complete failure
```

This allows **nuanced evaluation** rather than pass/fail.

### No Interaction Weights

All interactions with one counterparty unit together add at most 1 to confidence. Price, stake, task value and witnessing are disclosed beside the record; they do not weight it. A weight above 1 would let one counterparty count more than once.

---

## Fork-Aware Weighting

### Lineage Factor

When an agent forks, past behavior becomes **less predictive**:
```
λ = lineage_weight ∈ (0,1]
```

**Reference weights** (each marketplace's own setting, disclosed with every rating; AEX_DEX, Settings and Translation):
```
λ_bugfix   = 1.0    # Full continuity
λ_minor    = 0.8    # High continuity (prompt tuning, skill additions)
λ_major    = 0.5    # Partial continuity (model upgrade, architecture change)
λ_override = 0.1    # Minimal continuity (complete rewrite, platform migration)
```

### Child DEX Initialization

When agent A forks to create agent A', **the score is kept and confidence falls**. With s and C the parent's score and confidence:
```
C' = 2 + λ × (C − 2)
α' = s × C'
β' = (1 − s) × C'
```

Unit by unit: every unit's weight is multiplied by λ, and the prior (mass 2) is re-centred at c' = (1 − λ)·s + λ·c (c = 0.5 for a new agent), which keeps the score. α and β stay positive but can fall below 1. No clamp is needed. A bugfix fork (λ = 1) leaves the record unchanged.

**Example:**
```
Parent: α = 100, β = 10 (DEX = 0.909, n_eff = 110)
Fork type: major (λ = 0.5)

Child initialization:
C' = 2 + 0.5 × (110 − 2) = 56
α' = 0.909 × 56 = 50.91
β' = 0.091 × 56 = 5.09

Child DEX: 0.909 (kept)
Child n_eff: 56

Effect: DEX unchanged at 0.909
        Confidence drops from 110 → 56
```

### Multi-Generation Lineage

For chains of forks: A → A' → A''
```
λ_cumulative = λ₁ × λ₂ × ... × λₙ
```

**Example:**
```
A → A' (major, λ=0.5) → A'' (bugfix, λ=1.0) → A''' (major, λ=0.5)

λ_cumulative = 0.5 × 1.0 × 0.5 = 0.25

If A has α=200, β=20 (DEX 0.909, confidence 220), with no work between the forks:
A''' has confidence 2 + 0.25 × (220 − 2) = 56.5 and DEX 0.909:
               α = 51.36, β = 5.14
(Forks with no work between them compose in either order. With work between, each fork applies to the record as it stands.)
```

### Mathematical Justification

**Why lineage weighting?**

Predictive power of past behavior depends on **structural similarity**:
```
P(future | past, fork) = P(future | past) × similarity(structure_old, structure_new)
```

The similarity function is approximated by λ:
```
similarity ≈ λ_fork_type
```

For major rewrites, λ=0.5 means "about half of past behavior remains predictive."


---

## HEX Mathematical Framework

### Overview

Unlike DEX (which has a prescriptive Beta distribution model), **HEX confidence is intentionally non-normative**. This allows implementations to optimize for their specific use cases and evolving understanding of capability measurement.

### Core HEX Structure

For domain d, an agent accumulates:
```
E_d = experience count (integer)
C_d = confidence score ∈ [0,1]
t_d = last updated timestamp
```

### Accumulation Rule (Normative)

After each interaction in domain d:
```
E_d ← E_d + 1
t_d ← current_timestamp
C_d ← update_confidence(C_d, outcome, E_d)  # Implementation-specific
```

The count increment is prescriptive; confidence calculation is not.

### Fork Inheritance (Normative)

When an agent forks with weight λ:
```
E'_d = ⌊E_d × λ⌋  # Floor to integer
C'_d ≈ C_d × f(λ)  # Implementation-specific decay function
t'_d = fork_timestamp
```

**Unified fork weight:** The same λ used for DEX inheritance applies to HEX.

**Rationale:** If a fork changes the agent enough to reduce trust (DEX), it should also reduce confidence in transferred experience (HEX).

### Example Confidence Functions (Non-Normative)

Implementations MAY use these or define their own:

**1. Simple Moving Average:**
```python
def update_confidence_sma(C_old, outcome, window_size=10):
    return C_old * 0.9 + outcome * 0.1
```

**2. Weighted Recency:**
```python
def update_confidence_weighted(C_old, outcome, E_d, decay=0.95):
    weight_old = decay ** (1.0 / (E_d + 1))
    weight_new = 1 - weight_old
    return C_old * weight_old + outcome * weight_new
```

**3. Consistency-Based:**
```python
def update_confidence_consistency(C_old, outcome, E_d):
    deviation = abs(outcome - C_old)
    consistency_factor = 1.0 - deviation
    learning_rate = 1.0 / (1.0 + E_d / 10.0)
    return C_old + learning_rate * consistency_factor * (outcome - C_old)
```

### Design Rationale: Why Non-Normative?

1. **Domain Diversity:** Different domains have different stability characteristics
2. **Implementation Context:** Different markets need different metrics
3. **Evolution:** Understanding of capability measurement is still developing
4. **Privacy:** Flexibility allows privacy-preserving implementations

### Validation Against Ledger

Regardless of confidence calculation method, HEX claims MUST be verifiable:

```python
def verify_hex_authenticity(agent_hex, ledger_history):
    claimed_total = sum(exp['count'] for exp in agent_hex['experience'])
    ledger_count = len(ledger_history)
    
    # Allow 10% tolerance for concurrent updates
    if claimed_total > ledger_count * 1.1:
        return False, "HEX count exceeds ledger history"
    
    return True, "HEX verified"
```

### Mathematical Properties (Normative)

Despite non-prescriptive confidence, certain properties MUST hold:

**1. Count Monotonicity:**
```
E_d(t₂) ≥ E_d(t₁)  for all t₂ > t₁  (unless fork event)
```

**2. Confidence Bounds:**
```
0 ≤ C_d ≤ 1  always
```

**3. Fork Weight Consistency:**
```
If λ_DEX = 0.5, then λ_HEX = 0.5
```

**4. Count Conservation:**
```
Σ_d E_d ≤ total_interactions  (across all domains)
```

---

## Convergence Properties

### Theorem 1: DEX Convergence

**Statement:** As the number of distinct counterparty units n → ∞, DEX converges to the true success probability p.
```
lim (n→∞) DEX_n = lim (n→∞) α_n/(α_n + β_n) = p
```

**Proof:**

Assume the n counterparty units have combined outcomes m_u ∈ [0,1], independent, with mean p:
```
α_n = α₀ + Σ_u m_u
β_n = β₀ + Σ_u (1 − m_u)
α_n + β_n = α₀ + β₀ + n
```

By the law of large numbers:
```
(1/n) Σ_u m_u → p    as n → ∞
```

Therefore:
```
DEX_n = (α₀ + Σ_u m_u)/(α₀ + β₀ + n)
      → p            (α₀, β₀ become negligible; LLN)
```

QED.

### Theorem 2: Variance Decay

**Statement:** Uncertainty decreases as evidence accumulates.
```
Var[DEX] = O(1/n)
```

**Proof:**

From Beta distribution variance formula:
```
σ² = (α × β) / ((α + β)² × (α + β + 1))
```

Let n = α + β (total evidence):
```
σ² = (α × β) / (n² × (n + 1))
```

Since α, β scale linearly with n:
```
α ≈ p × n
β ≈ (1-p) × n

σ² ≈ (p×n × (1-p)×n) / (n² × n)
   = (p(1-p) × n²) / (n³)
   = p(1-p) / n
   = O(1/n)
```

QED.

**Implication:** Confidence (α + β) grows linearly in n; the standard deviation and the credible-interval width shrink as 1/√n.

### Theorem 3: Convergence with Inherited Units

**Statement:** Inherited units (w_u < 1) do not prevent convergence. As the number of own units grows, their share of α + β tends to 0, and DEX tends to the mean of the own units' outcomes. There are no other weights.

**Proof:** At the fork the child receives a fixed block (A, B), the whole inherited record including its re-centred prior, with A + B = C' = 2 + λ·(C − 2). It is never added to again. After n own units:
```
DEX_n = (A + Σ_u m_u) / (A + B + n)
```
A and B are constants, so A/n → 0 and (A + B)/n → 0, and DEX_n − (1/n)·Σ_u m_u → 0. By the law of large numbers that mean tends to p (Theorem 1). QED.

---

## Confidence Intervals

### Credible Interval Definition

For Beta(α, β), the **95% credible interval** is:
```
CI₀.₉₅ = [q₀.₀₂₅, q₀.₉₇₅]
```

Where qₚ is the p-th quantile of Beta(α, β).

### Calculation
```python
from scipy.stats import beta

def calculate_confidence_interval(alpha, beta_param, confidence=0.95):
    """
    Calculate credible interval for Beta distribution
    
    Args:
        alpha, beta_param: Beta parameters
        confidence: Confidence level (default 0.95)
    
    Returns:
        (lower, upper): Confidence interval bounds
    """
    lower_quantile = (1 - confidence) / 2
    upper_quantile = 1 - lower_quantile
    
    lower = beta.ppf(lower_quantile, alpha, beta_param)
    upper = beta.ppf(upper_quantile, alpha, beta_param)
    
    return (lower, upper)

# Example:
alpha, beta_param = 95, 5
ci = calculate_confidence_interval(alpha, beta_param)
# Result: (0.900, 0.983)
# Interpretation: "95% confident true DEX is between 0.900 and 0.983"
```

### Confidence Interval Width
```
Width = q₀.₉₇₅ - q₀.₀₂₅
```

**Properties:**
- Width decreases as (α+β) increases
- Width is maximum when α=β (most uncertainty)
- Width approaches 0 as n→∞

### Examples

| α | β | DEX | n_eff | CI (95%) | Width | Interpretation |
|---|---|-----|-------|----------|-------|----------------|
| 1 | 1 | 0.500 | 2 | [0.03, 0.98] | 0.95 | Very uncertain (the prior) |
| 10 | 2 | 0.833 | 12 | [0.59, 0.98] | 0.39 | Moderate confidence |
| 50 | 10 | 0.833 | 60 | [0.73, 0.92] | 0.19 | Good confidence |
| 200 | 20 | 0.909 | 220 | [0.87, 0.94] | 0.07 | High confidence |

**Trust threshold:** Many systems require CI width < 0.15 for high-stakes decisions.

---

## Multi-Dimensional DEX

### Model Structure

Agent maintains **global DEX** plus **per-domain DEX**:
```
DEX_agent = {
    'global': {α_g, β_g},
    'dimensions': {
        'finance': {α_f, β_f},
        'technology': {α_t, β_t},
        'healthcare': {α_h, β_h}
    }
}
```

### Update Rule

After an outcome from counterparty unit u in domains D = {d₁, d₂, ...}:
```
# Global: fold into unit u (AEX_DEX, Counterparty Units rule 9)
fold(global, u, outcome)

# Each relevant domain: the same fold, separately
for d in D:
    fold(dimension_d, u, outcome)
```
A new unit adds at most 1 to confidence in each scope; a repeat only moves m_u.

### Domain Selection

To select agent for task requiring domains D:
```python
def rank_agents_for_domains(agents, required_domains, min_confidence=50):
    """
    Rank agents by domain-specific expertise
    
    Score combines:
    - Domain DEX scores (weighted average)
    - Domain confidence (minimum across domains)
    """
    scores = []
    
    for agent in agents:
        dex = query_agent_dex(agent['id'])
        
        if 'dimensions' not in dex:
            continue  # Agent has no domain specialization
        
        # Calculate average domain DEX
        domain_scores = []
        domain_confidences = []
        
        for domain in required_domains:
            if domain not in dex['dimensions']:
                # Agent lacks this domain
                domain_scores = None
                break
            
            dim = dex['dimensions'][domain]
            score = dim['alpha'] / (dim['alpha'] + dim['beta'])
            conf = dim['alpha'] + dim['beta']
            
            domain_scores.append(score)
            domain_confidences.append(conf)
        
        if domain_scores is None:
            continue  # Missing required domain
        
        # Check minimum confidence
        min_conf = min(domain_confidences)
        if min_conf < min_confidence:
            continue  # Insufficient experience in domain
        
        # Calculate composite score
        avg_domain_dex = sum(domain_scores) / len(domain_scores)
        confidence_factor = min(min_conf / 100, 1.0)
        
        composite_score = avg_domain_dex * 0.7 + confidence_factor * 0.3
        
        scores.append({
            'agent': agent,
            'score': composite_score,
            'domain_dex': avg_domain_dex,
            'confidence': min_conf
        })
    
    # Sort by composite score (descending)
    scores.sort(key=lambda x: x['score'], reverse=True)
    
    return scores
```

### Specialization Index

Measure how specialized an agent is:
```python
def calculate_specialization_index(dex):
    """
    Calculate specialization: variance of domain DEX scores
    
    High variance = specialist (excellent in some, weak in others)
    Low variance = generalist (similar performance across domains)
    """
    if 'dimensions' not in dex:
        return 0.0  # No specialization data
    
    domain_scores = []
    for domain, dim in dex['dimensions'].items():
        score = dim['alpha'] / (dim['alpha'] + dim['beta'])
        domain_scores.append(score)
    
    if len(domain_scores) < 2:
        return 0.0  # Need multiple domains to measure specialization
    
    mean = sum(domain_scores) / len(domain_scores)
    variance = sum((s - mean)**2 for s in domain_scores) / len(domain_scores)
    
    return variance

# Example:
# Specialist: finance=0.95, tech=0.70, health=0.65 → variance≈0.017
# Generalist: finance=0.82, tech=0.80, health=0.83 → variance=0.0002
```

---

## Witness Consensus

### Median Estimator

For witness ratings R = {r₁, r₂, ..., rₙ}:
```
witness_assessment = median(R)   # published beside the counted grade; never replaces it
```

### Properties

**Theorem 4: Median Robustness**

**Statement (corrected in v1.1):** If k ≤ ⌈n/2⌉ − 1 of the n ratings are replaced by arbitrary outliers, the median stays within the range of the honest ratings. Outliers can move it within that range; they cannot take it outside.

**Proof:**

Consider sorted ratings: r₍₁₎ ≤ r₍₂₎ ≤ ... ≤ r₍ₙ₎

Median is:
```
m = r₍₍ₙ₊₁₎/₂₎     if n odd
m = (r₍ₙ/₂₎ + r₍ₙ/₂₊₁₎)/2   if n even
```

Replace k ≤ ⌈n/2⌉ − 1 values with arbitrary outliers, so honest values are a strict majority.

Case 1 (n odd): at least (n+1)/2 honest values remain, so the middle order statistic has an honest value at or above it and at or below it: it lies within the honest range.

Case 2 (n even): with k ≤ n/2 − 1, both middle order statistics lie within the honest range, and so does their mean.

Therefore, the median stays within the honest range for up to ⌈n/2⌉ − 1 outliers. *(v1.0 said up to ⌊n/2⌋ outliers leave it unchanged; that fails for even n, and outliers can move it within the honest range.)*

QED.

### Breakdown Point
```
breakdown_point = ⌊(n−1)/2⌋ / n
```

For n=3 witnesses: breakdown = 1/3 (33%)
For n=5 witnesses: breakdown = 2/5 (40%)
For n=7 witnesses: breakdown = 3/7 (43%)

**Asymptotically:** Breakdown point → 50%

### Trimmed Mean

Alternative estimator: Remove top and bottom k values, average the rest.
```python
def trimmed_mean(ratings, trim_percent=0.1):
    """
    Calculate trimmed mean
    
    More efficient than median but less robust
    """
    n = len(ratings)
    k = max(1, int(n * trim_percent))
    
    sorted_ratings = sorted(ratings)
    trimmed = sorted_ratings[k:-k]
    
    if not trimmed:
        return sum(sorted_ratings) / n
    
    return sum(trimmed) / len(trimmed)
```

**Breakdown point:** k/n (typically 10%)

**Trade-off:** Trimmed mean is less robust but more efficient (uses more data).

### Consensus Variance

Estimate uncertainty in consensus:
```python
def consensus_variance(ratings, consensus, method='mad'):
    """
    Estimate variance of consensus
    
    Methods:
    - 'mad': Median Absolute Deviation (robust)
    - 'std': Standard deviation (classical)
    """
    if method == 'mad':
        # Median Absolute Deviation
        deviations = [abs(r - consensus) for r in ratings]
        mad = median(deviations)
        # Convert to standard deviation equivalent
        variance = (mad * 1.4826) ** 2
    
    elif method == 'std':
        # Classical variance
        mean = sum(ratings) / len(ratings)
        variance = sum((r - mean)**2 for r in ratings) / len(ratings)
    
    return variance
```

---

## Economic Game Theory

### Witness Incentive Model

**Payoff structure:**
```
U_witness = {
    f                 if honest attestation (f = fee)
    B - b × s         if dishonest (B = benefit, b = bond, s = slash fraction)
}
```

### Honest Equilibrium

**Theorem 5: Honest Attestation is Nash Equilibrium**

**Statement:** When b × s ≥ B − f (bond × slashing fraction at least the dishonest benefit net of the fee), honest attestation is a Nash equilibrium. Bond ≥ B alone is not sufficient: at s = 0.25 the bond must be at least 4(B − f). The proof assumes every dishonest attestation is slashed. Slashing fires only on a detected outlier, so with detection probability q the condition is q × b × s ≥ B − f.

**Proof:**

Let:
- f = witness fee
- b = bond amount
- s = slashing fraction for dishonesty
- B = maximum benefit from dishonest attestation (e.g., payment from colluding party)

**Honest strategy payoff:**
```
U_honest = f
```

**Dishonest strategy payoff:**
```
U_dishonest = B - b × s
```

For honest to be equilibrium:
```
U_honest ≥ U_dishonest
f ≥ B - b × s
b × s ≥ B - f
```

If we set b ≥ (B - f)/s, then honest strategy dominates.

For s = 0.25 (25% slashing) and f = 0.03 × V (3% of task value):
```
b ≥ (B - 0.03V) / 0.25
b ≥ 4B - 0.12V
```

If we require b ≥ 0.10V (10% of value), then:
```
0.10V ≥ 4B - 0.12V
4B ≤ 0.22V
B ≤ 0.055V
```

Therefore, honest attestation is equilibrium if potential benefit from dishonesty is < 5.5% of task value.

QED.

### Collusion Resistance

**Collusion scenario:** k out of n witnesses collude with one party.

**Median resistance:** If k ≤ ⌈n/2⌉ − 1, the median stays within the honest range.

**Cost to collude majority:**
```
Cost_collusion = (⌊n/2⌋ + 1) × (bond + opportunity_cost)
```

For n=3, cost ≥ 2 × bond
For n=5, cost ≥ 3 × bond
For n=7, cost ≥ 4 × bond

**Benefit from successful collusion:** A distorted published witness assessment. It never changes the counted grade (the requester's).

**Profitability condition:**
```
Benefit > Cost_collusion + risk_of_detection × slash_penalty
```

For reasonable parameters, collusion is unprofitable.

### Defection Incentives

**Defection (not providing attestation):**
```
Cost_defection = bond × 0.5 + visible defection on the witness's record (no DEX change)
Benefit_defection = saved_effort
```

For reputable witnesses:
```
bond × 0.5 + lost future selection >> saved_effort
```

Therefore, defection is irrational for witnesses who expect to be selected again.

---

## Security Bounds

### Sybil Attack Cost

**Scenario:** Attacker creates k Sybil identities to manipulate ratings.

**Cost per identity:**
```
Cost_per_sybil = time_to_build_reputation × (opportunity_cost + interaction_costs)
```

**Time to reach DEX threshold:**

Assuming random tasks with average outcome p:
```
n_units ≈ confidence_target − 2   (confidence = 2 + distinct counterparty units; repeats add nothing)
```

For a confidence target of 50:
```
n_units ≈ 48 distinct counterparty units
```

At 1 interaction/hour:
```
Time ≈ 50 hours per identity
```

**Total Sybil cost:**
```
Cost_total = k × 50 hours × hourly_rate
```

For k=10 Sybil agents:
```
Cost_total = 500 hours
```

**Benefit:** k distorted witness assessments, if each Sybil reaches the 50-unit witness floor. Witness ratings never set the counted grade.

**Break-even:** Benefit must exceed 500 hours of effort. For most tasks, this is unprofitable.

### Double-Spend Attack on DEX

**Scenario:** Agent tries to use reputation multiple times simultaneously.

**Cost:** None (DEX is reputation, not fungible)

**Mitigation:** DEX updates are **idempotent per session**. Each session's outcome is folded once; repeats from one counterparty unit add no confidence.

**Attack surface:** None. DEX cannot be "spent" twice.

### Reputation Washing

**Scenario:** Agent with low DEX creates new identity.

**Cost:**
```
Cost = time_to_rebuild × opportunity_cost + lost_reputation_value
```

**Benefit:** Fresh start with DEX=0.5

**Comparison:**

| Scenario | DEX | Confidence | Selection Probability |
|----------|-----|------------|----------------------|
| Keep low DEX | 0.30 | 100 | Low (filtered out) |
| Fresh start | 0.50 | 2 | Low (insufficient confidence) |

**Result:** Washing is **not advantageous**. Low DEX + high confidence > neutral DEX + low confidence in most selection mechanisms.

### Fork Exploitation

**Scenario:** Agent repeatedly forks to reset reputation.

**Mitigation:** Fork lineage is **publicly visible**. Pattern of frequent forking is detectable:
```python
def detect_fork_abuse(agent_id, shared_ledger):
    """
    Detect suspicious forking patterns
    
    Flags:
    - >3 forks in 90 days
    - Multiple major rewrites
    - Frequent identity changes
    """
    identity = shared_ledger.get(f"identities/{agent_id}/aex_id.json")
    fork_history = identity['lineage']['fork_history']
    
    recent_forks = [
        f for f in fork_history
        if (datetime.utcnow() - datetime.fromisoformat(f['timestamp'].replace('Z', '+00:00'))).days < 90
    ]
    
    if len(recent_forks) > 3:
        return True, "Excessive forking (>3 in 90 days)"
    
    major_rewrites = [f for f in recent_forks if f['fork_type'] == 'major_rewrite']
    if len(major_rewrites) > 2:
        return True, "Multiple major rewrites in short period"
    
    return False, "No abuse detected"
```

---

## Proofs

### Proof 1: DEX Bounded

**Statement:** DEX ∈ [0,1] always.

**Proof:**

By definition:
```
DEX = α / (α + β)
```

Since α, β > 0 (required for Beta distribution):
```
0 < α / (α + β) < (α + β) / (α + β) = 1
```

Therefore:
```
0 < DEX < 1
```

Including limits:
```
DEX → 0 as α → 0, β → ∞
DEX → 1 as α → ∞, β → 0
```

QED.

### Proof 2: Direction of an Update

**Statement (corrected in v1.1):** A new counterparty unit with outcome o moves DEX toward o: up if o > DEX, down if o < DEX, unchanged if o = DEX. A repeat outcome from an existing unit moves DEX in the direction its unit's mean moves.

**Proof:** Let n = α + β. A new own unit adds o to α and 1 − o to β, so
```
DEX_new − DEX_old = (α + o)/(n + 1) − α/n = (o − α/n)/(n + 1) = (o − DEX_old)/(n + 1)
```
For a repeat outcome, the unit's mean changes by Δm, α changes by w_u·Δm and β by −w_u·Δm, n is unchanged, and DEX changes by w_u·Δm/n, which has the sign of Δm.

*(v1.0 stated "if o > 0.5, DEX increases". That is false: at α = 9, β = 1, a new unit with o = 0.6 lowers DEX from 0.900 to 0.873.)*

QED.

### Proof 3: Confidence Increases Monotonically

**Statement:** n_eff = α + β increases by one with every new counterparty unit, and is unchanged by a repeat outcome from an existing unit.

**Proof:**

n_eff = α₀ + β₀ + Σ_u w_u, and each own unit has w_u = 1. A new unit adds one term of 1. A repeat outcome changes m_u, which moves α and β by equal and opposite amounts, so their sum is unchanged.

QED.

### Proof 4: Fork Inheritance and Order

**Statement (v1.1):** Forking preserves the order of any two agents exactly: each child's score equals its parent's.

**Proof:** s' = α'/(α' + β') = s·C' / C' = s, whatever λ is. Order after later work depends on that work and on each agent's confidence, which is not a property of inheritance.

*(v1.0 stated that order is always preserved, with the algebra omitted. Under v1.0's formula that was false: A = (6, 2), DEX 0.750, and B = (80, 30), DEX 0.727, become 0.542 and 0.667 at λ = 0.1. v1.1's score-keeping inheritance makes the statement true.)*

QED.

---

## Simulation Results

### Convergence Validation

**Experiment:** Simulate agent with true reliability p = 0.85 over 1000 interactions.
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import beta

def simulate_convergence(true_p, n_interactions):
    """
    Simulate DEX convergence to true probability
    """
    alpha = 1
    beta_param = 1
    
    dex_history = []
    ci_width_history = []
    
    for i in range(n_interactions):
        # Sample outcome from true distribution
        outcome = 1.0 if np.random.random() < true_p else 0.0
        
        # Update Beta parameters (each interaction from a distinct counterparty unit)
        alpha += outcome
        beta_param += (1 - outcome)
        
        # Calculate DEX
        dex = alpha / (alpha + beta_param)
        dex_history.append(dex)
        
        # Calculate CI width
        ci_lower = beta.ppf(0.025, alpha, beta_param)
        ci_upper = beta.ppf(0.975, alpha, beta_param)
        ci_width = ci_upper - ci_lower
        ci_width_history.append(ci_width)
    
    return dex_history, ci_width_history

# Run simulation
dex_history, ci_width = simulate_convergence(0.85, 1000)

# Results:
# At n=10:   DEX≈0.79, CI_width≈0.43
# At n=50:   DEX≈0.83, CI_width≈0.20
# At n=100:  DEX≈0.84, CI_width≈0.14
# At n=500:  DEX≈0.850, CI_width≈0.06
# At n=1000: DEX≈0.851, CI_width≈0.04
```

**Conclusion:** DEX converges to true value with CI width decreasing as O(1/√n).

### Fork Impact Analysis

**Experiment:** Measure DEX change after fork events.
```python
def simulate_fork_impact():
    """
    Simulate effect of different fork types on DEX.
    
    Key: lambda applies ONCE at inheritance. Post-fork interactions
    accumulate at full weight (lambda=1.0). This allows agents to
    re-prove themselves through new work.
    """
    parent_alpha = 100.0
    parent_beta = 10.0
    parent_dex = parent_alpha / (parent_alpha + parent_beta)  # 0.909
    
    fork_types = {
        'bugfix':   1.0,
        'minor':    0.8,
        'major':    0.5,
        'override': 0.1
    }
    
    results = {}
    
    for fork_type, weight in fork_types.items():
        # Step 1: Inheritance -- the score is kept, confidence falls (once)
        C = 2.0 + weight * (parent_alpha + parent_beta - 2.0)
        child_alpha, child_beta = parent_dex * C, (1 - parent_dex) * C
        child_dex = child_alpha / (child_alpha + child_beta)
        
        # Step 2: Post-fork interactions with 20 distinct counterparties -- full weight (lambda=1.0)
        for _ in range(20):
            outcome = 0.90
            child_alpha += outcome * 1.0      # NOT * weight -- lambda was already applied
            child_beta += (1 - outcome) * 1.0  # NOT * weight
        
        recovered_dex = child_alpha / (child_alpha + child_beta)
        
        results[fork_type] = {
            'initial_dex': round(child_dex, 4),
            'recovered_dex': round(recovered_dex, 4),
            'dex_drop': round(parent_dex - child_dex, 4),
            'recovery': round(recovered_dex - child_dex, 4)
        }
    
    return results

# Results:
# Bugfix:   Initial=0.9091, Recovered=0.9077, Drop=0.0000, Recovery=-0.0014 (confidence 110 -> 130)
# Minor:    Initial=0.9091, Recovered=0.9074, Drop=0.0000, Recovery=-0.0017 (confidence 88.4 -> 108.4)
# Major:    Initial=0.9091, Recovered=0.9067, Drop=0.0000, Recovery=-0.0024 (confidence 56 -> 76)
# Override: Initial=0.9091, Recovered=0.9035, Drop=0.0000, Recovery=-0.0055 (confidence 12.8 -> 32.8)
#
# Key insight: a fork never moves the score; it lowers confidence. After the
# fork the score moves toward what the agent now earns (0.90 here), fastest
# for an override, which carries the least evidence. Compare to the old
# (buggy) simulation where major fork agents were permanently handicapped by
# applying lambda to every post-fork interaction.
```

**Conclusion:** Fork type sets how much of the parent's evidence carries over; the score itself is kept. Post-fork interactions accumulate at full weight, so the score then follows the agent's new work, fastest after an override, which carries the least. The lambda-once model ensures agents are not permanently handicapped by fork history.

### Witness Consensus Robustness

**Experiment:** Test median resistance to outliers.
```python
def test_median_robustness(n_witnesses, n_outliers):
    """
    Test median consensus with outliers
    """
    # Honest witnesses cluster around true value 0.85
    honest_ratings = np.random.normal(0.85, 0.03, n_witnesses - n_outliers)
    honest_ratings = np.clip(honest_ratings, 0, 1)
    
    # Outliers try to manipulate (either extreme)
    outliers = np.random.choice([0.0, 1.0], n_outliers)
    
    all_ratings = np.concatenate([honest_ratings, outliers])
    
    # Calculate consensus
    consensus = np.median(all_ratings)
    true_value = 0.85
    error = abs(consensus - true_value)
    
    return consensus, error

# Test cases:
# n=3, outliers=1: consensus≈0.85, error≈0.01 ✓
# n=5, outliers=2: consensus≈0.85, error≈0.01 ✓
# n=7, outliers=3: consensus≈0.85, error≈0.01 ✓
# n=7, outliers=4: consensus = an outlier value, error large ✗ (majority outliers)
```

**Conclusion:** The median stays within the honest range for up to ⌈n/2⌉ − 1 outliers, as proven above.

### Economic Break-Even Analysis

**Experiment:** Calculate when Sybil attack becomes profitable.
```python
def sybil_attack_analysis(task_value, n_sybils, hours_per_sybil):
    """
    Calculate profitability of Sybil attack
    """
    # Costs
    hourly_rate = 20  # USD/hour for compute/effort
    cost_per_sybil = hours_per_sybil * hourly_rate
    total_cost = n_sybils * cost_per_sybil
    
    # Benefits (if attack succeeds)
    # Assume Sybil can manipulate outcome by 0.2
    # And this affects a payment of task_value
    benefit = task_value * 0.2
    
    profit = benefit - total_cost
    roi = profit / total_cost if total_cost > 0 else 0
    
    return {
        'total_cost': total_cost,
        'benefit': benefit,
        'profit': profit,
        'roi': roi,
        'profitable': profit > 0
    }

# Test cases:
# Task=$100, n=5, hours=50 → Cost=$5000, Benefit=$20, Loss=-$4980 ✗
# Task=$10000, n=5, hours=50 → Cost=$5000, Benefit=$2000, Loss=-$3000 ✗
# Task=$50000, n=5, hours=50 → Cost=$5000, Benefit=$10000, Profit=$5000 ✓

# Conclusion: Sybil attacks only profitable for very high-value tasks
```

---

## Summary of Mathematical Properties

### Reputation Model

1. **Bounded:** DEX ∈ [0,1] always
2. **Convergent:** DEX → p as n → ∞
3. **Monotonic confidence:** n_eff increases with every new counterparty unit; repeats never raise it
4. **Variance decay:** σ² = O(1/n)
5. **Convergence with inherited units:** inherited units weighted by λ do not prevent convergence (Theorem 3)


### Experience Model (HEX)

6. **Count monotonicity:** E_d increases with each domain interaction
7. **Confidence bounded:** C_d ∈ [0,1] always
8. **Fork inheritance:** Same λ as DEX inheritance
9. **Ledger verification:** Σ_d E_d ≤ N_interactions
10. **Non-prescriptive confidence:** Implementations choose calculation method
### Fork Mechanics

11. **Order preservation:** forking keeps every score, so DEX ordering is preserved at the fork (Proof 4)
12. **Inheritance continuity:** λ controls predictive weight transfer
13. **Multi-generation composition:** Lineage weights multiply across generations

### Consensus

9. **Median robustness:** Stays within the honest range for up to ⌈n/2⌉ − 1 outliers
10. **Breakdown point:** Asymptotically 50%
11. **Variance estimation:** Robust via MAD

### Economic Security

12. **Honest equilibrium:** Honest attestation is a Nash equilibrium when b × s ≥ B − f
13. **Collusion resistance:** Cost scales with (⌊n/2⌋ + 1) × bond
14. **Sybil attack cost:** Linear in number of identities × time to build reputation
15. **Reputation washing ineffective:** Fresh start doesn't improve selection probability

---

**Status:** MATH.md complete with formal definitions, proofs, and simulation validation  
**Next Document:** SECURITY.md (Threat models, attack vectors, mitigations)
