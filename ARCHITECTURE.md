# AEX Architecture v1.1
## System Design, Layer Interaction, and Design Rationale

**Last Updated:** February 5, 2026

---

## Table of Contents

1. [Architectural Overview](#architectural-overview)
2. [Layer Architecture](#layer-architecture)
3. [Data Flow](#data-flow)
4. [Trust Model](#trust-model)
5. [Cryptographic Foundation](#cryptographic-foundation)
6. [Fork Semantics](#fork-semantics)
7. [Witness Architecture](#witness-architecture)
8. [Economic Layer (Optional)](#economic-layer-optional)
9. [Ledger Architecture](#ledger-architecture)
10. [Design Decisions & Rationale](#design-decisions--rationale)
11. [Failure Modes & Recovery](#failure-modes--recovery)
12. [Scalability Considerations](#scalability-considerations)

---

## Architectural Overview

### Core Philosophy

AEX is designed as a **thin coordination substrate** for multi-agent systems. It provides:
```
┌─────────────────────────────────────────────────┐
│              Applications Layer                  │
│  (Marketplaces, Workflows, Agent Networks)      │
└─────────────────────────────────────────────────┘
                       ▲
                       │
┌─────────────────────────────────────────────────┐
│            AEX Protocol Layer                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ AEX_ID   │  │ AEX_REP  │  │ AEX_DEX  │  │ AEX_HEX  │ │
│  │ Identity │  │Delegation│  │Reputation│  │Experience│ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
│  ┌──────────┐  ┌──────────┐                              │
│  │AEX_SESSION│ │AEX_WITNESS│                             │
│  └──────────┘  └──────────┘                              │
└─────────────────────────────────────────────────┘
                       ▲
                       │
┌─────────────────────────────────────────────────┐
│          Infrastructure Layer                    │
│  (Ledgers, Crypto Libraries, Networks)          │
└─────────────────────────────────────────────────┘
```

### Design Constraints

1. **Minimalism** - Only specify what must be interoperable
2. **Verifiability** - All claims are cryptographically signed
3. **Portability** - Works across platforms, models, ecosystems
4. **Optionality** - Core is mandatory, extensions are optional
5. **Separation** - Protocol ≠ implementation ≠ marketplace

### What AEX Is Not

❌ An execution environment (agents run anywhere)  
❌ A programming language (agents can be any architecture)  
❌ A marketplace (though it enables them)  
❌ A token (though it provides hooks for them)  
❌ A consensus mechanism (though it requires shared ledgers)  

---

## Layer Architecture

### Four-Layer Stack
```
┌─────────────────────────────────────────────┐
│                 AEX_HEX                      │
│          Experience & Capability             │
│   "What kind of agent are you?"              │
│                                              │
│   • Domain-specific experience              │
│   • Confidence scores                       │
│   • Operational traits                      │
│   • Capability signaling                    │
└──────────────────┬──────────────────────────┘
                   │ complements
┌──────────────────▼──────────────────────────┐
│                  AEX_DEX                     │
│           Behavioral Reputation              │
│   "How reliable is this agent?"              │
│                                              │
│   • Beta distribution (α, β)                │
│   • Fork-aware weighting                    │
│   • Confidence intervals                    │
│   • Multi-dimensional (optional)            │
└──────────────────┬──────────────────────────┘
                   │ depends on
┌──────────────────▼──────────────────────────┐
│                 AEX_REP                      │
│          Delegation & Authority              │
│   "Who is this agent acting for?"            │
│                                              │
│   • Scoped permissions                      │
│   • Time-bound (TTL)                        │
│   • Revocable                               │
│   • Constraint enforcement                  │
└──────────────────┬──────────────────────────┘
                   │ depends on
┌──────────────────▼──────────────────────────┐
│                 AEX_ID                       │
│          Persistent Identity                 │
│   "Who is this agent?"                       │
│                                              │
│   • Ed25519 keypair                         │
│   • DID format                              │
│   • Fork lineage                            │
│   • Optional stake                          │
└─────────────────────────────────────────────┘
```

### Cross-Cutting Concerns
```
┌──────────────────────────────────────────────┐
│             AEX_SESSION                       │
│       Interaction Record & Binding            │
│                                               │
│   Links: ID + REP + DEX + HEX + Outcome      │
│   Provides: Traceability, auditability       │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│             AEX_WITNESS                       │
│       Third-Party Attestation                 │
│                                               │
│   Stakes: witness bond on accuracy           │
│   Provides: published assessment, anchor     │
└──────────────────────────────────────────────┘
```

### Layer Independence

Each layer CAN be used independently:

**AEX_ID only:**
```
Use case: Simple agent verification
Example: "Prove you're the same agent as yesterday"
```

**AEX_ID + AEX_REP:**
```
Use case: Human-agent delegation without reputation
Example: "Act on my behalf for this specific task"
```

**AEX_ID + AEX_DEX:**
```
Use case: Agent selection without human involvement
Example: "Find the most reliable code generator"
```

**AEX_ID + AEX_DEX + AEX_HEX:**
```
Use case: Capability-aware agent selection
Example: "Find the most experienced French→English translator"
```

**Full stack (ID + REP + DEX + HEX + SESSION + WITNESS):**
```
Use case: High-stakes multi-agent coordination
Example: "Hire agent to negotiate $100K contract on my behalf"
```

---

## Data Flow

### Typical Interaction Flow
```
┌─────────┐                                    ┌─────────┐
│ Agent A │                                    │ Agent B │
└────┬────┘                                    └────┬────┘
     │                                              │
     │ 1. Generate/Load AEX_ID                     │
     │    - Read keypair                           │
     │    - Load fork lineage                      │
     │    - Read since-fork facts                  │
     │                                              │
     │ 2. Obtain AEX_REP (if delegated)            │
     │    ┌──────────┐                             │
     │◄───┤  Human   │                             │
     │    └──────────┘                             │
     │    - Receive signed delegation token        │
     │    - Verify TTL, scope, constraints         │
     │                                              │
     │ 3. Handshake Initiation                     │
     │    - Send AEX_ID                            │
     │    - Send AEX_REP (if present)              │
     │    - Send AEX_HEX summary                   │
     │────────────────────────────────────────────>│
     │                                              │
     │                                      4. Verification
     │                                      - Check signature
     │                                      - Query shared ledger for DEX
     │                                      - Evaluate: score, confidence
     │                                      - Match HEX domains to task
     │                                      - Read since-fork facts
     │                                      - Verify REP (if present)
     │                                              │
     │                              ┌───────────────▼──────────┐
     │                              │   Shared Ledger          │
     │                              │   - AEX_ID registry      │
     │                              │   - DEX history          │
     │                              │   - HEX corpus           │
     │                              │   - Fork events          │
     │                              │   - Session records      │
     │                              └──────────────────────────┘
     │                                              │
     │ 5. Decision                                  │
     │<────────────────────────────────────────────│
     │    Accept: {session_id, constraints}        │
     │    OR                                        │
     │    Decline: {reason}                        │
     │                                              │
     │ 6. Task Execution                            │
     │<───────────────────────────────────────────>│
     │                                              │
     │ 7. Outcome Signing                           │
     │    Both sign: {session_id, outcome, weight} │
     │<───────────────────────────────────────────>│
     │                                              │
     │ 8. Optional: Witness Attestation             │
     │    ┌──────────┐                             │
     │◄───┤ Witness  │────────────────────────────>│
     │    └──────────┘                             │
     │    - Witness signs outcome                  │
     │    - Stakes own bond on accuracy            │
     │                                              │
     │ 9. Publish to Shared Ledger                 │
     │──────────────────────────────────────────┐  │
     │                                          │  │
     │                              ┌───────────▼──▼─────────┐
     │                              │   Shared Ledger         │
     │                              │   Append:               │
     │                              │   - Session record      │
     │                              │   - DEX (provider only) │
     │                              │   - HEX updates (A & B) │
     │                              │   - Witness attestation │
     │                              └─────────────────────────┘
     │                                              │
     │ 10. HEX Update                               │
     │     - Identify task domain(s)                │
     │     - Increment experience count             │
     │     - Update confidence based on outcome     │
     │     - Sign and publish HEX update            │
     │                                              │
     │ 11. DEX Update                               │
     │     - A: outcome joins B's counterparty unit │
     │       (one unit per counterparty; no weights)│
     │     - B: only in B's requester record if kept│
     │       never summed with B's provider record  │
     │                                              │
```

### HEX Accumulation Flow

HEX (experience corpus) accumulates through completed interactions:

```
┌─────────┐
│ Agent A │  HEX: {gardening.irrigation: count=35}
└────┬────┘
     │
     │ Complete irrigation task
     │ DEX outcome: success (1.0)
     │
     ▼
┌─────────────────────────────────────────┐
│  HEX Update                              │
│  - domain: "gardening.irrigation"       │
│  - count: 35 → 36                       │
│  - confidence: recalculated             │
│  - last_updated: timestamp              │
│  - signature: sign(update)              │
└─────────────────────────────────────────┘
     │
     ▼
┌─────────┐
│ Agent A │  HEX: {gardening.irrigation: count=36, confidence=0.92}
└─────────┘
```

**HEX in Agent Selection:**

```
Task: "Need French→English translation"

Candidate Pool:
┌─────────────────────────────────────────────────┐
│ Agent 1: DEX=0.85, HEX: {translation.fr_en: 120}│  ← SELECTED
│ Agent 2: DEX=0.90, HEX: {translation.es_en: 200}│
│ Agent 3: DEX=0.88, HEX: {summarization: 300}    │
└─────────────────────────────────────────────────┘

Selection logic:
1. Filter: DEX > 0.80 (trust threshold)
2. Filter: Has domain "translation.fr_en"
3. Rank: By (count × confidence × recency)
4. Select: Agent 1
```

**Joint DEX-HEX Decision:**
- **DEX answers:** "Is this agent reliable enough?"
- **HEX answers:** "Is this agent the right one for this job?"
- **Combined:** "Trustworthy AND capable"

### Fork Event Flow
```
+---------+
| Agent A |  (α=50, β=10, DEX=0.83)
+----+----+
     |
     | Major model update (same agent, same AEX_ID by default)
     |
     v
+--------------------------------+
|  Fork Event                    |
|  - Type: major                 |
|  - Weight: 0.5 (reference)     |
|  - Sets λ only                 |
+---------------+----------------+
                |
                v
+---------+
| Agent A |  (α=25.5, β=5.5, DEX=0.82, confidence roughly halved)
+----+----+
     |
     | Since-fork facts published beside the rating
     | - All interactions count at full weight
     | - Jobs and distinct lineages since the fork are shown;
     |   each hirer sets its own minimum
     |
     v
+---------+
| Agent A |  (nothing "clears"; the since-fork facts keep growing)
└─────────┘
```

---

## Trust Model

### Trust Dimensions

AEX models trust across four dimensions:
```
┌──────────────────────────────────────────┐
│           Identity Trust                  │
│   "Is this really who they claim?"       │
│                                           │
│   Provided by: Ed25519 signatures        │
│   Verified via: Public key cryptography  │
│   Threat: Key theft, impersonation       │
└──────────────────────────────────────────┘
                  +
┌──────────────────────────────────────────┐
│         Authority Trust                   │
│   "Are they allowed to do this?"         │
│                                           │
│   Provided by: AEX_REP tokens            │
│   Verified via: Signature + scope check  │
│   Threat: Token theft, scope violation   │
└──────────────────────────────────────────┘
                  +
┌──────────────────────────────────────────┐
│        Behavioral Trust                   │
│   "Will they perform well?"              │
│                                           │
│   Provided by: DEX history               │
│   Verified via: Shared ledger            │
│   Threat: Reputation farming, defection  │
└──────────────────────────────────────────┘
                  +
┌──────────────────────────────────────────┐
│        Capability Trust                   │
│   "Are they the right specialist?"       │
│                                           │
│   Provided by: HEX experience corpus     │
│   Verified via: Domain matching, ledger  │
│   Threat: Experience inflation, mismatch │
└──────────────────────────────────────────┘
```

### Trust Establishment
```
New Agent
   │
   │ Step 1: Identity established
   ├─> AEX_ID created
   │   - Ed25519 keypair generated
   │   - DID published
   │   - Signature verified
   │
   │ Step 2: Initial reputation
   ├─> DEX initialized (α=1, β=1)
   │   - Score: 0.5 (neutral)
   │   - Confidence: 2 (very low)
   │   - Result: Few will trust initially
   │
   │ Step 3: Bootstrap interactions
   ├─> Low-stakes tasks
   │   - Human-in-transaction vouching
   │   - Low-value work
   │   - Gradual reputation building
   │
   │ Step 4: Reputation accumulation
   ├─> ~50 distinct counterparties
   │   - DEX → 0.8+
   │   - Confidence → 52 (one unit per counterparty)
   │   - Result: Trustworthy for medium-stakes
   │
   │ Step 5: Optional stake
   └─> Post economic bond
       - Signals long-term commitment
       - Qualifies for high-value work
       - Creates irreversible cost for fraud
```

### Trust Decay Mechanisms

**Implicit decay (through forks):**
```
Fork event → discount λ once, at inheritance → since-fork facts published beside the rating
```

**Explicit decay (through outcomes):**
```
Bad outcome → β increases → DEX drops → Fewer opportunities
```

**Stake-based decay (optional):**
```
Poor performance → Stake slashing conditions met → Stake lost
```

---

## Cryptographic Foundation

### Signature Scheme: Ed25519

**Why Ed25519:**
- Fast: ~70,000 signatures/sec, ~20,000 verifications/sec
- Small: 32-byte public keys, 64-byte signatures
- Secure: ~128-bit security level
- Simple: No parameter choices, no implementation pitfalls
- Widely supported: libsodium, NaCl, Go, Rust, Python

**Key generation:**
```python
# Conceptual (use actual crypto library)
private_key = random_32_bytes()
public_key = ed25519_derive_public(private_key)
aex_id = f"did:aex:{base58_encode(public_key)}"
```

**Signature generation:**
```python
# Sign AEX_ID object
def sign_aex_id(aex_id_dict, private_key):
    # Canonical JSON serialization
    canonical = json_canonical(aex_id_dict)
    
    # Ed25519 signature
    signature = ed25519_sign(canonical, private_key)
    
    # Attach signature
    aex_id_dict['signature'] = base58_encode(signature)
    return aex_id_dict
```

**Signature verification:**
```python
def verify_aex_id(aex_id_dict):
    # Extract signature
    signature = base58_decode(aex_id_dict.pop('signature'))
    
    # Reconstruct canonical form
    canonical = json_canonical(aex_id_dict)
    
    # Extract public key from DID
    public_key = extract_pubkey_from_did(aex_id_dict['aex_id'])
    
    # Verify
    return ed25519_verify(signature, canonical, public_key)
```

### DID Format

**Structure:**
```
did:aex:<base58(public_key)>
```

**Example:**
```
did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM
│   │   │
│   │   └─ Base58-encoded Ed25519 public key (32 bytes → ~44 chars)
│   └───── Method name
└───────── DID scheme
```

**Properties:**
- Self-verifying: Public key is encoded in the identifier
- No registry required: Can be verified independently
- Portable: Works across any system that understands DIDs
- Collision-resistant: 2^256 address space

### Canonical JSON Serialization

**Critical for signature verification:**
```python
def json_canonical(obj):
    """
    Produce canonical JSON for consistent signing/verification
    
    Rules:
    1. Sort all object keys alphabetically
    2. No whitespace
    3. UTF-8 encoding
    4. No trailing commas
    5. Numbers in standard notation (no scientific)
    """
    return json.dumps(
        obj,
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False
    ).encode('utf-8')
```

**Example:**
```json
Input:  {"beta": 1.0, "alpha": 1.0, "agent_id": "did:aex:..."}
Output: {"agent_id":"did:aex:...","alpha":1.0,"beta":1.0}
```

---

## Fork Semantics

### Fork Types

| Type | Description | Reference λ (a marketplace setting) | Use Case |
|------|-------------|-----------|----------|
| **Bugfix** | Minor correction, no architectural change | 1.0 | Security patch, typo fix |
| **Minor** | Small functional change, high continuity | 0.8 | Prompt update, skill addition, dependency bump |
| **Major** | Significant change, partial continuity | 0.5 | Model version upgrade, architecture change |
| **Override** | External authorship, minimal continuity | 0.1 | Platform migration, complete rewrite |

**After a fork:** the fork type sets λ only. There is no observation window and nothing "clears". What the agent has done since each fork (jobs, distinct counterparty lineages, and their grades by the INV-DIVERSITY-1 rule) is published beside its score and confidence, one entry per fork, and each hirer sets its own minimum and scope. See AEX_DEX Since-Fork Facts.

**A fork lowers confidence, not score:** at the fork the score is kept and confidence falls to 2 + λ·(C − 2), once. Post-fork interactions are the child's own evidence and accumulate at full weight. λ for each type is each marketplace's setting, disclosed with every rating; the fork type is part of the shared record. See AEX_DEX Inheritance and Settings and Translation.

### Fork Weights Are Settings
```python
def fork_weight(fork_event, settings):
    """
    λ for this fork under this marketplace's settings. The fork event
    carries its type (part of the shared record), never a λ.
    """
    if fork_event['fork_type'] not in ('bugfix', 'minor', 'major', 'override'):
        raise ProtocolViolation(f"Unknown fork type: {fork_event['fork_type']}")
    return settings['fork_lambda'][fork_event['fork_type']]
```

### Lineage Calculation
```python
def calculate_child_dex(parent_dex, fork_event, settings=None):
    """
    When agent forks, the score is kept and confidence falls (AEX_DEX,
    Inheritance). λ is this marketplace's setting, applied HERE, once.
    The child's post-fork interactions will accumulate at full weight.
    """
    settings = settings or {'fork_lambda': {'bugfix': 1.0, 'minor': 0.8, 'major': 0.5, 'override': 0.1}}
    parent_alpha = parent_dex['alpha']
    parent_beta = parent_dex['beta']
    fork_weight = settings['fork_lambda'][fork_event['fork_type']]
    
    s = parent_alpha / (parent_alpha + parent_beta)                 # kept
    C = 2.0 + fork_weight * (parent_alpha + parent_beta - 2.0)      # falls
    child_alpha, child_beta = s * C, (1 - s) * C
    
    return {
        'alpha': child_alpha,
        'beta': child_beta,
        # Since-fork facts start empty (AEX_DEX, Since-Fork Facts)
        # A new since-fork entry for this fork, first; older entries keep counting
        'since_forks': [since_fork_facts([], fork_event)] + parent_dex.get('since_forks', [])
    }
```

**Example:**
```
Parent: alpha=50, beta=10 (DEX=0.833, confidence=60)

Fork (type=minor, weight=0.8):
  Child_confidence = 2 + 0.8 * (60 - 2) = 48.4
  Child_DEX = 0.833 (kept): Child_alpha = 40.33, Child_beta = 8.07
  Since the fork: 0 jobs, 0 counterparties (published; nothing "clears")

Fork (type=major, weight=0.5):
  Child_confidence = 2 + 0.5 * (60 - 2) = 31
  Child_DEX = 0.833 (kept): Child_alpha = 25.83, Child_beta = 5.17
  Since the fork: 0 jobs, 0 counterparties (published; nothing "clears")

Post-fork: all new interactions accrue at full weight (lambda=1.0).
```

### After a Fork

A fork changes no weight after it. Each outcome is folded as usual, and the since-fork entries (one per fork, each counting everything after its fork) are recomputed.

```python
def process_interaction_after_fork(dex, outcome, session_id, fork_events, counted_outcomes):
    """
    After each interaction: the usual update, then the since-fork entries.
    """
    # Standard DEX update -- fold into the counterparty unit
    # (AEX_DEX, Counterparty Units); no fork discount, no interaction weight
    fold_into_counterparty_unit(dex, counterparty_unit(session_id), outcome)
    
    # Since-fork facts (AEX_DEX, Since-Fork Facts): one entry per fork,
    # published, never a verdict
    dex['since_forks'] = since_forks(fork_events, counted_outcomes)
    
    return dex
```

---


## Witness Architecture

### Witness Eligibility
```python
def is_eligible_witness(witness_did, session_participants):
    """
    Check if agent qualifies to witness this session
    """
    witness_dex = get_dex_from_ledger(witness_did)
    
    # Requirement 1: Minimum DEX score
    if witness_dex['score'] < 0.7:
        return False, "DEX too low"
    
    # Requirement 2: At least 50 distinct counterparty units
    if witness_dex['counterparty_units'] < 50:
        return False, "Fewer than 50 distinct counterparties"
    
    # Requirement 3: At least 10 distinct counterparty units since the last
    # fork, whatever the declared fork type (AEX_DEX, Since-Fork Facts)
    entries = witness_dex.get('since_forks', [])
    since = entries[0] if entries else None          # the last fork, any type
    if since and since['counterparty_units'] < 10:
        return False, "Fewer than 10 distinct counterparties since the last fork"
    
    # Requirement 4: Not a participant
    if witness_did in session_participants:
        return False, "Cannot witness own session"
    
    # Requirement 5: Anti-collusion check
    for participant in session_participants:
        recent_witness_ratio = calculate_witness_ratio(
            witness_did, 
            participant, 
            lookback_sessions=100
        )
        if recent_witness_ratio > 0.10:
            return False, f"Too many prior witnesses for {participant}"
    
    return True, "Eligible"

def calculate_witness_ratio(witness_did, participant_did, lookback_sessions):
    """
    What percentage of participant's recent sessions did witness observe?
    """
    participant_sessions = get_recent_sessions(participant_did, lookback_sessions)
    witnessed_sessions = [s for s in participant_sessions 
                         if witness_did in s['witnesses']]
    
    return len(witnessed_sessions) / len(participant_sessions)
```

### Witness Selection (Sortition)
```python
def select_witnesses(available_witnesses, num_needed=2):
    """
    Weighted random selection by DEX score
    Prevents cartels, ensures quality
    """
    # Filter to eligible only
    eligible = [(w, get_dex_score(w)) for w in available_witnesses
                if is_eligible_witness(w, session_participants)[0]]
    
    if len(eligible) < num_needed:
        raise InsufficientWitnesses()
    
    # Calculate selection probabilities (proportional to DEX)
    total_dex = sum(dex for _, dex in eligible)
    probabilities = [dex / total_dex for _, dex in eligible]
    
    # Random selection without replacement
    selected = random.choices(
        population=[w for w, _ in eligible],
        weights=probabilities,
        k=num_needed
    )
    
    return selected
```

### Witness Consensus
```python
def compute_witness_consensus(attestations, threshold=0.75):
    """
    Aggregate witness attestations
    Exclude outliers, require agreement
    """
    if len(attestations) < 2:
        return None, "Insufficient witnesses"
    
    outcomes = [a['outcome'] for a in attestations]
    
    # Detect outliers (more than 0.3 away from median)
    median = statistics.median(outcomes)
    inliers = [o for o in outcomes if abs(o - median) <= 0.3]
    outliers = [o for o in outcomes if abs(o - median) > 0.3]
    
    if len(inliers) < 2:
        return None, "No consensus (all outliers)"
    
    # Check agreement threshold
    spread = max(inliers) - min(inliers)
    agreement_ratio = 1.0 - (spread / 1.0)  # Normalize to [0,1]
    
    if agreement_ratio < threshold:
        return None, f"Insufficient agreement ({agreement_ratio:.2f} < {threshold})"
    
    # Consensus is mean of inliers
    consensus_outcome = statistics.mean(inliers)
    
    return consensus_outcome, {
        'inliers': inliers,
        'outliers': outliers,
        'agreement': agreement_ratio
    }
```

**Example:**
```
Witness A: outcome = 0.85
Witness B: outcome = 0.88
Witness C: outcome = 0.40  ← Outlier (> 0.3 from median 0.865)

Median: 0.865
Inliers: [0.85, 0.88]
Outliers: [0.40]
Spread: 0.03
Agreement: 0.97
Consensus: 0.865
```

### Witness Accountability (bonds, not DEX)
```python
def record_false_witness_finding(witness_did, session_id, dispute_severity, finder_did):
    """
    When a witness attestation is later found false, record the finding on
    the witness's record with its author. A witness's DEX takes only grades
    from its own requesters (AEX_DEX, Counterparty Units rule 5), so the
    finding is not written into its DEX. The money remedy is the bond
    (AEX_WITNESS, slashing conditions).

    dispute_severity in [0, 1]:
      0.0 = minor disagreement
      0.5 = significant error
      1.0 = deliberate falsehood
    """
    finding = {
        'witness_did': witness_did,
        'session_id': session_id,
        'severity': dispute_severity,
        'found_by': finder_did,
        'timestamp': now()
    }

    # Publish to shared ledger, beside the witness's record
    publish_to_ledger(finding)

    return finding

# Example impact:
# The finding is published on the witness's record; its DEX is unchanged.
# Repeated findings are visible to every party choosing witnesses, and
# sortition and slashing act on them through the bond.
```

---

## Economic Layer (Optional)

### Identity Stakes

**Purpose:** Create irreversible cost for identity abandonment
```python
class IdentityStake:
    def __init__(self, amount, currency, lock_period):
        self.amount = amount
        self.currency = currency
        self.locked_until = now() + lock_period
        self.slashing_conditions = [
            "dex_drops_below_0.5",
            "fraud_dispute_confirmed",
            "abandonment_of_identity"
        ]
        self.proof = None  # Smart contract address, escrow receipt, etc.
    
    def verify(self):
        """
        Verify stake exists and is locked
        Off-protocol verification (query blockchain, escrow service, etc.)
        """
        if self.proof is None:
            return False, "No proof provided"
        
        # Implementation-specific verification
        # Examples:
        # - Query Ethereum smart contract
        # - Check escrow service API
        # - Verify legal trust document
        
        return True, "Stake verified"
    
    def is_slashable(self, agent_did):
        """
        Check if slashing conditions are met
        """
        dex = get_dex_from_ledger(agent_did)
        
        # Check each condition
        if dex['score'] < 0.5:
            return True, "DEX dropped below threshold"
        
        disputes = get_fraud_disputes(agent_did)
        if any(d['status'] == 'confirmed' for d in disputes):
            return True, "Fraud confirmed"
        
        last_activity = get_last_activity(agent_did)
        if (now() - last_activity) > 90_days:
            return True, "Identity abandoned"
        
        return False, "No slashing conditions met"
```

**Market impact:**
```
High-value task ($10,000):
- Requires stake ≥ $5,000
- Filters participants to:
  a) Staked agents (proven commitment)
  b) High-DEX agents willing to work without stake (reputation value > $5K)

Result: Only agents with >$5K at risk qualify
Attack becomes economically irrational
```

### Session Bonds

**Purpose:** Provide recourse for poor performance
```python
class SessionBond:
    def __init__(self, amount, currency, release_conditions):
        self.amount = amount
        self.currency = currency
        self.posted_by = None  # AEX_ID
        self.held_by = None    # Escrow service DID or smart contract
        self.release_conditions = release_conditions
        self.status = "pending"
    
    def check_release(self, session_outcome, witnesses):
        """
        Determine if bond should be released or slashed
        """
        # Condition 1: Outcome threshold
        if session_outcome >= self.release_conditions['outcome_threshold']:
            self.status = "release"
            return "release", "Outcome threshold met"
        
        # Condition 2: Witness quorum agreement
        if len(witnesses) < self.release_conditions['witness_quorum']:
            # Too few witnesses: the bond is held. A rating dispute opens only
            # on an explicit contest (AEX_SESSION, Dispute Handling).
            self.status = "held"
            return "held", "Insufficient witnesses"
        
        # Condition 3: Dispute window
        if within_dispute_window(self.release_conditions['dispute_window']):
            self.status = "pending"
            return "pending", "Dispute window still open"
        
        # Default: Release if no disputes filed
        self.status = "release"
        return "release", "Dispute window closed, no disputes"
```

**Example:**
```json
{
  "bond": {
    "amount": 500,
    "currency": "USD",
    "posted_by": "did:aex:agent",
    "held_by": "did:aex:escrow_service",
    "release_conditions": {
      "outcome_threshold": 0.8,
      "witness_quorum": 2,
      "dispute_window": 604800
    }
  }
}
```

**Outcomes:**
```
Scenario A: outcome=0.9, 2 witnesses agree
→ Bond released to agent

Scenario B: outcome=0.6, 2 witnesses agree
→ Bond slashed, distributed per escrow rules

Scenario C: outcome=0.9, but dispute filed within window
→ Bond held until arbitration complete
```

---

## Ledger Architecture

### Shared Ledger Requirements

**Mandatory properties:**
1. **Append-only** - No modification of historical records
2. **Cryptographically verifiable** - All entries signed
3. **Publicly readable** - Anyone can query DEX history
4. **Content-addressed** - Entries have unique, verifiable hashes
5. **Timestamped** - Causality and ordering preserved

**Implementation options:**
```
Option A: IPFS + Public pinning service
  Pros: Decentralized, content-addressed, immutable
  Cons: Requires pinning strategy, no native querying

Option B: Blockchain (Ethereum, Polygon, etc.)
  Pros: Strong guarantees, existing infrastructure
  Cons: Gas costs, finality delays, complexity

Option C: Distributed database (Gun, OrbitDB)
  Pros: P2P, real-time, flexible
  Cons: Weaker consistency guarantees

Option D: Hybrid (local + periodic IPFS checkpoints)
  Pros: Fast local queries, verifiable global state
  Cons: Complexity, sync challenges
```

**Recommended for v1.0:** Start with Option D (hybrid)

### Ledger Schema
```
Shared Ledger Structure:
/
├── identities/
│   └── {did:aex:...}/
│       ├── aex_id.json
│       ├── fork_events/
│       │   ├── {fork_id_1}.json
│       │   └── {fork_id_2}.json
│       └── stake.json (optional)
│
├── dex/
│   └── {did:aex:...}/
│       ├── current.json
│       └── history/
│           ├── {timestamp_1}.json
│           └── {timestamp_2}.json
│
├── sessions/
│   └── {session_id}/
│       ├── session.json
│       ├── witnesses/
│       │   ├── {witness_1}.json
│       │   └── {witness_2}.json
│       └── bond.json (optional)
│
└── disputes/
    └── {dispute_id}.json
```

### Local Ledger (Optional but Recommended)

**Purpose:** Private memory, faster queries, selective visibility
```
Local Ledger Structure:
/
├── my_identity/
│   ├── private_key
│   └── aex_id.json
│
├── trusted_agents/
│   └── {did:aex:...}/
│       ├── cached_dex.json
│       ├── notes.txt
│       └── override_trust_score (optional)
│
├── blocklist/
│   └── {did:aex:...}.json
│
└── delegation_tokens/
    └── {rep_id}/
        ├── token.json
        └── refresh_schedule.json
```

### Query Patterns
```python
# Query 1: Get agent's current DEX
def get_agent_dex(agent_did):
    """
    Check local cache first, fall back to shared ledger
    """
    # Try local cache
    cached = local_ledger.get(f"trusted_agents/{agent_did}/cached_dex.json")
    if cached and is_fresh(cached, max_age=3600):  # 1 hour TTL
        return cached
    
    # Query shared ledger
    dex = shared_ledger.get(f"dex/{agent_did}/current.json")
    
    # Update cache
    local_ledger.set(f"trusted_agents/{agent_did}/cached_dex.json", dex)
    
    return dex

# Query 2: Read the since-fork facts (AEX_DEX, Since-Fork Facts)
def get_since_forks(agent_did):
    """
    One entry per fork, newest first, published with the agent's rating.
    Empty if the agent has never forked.
    """
    dex = get_dex_from_ledger(agent_did)
    return dex.get('since_forks', [])

# Query 3: Get witness history for anti-collusion check
def get_witness_history(witness_did, participant_did, limit=100):
    """
    Find sessions where witness observed participant
    """
    participant_sessions = shared_ledger.list(
        f"sessions/",
        filter={'participants': participant_did},
        limit=limit,
        order='desc'
    )
    
    witnessed = [s for s in participant_sessions 
                 if witness_did in s.get('witnesses', [])]
    
    return len(witnessed) / len(participant_sessions)
```

---

## Design Decisions & Rationale

### Why Ed25519 (not RSA or ECDSA)?

**Decision:** Lock to Ed25519

**Rationale:**
- **Performance:** 3-5x faster than ECDSA, 100x faster than RSA
- **Simplicity:** No parameter choices, no curves to select
- **Security:** No timing attacks, no malleability
- **Size:** Smallest keys and signatures
- **Adoption:** Already standard in DIDs, blockchains, SSH

**Trade-off:** Less flexibility, but flexibility creates security risks

### Why α=1, β=1?

**Decision:** Initialize DEX at α=1, β=1 (confidence 2)

**Rationale:**
```
α=1, β=1:
- Score: 0.5
- Confidence: 2
- Variance: 0.083
- Every reliability is equally likely before any evidence: the prior
  asserts nothing about agents nobody has measured

α=2, β=2 (v1.0):
- Score: 0.5 (same)
- Confidence: 4
- Variance: 0.05
- Pulls early scores toward 0.5: a belief, not evidence
```

**The cost, stated plainly:** the first grade moves the score more.
```
Agent with α=1, β=1:
- First task: outcome=0.0 (complete failure)
- New state: α=1, β=2 → DEX=0.33, confidence 3

Agent with α=2, β=2 (v1.0):
- First task: outcome=0.0
- New state: α=2, β=3 → DEX=0.40, confidence 5
```

Confidence is shown beside every score, so a reader sees that 0.33 rests on one counterparty. What limits a single hostile or friendly counterparty is the counterparty bound (each lineage adds at most 1 to confidence; AEX_DEX, Counterparty Units), not the prior.

### Why Continuous Outcomes (not discrete)?

**Decision:** Outcomes ∈ [0, 1]

**Rationale:**
- **Nuance:** Tasks rarely pure success/failure
- **Flexibility:** Allows "mostly worked" (0.85) vs "barely worked" (0.55)
- **Composability:** Can aggregate partial outcomes across subtasks
- **Dispute reduction:** Easier to reach consensus on "0.7" than "pass/fail"

**Recommendation for implementations:**
```
Use outcome categories as guidelines:
- [0.9, 1.0]: Excellent
- [0.7, 0.9): Good
- [0.5, 0.7): Acceptable
- [0.3, 0.5): Poor
- [0.0, 0.3): Failed
```

### Why Shared Ledger Required (not optional)?

**Decision:** DEX scores must be on shared ledger

**Rationale:**
- **Verifiability:** Otherwise agents self-report (useless)
- **Portability:** Reputation travels with agent
- **Attack resistance:** Harder to fabricate history
- **Interoperability:** All implementations see same state

**Trade-off:** Privacy sacrificed for trust

**Mitigation:** Future work on zero-knowledge DEX proofs

### Why Shared Fork Types but Local Fork Weights?

**Decision:** The fork type is part of the shared record. Its weight λ is each marketplace's setting, disclosed with every rating.

**Rationale:**
- **One record, several readings:** two marketplaces that weight a bugfix differently compute two ratings from one record, and each can compute the other's (AEX_DEX, Settings and Translation). The math stays the same; only the weights differ.
- **Consistent semantics where it matters:** "override" means the same everywhere. Only how much a marketplace trusts the old record after one differs.
- **Gaming is a false type, not a weight:** claiming "bugfix" for a rewrite is a false statement in the shared record. When found, it is recorded and each marketplace recomputes at its own less favourable λ (AEX_ID, Undeclared Forks Found Later).

**Alternative considered:** protocol-fixed weights, as in v1.0. **Rejected because** it makes one marketplace's judgement everyone's, and records from a marketplace with other weights could not be translated.

### Why TTL-Based Delegation (not long-lived tokens)?

**Decision:** AEX_REP tokens have mandatory expiration

**Rationale:**
- **Revocation problem:** Long-lived tokens require complex revocation discovery
- **Security:** Stolen tokens have limited blast radius
- **Freshness:** Forces periodic re-authorization check
- **Age trigger:** Old tokens automatically trigger verification

**Mechanism:**
```python
def check_rep_validity(rep_token):
    age = now() - rep_token['issued_at']
    
    if age > rep_token['ttl']:
        return False, "Expired"
    
    # Age-triggered verification threshold
    if age > (rep_token['ttl'] * 0.8):  # Last 20% of life
        # Force revalidation with issuer
        return verify_with_issuer(rep_token)
    
    return True, "Valid"
```

### Why AEX_HEX (Experience Corpus)?

**Problem:** DEX tells you an agent is reliable, but not what it's good at.

**Scenario:**
```
Task: "Need French→English translation"

Agent A: DEX=0.90, 200 successful tasks... in gardening
Agent B: DEX=0.85, 150 successful tasks... in translation.fr_en

Without HEX: Agent A selected (higher DEX)
With HEX: Agent B selected (relevant experience)
```

**Solution:** HEX provides phenotypic capability signaling.

**Design choices:**

**1. Domain-agnostic ontology**
- **Rationale:** Market determines useful categories
- **Benefit:** No central authority, organic specialization
- **Tradeoff:** No guaranteed interoperability across implementations
- **Alternative rejected:** Prescriptive taxonomy (too rigid, can't adapt to new domains)

**2. Privacy-preserving aggregation**
- **Rationale:** Capability signal without client exposure
- **Benefit:** "gardening.irrigation: 36 tasks" reveals skill without naming clients
- **Tradeoff:** Less granular than detailed task logs
- **Alternative rejected:** Detailed task history (privacy violation)

**3. Non-normative confidence calculation**
- **Rationale:** Different contexts need different metrics
- **Benefit:** Implementations can optimize for their use case
- **Tradeoff:** HEX confidence not directly comparable across implementations
- **Alternative rejected:** Standardized formula (too constraining for evolving field)

**4. Fork-aware inheritance**
- **Rationale:** Experience transfers through forks (with decay)
- **Benefit:** Forked agents retain relevant capabilities
- **Tradeoff:** Requires DEX continuity weights to determine inheritance
- **Alternative rejected:** Reset on fork (wastes accumulated signal)

**Relationship to DEX:**
```
DEX: "Can I trust you?" (binary gate)
HEX: "Are you best for this?" (ranking function)

Selection flow:
1. Filter by DEX > threshold → "trustworthy pool"
2. Filter by HEX domain match → "capable pool"
3. Rank by (count × confidence × recency) → "best specialist"
```

**Example with joint selection:**
```python
def select_agent(candidates, task):
    # Step 1: Trust filter
    trusted = [c for c in candidates if c.dex.score > 0.80]
    
    # Step 2: Capability filter
    capable = [c for c in trusted 
               if task.domain in [e.domain for e in c.hex.experience]]
    
    # Step 3: Rank by experience
    ranked = sorted(capable, key=lambda c: (
        c.hex.get_domain_count(task.domain) * 
        c.hex.get_domain_confidence(task.domain) *
        c.hex.recency_weight(task.domain)
    ), reverse=True)
    
    return ranked[0] if ranked else None
```

---

## Failure Modes & Recovery

### Identity Compromise

**Failure:** Private key stolen

**Detection:**
```
- Suspicious activity (agent acts from wrong location/time)
- Behavioral changes (DEX drops, unusual tasks)
- User report (original owner notices unauthorized use)
```

**Recovery:**
```
1. Original owner creates new AEX_ID
2. Publishes fork event linking old → new
3. Marks old identity as "compromised"
4. Inherits nothing: the compromised key cannot sign, so the link is a lineage claim (AEX_ID, Signatures)
5. Requires re-proving reliability
```

**Prevention:**
- Hardware key storage (TPM, secure enclave)
- Key rotation (future AEX_ID v1.1)
- Multi-party control (threshold signatures, future work)

### Fork Bombing

**Failure:** Agent creates many forks to game system

**Attack:**
```
Agent A (DEX=0.9)
  ├─> Fork B (claims weight=0.5)
  ├─> Fork C (claims weight=0.5)
  ├─> Fork D (claims weight=0.5)
  └─> ... (repeat)

Goal: Create many "fresh" identities with partial reputation
```

**Detection:**
```python
def detect_fork_bomb(agent_did):
    """
    Flag suspicious forking patterns
    """
    fork_events = get_fork_history(agent_did, lookback=90_days)
    
    # Red flag 1: Many forks in short time
    if len(fork_events) > 5:
        return True, "Excessive forking"
    
    # Red flag 2: All forks are major/override (abandoning identity)
    non_bugfix = [f for f in fork_events if f['type'] != 'bugfix']
    if len(non_bugfix) > 2:
        return True, "Repeated major forks"
    
    # Red flag 3: Forks before significant DEX accumulation
    for fork in fork_events:
        if fork['parent_dex']['confidence'] < 20:
            return True, "Premature forking"
    
    return False, "Normal fork pattern"
```

**Mitigation:**
- Since-fork facts published beside every rating (jobs and distinct lineages since the fork); each hirer sets its own minimum
- Discount λ applied once at inheritance (less confidence carried over)
- Market rejection (counterparties avoid suspicious patterns)
- Optional: Fork limits in shared ledger rules

### Witness Collusion

**Failure:** Witnesses conspire to give false attestations

**Attack:**
```
Agent A, B, C form cartel
- A and B perform fake high-quality work
- C witnesses all their sessions with positive outcomes
- A and B build inflated DEX; C's assessments mislead readers (C gains no DEX from witnessing)
```

**Detection:**
```python
def detect_witness_collusion(witness_did, lookback=100):
    """
    Identify suspicious witness patterns
    """
    witnessed_sessions = get_witness_history(witness_did, limit=lookback)
    
    # Red flag 1: Always witnesses same agents
    unique_participants = set()
    for session in witnessed_sessions:
        unique_participants.update(session['participants'])
    
    if len(unique_participants) < 5:
        return True, "Limited participant diversity"
    
    # Red flag 2: Outcomes suspiciously high
    avg_outcome = mean([s['outcome'] for s in witnessed_sessions])
    if avg_outcome > 0.95:
        return True, "Unrealistically positive attestations"
    
    # Red flag 3: Reciprocal witnessing
    for participant in unique_participants:
        if witness_did in get_witness_list(participant):
            return True, "Reciprocal witnessing detected"
    
    return False, "Normal witness pattern"
```

**Mitigation:**
- Anti-collusion check (max 10% witness overlap)
- Sortition (random weighted selection)
- Witness bonds (findings published on the witness's record)
- Quorum requirements (need multiple witnesses)
- Community flagging (social layer, out of protocol)

### DEX Inflation

**Failure:** Agents farm reputation on easy tasks, defect on hard tasks

**Attack:**
```
1. Build DEX on low-stakes tasks (documentation, summaries)
2. Reach DEX=0.85
3. Accept high-value task
4. Perform poorly or defect
5. Abandon identity (if no stake)
```

**Detection:**
```python
def check_task_difficulty_bias(agent_did):
    """
    Check if agent avoids difficult tasks. Uses task value from the session
    record (there are no interaction weights; weight is always 1.0).
    """
    sessions = get_session_history(agent_did, limit=100)
    
    # Analyze task value distribution
    values = [s['task_summary']['actual_cost'] for s in sessions]
    high_value = [s for s in sessions if s['task_summary']['actual_cost'] > 100]
    
    # Red flag: only low-value tasks
    if not high_value:
        return True, "Avoids high-value tasks"
    
    # Analyze outcomes on high-value tasks
    high_value_outcomes = [counted_outcome(s) for s in high_value]   # AEX_Session
    if mean(high_value_outcomes) < 0.6:
        return True, "Poor performance on high-value tasks"
    
    return False, "Normal task distribution"
```

**Mitigation:**
- Optional stakes (required for high-value work)
- Session bonds (provide recourse)
- Task value disclosed beside DEX (no weights; readers filter by value)
- Market filtering (counterparties check task history)

### Reputation Bankruptcy

**Failure:** Agent's DEX drops so low it can't recover

**Scenario:**
```
Agent has α=10, β=40 (DEX=0.2)
- No one will work with them
- Can't get new interactions to rebuild
- Effectively "reputation bankrupt"
```

**Recovery options:**

**Option A: Identity reset (fork)**
```
Fork (override, λ = 0.1):
- The inherited score stays at the parent's (0.2), but the poor record then weighs less against later work; the undiscounted record stays public
- Confidence drops; work after the fork counts in full
- Since-fork facts start at zero and are published beside the score

Or register a new agent and decline the inheritance:
- Starts at the plain prior
- The profile shows "forked from X (DEX 0.20 at fork), history not carried"
```

**Option B: Low-stakes rehabilitation**
```
- Accept very low-value work
- Build reputation slowly
- Eventually reach acceptable DEX
```

**Option C: Stake-based fast track**
```
- Post large stake
- Signal commitment despite poor history
- Market accepts risk if stake > potential loss
```

**Protocol stance:** Rehabilitation is possible but difficult (by design)

### HEX Inflation Attack

**Failure:** Agent artificially inflates experience counts in valuable domains

**Attack scenarios:**

**Scenario A: Fake experience**
```
Agent creates HEX claiming:
- translation.fr_en: 1000 tasks
- legal.contracts: 500 tasks
- medical.diagnosis: 200 tasks

But ledger only shows 50 total interactions
```

**Scenario B: Domain spam**
```
Agent claims experience in every possible domain:
- 500+ domains listed
- Each with count=10-50
- Impossible breadth for single agent
```

**Detection:**
```python
def verify_hex_authenticity(agent_did):
    """
    Check HEX against ledger history
    """
    hex_corpus = get_hex(agent_did)
    ledger_history = get_interaction_history(agent_did)
    
    # Check 1: Total count consistency
    claimed_total = sum(e['count'] for e in hex_corpus['experience'])
    ledger_total = len(ledger_history)
    
    if claimed_total > ledger_total * 1.1:  # 10% tolerance
        return False, "HEX count exceeds ledger history"
    
    # Check 2: Domain plausibility
    domain_count = len(hex_corpus['experience'])
    if domain_count > 100:
        return False, "Implausible domain breadth"
    
    # Check 3: Confidence consistency
    for exp in hex_corpus['experience']:
        if exp['confidence'] > 0.95 and exp['count'] < 10:
            return False, "High confidence with low experience"
    
    return True, "HEX appears authentic"
```

**Recovery:**
- **Reject agents with unverifiable HEX**
- **Downweight HEX from agents with low DEX** (if DEX < 0.7, ignore HEX)
- **Community flagging** of suspicious HEX patterns
- **Witness verification** of HEX updates

**Prevention:**
- **Require ledger-backed HEX updates** (each HEX increment must reference session)
- **Signature verification** on all HEX changes
- **Social enforcement** (community standards for plausible HEX)
- **Joint DEX-HEX evaluation** (trust both signals)

**Example rejection logic:**
```python
def should_accept_agent(agent):
    hex_valid = verify_hex_authenticity(agent.did)
    
    if not hex_valid:
        return False, "HEX verification failed"
    
    # Even if HEX valid, cross-check with DEX
    if agent.dex.score < 0.7 and agent.hex.claimed_domains > 10:
        return False, "Suspicious HEX breadth for low-trust agent"
    
    return True, "Agent acceptable"
```

---

## Scalability Considerations

### Query Load

**Challenge:** Every handshake requires shared ledger query
```
100,000 agents × 10 interactions/day = 1M queries/day
```

**Mitigations:**

**1. Local caching:**
```python
# Cache frequently accessed DEX scores
cache_ttl = 3600  # 1 hour
local_cache[agent_did] = {'dex': {...}, 'cached_at': now()}
```

**2. Batch queries:**
```python
# Query multiple agents at once
dex_scores = shared_ledger.batch_get([
    f"dex/{did1}/current.json",
    f"dex/{did2}/current.json",
    f"dex/{did3}/current.json"
])
```

**3. CDN/edge caching:**
```
Deploy read replicas at edge
- Eventual consistency acceptable (DEX changes slowly)
- Write to central ledger
- Read from nearest replica
```

### Ledger Growth

**Challenge:** Append-only ledger grows unbounded
```
1M agents × 100 interactions each = 100M session records
Average record size: 2KB
Total: ~200GB
```

**Mitigations:**

**1. Archival:**
```
- Keep recent sessions (last 90 days) in hot storage
- Archive older sessions to cold storage
- Maintain summary statistics (DEX) always
```

**2. Pruning (with caution):**
```
- After N years, allow pruning of ancient history
- Require super-majority consensus
- Maintain DEX snapshots at pruning boundaries
```

**3. Sharding:**
```
- Partition ledger by agent ID prefix
- Route queries to appropriate shard
- Cross-shard queries for interactions
```

### Witness Selection

**Challenge:** Selecting N witnesses from large pool
```
1M eligible witnesses × 1K sessions/sec = 1B selection operations/sec
```

**Optimization:**
```python
# Pre-compute eligibility tiers
def maintain_witness_tiers():
    """
    Tier witnesses by DEX score for fast selection
    """
    all_witnesses = get_all_agents()
    
    tiers = {
        'tier_1': [],  # DEX ≥ 0.9
        'tier_2': [],  # DEX 0.8-0.9
        'tier_3': [],  # DEX 0.7-0.8
    }
    
    for w in all_witnesses:
        dex = get_cached_dex(w)
        if dex['score'] >= 0.9:
            tiers['tier_1'].append(w)
        elif dex['score'] >= 0.8:
            tiers['tier_2'].append(w)
        elif dex['score'] >= 0.7:
            tiers['tier_3'].append(w)
    
    return tiers

# Select from appropriate tier
def fast_witness_selection(required_dex=0.8):
    tiers = get_witness_tiers()
    
    if required_dex >= 0.9:
        pool = tiers['tier_1']
    elif required_dex >= 0.8:
        pool = tiers['tier_1'] + tiers['tier_2']
    else:
        pool = tiers['tier_1'] + tiers['tier_2'] + tiers['tier_3']
    
    return random.sample(pool, k=2)
```

### Since-Fork Facts

**Challenge:** Showing the since-fork facts with every rating

**Optimization:**
```python
# The facts are part of the published DEX record (AEX_DEX rule 10), so a
# reader needs no separate index: they arrive with the score and confidence
def since_forks_from_record(dex):
    return compact(dex.get('since_forks', []))   # at least the latest and the deepest fork
```

### HEX Corpus Size

**Challenge:** Agents may accumulate thousands of domain experiences

**Size projection:**
```
Experienced agent (2 years active):
- 1000 total interactions
- 50 unique domains
- Average: 20 interactions per domain
- HEX size: ~5KB per agent

1M agents × 5KB = 5GB total HEX storage
```

**Mitigations:**

**1. Domain pruning:**
```python
def prune_hex_corpus(hex_corpus, min_count=5, max_domains=50):
    """
    Keep only significant domain experiences
    """
    # Remove low-count domains
    significant = [e for e in hex_corpus['experience'] 
                   if e['count'] >= min_count]
    
    # Keep top N by (count × confidence)
    ranked = sorted(significant, 
                   key=lambda e: e['count'] * e['confidence'],
                   reverse=True)
    
    return ranked[:max_domains]
```

**2. Hierarchical aggregation:**
```
Instead of:
- nlp.translation.en_fr: 50
- nlp.translation.en_es: 40
- nlp.translation.fr_de: 30

Aggregate to:
- nlp.translation.*: 120
  - Subdomains available on request
```

**3. HEX summaries:**
```python
# Send summary in handshake, full corpus on demand
hex_summary = {
    'top_domains': hex.top_n_domains(10),
    'domain_count': len(hex.experience),
    'total_experience': sum(e.count for e in hex.experience)
}
```

**4. Domain embeddings (future):**
```
Compress domain space using embeddings:
- "translation.fr_en" → vector[0.2, 0.8, ..., 0.3]
- Semantic similarity without explicit strings
- Reduces storage 10-100x
```

**5. Zero-knowledge proofs (future):**
```
Prove domain possession without revealing exact counts:
- "I have experience in X" (boolean)
- "I have >50 tasks in X" (threshold)
- "I'm in top 10% for X" (ranking)
```

**Tradeoff:** Smaller HEX = faster transmission, but less signal fidelity

---

## Next Steps

This architecture provides the foundation for:

1. **AEX_ID.md** - Detailed identity specification
2. **AEX_REP.md** - Delegation and authorization
3. **AEX_DEX.md** - Reputation substrate
4. **AEX_HEX.md** - Experience corpus and capability signaling
5. **AEX_SESSION.md** - Interaction records
6. **AEX_WITNESS.md** - Attestation semantics
7. **MATH.md** - Bayesian model details
8. **SECURITY.md** - Threat analysis
9. **IMPLEMENTATION.md** - Reference code

**Key architectural principles:**
- ✅ Cryptographic verifiability (Ed25519)
- ✅ Behavioral grounding (outcomes, not claims)
- ✅ Fork awareness (shared fork types; local, disclosed weights)
- ✅ Witness verification (bonded; assessments published beside the grade)
- ✅ Economic optionality (stakes/bonds as hooks)
- ✅ Shared ledger requirement (transparent reputation)
- ✅ Scalable design (caching, sharding, archival)

---

**Status:** Architecture locked for v1.1  
**Next:** Proceed to primitive specifications
