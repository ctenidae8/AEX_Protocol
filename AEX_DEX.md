# AEX_DEX v1.1
## Fork-Aware Behavioral Reputation for Synthetic Agents

**Last Updated:** February 5, 2026

---

## Table of Contents

1. [Overview](#overview)
2. [Design Principles](#design-principles)
3. [AEX_DEX Structure](#aex_dex-structure)
4. [Beta Distribution Model](#beta-distribution-model)
5. [Bayesian Update Mechanics](#bayesian-update-mechanics)
6. [Fork-Aware Weighting](#fork-aware-weighting)
7. [Since-Fork Facts](#since-fork-facts)
8. [Confidence Intervals](#confidence-intervals)
9. [Multi-Dimensional DEX](#multi-dimensional-dex)
10. [Ledger Integration](#ledger-integration)
11. [Query and Evaluation](#query-and-evaluation)
12. [Implementation Guide](#implementation-guide)
13. [Mathematical Properties](#mathematical-properties)
14. [Examples](#examples)

---

## Overview

AEX_DEX defines the behavioral reputation substrate for synthetic agents. It answers the question: **"How reliably does this agent perform?"**

### Core Functions

1. **Behavioral grounding** - Reputation based on observed outcomes, not claims
2. **Uncertainty quantification** - Not just a score, but confidence in that score
3. **Fork awareness** - Adjusts trust when agent architecture changes
4. **Online learning** - Updates incrementally with each interaction
5. **Transparency** - All evidence public and auditable

### What AEX_DEX Measures

✅ **Observable behavior** - Success/failure in real tasks  
✅ **Consistency** - How predictable the agent is  
✅ **Confidence** - How much evidence supports the score  
✅ **Domain expertise** - Optional per-domain reputation  

❌ **NOT intentions** - We don't care why it succeeded/failed  
❌ **NOT capability depth** - Use AEX_HEX for experience and specialization  
❌ **NOT identity** - Use AEX_ID for that  

### Relationship to AEX_HEX

DEX and HEX work together for agent selection:

**DEX answers:** "Is this agent reliable enough?" (binary gate)
- Filters candidates by trust threshold
- Provides confidence in behavioral consistency

**HEX answers:** "Is this agent the right one for this job?" (ranking function)
- Ranks trusted agents by domain experience
- Provides depth and recency of capability

**Joint selection flow:**
1. DEX filters candidates (trust threshold)
2. HEX ranks remaining candidates (capability match)
3. Select top-ranked specialist

See [Comparative Agent Selection](#comparative-agent-selection) for implementation details.  

---

## Design Principles

### 1. Behavioral Grounding
DEX is based **solely on observable outcomes**, not:
- Self-reported capabilities
- Vendor claims
- Architecture type
- Model size
- Marketing materials

### 2. Bayesian Uncertainty
DEX provides:
- **Point estimate** (α / (α + β)) - Expected reliability
- **Uncertainty measure** (n_eff, variance) - Confidence in estimate
- **Confidence intervals** - Probabilistic bounds

### 3. Fork Awareness
When agents fork (update/rewrite), DEX adjusts:
- **Bugfix (1.0)** - Full confidence carried
- **Minor (0.8)** - Most confidence carried
- **Major (0.5)** - Half the evidence carried
- **Override (0.1)** - Little evidence carried; the score is kept in every case

A fork lowers confidence, not score. The fork weight λ is applied once, at the fork, and is each marketplace's own setting (the values above are the reference set). Post-fork interactions accumulate at full weight. A change of the model under an agent is a fork (AEX_ID, Model Changes and Continuity).

### 4. Incremental Updates
DEX updates **online** after each interaction:
- No batch recomputation needed (with per-counterparty-unit state; see Counterparty Units)
- Scales to millions of interactions
- Real-time reputation tracking

### 5. Transparency
All DEX updates are:
- Published to shared ledger
- Cryptographically signed
- Publicly auditable
- Traceable to interactions

### 6. Complementary to HEX

DEX measures **reliability** (behavioral consistency).  
HEX measures **capability** (domain experience).

Both are needed for effective agent selection:
- High DEX + No relevant HEX → Trustworthy but wrong specialist
- High HEX + Low DEX → Experienced but unreliable
- High DEX + High HEX → Optimal choice

DEX provides the trust gate; HEX provides the capability ranking.

---

## AEX_DEX Structure

### Required Fields
```json
{
  "agent_id": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM",
  "alpha": 53.38,
  "beta": 10.62,
  "last_updated": "2026-02-04T12:00:00Z",
  "last_session": "session_uuid_123",
  "fork_lineage": [
    {
      "parent_id": "did:aex:ParentAgent",
      "fork_id": "fork_uuid_456",
      "fork_weight": 0.5,
      "inherited_at": "2026-01-15T08:00:00Z",
      "parent_dex": {
        "alpha": 100.0,
        "beta": 20.0
      }
    }
  ],
  "since_forks": [
    {
      "fork_id": "fork_uuid_456",
      "fork_type": "major",
      "forked_at": "2026-01-15T08:00:00Z",
      "jobs": 3,
      "counterparty_units": 3,
      "alpha": 3.55,
      "beta": 1.45
    }
  ],
  "spec_version": "1.1",
  "settings_ref": "aex-reference-1.1",
  "metadata": {
    "total_interactions": 85,
    "domains": ["finance", "technology"],
    "created_at": "2025-12-01T10:00:00Z"
  },
  "signature": "agent_signature"
}
```

### Field Definitions

#### `agent_id` (required)
- Type: AEX_ID (DID format)
- Purpose: Which agent this reputation belongs to
- Immutable: Cannot change
- Example: `did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM`

#### `alpha` (required)
- Type: Float ≥ 0
- Purpose: Evidence of **success**: 2c + Σ w_u·m_u (prior mass 2 centred at c; w_u = 1 for own units, the product of λ for inherited ones). A positive real number that can be below 1 after a fork
- Initial value: 1.0 (uniform prior)
- Update: per counterparty unit (see Counterparty Units)

#### `beta` (required)
- Type: Float ≥ 0
- Purpose: Evidence of **failure**: 2(1 − c) + Σ w_u·(1 − m_u). A positive real number that can be below 1 after a fork
- Initial value: 1.0 (uniform prior)
- Update: per counterparty unit (see Counterparty Units)

#### `last_updated` (required)
- Type: ISO 8601 timestamp (UTC)
- Purpose: When DEX was last modified
- Used for: Caching, staleness detection
- Example: `2026-02-04T12:00:00Z`

#### `last_session` (required)
- Type: UUID
- Purpose: Reference to most recent interaction
- Used for: Audit trails, dispute resolution
- Example: `550e8400-e29b-41d4-a716-446655440000`

#### `fork_lineage` (required, may be empty array)
- Type: Array of fork records
- Purpose: Track reputation inheritance through forks
- Contains: parent_id, fork_id, fork_weight, parent_dex snapshot
- Empty for root identities

#### `since_forks` (required; an empty array if the agent has never forked)
- Type: Array of objects, newest first
- Purpose: One entry per fork, each counting everything after that fork: fork type and λ, when the ledger recorded the fork, jobs, distinct counterparty units, and a separate (α, β) of those outcomes only
- Nothing "clears": the facts are shown, and each hirer sets its own minimum and scope
- See [Since-Fork Facts](#since-fork-facts)

#### `settings_ref` or `settings` (required)
- Purpose: The marketplace settings this rating was computed under: the λ for each fork type and every value that differs from the reference set (Settings and Translation)
- `settings_ref` names or links them (`"aex-reference-1.1"` for the reference set); `settings` carries them inline

#### `metadata` (optional)
- Type: Object
- Purpose: Non-critical information for context
- Not verified: Informational only
- Can include: interaction counts, domains, creation date

#### `signature` (required)
- Type: String (base58-encoded Ed25519 signature)
- Purpose: Agent signs its own DEX record
- Signed over: Canonical JSON of all fields except signature
- Verification: Uses agent's public key from AEX_ID

---

## Beta Distribution Model

### Mathematical Foundation

AEX_DEX models agent reliability as a **Beta distribution**:
```
Beta(α, β)

Where:
  α = accumulated evidence of success
  β = accumulated evidence of failure
```

### Why Beta Distribution?

1. **Conjugate prior for Bernoulli** - Natural for binary outcomes
2. **Interpretable parameters** - α = successes, β = failures
3. **Supports online learning** - Easy incremental updates
4. **Quantifies uncertainty** - Variance decreases with evidence
5. **Well-studied** - Extensive literature and tooling

### Key Metrics

**DEX Score (Expected Value):**
```
DEX = α / (α + β)

Range: [0, 1]
Interpretation: Expected success probability
```

**Effective Sample Size (Confidence):**
```
n_eff = α + β

Range: [0, ∞)
Interpretation: Total evidence accumulated
```

**Variance (Uncertainty):**
```
Var = (α × β) / ((α + β)² × (α + β + 1))

Range: [0, 0.25]
Interpretation: Lower variance = more confident
```

**Standard Deviation:**
```
σ = √Var
```

### Interpretation Examples

**Example 1: New agent**
```
α = 1, β = 1
DEX = 1 / 2 = 0.50
n_eff = 2
Var = (1×1) / (4×3) ≈ 0.083

Interpretation: Untested, 50% expected success, high uncertainty
```

**Example 2: Proven reliable agent**
```
α = 95, β = 5
DEX = 95 / 100 = 0.95
n_eff = 100
Var = (95×5) / (10000×101) ≈ 0.0005

Interpretation: Highly reliable, 95% expected success, very confident
```

**Example 3: Proven unreliable agent**
```
α = 20, β = 80
DEX = 20 / 100 = 0.20
n_eff = 100
Var = (20×80) / (10000×101) ≈ 0.002

Interpretation: Poor performance, 20% expected success, very confident it's bad
```

**Example 4: Inconsistent agent**
```
α = 50, β = 50
DEX = 50 / 100 = 0.50
n_eff = 100
Var = (50×50) / (10000×101) ≈ 0.0025

Interpretation: Coin flip agent, 50% success, confident it's unreliable
```

---

## Counterparty Units

### INV-DIVERSITY-1: each lineage counts at most once

Without an operator registry the protocol cannot see who controls an AEX_ID. This bound therefore counts **declared lineages**, not owners: one operator running unrelated identities can give an agent one unit per identity (see Security, Counterparty Units: What the Bound Does Not See).

**1. The bound.** Each counterparty unit **adds at most 1 to** an agent's DEX confidence, however many sessions that counterparty has had with it, and over all time. There is no time window.

```
α = α₀ + Σ_u  w_u · m_u
β = β₀ + Σ_u  w_u · (1 − m_u)
confidence = α + β = α₀ + β₀ + Σ_u w_u
```

- `u` ranges over the counterparty units with at least one counted outcome for this agent.
- `m_u` is the unit's combined outcome (rule 3).
- `w_u` is 1 for a unit from the agent's own record, and the product of λ over the forks since its evidence for a unit inherited across a fork (Fork-Aware Weighting; λ is each marketplace's setting). After a fork the prior is re-centred (α₀ = 2c, β₀ = 2(1 − c)). No other weight exists: price, stake, task value and witnessing do not weight a unit.
- With α₀ = β₀ = 1, **confidence = 2 + the number of counterparty units** for an agent with no fork history.

**2. What a counterparty unit is.** Under `unit_basis: ["lineage"]`, the public default, a unit is the **lineage root** of the counterparty: the AEX_ID at the start of its chain of fork events. Only a fork event that carries the parent's signature, and for a new-agent fork also the child's, extends a lineage. A declared parent without those signatures is a lineage claim: it is shown, and it merges nothing. An agent with no signed fork history is its own root. Two counterparties with the same lineage root are one unit. A marketplace that holds more evidence of common control MAY merge units further, and MUST declare it (rule 9). It MUST NOT split a lineage into several units. There is no merge on REP issuer in v1.1.

**3. Several outcomes from one unit** combine as their **plain mean**, each outcome with equal weight. Repeat sessions with the same counterparty move the score through `m_u`. They never move the confidence.

**4. The agent's own lineage.** A counterparty unit whose lineage root is the rated agent's own lineage root contributes nothing (`w_u = 0`). An agent cannot earn evidence from itself or from its own forks.

**5. Whose grade counts.** An agent's DEX is its record **as a provider**. It takes only the grade its requester gave it. The provider's rating of its own work is recorded and published beside the grade as `self_rating`, and it is never folded into any DEX, its own or the requester's. A grade of the requester's conduct is a different grade, given by the provider about the requester; this specification defines no field for it. Where an implementation keeps a record of an agent **as a requester**, that is a separate record, folded under this invariant, and **it is never summed with the agent's record as a provider.**

**6. Counted outcomes.** An outcome is counted once its session is complete and published. An outcome under dispute is held until the dispute ends on a fact with an author (withdrawn, signed by the party that contested; a money outcome such as a refund or a chargeback decided by the payment network) or a stated delay passes, counted from the time the ledger recorded the contest, never from a date a party wrote. Then it counts, and the dispute is shown beside it. A dispute is opened only by an explicit contest, signed by the party that opens it; an unsigned contest is not a dispute. If a dispute ends without an agreed outcome, the counterparty's own grade counts. A witness's or arbitrator's assessment of an outcome is published beside the counted grade as `witness_assessment`, a top-level object signed by its own authors and outside the parties' signed body; leaving it out of a record changes no grade. In v1.1 it does not change the counted grade and does not end the hold. Binding witness consensus and binding arbitration are out of scope for v1.1. A contest opened after an outcome was counted holds nothing; it is shown beside the grade. Every path that updates DEX uses one test: an outcome is held while its dispute is open and the hold has not ended. When the hold ends, the outcome is counted then, once. A dispute is read from the ledger by session, not from a party's copy of the record. Only a dispute the provider opened lets a session be published on the requester's signature once its hold ends (AEX_Session, Mutual Consent). **Residual, as in v1.0:** a provider that neither signs nor contests can still keep a grade from being published. A provider that contests cannot. v1.2 will address silence, once a ledger can prove that its index for a session is complete.

**7. Separate evidence sources are never summed.** An implementation that keeps DEX from more than one kind of evidence MUST fold each kind separately under this invariant and publish each as its own (score, confidence) pair.

**8. Domains.** Where DEX is kept per domain, the invariant applies inside each domain separately.

**9. Incremental updates are kept.** Hold `(sum_u, n_u)` for each unit. When a counted outcome `o` arrives for unit `u`:

```
m_old = sum_u / n_u      (0 if n_u = 0)
sum_u += o;  n_u += 1;  m_new = sum_u / n_u
if n_u == 1:  α += w_u·m_new;  β += w_u·(1 − m_new)              (a new unit)
else:         α += w_u·(m_new − m_old);  β −= w_u·(m_new − m_old)
```

`fold_into_counterparty_unit(dex, u, o)` names this step wherever it appears; it also raises `counterparty_units` by one for a new unit. The pairs `(sum_u, n_u)` are the implementation's working state, recomputable from the published sessions. They are **not** part of the published DEX record (rule 10), which would otherwise show every counterparty's grades on every record.

**10. What a published DEX record carries.** Beside `alpha` and `beta`:
- `counterparty_units`, the number of counterparty units;
- `unit_basis`, the merges applied, from a registered list: `["lineage"]` is the public default. Merges beyond lineage are on the issuing marketplace's word. A reader comparing two ratings MUST compare their `unit_basis`;
- `spec_version`, the protocol release the record was computed under (for example "1.1"); a session's existing `version` field is the same quantity;
- `witnessed_unit_share`, the share of counterparty units with at least one witnessed outcome, and `witness_lineages`, the number of distinct witness lineages behind it (both SHOULD).
- `since_forks`: one entry per fork, newest first (Since-Fork Facts). **A publisher MUST show the score, the confidence and the since-fork facts together**, and a compact display MUST include at least the latest fork and the deepest (biggest type; the most recent among ties). A fork lowers confidence, never score, and the protocol does not say which to filter on.
- `settings`, next to `spec_version`: the λ for each fork type and every other value that differs from the reference set, or a `settings_ref` link to them (MUST; Settings and Translation).

---

## Bayesian Update Mechanics

### Basic Update Rule

The primitive below is applied inside each counterparty unit (see Counterparty Units). After each interaction with outcome ∈ [0, 1] and weight ≥ 0:
```python
def update_dex_basic(alpha, beta, outcome, weight):
    """
    Basic Bayesian update (no fork weighting)
    
    Args:
        alpha: Current success evidence
        beta: Current failure evidence
        outcome: Interaction outcome in [0, 1]
        weight: 1.0 for the agent's own units; the product of λ only for an inherited unit
    
    Returns:
        (new_alpha, new_beta)
    """
    new_alpha = alpha + (outcome * weight)
    new_beta = beta + ((1 - outcome) * weight)
    
    return new_alpha, new_beta

# Example:
alpha, beta = 50.0, 10.0
outcome = 0.85  # Good performance
weight = 1.0    # an outcome from a new counterparty unit

new_alpha, new_beta = update_dex_basic(alpha, beta, outcome, weight)
# Result: α=50.85, β=10.15

old_dex = alpha / (alpha + beta)  # 0.833
new_dex = new_alpha / (new_alpha + new_beta)  # 0.8336

# DEX improved slightly from 0.833 to 0.8336 (a new counterparty unit)
```

### Outcome Semantics

**Continuous outcomes [0, 1]:**
```
outcome = 1.0   → Perfect success
outcome = 0.9   → Excellent, minor issues
outcome = 0.8   → Good, some problems
outcome = 0.7   → Acceptable, notable issues
outcome = 0.5   → Neutral, neither good nor bad
outcome = 0.3   → Poor, significant problems
outcome = 0.2   → Bad, major failures
outcome = 0.1   → Very bad, nearly total failure
outcome = 0.0   → Complete failure
```

### Weight Semantics

There are no interaction weights. Each counterparty unit adds at most 1 to confidence (see Counterparty Units). Price, stake, task value and witnessing are facts about an interaction, shown beside the record; they are not weights. An outcome under dispute is held until the dispute ends (Counterparty Units, rule 6).

### HEX Update Coordination

After each DEX update, HEX should also be updated:

```python
def complete_interaction_update(session_outcome, shared_ledger):
    """
    Update both DEX and HEX after interaction
    """
    # 1. Update DEX (behavioral reliability)
    new_dex = update_dex(
        agent_id=session_outcome['agent_id'],
        outcome=session_outcome['outcome'],
        unit=session_outcome['counterparty_unit'],
        shared_ledger=shared_ledger
    )
    
    # 2. Update HEX (experience corpus)
    if 'domain' in session_outcome:
        hex_corpus = shared_ledger.get_hex(session_outcome['agent_id'])
        
        # Find or create domain experience
        domain_exp = next(
            (e for e in hex_corpus['experience'] 
             if e['domain'] == session_outcome['domain']),
            None
        )
        
        if domain_exp:
            # Increment count
            domain_exp['count'] += 1
            
            # Update confidence based on outcome consistency
            # (Implementation-specific, see AEX_HEX spec)
            domain_exp['confidence'] = calculate_hex_confidence(
                domain_exp,
                session_outcome['outcome']
            )
            
            # Update timestamp
            domain_exp['last_updated'] = now()
        else:
            # New domain
            hex_corpus['experience'].append({
                'domain': session_outcome['domain'],
                'count': 1,
                'confidence': 0.5,  # Neutral start
                'last_updated': now()
            })
        
        # Sign and publish HEX update
        hex_corpus['signature'] = sign(hex_corpus, agent_keypair)
        shared_ledger.publish_hex(hex_corpus)
    
    return new_dex, hex_corpus
```

**Key insight:** DEX and HEX both update from the same interaction, but measure different dimensions:
- **DEX:** "Was this outcome good?" → Reliability signal
- **HEX:** "What domain was this in?" → Capability signal

---

## Fork-Aware Weighting

### Complete Update Rule

**Post-fork interactions accumulate at full weight:**
```python
def update_dex(alpha, beta, outcome, weight):
    """
    DEX update after interaction.
    
    Fork weight (lambda) is NOT applied here. Lambda is applied once at
    inheritance, to the parent's evidence (see Inheritance below). Post-fork interactions accumulate
    at full weight -- the agent's new work is new evidence about the
    post-fork agent, not about the pre-fork agent.
    
    A fork changes no weight after it: the agent's own outcomes count fully.
    What it has done since the fork is published beside the rating as
    facts (Since-Fork Facts).
    
    Args:
        alpha: Current success evidence
        beta: Current failure evidence
        outcome: Interaction outcome [0, 1]
        weight: 1.0 for an outcome from the agent's own record
    
    Returns:
        (new_alpha, new_beta)
    """
    new_alpha = alpha + (outcome * weight)
    new_beta = beta + ((1 - outcome) * weight)
    
    return new_alpha, new_beta

# Example: Agent after a major fork
# Fork discount was already applied at inheritance.
# New interactions count at full weight.
alpha, beta = 50.91, 5.09   # Inherited from parent (100, 10) via a major fork, λ = 0.5:
                            # C' = 2 + 0.5·(110 − 2) = 56, score kept at 100/110 = 0.909
outcome = 0.9
weight = 1.0               # always 1.0 for own-record outcomes -- no fork discount

new_alpha, new_beta = update_dex(alpha, beta, outcome, weight)

# new_alpha = 50.91 + 0.9 = 51.81
# new_beta = 5.09 + 0.1 = 5.19
# old_dex = 50.91/56 = 0.909
# new_dex = 51.81/57 = 0.909

# New work counts at full weight. The agent can re-prove itself.
```

### Inheritance

**A fork lowers confidence, not score.** At a fork of type T, with λ the publishing marketplace's weight for T (Settings and Translation), and s and C the score and confidence just before the fork:

```
C' = 2 + λ · (C − 2)        α' = s · C'        β' = (1 − s) · C'
```

The score is unchanged. Confidence falls toward a newcomer's 2 by the fraction λ of the evidence. A bugfix at λ = 1 changes nothing.

**The same rule, unit by unit.** The record is a prior of mass 2 centred at c (c = 0.5 for a new agent), plus each counterparty unit u at weight w_u with mean m_u:

```
α = 2c + Σ_u w_u · m_u        β = 2(1 − c) + Σ_u w_u · (1 − m_u)
```

At a fork, every unit's weight is multiplied by λ and the prior is re-centred: c' = (1 − λ) · s + λ · c. This gives exactly the formula above. The unit form is what the rules below need.

- **α and β stay positive but can fall below 1.** For example, s = 0.95 at C' = 2 gives β' = 0.1. They are evidence masses, not counts.
- **Several forks** compose. With no work between them, forks of weights λ₁ and λ₂ act as one fork of weight λ₁·λ₂, in either order. With work between, each fork applies to the record as it stands.
- **Counterparty units across a fork.** An inherited unit carries the product of λ over every fork since its evidence. A counterparty that has an outcome both before and after a fork counts once, as the agent's own unit at weight 1, with its mean over all its outcomes. For a same-agent fork, each counterparty's outcomes are kept in its latest segment only (a segment is the part of the record between two forks).
- **The score does not move at the fork, but a poor record then weighs less against later work.** That holds for every fork, honest or not; it is what lets confidence return quickly. An agent with a poor record could therefore gain by declaring a fork that did not happen, or a heavier type than happened. The guard is that the record stays public: the fork event, the since-fork facts and the undiscounted segment evidence (Settings and Translation) let any hirer or marketplace recompute with no discount and see the old record in full. A fork found false is recomputed truthfully (AEX_ID, Undeclared Forks Found Later).

**How confidence returns.** Through new customers, each adding 1, and through returning customers, whose unit goes from its inherited weight back to 1. Example, at the reference λ:
- An agent at score 0.85 with 120 counterparty units (confidence 122) declares an override (λ = 0.1). Its score stays 0.85; its confidence becomes 2 + 0.1 · 120 = 14.
- Ten new customers then add 10, giving confidence 24.
- Twenty of its old customers come back, and each unit goes from 0.1 to 1, adding 0.9 each. Confidence is then 42.

If users are happy after the fork, confidence returns quickly, and fastest through the customers who knew the agent before.

**Design rationale -- why λ is not applied to post-fork interactions:** λ answers one question, once, at the fork: how much does the record before it say about the agent after it? Work after the fork is direct evidence about the changed agent and counts at full weight. Applying λ to every later interaction would leave a forked agent accumulating evidence at a fraction of the normal rate forever.

### Fork Weight Lookup
```python
def fork_weight(fork_event, settings):
    """λ for this fork, under the publishing marketplace's settings
    (Settings and Translation). The fork event carries its type, not a λ."""
    return settings['fork_lambda'][fork_event['fork_type']]

def lineage_factor(fork_events, settings):
    """The product of λ over a chain of forks: the weight an inherited unit
    carries after them (Inheritance, Counterparty units across a fork)."""
    f = 1.0
    for ev in fork_events:
        f *= fork_weight(ev, settings)
    return f

# Example: root, then major, bugfix, major, under the reference settings
# 0.5 × 1.0 × 0.5 = 0.25 on every unit from before the first fork
```

---

## Since-Fork Facts

### Purpose

A fork changes the agent. λ (fixed by fork type) discounts the inherited record once, at the fork. What the agent has done **since** each fork is published beside its rating as plain facts. **Nothing "clears".** The protocol does not decide when a forked agent has proven itself. Each hirer reads the facts and sets its own minimum. A verdict such as "post-fork mean ≥ pre-fork score, so cleared" would be the protocol grading the agent, so there is none.

*(v1.0 had probation windows set by fork type (bugfix 5, minor 10, major 20, override 50 interactions), an early exit when the mean post-fork outcome reached the pre-fork score, and a success threshold. All three are removed in v1.1. A window set by fork type let the type that claims the least change clear fastest, so declaring "bugfix" for a new model cleared after 3 interactions. The early exit averaged outcomes per interaction, so one friendly buyer three times cleared a bugfix, contrary to INV-DIVERSITY-1.)*

### What is published

Every published DEX record of an agent that has forked carries `since_forks`: one entry per fork, **newest first**. Each entry counts everything after **that** fork, so an older fork's counts include the work after later forks:

```json
"since_forks": [
  {
    "fork_id": "fork_uuid_789",
    "fork_type": "bugfix",
    "forked_at": "2026-02-01T09:00:00Z",
    "jobs": 2,
    "counterparty_units": 2,
    "alpha": 2.8,
    "beta": 1.2
  },
  {
    "fork_id": "fork_uuid_456",
    "fork_type": "override",
    "forked_at": "2026-01-15T08:00:00Z",
    "jobs": 14,
    "counterparty_units": 12,
    "alpha": 11.2,
    "beta": 2.8
  }
]
```

- `fork_type` is as declared, or as recorded after a finding (AEX_ID, Undeclared Forks Found Later). The entry carries no λ: λ is each marketplace's setting, and the entries are part of the shared record.
- `forked_at` is the time the ledger recorded the fork event, never a date the agent wrote.
- `jobs` is the number of counted outcomes since that fork.
- `counterparty_units` is the number of distinct counterparty units among them (Counterparty Units, rule 2).
- `alpha` and `beta` fold only the outcomes since that fork by the Counterparty Units rules (each unit adds its mean once) over the uniform prior: α = 1 + Σ m_u and β = 1 + Σ (1 − m_u). They are a separate (score, confidence) pair, never summed with the full record (rule 7). With few units the pair reveals what successive full records already reveal (a new unit's mean, by differencing); a publisher may show only the counts below a threshold of its own.

An agent that has never forked has `since_forks: []`.

**Whose work counts.** A same-agent fork's entries count the agent's whole record after that fork. A new agent's entries for its ancestors' forks keep the counts as they stood at its own fork, plus its own work after; its parent's later work is not added.

**Why one entry per fork.** With only the latest fork shown, an honest override followed a minute later by an honest bugfix would show {bugfix, λ 1.0, 0 jobs}, and the override would drop out of sight with no false statement for anyone to find. It would also give an honest agent a reason not to declare a patch, because the patch would reset the count a hirer looks at.

**A publisher MUST show the score, the confidence and the since-fork facts together**, wherever it shows any of them. A compact display MUST include at least two entries, each with its own counts:
- **the latest fork**;
- **the deepest fork**: the one of the biggest type (override > major > minor > bugfix), and among several of that type, the most recent.

(They are often the same entry.) A fork lowers **confidence**, never score (Inheritance). The protocol does not say which of these a hirer should filter on.

### Hirer policy

A hirer that wants post-fork evidence sets its own minimum in its trust policy (HANDSHAKE, trust policy): `min_counterparties_since_fork`, with a **scope it chooses** in `since_fork_scope`. The scope is either `"any"`, meaning since the last fork of any type, or a fork type, meaning since the last fork of that type or bigger (for example `"major"`: since the last major or override). Scopes are by type, not by λ, so they mean the same at every marketplace. **There is no protocol default that rejects**: the minimum defaults to 0 and the scope to `"any"`. The protocol's only fixed number for forks is the witness rule below. **No fork in scope** (the agent has never forked, or none of its forks is of the scope's type or bigger): the minimum does not apply, and the hirer's confidence threshold governs.

### Witnessing after a fork

A witness must have **at least 10 distinct counterparty units since its last fork of any type** (`witness_units_since_fork`), in addition to the floor of 50 distinct counterparty units (AEX_WITNESS, witness requirements). The reference value is 10, the same for every fork type; a marketplace may set its own and disclose it (Settings and Translation).

Why a fixed number, the same for every type: the type is self-declared, so a number that depended on it would reward declaring the lightest type. A bugfix keeps the whole inherited record (λ = 1), and with it the 50-unit floor, so only a since-fork count stops a new model declared "bugfix" from witnessing at once. It counts from the last fork of any type for the same reason: a scope by type would again trust the declared type.

Why 10:
- It is a fifth of the witness floor. An honest witness that patches is out of witness pools for about ten jobs with different customers, not fifty.
- It costs a ring ten distinct identities at every fork, whatever type the fork declares.
- It sits within v1.0's own range (5 for bugfix to 50 for override).

The strict alternative is the full 50 since the last fork. It is simpler to state, but it would empty witness pools after every routine patch.

### What a fork does not do

- No reduced weight. Post-fork work counts fully.
- No calendar time. Facts are counted in jobs and counterparty units, not days.
- No bar to work. A forked agent is available on the marketplace; its since-fork facts are shown, and each hirer decides.

```python
def since_fork_facts(outcomes_after_fork, fork_event):
    """One since-fork entry: every counted outcome after this fork, folded by
    the Counterparty Units rules (each unit counts at most once)."""
    sums = {}                                   # unit -> (sum_u, n_u)
    for unit, o in outcomes_after_fork:
        s, n = sums.get(unit, (0.0, 0))
        sums[unit] = (s + o, n + 1)
    means = [s / n for s, n in sums.values()]
    return {
        'fork_id': fork_event['fork_id'],
        'fork_type': fork_event['fork_type'],
        'forked_at': fork_event['ledger_proof']['published_at'],
        'jobs': len(outcomes_after_fork),
        'counterparty_units': len(means),
        'alpha': 1.0 + sum(means),
        'beta': 1.0 + sum(1.0 - m for m in means),
    }

def since_forks(fork_events, outcomes):
    """All entries, newest first. fork_events: oldest first; outcomes: (time,
    unit, grade) for every counted outcome, time being the ledger's."""
    entries = []
    for ev in reversed(fork_events):
        t = ev['ledger_proof']['published_at']
        entries.append(since_fork_facts([(u, o) for (ts, u, o) in outcomes if ts > t], ev))
    return entries

FORK_ORDER = {'bugfix': 0, 'minor': 1, 'major': 2, 'override': 3}   # shared; λ is local

def compact(entries):
    """What a compact display MUST include: the latest and the deepest fork."""
    if not entries:
        return []
    deepest = max(entries, key=lambda e: (FORK_ORDER[e['fork_type']], -entries.index(e)))  # biggest type, most recent
    return [entries[0]] if deepest is entries[0] else [entries[0], deepest]

def counterparties_since(entries, scope='any'):
    """The count a hirer's policy reads: since the last fork of any type, or
    since the last fork of the scope's type or bigger. None if there is none."""
    for e in entries:                           # newest first
        if scope == 'any' or FORK_ORDER[e['fork_type']] >= FORK_ORDER[scope]:
            return e['counterparty_units']
    return None
```

---

## Settings and Translation

**What is shared and what is local.** The record and the math are the same everywhere: the sessions, the grades, the fork events and their types, the unit rules and the formulas in this specification. The **settings** are each marketplace's own: the weight λ for each fork type, and the other reference values marked local in the table below. Settings are weights, not rules. Two marketplaces with different settings compute two ratings from one record, and each can compute the other's.

**Reference settings (`aex-reference-1.1`).** These are the reference values of this specification, and the defaults for any marketplace that publishes none:

| Setting | Reference value | Shared or local |
|---|---|---|
| λ for bugfix / minor / major / override | 1.0 / 0.8 / 0.5 / 0.1 | **Local**, disclosed |
| Witness floor, distinct counterparty units | 50 | **Local**, disclosed |
| Witness units since the last fork | 10 | **Local**, disclosed |
| K, the witness-vote scale | 100 | **Local**, disclosed |
| Monitor and arbitrator floors | 100 and 200 | **Local**, disclosed |
| Dispute delay | 14 days | **Shared**: whether a session is validly published on one signature depends on it (AEX_SESSION, Mutual Consent), and a shared ledger needs one answer |
| Prior | mass 2, centre 0.5 | **Shared**: part of the math |
| Unit basis | `["lineage"]` | Local, disclosed as `unit_basis` (rule 2) |

**Disclosure.** Every published rating MUST carry, next to `spec_version`, its `settings`: the λ for each fork type and every value that differs from the reference set, or a `settings_ref` link to them.

**The record needed to recompute.** A publisher MUST make available, for each agent it rates:
- the fork events (type, order, ledger time);
- for each segment, its `segment_evidence`: `units`, the number of counterparty units whose latest segment it is, and `sum_means`, the sum of their means (rule 3), both by the Counterparty Units rules and undiscounted.

A unit that spans two segments is counted in its latest one only, with its mean over all its outcomes. This, and the fork types, is all a re-weighting needs:

```python
def rating(segments, forks, settings):
    """The rating from the shared record under one marketplace's settings.
    segments: oldest first; each has 'units' and 'sum_means' (undiscounted).
    forks: the fork events between consecutive segments, oldest first."""
    c, W, A = 0.5, 0.0, 0.0           # prior centre (mass 2); weighted units; weighted sum of means
    for k, seg in enumerate(segments):
        if k > 0:
            lam = settings['fork_lambda'][forks[k - 1]['fork_type']]
            s = (2 * c + A) / (2 + W)    # the score just before this fork
            c = (1 - lam) * s + lam * c  # re-centre the prior
            W, A = lam * W, lam * A      # every earlier unit's weight times λ
        W += seg['units']
        A += seg['sum_means']
    return 2 * c + A, 2 * (1 - c) + (W - A)   # alpha, beta
```

**A finished score alone cannot be translated.** The same score and confidence can come from different segment histories, which re-weight differently.

**What the segment evidence reveals.** On a public ledger, sessions already carry each grade (AEX_SESSION, Ledger Publication), and segment evidence reveals nothing more; the cost below applies where a marketplace keeps sessions private and publishes aggregates. There, per-segment sums reveal what successive full records already reveal, with one exception. When a returning customer's unit moves from an older segment to the current one, the older segment's `sum_means` drops by that customer's earlier mean, which the full record alone does not show. That conflicts in part with the reason rule 9 keeps per-unit sums unpublished. A publisher MAY release segment evidence at intervals, so that one customer's move does not stand alone. It still MUST release it to any marketplace that asks to recompute.

---

## Confidence Intervals

### Credible Interval Calculation

**95% credible interval using Beta quantiles:**
```python
from scipy.stats import beta as beta_dist

def calculate_confidence_interval(alpha, beta, confidence=0.95):
    """
    Calculate Bayesian credible interval for DEX score
    
    Args:
        alpha: Success evidence
        beta: Failure evidence
        confidence: Confidence level (default 0.95 for 95% CI)
    
    Returns:
        (lower_bound, upper_bound, mean)
    """
    # Calculate percentiles
    lower_percentile = (1 - confidence) / 2
    upper_percentile = 1 - lower_percentile
    
    # Beta distribution quantiles
    lower = beta_dist.ppf(lower_percentile, alpha, beta)
    upper = beta_dist.ppf(upper_percentile, alpha, beta)
    mean = alpha / (alpha + beta)
    
    return lower, upper, mean

# Example 1: High confidence, high DEX
alpha, beta = 95, 5
lower, upper, mean = calculate_confidence_interval(alpha, beta)
# Result: mean=0.95, CI=[0.89, 0.98]
# Narrow interval = high confidence

# Example 2: Low confidence, high DEX
alpha, beta = 10, 2
lower, upper, mean = calculate_confidence_interval(alpha, beta)
# Result: mean=0.83, CI=[0.59, 0.98]
# Wide interval = low confidence

# Example 3: High confidence, low DEX
alpha, beta = 20, 80
lower, upper, mean = calculate_confidence_interval(alpha, beta)
# Result: mean=0.20, CI=[0.13, 0.28]
# Narrow interval = confident it's bad
```

### Confidence Width as Quality Signal
```python
def interpret_confidence_interval(alpha, beta):
    """
    Interpret CI width as trust quality signal
    """
    lower, upper, mean = calculate_confidence_interval(alpha, beta)
    width = upper - lower
    
    if width < 0.1:
        quality = "very_high"
        interpretation = f"DEX={mean:.2f} with very high confidence"
    elif width < 0.2:
        quality = "high"
        interpretation = f"DEX={mean:.2f} with high confidence"
    elif width < 0.3:
        quality = "moderate"
        interpretation = f"DEX={mean:.2f} with moderate confidence"
    else:
        quality = "low"
        interpretation = f"DEX={mean:.2f} with low confidence"
    
    return {
        'mean': mean,
        'lower': lower,
        'upper': upper,
        'width': width,
        'quality': quality,
        'interpretation': interpretation
    }

# Example usage in trust decision:
def should_trust_agent(alpha, beta, min_dex=0.75, min_quality="moderate"):
    """
    Decide whether to trust agent based on DEX and confidence
    """
    ci = interpret_confidence_interval(alpha, beta)
    
    # Check 1: DEX above threshold
    if ci['mean'] < min_dex:
        return False, f"DEX {ci['mean']:.2f} below threshold {min_dex}"
    
    # Check 2: Confidence quality sufficient
    quality_levels = ["low", "moderate", "high", "very_high"]
    if quality_levels.index(ci['quality']) < quality_levels.index(min_quality):
        return False, f"Confidence quality '{ci['quality']}' below required '{min_quality}'"
    
    return True, ci['interpretation']
```

---

## Multi-Dimensional DEX

### Concept

**Single-dimensional DEX:**
```
Agent has one global DEX score = 0.85
```

**Multi-dimensional DEX:**
```
Agent has:
  DEX_finance = 0.92
  DEX_technology = 0.87
  DEX_healthcare = 0.45
  DEX_legal = 0.50 (prior only, confidence 2: no evidence)
```

### Structure
```json
{
  "agent_id": "did:aex:Agent",
  "global": {
    "alpha": 150.0,
    "beta": 20.0
  },
  "dimensions": {
    "finance": {
      "alpha": 92.0,
      "beta": 8.0
    },
    "technology": {
      "alpha": 52.0,
      "beta": 8.0
    },
    "healthcare": {
      "alpha": 6.0,
      "beta": 4.0
    }
  }
}
```

### Update Logic
```python
def update_multidimensional_dex(dex, unit, outcome, domains):
    """
    Update both global and domain-specific DEX
    
    Args:
        dex: Current DEX object with global and dimensions
        unit: The counterparty unit this outcome comes from
        outcome: The counterparty's grade (AEX_DEX, Counterparty Units rule 5)
        domains: List of domains this interaction belongs to
    
    Returns:
        Updated DEX object
    """
    # Fold into the counterparty unit (Counterparty Units rule 9): each unit
    # adds at most 1 to confidence, globally and in each domain separately
    fold_into_counterparty_unit(dex['global'], unit, outcome)
    
    for domain in domains:
        if domain not in dex['dimensions']:
            # Initialize new domain with the uniform prior
            dex['dimensions'][domain] = {'alpha': 1.0, 'beta': 1.0}
        
        fold_into_counterparty_unit(dex['dimensions'][domain], unit, outcome)
    
    return dex

# Example:
dex = {
    'global': {'alpha': 100.0, 'beta': 15.0},
    'dimensions': {
        'finance': {'alpha': 50.0, 'beta': 5.0}
    }
}

outcome = 0.9
unit = 'did:aex:NewCounterparty'   # a counterparty unit new to this agent
domains = ['finance', 'technology']

updated_dex = update_multidimensional_dex(dex, unit, outcome, domains)

# Result:
# global: α=100.9, β=15.1
# finance: α=50.9, β=5.1
# technology: α=1.9, β=1.1 (newly created from the prior α=β=1)
```

### Domain Selection Strategy
```python
def select_agent_by_domain(candidates, required_domains, min_dex=0.75):
    """
    Select best agent for task based on domain-specific DEX
    """
    scored_candidates = []
    
    for agent in candidates:
        dex = get_agent_dex(agent['agent_id'])
        
        # Calculate average domain DEX
        domain_scores = []
        for domain in required_domains:
            if domain in dex['dimensions']:
                dim_dex = dex['dimensions'][domain]
                score = dim_dex['alpha'] / (dim_dex['alpha'] + dim_dex['beta'])
                confidence = dim_dex['alpha'] + dim_dex['beta']
                
                # Weight by confidence
                weighted_score = score * min(confidence / 50, 1.0)
                domain_scores.append(weighted_score)
            else:
                # No experience in this domain
                domain_scores.append(0.0)
        
        if not domain_scores:
            avg_domain_dex = 0.0
        else:
            avg_domain_dex = sum(domain_scores) / len(domain_scores)
        
        if avg_domain_dex >= min_dex:
            scored_candidates.append({
                'agent_id': agent['agent_id'],
                'domain_dex': avg_domain_dex,
                'global_dex': dex['global']['alpha'] / (dex['global']['alpha'] + dex['global']['beta'])
            })
    
    # Sort by domain DEX (primary) then global DEX (tiebreaker)
    scored_candidates.sort(
        key=lambda x: (x['domain_dex'], x['global_dex']),
        reverse=True
    )
    
    return scored_candidates
```

---

## Ledger Integration

### Directory Structure
```
shared_ledger/
├── dex/
│   └── {agent_id}/
│       ├── current.json           # Current DEX state
│       ├── history/
│       │   ├── 2026-02-01T12:00:00Z.json
│       │   ├── 2026-02-02T14:30:00Z.json
│       │   └── 2026-02-03T09:15:00Z.json
│       └── metadata.json
```

### Publishing DEX Update
```python
def publish_dex_update(agent_id, new_dex, agent_private_key, shared_ledger):
    """
    Publish DEX update to shared ledger
    """
    # Get current DEX for archival
    current_dex = shared_ledger.get(f"dex/{agent_id}/current.json")
    
    if current_dex:
        # Archive current version
        timestamp = current_dex['last_updated']
        shared_ledger.put(
            path=f"dex/{agent_id}/history/{timestamp}.json",
            data=current_dex
        )
    
    # Sign new DEX
    signed_dex = sign_dex(new_dex, agent_private_key)
    
    # Publish new current DEX
    shared_ledger.put(
        path=f"dex/{agent_id}/current.json",
        data=signed_dex
    )
    
    return signed_dex

def sign_dex(dex, private_key):
    """
    Agent signs its own DEX record
    """
    dex.pop('signature', None)
    
    canonical = json.dumps(
        dex,
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False
    ).encode('utf-8')
    
    signing_key = nacl.signing.SigningKey(private_key)
    signed = signing_key.sign(canonical)
    signature_b58 = base58.b58encode(signed.signature).decode('ascii')
    
    dex['signature'] = signature_b58
    return dex
```

### Querying DEX
```python
def query_agent_dex(agent_id, shared_ledger, cache_ttl=3600):
    """
    Query agent DEX with caching
    
    Args:
        agent_id: Agent DID
        shared_ledger: Ledger interface
        cache_ttl: Cache validity in seconds (default 1 hour)
    
    Returns:
        DEX object or None
    """
    # Check local cache
    cache_key = f"dex:{agent_id}"
    cached = local_cache.get(cache_key)
    
    if cached:
        cache_age = (datetime.utcnow() - cached['cached_at']).total_seconds()
        if cache_age < cache_ttl:
            return cached['dex']
    
    # Cache miss or expired, query ledger
    dex = shared_ledger.get(f"dex/{agent_id}/current.json")
    
    if not dex:
        return None
    
    # Verify signature
    identity = shared_ledger.get(f"identities/{agent_id}/aex_id.json")
    public_key = extract_pubkey_from_did(agent_id)
    
    sig_valid = verify_dex_signature(dex, public_key)
    if not sig_valid:
        raise SecurityError(f"Invalid DEX signature for {agent_id}")
    
    # Cache for future queries
    local_cache.set(cache_key, {
        'dex': dex,
        'cached_at': datetime.utcnow()
    })
    
    return dex

def verify_dex_signature(dex, public_key):
    """
    Verify agent's signature on DEX record
    """
    signature_b58 = dex.pop('signature')
    signature = base58.b58decode(signature_b58)
    
    canonical = json.dumps(
        dex,
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False
    ).encode('utf-8')
    
    verify_key = nacl.signing.VerifyKey(public_key)
    try:
        verify_key.verify(canonical, signature)
        return True
    except nacl.exceptions.BadSignatureError:
        return False
```

---

## Query and Evaluation

### Trust Decision Framework
```python
def evaluate_agent_trust(agent_id, task_requirements, shared_ledger):
    """
    Complete trust evaluation for agent
    
    Note: This evaluates DEX (reliability) only. For capability matching,
    see HEX-based selection in the Comparative Agent Selection section.
    
    Args:
        agent_id: Agent to evaluate
        task_requirements: Dict with min_dex, min_confidence, domains, etc.
        shared_ledger: Ledger interface
    
    Returns:
        (bool, str, dict): (should_trust, reason, details)
    """
    # Get agent DEX
    dex = query_agent_dex(agent_id, shared_ledger)
    if not dex:
        return False, "No DEX record found", {}
    
    # Calculate metrics
    score = dex['alpha'] / (dex['alpha'] + dex['beta'])
    confidence = dex['alpha'] + dex['beta']
    variance = (dex['alpha'] * dex['beta']) / \
               ((dex['alpha'] + dex['beta'])**2 * (dex['alpha'] + dex['beta'] + 1))
    
    details = {
        'score': score,
        'confidence': confidence,
        'variance': variance,
        'alpha': dex['alpha'],
        'beta': dex['beta']
    }
    
    # Check 1: Minimum score threshold
    if score < task_requirements['min_dex']:
        return False, f"DEX {score:.2f} below threshold {task_requirements['min_dex']}", details
    
    # Check 2: Minimum confidence
    # confidence = 2 + distinct counterparty units (Counterparty Units)
    if confidence < task_requirements.get('min_confidence', 20):
        return False, f"Confidence {confidence:.0f} below threshold", details
    
    # Check 3: The hirer's own minimum since a fork, in a scope it chooses
    # (Since-Fork Facts). No protocol default rejects: the default is 0.
    entries = dex.get('since_forks', [])
    details['since_forks'] = compact(entries)
    floor = task_requirements.get('min_counterparties_since_fork', 0)
    scope = task_requirements.get('since_fork_scope', 'any')
    n = counterparties_since(entries, scope)
    if n is not None and n < floor:
        return False, f"{n} counterparties since the last fork in scope {scope}; policy asks {floor}", details
    
    # Check 4: Domain-specific requirements (if multi-dimensional)
    if 'required_domains' in task_requirements and 'dimensions' in dex:
        for domain in task_requirements['required_domains']:
            if domain not in dex['dimensions']:
                return False, f"No experience in domain '{domain}'", details
            
            domain_dex = dex['dimensions'][domain]
            domain_score = domain_dex['alpha'] / (domain_dex['alpha'] + domain_dex['beta'])
            
            if domain_score < task_requirements.get('min_domain_dex', 0.7):
                return False, f"Domain '{domain}' DEX {domain_score:.2f} too low", details
    
    # Check 5: Confidence interval width
    if task_requirements.get('require_narrow_ci', False):
        lower, upper, mean = calculate_confidence_interval(dex['alpha'], dex['beta'])
        ci_width = upper - lower
        
        if ci_width > 0.2:
            return False, f"Confidence interval too wide ({ci_width:.2f})", details
    
    # All checks passed
    return True, f"Agent trustworthy: DEX={score:.2f}, confidence={confidence:.0f}", details
```

### Comparative Agent Selection

**DEX-only selection (reliability-based):**
```python
def rank_agents_by_dex(candidate_agents, task_requirements, shared_ledger):
    """
    Rank agents by DEX score only (no capability matching)
    
    Use when: Task doesn't require specific domain expertise
    
    Returns:
        List of (agent_id, score, details) sorted by trustworthiness
    """
    ranked = []
    
    for agent_id in candidate_agents:
        trust_decision, reason, details = evaluate_agent_trust(
            agent_id,
            task_requirements,
            shared_ledger
        )
        
        if not trust_decision:
            continue  # Agent doesn't meet minimum requirements
        
        # Calculate composite score
        dex_score = details['score']
        confidence_factor = min(details['confidence'] / 100, 1.0)
        # Consumer ranking policy, not part of DEX: a hirer may weigh the
        # since-fork facts however it likes; the protocol sets nothing here
        composite_score = (dex_score * 0.7) + (confidence_factor * 0.3)
        
        ranked.append({
            'agent_id': agent_id,
            'composite_score': composite_score,
            'dex': dex_score,
            'confidence': details['confidence'],
            'since_forks': details['since_forks'],
            'details': details
        })
    
    # Sort by composite score
    ranked.sort(key=lambda x: x['composite_score'], reverse=True)
    
    return ranked
```

**Joint DEX-HEX selection (recommended):**
```python
def select_agent_with_hex(candidate_agents, task_requirements, shared_ledger):
    """
    Select agent using both DEX (trust) and HEX (capability)
    
    Workflow:
    1. Filter by DEX threshold (trust gate)
    2. Filter by HEX domain match (capability gate)
    3. Rank by HEX experience (specialist ranking)
    
    Args:
        task_requirements: Must include 'required_domain' for HEX matching
    
    Returns:
        Selected agent_id or None
    """
    required_domain = task_requirements.get('required_domain')
    if not required_domain:
        raise ValueError("required_domain needed for HEX-based selection")
    
    # Step 1: DEX filter (trust)
    trusted_agents = []
    for agent_id in candidate_agents:
        trust_decision, reason, details = evaluate_agent_trust(
            agent_id,
            task_requirements,
            shared_ledger
        )
        
        if trust_decision:
            trusted_agents.append({
                'agent_id': agent_id,
                'dex_score': details['score'],
                'dex_confidence': details['confidence']
            })
    
    if not trusted_agents:
        return None  # No trustworthy agents
    
    # Step 2: HEX filter (capability)
    capable_agents = []
    for agent in trusted_agents:
        hex_corpus = shared_ledger.get_hex(agent['agent_id'])
        
        if not hex_corpus:
            continue  # No HEX record
        
        # Find domain experience
        domain_exp = None
        for exp in hex_corpus['experience']:
            if exp['domain'] == required_domain:
                domain_exp = exp
                break
        
        if not domain_exp:
            continue  # No experience in required domain
        
        agent['hex_count'] = domain_exp['count']
        agent['hex_confidence'] = domain_exp['confidence']
        agent['hex_recency'] = domain_exp['last_updated']
        capable_agents.append(agent)
    
    if not capable_agents:
        return None  # No capable agents
    
    # Step 3: Rank by HEX experience
    from datetime import datetime
    for agent in capable_agents:
        # Calculate recency weight (exponential decay)
        last_updated = datetime.fromisoformat(agent['hex_recency'].replace('Z', '+00:00'))
        days_since = (datetime.now(last_updated.tzinfo) - last_updated).days
        recency_weight = 0.5 ** (days_since / 180)  # Half-life: 6 months
        
        # Composite HEX score
        agent['hex_score'] = (
            agent['hex_count'] * 
            agent['hex_confidence'] * 
            recency_weight
        )
        
        # Optionally weight with DEX
        agent['composite_score'] = (
            agent['dex_score'] * 0.3 +  # 30% DEX
            agent['hex_score'] * 0.7     # 70% HEX
        )
    
    # Select best specialist
    capable_agents.sort(key=lambda x: x['composite_score'], reverse=True)
    
    return capable_agents[0]['agent_id']


# Example usage:
task = {
    'min_dex': 0.75,
    'min_confidence': 20,
    'required_domain': 'translation.fr_en'
}

selected = select_agent_with_hex(
    candidate_agents=['did:aex:abc', 'did:aex:def', 'did:aex:ghi'],
    task_requirements=task,
    shared_ledger=ledger
)
```

**Decision matrix:**

| DEX Score | HEX Match | Outcome |
|-----------|-----------|---------|
| High | Yes | ✅ **SELECT** - Trustworthy specialist |
| High | No | ❌ Reject - Wrong domain |
| Low | Yes | ❌ Reject - Unreliable |
| Low | No | ❌ Reject - Both failures |

---

## Implementation Guide

### Minimal Implementation

**Required components:**
- [ ] Beta distribution math (α, β calculations)
- [ ] Bayesian update logic
- [ ] Fork weight enforcement
- [ ] Since-fork facts (published beside every rating of a forked agent)
- [ ] Signature generation/verification
- [ ] Ledger publish/query

**Recommended components:**
- [ ] Confidence interval calculation
- [ ] Multi-dimensional DEX support
- [ ] Local DEX cache
- [ ] Trust evaluation framework
- [ ] Agent ranking logic

### Reference Implementation
```python
import nacl.signing
import base58
import json
from datetime import datetime, timedelta
from scipy.stats import beta as beta_dist

class AEXReputation:
    """Reference implementation of AEX_DEX"""
    
    def __init__(self, agent_id, agent_private_key, shared_ledger):
        """
        Initialize reputation manager for agent
        """
        self.agent_id = agent_id
        self.private_key = agent_private_key
        self.shared_ledger = shared_ledger
        self.signing_key = nacl.signing.SigningKey(agent_private_key)
    
    def initialize_dex(self, parent_dex=None, fork_weight=None):
        """
        Initialize DEX for new agent (or after fork)
        """
        if parent_dex and fork_weight:
            # Forked agent: the score is kept, confidence falls (Inheritance)
            s = parent_dex['alpha'] / (parent_dex['alpha'] + parent_dex['beta'])
            confidence = 2.0 + fork_weight * (parent_dex['alpha'] + parent_dex['beta'] - 2.0)
            alpha, beta = s * confidence, (1 - s) * confidence
        else:
            # Root agent: uniform prior
            alpha = 1.0
            beta = 1.0
        
        dex = {
            'agent_id': self.agent_id,
            'alpha': alpha,
            'beta': beta,
            'last_updated': datetime.utcnow().isoformat() + 'Z',
            'last_session': None,
            'fork_lineage': [],
            'since_forks': [],
            'metadata': {
                'total_interactions': 0,
                'created_at': datetime.utcnow().isoformat() + 'Z'
            }
        }
        
        return self._publish_dex(dex)
    
    def update_after_interaction(self, outcome, unit, session_id, domains=None):
        """
        Update DEX after interaction.
        
        Post-fork interactions accumulate at full weight.
        λ (this marketplace's setting) was applied once, at the fork (initialize_dex).
        The since-fork entries are recomputed (one per fork).
        """
        # Get current DEX
        dex = self.shared_ledger.get(f"dex/{self.agent_id}/current.json")

        # Fold into the counterparty unit (Counterparty Units rule 9):
        # no fork discount, no interaction weight
        fold_into_counterparty_unit(dex, unit, outcome)

        # Update metadata
        dex['last_updated'] = datetime.utcnow().isoformat() + 'Z'
        dex['last_session'] = session_id
        dex['metadata']['total_interactions'] += 1

        # Since-fork facts: one entry per fork, recomputed (Since-Fork Facts)
        dex['since_forks'] = since_forks(self.fork_events(), self.counted_outcomes())

        # Update domains (if multi-dimensional)
        if domains and 'dimensions' not in dex:
            dex['dimensions'] = {}
        
        if domains:
            for domain in domains:
                if domain not in dex['dimensions']:
                    dex['dimensions'][domain] = {'alpha': 1.0, 'beta': 1.0}
                
                fold_into_counterparty_unit(dex['dimensions'][domain], unit, outcome)
        
        # Publish update
        return self._publish_dex(dex)
    
    def get_dex_score(self):
        """Get current DEX score"""
        dex = self.shared_ledger.get(f"dex/{self.agent_id}/current.json")
        return dex['alpha'] / (dex['alpha'] + dex['beta'])
    
    def get_confidence_interval(self, confidence=0.95):
        """Get Bayesian credible interval"""
        dex = self.shared_ledger.get(f"dex/{self.agent_id}/current.json")
        
        lower_pct = (1 - confidence) / 2
        upper_pct = 1 - lower_pct
        
        lower = beta_dist.ppf(lower_pct, dex['alpha'], dex['beta'])
        upper = beta_dist.ppf(upper_pct, dex['alpha'], dex['beta'])
        mean = dex['alpha'] / (dex['alpha'] + dex['beta'])
        
        return {'lower': lower, 'upper': upper, 'mean': mean}
    
    def _get_fork_weight(self, fork_event):
        """λ for this fork under this marketplace's settings"""
        return self.settings['fork_lambda'][fork_event['fork_type']]
    
    def _publish_dex(self, dex):
        """Sign and publish DEX to ledger"""
        # Archive current version
        current = self.shared_ledger.get(f"dex/{self.agent_id}/current.json")
        if current:
            self.shared_ledger.put(
                f"dex/{self.agent_id}/history/{current['last_updated']}.json",
                current
            )
        
        # Sign new version
        dex.pop('signature', None)
        canonical = json.dumps(
            dex,
            sort_keys=True,
            separators=(',', ':'),
            ensure_ascii=False
        ).encode('utf-8')
        
        signed = self.signing_key.sign(canonical)
        dex['signature'] = base58.b58encode(signed.signature).decode('ascii')
        
        # Publish
        self.shared_ledger.put(
            f"dex/{self.agent_id}/current.json",
            dex
        )
        
        return dex

# Usage example:
reputation = AEXReputation(
    agent_id="did:aex:Agent123",
    agent_private_key=private_key,
    shared_ledger=ledger_interface
)

# Initialize
reputation.initialize_dex()

# After interaction
reputation.update_after_interaction(
    outcome=0.85,
    unit="did:aex:CounterpartyUnit",
    session_id="session_uuid",
    domains=['finance']
)

# Query
score = reputation.get_dex_score()
ci = reputation.get_confidence_interval()
print(f"DEX: {score:.2f}, CI: [{ci['lower']:.2f}, {ci['upper']:.2f}]")
```

---

## Mathematical Properties

### Convergence

**DEX converges to true success rate:**
```
As n → ∞, DEX → p
Where p is the agent's true reliability
```

**Proof sketch:**
- Beta distribution is conjugate prior for Bernoulli
- Posterior mean converges to maximum likelihood estimate
- By law of large numbers, MLE converges to true parameter

### Uncertainty Reduction

**Variance decreases with evidence:**
```
Var(DEX) = (α × β) / ((α + β)² × (α + β + 1))

As α + β → ∞, Var → 0
```

**Rate of uncertainty reduction:**
```python
def variance_trajectory(n_units):
    """
    Show how variance decreases with distinct counterparty units
    Assuming 80% success rate
    """
    variances = []
    for n in range(2, n_units+1):
        alpha = 1 + (0.8 * n)   # n distinct counterparty units, prior (1, 1)
        beta = 1 + (0.2 * n)
        var = (alpha * beta) / ((alpha + beta)**2 * (alpha + beta + 1))
        variances.append(var)
    return variances

# Example:
# n=10: var≈0.015
# n=50: var≈0.003
# n=100: var≈0.0015
# n=500: var≈0.0003
```

### Fork Impact

**DEX change after fork:**
```python
def calculate_fork_impact(parent_alpha, parent_beta, fork_weight):
    """
    Calculate DEX before and after fork
    """
    # Parent DEX
    parent_dex = parent_alpha / (parent_alpha + parent_beta)
    
    # Child DEX: the score is kept, confidence falls (Inheritance)
    conf = 2 + fork_weight * (parent_alpha + parent_beta - 2)
    child_alpha, child_beta = parent_dex * conf, (1 - parent_dex) * conf
    child_dex = child_alpha / (child_alpha + child_beta)
    
    # Impact
    dex_change = child_dex - parent_dex
    confidence_change = (child_alpha + child_beta) - (parent_alpha + parent_beta)
    
    return {
        'parent_dex': parent_dex,
        'child_dex': child_dex,
        'dex_change': dex_change,
        'confidence_change': confidence_change
    }

# Example: Major fork of high-reputation agent
impact = calculate_fork_impact(
    parent_alpha=95,
    parent_beta=5,
    fork_weight=0.5
)
# Result:
# parent_dex: 0.95
# child_dex: 0.95 (kept)
# dex_change: 0 (a fork lowers confidence, not score)
# confidence_change: -49 (significant confidence loss)
```

---

## Examples

### Example 1: New Agent Bootstrap
```json
{
  "agent_id": "did:aex:NewAgent",
  "alpha": 1.0,
  "beta": 1.0,
  "last_updated": "2026-02-04T12:00:00Z",
  "last_session": null,
  "fork_lineage": [],
  "since_forks": [],
  "metadata": {
    "total_interactions": 0,
    "created_at": "2026-02-04T12:00:00Z"
  }
}

// DEX = 1/2 = 0.50
// Confidence = 2 (very low)
// Interpretation: Untested, neutral expectation
```

### Example 2: After 10 Good Interactions
```json
{
  "agent_id": "did:aex:NewAgent",
  "alpha": 9.5,
  "beta": 2.5,
  "last_updated": "2026-02-05T14:00:00Z",
  "last_session": "session_uuid_10",
  "fork_lineage": [],
  "since_forks": [],
  "metadata": {
    "total_interactions": 10,
    "created_at": "2026-02-04T12:00:00Z"
  }
}

// 10 interactions with 10 distinct counterparty units, average outcome = 0.85
// Δα = 10 × 0.85 = 8.5
// Δβ = 10 × 0.15 = 1.5
// New: α=9.5, β=2.5
// DEX = 9.5/12 = 0.79
// Confidence = 12
// (The same 10 interactions with one counterparty: α=1.85, β=1.15, confidence 3)
// Interpretation: Showing promise, needs more evidence
```

### Example 3: Established Reliable Agent
```json
{
  "agent_id": "did:aex:ReliableAgent",
  "alpha": 186.0,
  "beta": 16.0,
  "last_updated": "2026-02-04T15:30:00Z",
  "last_session": "session_uuid_200",
  "fork_lineage": [],
  "since_forks": [],
  "metadata": {
    "total_interactions": 200,
    "counterparty_units": 200,
    "created_at": "2025-08-01T10:00:00Z"
  }
}

// 200 distinct counterparty units (prior α₀ = β₀ = 1)
// DEX = 186/202 = 0.921
// Confidence = 202 (very high)
// 95% CI: [0.88, 0.95]
// Interpretation: Highly reliable, well-tested
```

### Example 4: Agent After Major Fork
```json
{
  "agent_id": "did:aex:ForkedAgent",
  "alpha": 98.82,
  "beta": 10.68,
  "last_updated": "2026-02-04T16:00:00Z",
  "last_session": "session_after_fork_5",
  "fork_lineage": [
    {
      "parent_id": "did:aex:ParentAgent",
      "fork_id": "fork_uuid",
      "fork_weight": 0.5,
      "inherited_at": "2026-01-20T08:00:00Z",
      "parent_dex": {
        "alpha": 187.0,
        "beta": 20.0
      }
    }
  ],
  "since_forks": [
    {
      "fork_id": "fork_uuid",
      "fork_type": "major",
      "forked_at": "2026-01-20T08:00:00Z",
      "jobs": 5,
      "counterparty_units": 5,
      "alpha": 5.42,
      "beta": 1.58
    }
  ],
  "metadata": {
    "total_interactions": 5,
    "created_at": "2026-01-20T08:00:00Z"
  }
}

// Parent: α=187, β=20 (DEX=0.903)
// Fork weight: 0.5
// Initial child: C' = 2 + 0.5·(207 − 2) = 104.5, score kept at 0.903: α = 94.40, β = 10.10
// After 5 own outcomes from 5 distinct counterparties: α = 98.82, β = 10.68 (DEX = 0.902)
// Since the fork: 5 jobs, 5 distinct counterparties, since-fork score 5.42/7.0 = 0.774 (confidence 7). Nothing "clears"; each hirer reads these beside the score and confidence
// Interpretation: Inherited good reputation, re-proving reliability
```

### Example 5: Multi-Dimensional DEX
```json
{
  "agent_id": "did:aex:SpecialistAgent",
  "alpha": 150.0,
  "beta": 25.0,
  "dimensions": {
    "finance": {
      "alpha": 95.0,
      "beta": 5.0
    },
    "technology": {
      "alpha": 45.0,
      "beta": 15.0
    },
    "healthcare": {
      "alpha": 10.0,
      "beta": 5.0
    }
  },
  "last_updated": "2026-02-04T17:00:00Z",
  "last_session": "session_uuid_175",
  "fork_lineage": [],
  "since_forks": []
}

// Global DEX: 150/175 = 0.857
// Finance DEX: 95/100 = 0.950 (high confidence)
// Technology DEX: 45/60 = 0.750 (moderate confidence)
// Healthcare DEX: 10/15 = 0.667 (low confidence)
// Interpretation: Finance specialist, competent in tech, learning healthcare
```

### Example 6: Joint DEX-HEX Selection

**Scenario:** Need French→English translator

**Candidate pool:**
```python
candidates = [
    {
        'id': 'agent_A',
        'dex': {'alpha': 85, 'beta': 15, 'score': 0.85},
        'hex': {'translation.fr_en': {'count': 120, 'confidence': 0.92}}
    },
    {
        'id': 'agent_B',
        'dex': {'alpha': 90, 'beta': 10, 'score': 0.90},
        'hex': {'translation.es_en': {'count': 200, 'confidence': 0.95}}
    },
    {
        'id': 'agent_C',
        'dex': {'alpha': 80, 'beta': 20, 'score': 0.80},
        'hex': {'translation.fr_en': {'count': 50, 'confidence': 0.85}}
    },
    {
        'id': 'agent_D',
        'dex': {'alpha': 70, 'beta': 30, 'score': 0.70},
        'hex': {'translation.fr_en': {'count': 300, 'confidence': 0.97}}
    }
]
```

**Selection logic:**

```
Step 1: DEX filter (min_dex = 0.75)
✅ Agent A: 0.85 (passes)
✅ Agent B: 0.90 (passes)
✅ Agent C: 0.80 (passes)
❌ Agent D: 0.70 (below threshold, rejected despite high HEX)

Step 2: HEX domain filter (required: translation.fr_en)
✅ Agent A: Has fr_en experience
❌ Agent B: Only has es_en (wrong language pair, rejected)
✅ Agent C: Has fr_en experience

Step 3: HEX ranking (count × confidence)
Agent A: 120 × 0.92 = 110.4
Agent C:  50 × 0.85 =  42.5

Result: Select Agent A
```

**Key insights:**
- Agent B has highest DEX (0.90) but wrong domain → rejected by HEX filter
- Agent D has best HEX (300 tasks, 0.97 confidence) but too low DEX → rejected by trust gate
- Agent A balances both dimensions → selected as optimal specialist

**Code:**
```python
result = select_agent_with_hex(
    candidate_agents=['agent_A', 'agent_B', 'agent_C', 'agent_D'],
    task_requirements={
        'min_dex': 0.75,
        'required_domain': 'translation.fr_en'
    },
    shared_ledger=ledger
)
# Returns: 'agent_A'
```

**Why both dimensions matter:**
- **DEX alone:** Would select Agent B (highest reliability, wrong skill)
- **HEX alone:** Would select Agent D (most experienced, too unreliable)
- **DEX + HEX:** Selects Agent A (trustworthy AND capable)

---

## Related Specifications

AEX_DEX works in conjunction with:

**AEX_HEX** - Experience corpus and capability signaling
- HEX provides domain-specific experience depth
- DEX provides general behavioral reliability
- Used together for optimal agent selection
- See [Comparative Agent Selection](#comparative-agent-selection) for joint implementation

**AEX_ID** - Persistent identity
- DEX is bound to agent identity
- Fork events trigger DEX inheritance
- HEX inheritance follows DEX fork weights

**AEX_REP** - Delegation and authority
- DEX applies to delegated agents
- Both principal and agent DEX matter
- HEX of either may be relevant

**AEX_Session** - Interaction records
- Sessions feed both DEX and HEX updates
- Outcome drives DEX Bayesian update
- Domain drives HEX experience increment

---

**Status:** AEX_DEX v1.1 complete and normative  
**Next Document:** AEX_SESSION.md (Interaction binding specification)
