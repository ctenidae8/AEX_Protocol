# AEX_SESSION v1.1
## Interaction Binding and Outcome Recording

**Last Updated:** February 4, 2026

---

## Table of Contents

1. [Overview](#overview)
2. [Design Principles](#design-principles)
3. [Session Structure](#session-structure)
4. [Session Lifecycle](#session-lifecycle)
5. [Outcome Agreement](#outcome-agreement)
6. [Witness Integration](#witness-integration)
7. [Dispute Handling](#dispute-handling)
8. [Signature Requirements](#signature-requirements)
9. [Ledger Integration](#ledger-integration)
10. [Implementation Guide](#implementation-guide)
11. [Security Considerations](#security-considerations)
12. [Examples](#examples)

---

## Overview

AEX_SESSION defines the interaction binding mechanism that connects the handshake, execution, and reputation update. It answers: **"What happened in this interaction?"**

### Core Functions

1. **Binding** - Links identity, delegation, and reputation to specific interaction
2. **Recording** - Documents what was agreed and what happened
3. **Attestation** - Both parties sign the session record; the provider's DEX takes the requester's grade
4. **Auditability** - Creates permanent, verifiable record
5. **Dispute resolution** - Provides evidence for disagreements

### Session vs Interaction

**Session:** The protocol-level binding (this document)  
**Interaction:** The actual work performed (application-specific)
```
Session: "Agent A performed task T for Agent B"
         signed by both parties, outcome = 0.85

Interaction: Agent A actually analyzed 50 financial documents
             (application-specific, not in protocol)
```

---

## Design Principles

### 1. Immutability
Sessions are **append-only**. Once published, cannot be modified.

### 2. Mutual Consent
Both parties sign. A session is published on the requester's signature alone in one case only: **a dispute the provider opened, whose hold has ended** (AEX_DEX, Counterparty Units rule 6). It also needs the terms of this job signed by both parties before work began and the requester's signed grade; otherwise nothing counts.
- **Terms signed by both:** signed by both handshake roles, with the provider's signature specific to this job, naming this `session_id` and the requester's AEX_ID. A broadcast introduction or offer never counts. One handshake gives one session: the first ACCEPT the ledger recorded wins.
- **The dispute:** the opener signs it over its `dispute_id`, `session_id`, `opened_by`, `opened_at` and `reason`; an unsigned dispute is not a dispute. The hold ends on a withdrawal signed by the opener over the same `dispute_id` and `session_id` (so an old withdrawal cannot be replayed), on a verified money outcome, or after the delay. The delay runs from the ledger's posting time, never from a date a party wrote. A dispute the requester opened gives no route to publication on one signature; otherwise a requester could open and withdraw its own dispute and publish at once.
- **What was posted counts.** A dispute is read from the ledger by `session_id`, never from the copy of the record a party publishes: what was posted for the session counts, whether or not the published record mentions it. So a requester cannot leave out the provider's contest.

Readers compute all of this from the record and the ledger (`one_signature_allowed`); none of it is a stored flag.

**Residual (v1.0's, kept in v1.1):** a provider that neither signs nor contests can still keep a grade from being published, as in v1.0. A provider that contests cannot. This gives a dishonest provider a reason to stay silent rather than dispute. v1.2 will address silence, once a ledger can prove that its index for a session is complete.

### 3. Outcome Agreement
The counted outcome is the requester's grade; the provider's `self_rating` and any `witness_assessment` are published beside it. The `witness_assessment` is a top-level object signed by its own witnesses, outside the parties' signed body (Signature Requirements). Leaving it out of a record changes no grade.

### 4. Auditability
All sessions **permanently recorded** to shared ledger with cryptographic proof.

### 5. Traceability
Sessions link to:
- Handshake (initial agreement)
- Identities (who participated)
- Delegation tokens (authority proof)
- Witnesses (if applicable)
- DEX updates (reputation consequence)

---

## Session Structure

### Required Fields
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "version": "1.1",
  "handshake_id": "handshake_uuid_123",
  "participants": {
    "agent_a": {
      "aex_id": "did:aex:AgentA",
      "role": "provider",
      "rep_token_id": null
    },
    "agent_b": {
      "aex_id": "did:aex:AgentB",
      "role": "requester",
      "rep_token_id": "rep_uuid_456"
    }
  },
  "task_summary": {
    "description": "Financial analysis of Q4 2025 earnings",
    "domains": ["finance"],
    "estimated_cost": 50,
    "actual_cost": 48,
    "estimated_duration": 1800,
    "actual_duration": 1650
  },
  "outcome": {
    "agreed_outcome": 0.85,
    "agreement_method": "bilateral",
    "agent_a_rating": 0.85,
    "agent_b_rating": 0.85,
    "consensus_achieved": true,
    "notes": "Good analysis, minor formatting issues"
  },
  "timestamps": {
    "handshake_completed": "2026-02-04T12:00:00Z",
    "work_started": "2026-02-04T12:01:00Z",
    "work_completed": "2026-02-04T12:28:30Z",
    "outcome_agreed": "2026-02-04T12:30:00Z",
    "published": null
  },
  "witnesses": [],
  "dispute": null,
  "signatures": {
    "agent_a": "signature_a_base58",
    "agent_b": "signature_b_base58"
  },
  "ledger_proof": {
    "content_id": "ipfs_hash_or_ledger_id",
    "published_at": "2026-02-04T12:30:15Z"
  }
}
```

### Field Definitions

#### `session_id` (required)
- Type: UUID (RFC 4122)
- Purpose: Unique identifier for this interaction session
- Generated: By Agent A during handshake acceptance
- Immutable: Cannot change after creation
- Example: `550e8400-e29b-41d4-a716-446655440000`

#### `version` (required)
- Type: String
- Purpose: AEX_SESSION protocol version
- Value: `"1.1"` for this specification
- Used for: Protocol evolution, backward compatibility

#### `handshake_id` (required)
- Type: UUID
- Purpose: Links to the handshake that initiated this session
- Used for: Audit trail, dispute resolution
- Verifiable: Handshake stored separately on ledger

#### `participants` (required)
- Type: Object
- Purpose: Identifies both agents and their roles
- Contains:
  - `agent_a`: Provider/executor of work
  - `agent_b`: Requester/evaluator of work
  - Each includes: `aex_id`, `role`, `rep_token_id` (if delegated)

**Role semantics:**
```
provider: Agent performing the work (being evaluated)
requester: Agent requesting the work (doing evaluation)
```

#### `task_summary` (required)
- Type: Object
- Purpose: High-level description of what was done
- Contains:
  - `description`: Human-readable task description
  - `domains`: Relevant domain(s) for multi-dimensional DEX
  - `estimated_cost/actual_cost`: Resource consumption
  - `estimated_duration/actual_duration`: Time in seconds

**Privacy note:** Keep task_summary abstract. Don't include:
- Client names
- Sensitive data
- Proprietary information
- Personal details

#### `outcome` (required)
- Type: Object
- Purpose: Records agreed-upon outcome of interaction
- Contains:
  - `agreed_outcome`: The counted outcome [0, 1]: the requester's grade
  - `agreement_method`: "bilateral", "disputed", "default_requester_grade" (witness consensus is published separately as `witness_assessment`)
  - Individual ratings from each party
  - Witness ratings (if applicable)
  - Consensus status
  - Optional notes

#### `timestamps` (required)
- Type: Object
- Purpose: Complete timeline of interaction
- Contains: All 8-step handshake timestamps plus work execution times
- All in ISO 8601 UTC format

#### `witnesses` (optional, empty array if none)
- Type: Array of witness objects
- Purpose: Third-party attestations for high-stakes interactions
- See [Witness Integration](#witness-integration)

#### `dispute` (optional, null if no dispute)
- Type: Object or null
- Purpose: Records a dispute opened by an explicit contest (never by divergence)
- See [Dispute Handling](#dispute-handling)

#### `signatures` (required)
- Type: Object with signature strings
- Purpose: Both parties cryptographically sign the session
- Contains:
  - `agent_a`: Provider's signature
  - `agent_b`: Requester's signature
- Format: Base58-encoded Ed25519 signatures

#### `ledger_proof` (required)
- Type: Object
- Purpose: Proof that session was published to ledger
- Contains:
  - `content_id`: Ledger identifier (IPFS hash, etc.)
  - `published_at`: Publication timestamp

---

## Session Lifecycle

### Phase 1: Session Creation (Handshake Step 5)

**When:** Immediately after Agent B accepts handshake
```python
def create_session(handshake_id, agent_a, agent_b, task_proposal):
    """
    Create session record after successful handshake
    
    Called by Agent B when accepting handshake
    """
    session = {
        'session_id': str(uuid.uuid4()),
        'version': '1.1',
        'handshake_id': handshake_id,
        'participants': {
            'agent_a': {
                'aex_id': agent_a['aex_id'],
                'role': 'provider',
                'rep_token_id': agent_a.get('rep_token_id')
            },
            'agent_b': {
                'aex_id': agent_b['aex_id'],
                'role': 'requester',
                'rep_token_id': agent_b.get('rep_token_id')
            }
        },
        'task_summary': {
            'description': task_proposal['description'],
            'domains': task_proposal.get('domains', []),
            'estimated_cost': task_proposal.get('estimated_cost', 0),
            'actual_cost': None,  # Filled during execution
            'estimated_duration': task_proposal.get('estimated_duration', 0),
            'actual_duration': None  # Filled during execution
        },
        'outcome': {
            'agreed_outcome': None,  # Filled after work completes
            'agreement_method': None,
            'agent_a_rating': None,
            'agent_b_rating': None,
            'consensus_achieved': False,
            'notes': None
        },
        'timestamps': {
            'handshake_completed': datetime.utcnow().isoformat() + 'Z',
            'work_started': None,
            'work_completed': None,
            'outcome_agreed': None,
            'published': None
        },
        'witnesses': [],
        'dispute': None,
        'signatures': {
            'agent_a': None,
            'agent_b': None
        },
        'ledger_proof': None
    }
    
    return session
```

### Phase 2: Work Execution (Handshake Step 6)

**When:** Agent A performs the actual work
```python
def start_work(session_id):
    """
    Mark work as started
    """
    session = get_session(session_id)
    session['timestamps']['work_started'] = datetime.utcnow().isoformat() + 'Z'
    save_session_draft(session_id, session)

def complete_work(session_id, actual_cost, deliverable):
    """
    Mark work as completed
    """
    session = get_session(session_id)
    
    work_started = datetime.fromisoformat(
        session['timestamps']['work_started'].replace('Z', '+00:00')
    )
    work_completed = datetime.utcnow()
    
    session['task_summary']['actual_cost'] = actual_cost
    session['task_summary']['actual_duration'] = \
        (work_completed - work_started).total_seconds()
    session['timestamps']['work_completed'] = work_completed.isoformat() + 'Z'
    
    save_session_draft(session_id, session)
    
    # Return deliverable to Agent B for evaluation
    return deliverable
```

### Phase 3: Outcome Agreement (Handshake Step 7)

**When:** Both parties rate the interaction
```python
def record_outcome_bilateral(session_id, agent_a_rating, agent_b_rating, 
                             agent_a_key, agent_b_key):
    """
    Record outcome with bilateral agreement (no witnesses)
    
    Args:
        session_id: Session UUID
        agent_a_rating: Provider's self-rating [0, 1]
        agent_b_rating: Requester's rating [0, 1]
        agent_a_key: Provider's private key for signing
        agent_b_key: Requester's private key for signing
    
    Returns:
        Signed session record
    """
    session = get_session(session_id)
    
    # Record individual ratings
    session['outcome']['agent_a_rating'] = agent_a_rating
    session['outcome']['agent_b_rating'] = agent_b_rating
    
    # Only the counterparty's grade counts toward the provider's DEX.
    # The provider's rating of its own work is recorded as self_rating and
    # disclosed beside the grade; it is never folded into its own DEX.
    session['outcome']['agreed_outcome'] = agent_b_rating
    session['outcome']['self_rating'] = agent_a_rating
    session['outcome']['agreement_method'] = 'bilateral'
    session['outcome']['consensus_achieved'] = True

    # Divergence between the two is disclosed. It does not open a dispute;
    # a dispute is opened only by an explicit contest (see Disputed).
    session['outcome']['divergence'] = abs(agent_a_rating - agent_b_rating)
    session['timestamps']['outcome_agreed'] = datetime.utcnow().isoformat() + 'Z'

    # Sign session
    session = sign_session_bilateral(session, agent_a_key, agent_b_key)

    return session

# Disclosure threshold examples: 0.15 standard; 0.10 flags more outcomes; 0.20 flags fewer.
# Divergence never gates the update.
```

### Phase 4: Signature Collection

**Both parties sign the outcome record:**
```python
# Fields outside the signed body (Signature Requirements): the signatures
# themselves, the ledger's receipt, a dispute (its opener signs it), the
# witness attestations and the witness assessment (signed by its witnesses).
SEPARATELY_SIGNED = ('signatures', 'ledger_proof', 'dispute', 'witnesses', 'witness_assessment')

def session_signing_bytes(session):
    """The bytes both parties sign: the session without SEPARATELY_SIGNED parts."""
    body = {k: v for k, v in session.items() if k not in SEPARATELY_SIGNED}
    return json.dumps(body, sort_keys=True, separators=(',', ':'),
                      ensure_ascii=False).encode('utf-8')

def sign_session_bilateral(session, agent_a_key, agent_b_key):
    """
    Collect signatures from both parties
    
    Signature covers: the session except SEPARATELY_SIGNED parts
    """
    canonical = session_signing_bytes(session)
    
    # Agent A signs
    signing_key_a = nacl.signing.SigningKey(agent_a_key)
    signed_a = signing_key_a.sign(canonical)
    sig_a = base58.b58encode(signed_a.signature).decode('ascii')
    
    # Agent B signs
    signing_key_b = nacl.signing.SigningKey(agent_b_key)
    signed_b = signing_key_b.sign(canonical)
    sig_b = base58.b58encode(signed_b.signature).decode('ascii')
    
    # Attach signatures
    session['signatures'] = {
        'agent_a': sig_a,
        'agent_b': sig_b
    }
    
    return session
```

### Phase 5: Ledger Publication (Handshake Step 8)

**When:** After signatures collected
```python
def publish_session_to_ledger(session, shared_ledger):
    """
    Publish signed session to shared ledger
    
    Args:
        session: Fully signed session record
        shared_ledger: Ledger interface
    
    Returns:
        Session with ledger_proof attached
    """
    # Verify both signatures present
    if not session['signatures']['agent_a'] or not session['signatures']['agent_b']:
        # Exception: published on the requester's signature alone after a
        # provider-opened dispute's hold ended (AEX_DEX rule 6)
        if not one_signature_allowed(session):
            raise ValueError("Session must be signed by both parties")
    
    # Publish to ledger
    path = f"sessions/{session['session_id']}.json"
    content_id = shared_ledger.put(path, session)
    
    # Attach proof
    session['ledger_proof'] = {
        'content_id': content_id,
        'published_at': datetime.utcnow().isoformat() + 'Z'
    }
    
    # The publication time is ledger_proof.published_at. It is not copied into
    # timestamps, which are inside the signed bytes (v1.0 did, and so broke
    # its own signatures).
    
    # Re-publish with proof (final version)
    shared_ledger.put(path, session)
    
    return session
```

### Phase 6: DEX Updates

**When:** After publication, for an outcome not under an open dispute
```python
def update_dex_from_session(session_id, shared_ledger):
    """
    Update the provider's DEX with the requester's grade; the requester's DEX is not updated.
    
    Called automatically after session publication
    """
    session = shared_ledger.get(f"sessions/{session_id}.json")
    
    # Extract participants and outcome
    agent_a_id = session['participants']['agent_a']['aex_id']
    agent_b_id = session['participants']['agent_b']['aex_id']
    agreed_outcome = counted_outcome(session)
    domains = session['task_summary']['domains']
    
    # A held outcome is not counted (AEX_DEX, Counterparty Units rule 6)
    if is_held(session):
        return
    
    # No interaction weights: the outcome folds into the requester's
    # counterparty unit (rule 9). Witnessing and cost are disclosed.
    weight = 1.0
    
    # Update Agent A's DEX (provider being evaluated)
    update_agent_dex(
        agent_id=agent_a_id,
        outcome=agreed_outcome,
        weight=weight,
        session_id=session_id,
        domains=domains,
        shared_ledger=shared_ledger
    )
    
    # Agent B's DEX as a provider is not updated (they're the evaluator).
    # An implementation that keeps Agent B's record as a requester updates that
    # separate record only with a grade Agent A gave of B's conduct (no field is
    # defined in this version), never with agent_a_rating, which is A's
    # self_rating. The two records are never summed.
```

---

## Outcome Agreement

### Agreement Methods

**1. Bilateral Agreement (Standard)**

Both parties rate independently. The requester's grade is the outcome; the provider's self-assessment is disclosed beside it:
```python
# Both parties submit ratings
agent_a_rating = 0.85  # Provider self-assessment -> self_rating
agent_b_rating = 0.80  # Requester evaluation

agreed_outcome = 0.80     # the requester's grade
self_rating = 0.85        # shown, never folded into the provider's DEX
divergence = 0.05         # shown
method = "bilateral"
```

**2. Witness Assessment (High-Stakes)**

Witnesses rate independently. Their consensus is published beside the requester's grade as a `witness_assessment`, with its authors. In v1.1 it does not change the counted grade.
```python
# Witnesses submit ratings
witness_ratings = [0.85, 0.82, 0.88, 0.80]

# Use median to resist outliers
witness_assessment = {"value": median([0.85, 0.82, 0.88, 0.80]),   # 0.835
                      "method": "median", "witnesses": [...]}

agreed_outcome = agent_b_rating   # the requester's grade still counts
```

**3. Disputed (Explicit Contest)**

A party contests the outcome:
```python
agent_a_rating = 0.90
agent_b_rating = 0.60
contest = {"by": "agent_a", "opened_at": "2026-02-04T12:40:00Z"}

# The outcome is held until the dispute ends on a fact with an author
# (withdrawn by the contesting party, or a money outcome such as a refund or
# a chargeback decided by the payment network), or 14 days pass.
# Then the grade counts, and the contest is shown beside it.
# If it ends without an agreed outcome, the requester's grade (0.60) counts.
method = "disputed"
```

### Divergence Thresholds

Divergence between the provider's self-rating and the requester's grade is **disclosed** with every outcome. It does not gate the update and does not open a dispute.

**Disclosure threshold: 0.15 (15%)** — outcomes above it are flagged as "large divergence" for readers.
```
Examples:
- 0.80 vs 0.70 → 0.10 divergence (shown)
- 0.90 vs 0.70 → 0.20 divergence (shown, flagged)
```

**Configurable per interaction:**
```json
{
  "divergence_threshold": 0.15,
  "threshold_policy": "disclose",
  "dispute_resolution": "explicit_contest"
}
```

### Outcome Semantics

**Interpreting outcomes:**
```
1.0 - Perfect execution
0.9 - Excellent, exceeded expectations
0.8 - Good, met expectations
0.7 - Acceptable, minor issues
0.6 - Mediocre, notable problems
0.5 - Neutral, neither good nor bad
0.4 - Poor, significant problems
0.3 - Bad, major failures
0.2 - Very bad, nearly unusable
0.1 - Terrible, complete failure
0.0 - Total failure, no value delivered
```

**Rating guidelines for evaluators:**
```
Ask: "Would I hire this agent again for the same task?"

Definitely yes → 0.8 - 1.0
Probably yes → 0.6 - 0.8
Maybe → 0.4 - 0.6
Probably not → 0.2 - 0.4
Definitely not → 0.0 - 0.2
```

---

## Witness Integration

### When Witnesses Required

**Automatic triggers:**
1. Task cost > $500
2. `witness_required: true` in AEX_REP
3. `min_witnesses` specified in delegation token
4. High-stakes domains (legal, financial, medical)

### Witness Structure
```json
{
  "witnesses": [
    {
      "witness_id": "did:aex:WitnessAgent1",
      "role": "observer",
      "selection_method": "sortition",
      "bond_amount": 10,
      "rating": 0.85,
      "attestation": "Work quality good, minor formatting issues",
      "timestamp": "2026-02-04T12:29:00Z",
      "signature": "witness_signature_base58"
    },
    {
      "witness_id": "did:aex:WitnessAgent2",
      "role": "observer",
      "selection_method": "sortition",
      "bond_amount": 10,
      "rating": 0.82,
      "attestation": "Accurate analysis, presentation could improve",
      "timestamp": "2026-02-04T12:29:30Z",
      "signature": "witness_signature_base58"
    }
  ]
}
```

### Witness Selection

**Method: Sortition (weighted random)**
```python
def select_witnesses(required_count, min_witness_dex, shared_ledger):
    """
    Select witnesses via weighted random selection (sortition)
    
    Args:
        required_count: Number of witnesses needed (typically 2-3)
        min_witness_dex: Minimum DEX threshold (typically 0.8)
        shared_ledger: Ledger interface
    
    Returns:
        List of selected witness agent IDs
    """
    # Get all eligible witnesses
    eligible_witnesses = []
    
    # Query all agents with DEX >= threshold
    for agent_id in get_all_agents(shared_ledger):
        dex = query_agent_dex(agent_id, shared_ledger)
        
        if not dex:
            continue
        
        dex_score = dex['alpha'] / (dex['alpha'] + dex['beta'])
        units = dex['counterparty_units']   # distinct counterparty units (AEX_DEX)
        
        # Eligibility: a units floor (the parties may raise it, never lower it)
        if dex_score >= min_witness_dex and units >= 50:
            # Weight by DEX and counterparty units
            weight = dex_score * min(units / 100, 1.0)
            
            eligible_witnesses.append({
                'agent_id': agent_id,
                'weight': weight,
                'dex': dex_score
            })
    
    if len(eligible_witnesses) < required_count:
        raise InsufficientWitnessesError(
            f"Only {len(eligible_witnesses)} eligible witnesses, need {required_count}"
        )
    
    # Weighted random selection without replacement
    selected = weighted_random_sample(
        eligible_witnesses,
        required_count,
        weight_key='weight'
    )
    
    return [w['agent_id'] for w in selected]

def weighted_random_sample(population, k, weight_key):
    """
    Select k items with probability proportional to weight
    """
    import random
    
    selected = []
    remaining = list(population)
    
    for _ in range(k):
        # Calculate cumulative weights
        total_weight = sum(item[weight_key] for item in remaining)
        weights = [item[weight_key] / total_weight for item in remaining]
        
        # Select one
        chosen = random.choices(remaining, weights=weights, k=1)[0]
        selected.append(chosen)
        remaining.remove(chosen)
    
    return selected
```

### Witness Consensus Calculation
```python
def calculate_witness_consensus(witness_ratings, method='median'):
    """
    Calculate consensus outcome from witness ratings
    
    Args:
        witness_ratings: List of ratings [0, 1]
        method: 'median' (default), 'mean', or 'trimmed_mean'
    
    Returns:
        Consensus outcome value
    """
    if not witness_ratings:
        return None
    
    if method == 'median':
        # Median resists outliers
        sorted_ratings = sorted(witness_ratings)
        n = len(sorted_ratings)
        
        if n % 2 == 0:
            consensus = (sorted_ratings[n//2-1] + sorted_ratings[n//2]) / 2
        else:
            consensus = sorted_ratings[n//2]
    
    elif method == 'mean':
        # Simple average
        consensus = sum(witness_ratings) / len(witness_ratings)
    
    elif method == 'trimmed_mean':
        # Remove top and bottom 10%, average the rest
        sorted_ratings = sorted(witness_ratings)
        trim_count = max(1, len(sorted_ratings) // 10)
        trimmed = sorted_ratings[trim_count:-trim_count]
        consensus = sum(trimmed) / len(trimmed) if trimmed else sum(sorted_ratings) / len(sorted_ratings)
    
    return consensus

# Example usage:
witness_ratings = [0.85, 0.82, 0.88, 0.80, 0.75]

median_consensus = calculate_witness_consensus(witness_ratings, 'median')
# Result: 0.82 (middle value, resistant to outliers)

mean_consensus = calculate_witness_consensus(witness_ratings, 'mean')
# Result: 0.82 (average of all)

# With outlier:
outlier_ratings = [0.85, 0.82, 0.88, 0.80, 0.30]

median_consensus = calculate_witness_consensus(outlier_ratings, 'median')
# Result: 0.82 (outlier ignored)

mean_consensus = calculate_witness_consensus(outlier_ratings, 'mean')
# Result: 0.73 (outlier pulls down average)
```

### Witness Bond Mechanics
```python
def lock_witness_bond(witness_id, session_id, bond_amount):
    """
    Lock witness bond at start of session
    
    Bond locked until:
    - Session completes successfully → bond returned + fee
    - Witness defects/refuses → bond slashed
    """
    witness_account = get_witness_account(witness_id)
    
    if witness_account['available_balance'] < bond_amount:
        raise InsufficientBondError(f"Witness {witness_id} lacks sufficient bond")
    
    # Lock bond
    witness_account['locked_bonds'][session_id] = {
        'amount': bond_amount,
        'locked_at': datetime.utcnow().isoformat() + 'Z',
        'status': 'locked'
    }
    
    witness_account['available_balance'] -= bond_amount
    
    save_witness_account(witness_id, witness_account)

def release_witness_bond(witness_id, session_id, witness_fee=2.0):
    """
    Release witness bond after successful attestation
    
    Witness earns fee for participation
    """
    witness_account = get_witness_account(witness_id)
    bond_record = witness_account['locked_bonds'][session_id]
    bond_amount = bond_record['amount']
    
    # Return bond + fee
    witness_account['available_balance'] += bond_amount + witness_fee
    
    # Remove from locked
    del witness_account['locked_bonds'][session_id]
    
    # Record in history
    witness_account['bond_history'].append({
        'session_id': session_id,
        'amount': bond_amount,
        'fee_earned': witness_fee,
        'released_at': datetime.utcnow().isoformat() + 'Z'
    })
    
    save_witness_account(witness_id, witness_account)
```

---

## Dispute Handling

```python
DELAY = timedelta(days=14)   # the dispute delay (shared: AEX_DEX, Settings and Translation)

def ledger_posted_at(obj):
    """When the ledger recorded obj: from the ledger's own receipt, never a
    date the poster wrote. Every delay below runs from this time."""
    return parse(obj['ledger_proof']['published_at'])

def parties(session):
    return (session['participants']['agent_a']['aex_id'],   # provider
            session['participants']['agent_b']['aex_id'])   # requester

def counted_outcome(session):
    """The outcome every DEX path counts: the requester's grade (AEX_DEX
    rule 5), read from the signed body, never from a field written later."""
    return session['outcome']['agent_b_rating']

def provider_signed_this_job(session, hs):
    """The provider signed something specific to this job: a message naming
    this session_id and the requester's AEX_ID. That is its ACCEPT, if the
    provider responded, or its countersignature of the session config, if it
    introduced. A broadcast introduction or offer never counts."""
    provider, requester = parties(session)
    return provider_signed_accept(session, hs) is not None

def provider_signed_accept(session, hs):
    """The ACCEPT the provider is bound by: its own, if it responded, or the
    one its terms_countersignature names by hash (accept_hash), if it
    introduced. The requester cannot swap in a second ACCEPT with other terms."""
    provider, requester = parties(session)
    accept, cs = hs['decision'], hs.get('terms_countersignature')
    if (accept.get('signer') == provider
            and accept.get('session_id') == session['session_id']
            and accept.get('counterparty_id') == requester
            and verify_signature(accept, provider)):
        return accept
    if (cs and cs.get('signer') == provider
            and cs.get('session_id') == session['session_id']
            and cs.get('counterparty_id') == requester
            and cs.get('accept_hash') == canonical_hash(accept)
            and verify_signature(cs, provider)):
        return accept
    return None

def session_terms(session):
    """The session config the provider signed (its ACCEPT, or the ACCEPT its
    countersignature hashes). Nothing else is the terms."""
    accept = provider_signed_accept(session, get_handshake(session['handshake_id']))
    return accept['session_config'] if accept else {}

def verify_terms_signed_by_both(session):
    """Both parties agreed this job before work began.

    By handshake role: the introducer signs the introduction (HANDSHAKE
    step 1) and the responder signs the ACCEPT (step 5). Either party may be
    the introducer. The two signers must be exactly the session's two parties,
    and the provider's signature must be specific to this job. A provider's
    introduction names no requester, so it never binds by itself: any number
    of requesters could ACCEPT one pitch. Hence provider_signed_this_job, and
    one session per handshake_id.
    """
    hs = get_handshake(session['handshake_id'])   # from the session record or the ledger
    intro, accept = hs['introduction'], hs['decision']
    introducer, responder = intro['identity']['aex_id'], accept.get('signer')
    if not verify_signature(intro, introducer):
        return False
    if accept.get('decision') != 'ACCEPT' or not verify_signature(accept, responder):
        return False
    if (accept['handshake_id'] != session['handshake_id']
            or accept['session_id'] != session['session_id']):
        return False
    if introducer == responder or {introducer, responder} != set(parties(session)):
        return False
    # One session per handshake: the first ACCEPT the ledger recorded wins
    first = first_accept_on_ledger(session['handshake_id'])
    if first['session_id'] != session['session_id']:
        return False
    # The terms came first: accepted before the provider's contest was
    # recorded, both by ledger time (an ACCEPT's own timestamp is self-written)
    dispute = provider_dispute(session)
    if dispute and ledger_posted_at(first) >= ledger_posted_at(dispute):
        return False
    return provider_signed_this_job(session, hs)

def verify_dispute_opening(dispute, session):
    """An unsigned dispute is not a dispute. The opener, one of the two
    parties, signs (dispute_id, session_id, opened_by, opened_at, reason); the delay runs
    from the ledger's posting time, so a back-dated opened_at gains nothing."""
    if dispute.get('session_id') != session['session_id']:
        return False
    if dispute.get('opened_by_id') not in parties(session):
        return False
    signed = {k: dispute.get(k) for k in ('dispute_id', 'session_id', 'opened_by', 'opened_at', 'reason')}
    return verify_signature_over(signed, dispute.get('opener_signature'),
                                 dispute['opened_by_id'])

def verify_withdrawal_signature(dispute):
    """A withdrawal counts only if the contesting party signed it, over this
    dispute_id and session_id (both inside the opener's signature too), so an
    old withdrawal cannot be replayed against a new dispute."""
    w = dispute.get('withdrawal')
    return bool(w) and w.get('dispute_id') == dispute['dispute_id'] \
        and w.get('session_id') == dispute['session_id'] \
        and verify_signature(w, dispute['opened_by_id'])

def verify_money_outcome(dispute, session):
    """A refund or chargeback counts only as a receipt from the payment system
    that the session's signed `payment.payment_ref` names, verified the way
    that system verifies its receipts (implementation-specific, as payment_ref
    is). An unverifiable receipt ends nothing; the delay still does."""
    r = dispute.get('money_outcome')
    payment = session.get('payment')
    return bool(r) and bool(payment) and r['session_id'] == session['session_id'] \
        and verify_payment_receipt(r, payment['payment_ref'])

def ledger_disputes(session):
    """The disputes posted to the ledger for this session_id, validly opened,
    oldest first. What was posted for the session counts, whether or not the
    published record mentions it; the publisher's copy is never the source."""
    found = [d for d in shared_ledger.list(f"disputes/{session['session_id']}/")
             if verify_dispute_opening(d, session)]
    return sorted(found, key=ledger_posted_at)

def session_dispute(session):
    """The first signed dispute on the ledger for this session, by either party."""
    found = ledger_disputes(session)
    return found[0] if found else None

def provider_dispute(session):
    """The first signed dispute on the ledger that the provider opened, else
    None. Only a provider's contest opens the route to publication on one
    signature; a requester could otherwise open and withdraw its own dispute
    and publish at once."""
    provider = parties(session)[0]
    for d in ledger_disputes(session):
        if d['opened_by_id'] == provider:
            return d
    return None

def hold_has_ended(dispute, session, now=None):
    """Computed from the record, never asserted (AEX_DEX rule 6)."""
    now = now or datetime.utcnow()
    if not verify_dispute_opening(dispute, session):
        return True                      # not a dispute: nothing was held
    if verify_withdrawal_signature(dispute):    # signed by the contesting party
        return True
    if verify_money_outcome(dispute, session):  # refund, or chargeback won/lost
        return True
    return now >= ledger_posted_at(dispute) + DELAY

def is_held(session):
    """The one held test, used by every path that updates DEX. Only a contest
    the provider opened holds the grade; the dispute is read from the ledger by
    session_id, not from the record in hand, and its state is computed, never
    read from an unsigned field."""
    d = provider_dispute(session)
    if not d:
        return False
    # A contest recorded after the session was published holds nothing (rule 6)
    if session.get('ledger_proof') and ledger_posted_at(d) > ledger_posted_at(session):
        return False
    # No unsigned `status` field is trusted: the hold ends only on the facts
    return not hold_has_ended(d, session)

def one_signature_allowed(session):
    """The only case a session is published on the requester's signature
    alone: a dispute the provider opened, whose hold has ended, with the terms
    of this job signed by both and the requester's signed grade. Otherwise
    nothing counts. A provider that neither signs nor contests can still keep
    the grade from being published, as in v1.0 (a residual; v1.2)."""
    if not session['signatures'].get('agent_b') \
            or session['outcome'].get('agent_b_rating') is None:
        return False
    if not verify_terms_signed_by_both(session):
        return False
    d = provider_dispute(session)
    return bool(d) and hold_has_ended(d, session)

```

**When the hold ends, the grade is counted then.** An update skipped during the hold is not retried by itself: when `hold_has_ended` first becomes true, the implementation runs `apply_default_dispute_resolution` (unless the dispute was withdrawn or ended by a money outcome) and then the DEX update, once. The update is idempotent per session.

A dispute is opened only by an explicit contest. Witness review and human escalation produce an **assessment**, published beside the requester's grade with its author. In v1.1 an assessment does not change the counted grade and does not end the hold; the dispute ends as AEX_DEX Counterparty Units rule 6 says, and the requester's grade counts. Binding witness review and binding arbitration are out of scope for v1.1.

### Dispute Structure
```json
{
  "dispute": {
    "dispute_id": "dispute_uuid",
    "session_id": "session_uuid",
    "opened_by": "agent_a",
    "opened_by_id": "did:aex:5Z7X...",
    "opened_at": "2026-02-04T12:30:00Z",
    "reason": "Deliverable incomplete",
    "opener_signature": "sig_by_opened_by_id_over_dispute_id_session_id_opened_by_opened_at_reason",
    "ledger_proof": {"published_at": "2026-02-04T12:30:04Z"},
    "agent_a_rating": 0.85,
    "agent_b_rating": 0.60,
    "assessment_method": "witness_review",
    "status": "open",
    "resolution": null,
    "resolved_at": null
  }
}
```

### Dispute Resolution Methods

**1. Witness Review (Recommended)**
```python
def resolve_dispute_via_witnesses(session_id, shared_ledger):
    """
    Obtain a non-binding witness assessment of a disputed session
    
    Steps:
    1. Select 3 witnesses
    2. Witnesses review work and rate independently
    3. Publish the witness consensus as an assessment beside the requester's grade
    """
    session = shared_ledger.get(f"sessions/{session_id}.json")
    
    # Select witnesses
    witnesses = select_witnesses(
        required_count=3,
        min_witness_dex=0.85,
        shared_ledger=shared_ledger
    )
    
    # Request ratings from each witness
    witness_ratings = []
    for witness_id in witnesses:
        rating = request_witness_rating(
            witness_id=witness_id,
            session_id=session_id,
            work_deliverable=get_work_deliverable(session_id)
        )
        witness_ratings.append(rating)
    
    # Calculate consensus: published as an assessment, never the counted grade
    assessment = calculate_witness_consensus(witness_ratings, method='median')
    
    # Published beside the requester's grade (AEX_DEX, Counterparty Units
    # rule 6), in the dispute: the review runs after the parties signed, so it
    # writes nothing inside the signed body
    session['dispute']['assessments'] = session['dispute'].get('assessments', []) + [{
        'method': 'witness_review',
        'value': assessment,
        'witnesses': witnesses,
        'witness_ratings': witness_ratings
    }]
    # The dispute stays open until a fact with an author or the stated delay.
    # Nothing is re-signed and nothing is published here: the assessment is
    # posted with the dispute, and publication follows the hold's end.
    shared_ledger.put(f"disputes/{session_id}/{session['dispute']['dispute_id']}.json",
                      session['dispute'])
    return session
```

**2. Human Escalation**
```python
def escalate_dispute_to_human(session_id, human_contact):
    """
    Escalate dispute to human decision maker
    
    Used when:
    - Witness review unavailable
    - Automated resolution inappropriate
    - High-stakes disagreement
    """
    session = get_session(session_id)
    
    # Package dispute information
    dispute_package = {
        'session_id': session_id,
        'agents': {
            'agent_a': session['participants']['agent_a']['aex_id'],
            'agent_b': session['participants']['agent_b']['aex_id']
        },
        'ratings': {
            'agent_a': session['outcome']['agent_a_rating'],
            'agent_b': session['outcome']['agent_b_rating']
        },
        'divergence': session['outcome']['divergence'],
        'work_description': session['task_summary']['description'],
        'deliverable': get_work_deliverable(session_id),
        'notes': {
            'agent_a': session['outcome'].get('notes_a'),
            'agent_b': session['outcome'].get('notes_b')
        }
    }
    
    # Send to human
    human_decision = request_human_adjudication(human_contact, dispute_package)
    
    # Publish the human's assessment beside the requester's grade; it does not
    # change the counted grade or end the hold (AEX_DEX, Counterparty Units rule 6)
    session['dispute']['assessments'] = session['dispute'].get('assessments', []) + [{
        'method': 'human_escalation',
        'adjudicator': human_decision['adjudicator_id'],
        'value': human_decision['outcome'],
        'rationale': human_decision['rationale']
    }]
    
    return session
```

**3. Default Resolution (Fallback)**
```python
def apply_default_dispute_resolution(session_id):
    """
    Apply the default when the dispute has not been withdrawn or ended by a
    money outcome and the stated delay has passed (AEX_DEX, Counterparty
    Units rule 6). The requester's own grade counts, and the dispute is
    shown beside it. There is no averaging and no lower-of-two policy.
    """
    session = get_session(session_id)
    
    # Nothing is written inside the signed body: the counted outcome is
    # computed (counted_outcome), and the note lives in the dispute, which is
    # outside the signed body
    session['dispute']['resolution'] = {
        'method': 'default',
        'policy': 'requester_grade_after_delay'
    }
    session['dispute']['status'] = 'resolved_default'
    session['dispute']['resolved_at'] = datetime.utcnow().isoformat() + 'Z'
    
    return session
```

---

## Signature Requirements

**The signed body.** The parties sign the session with these fields removed: `signatures`, `ledger_proof`, `dispute`, `witnesses` and `witness_assessment` (`SEPARATELY_SIGNED`, `session_signing_bytes`). Each of those is its own object, signed by its own authors (a dispute by its opener, an attestation by its witness, the assessment by its witnesses) or added by the ledger. Leaving any of them out of a record changes no grade. Bond status lives in the witnesses' accounts, not in the session. A witness review during a dispute, and the default at the end of a hold, write only into `dispute`. The counted outcome is computed (`counted_outcome`: the requester's grade, AEX_DEX rule 5), never rewritten. Nothing else is written into a session after the parties sign. The publication time is in `ledger_proof`; `timestamps.published` stays as signed.

### What Gets Signed

**Complete session record except** the `SEPARATELY_SIGNED` fields:
- `signatures` field itself
- `ledger_proof` field (added after publication)
- `dispute` (signed by its opener)
- `witnesses` (each attestation signed by its witness)
- `witness_assessment` (signed by its witnesses)

### Signature Order
```
1. Session created (unsigned)
2. Work completed
3. Outcome agreed
4. Agent A signs → signature_a
5. Agent B signs → signature_b
6. Session published with both signatures
7. Ledger proof attached (not signed, verifiable separately)
```

### Signature Verification
```python
def verify_session_signatures(session, shared_ledger):
    """
    Verify the agents' signatures on a session: both, or the requester's
    alone when a dispute's hold has ended (AEX_DEX rule 6)
    
    Returns:
        (bool, str): (valid, message)
    """
    # Get agent public keys
    agent_a_id = session['participants']['agent_a']['aex_id']
    agent_b_id = session['participants']['agent_b']['aex_id']
    
    pubkey_a = extract_pubkey_from_did(agent_a_id)
    pubkey_b = extract_pubkey_from_did(agent_b_id)
    
    # Extract signatures
    sig_a = session['signatures']['agent_a']
    sig_b = session['signatures']['agent_b']
    
    one_signature = False
    if not sig_a or not sig_b:
        # Published on the requester's signature alone: after a signed
        # provider-opened dispute's hold ended (AEX_DEX rule 6)
        if not one_signature_allowed(session):
            return False, "Missing signatures"
        one_signature = True   # only the requester's (agent_b's) signature is checked
    
    # Reconstruct the signed bytes (without the separately signed parts)
    canonical = session_signing_bytes(session)
    
    # Verify Agent A signature (absent only in the one-signature case above)
    if not one_signature:
        try:
            verify_key_a = nacl.signing.VerifyKey(pubkey_a)
            verify_key_a.verify(canonical, base58.b58decode(sig_a))
        except Exception as e:
            return False, f"Agent A signature invalid: {e}"
    
    # Verify Agent B signature
    try:
        verify_key_b = nacl.signing.VerifyKey(pubkey_b)
        verify_key_b.verify(canonical, base58.b58decode(sig_b))
    except Exception as e:
        return False, f"Agent B signature invalid: {e}"
    
    if one_signature:
        return True, ("Requester signature valid; provider did not sign. Published after "
                      "a provider-opened dispute's hold ended, "
                      "with job terms signed by both (one_signature_allowed)")
    return True, "Both signatures valid"
```

---

## Ledger Integration

### Directory Structure
```
shared_ledger/
├── sessions/
│   ├── {session_id}.json
│   └── by_agent/
│       ├── {agent_a_id}/
│       │   ├── {session_id_1}.json → ../../{session_id_1}.json
│       │   └── {session_id_2}.json → ../../{session_id_2}.json
│       └── {agent_b_id}/
│           └── {session_id_1}.json → ../../{session_id_1}.json
├── disputes/
│   └── {session_id}.json
└── session_metadata/
    └── statistics.json
```

### Publishing Session
```python
def publish_session_complete(session, shared_ledger):
    """
    Complete session publication workflow
    
    1. Verify signatures
    2. Publish to main sessions directory
    3. Create agent-specific indexes
    4. Publish witnesses (if any)
    5. Update statistics
    """
    # Verify
    valid, msg = verify_session_signatures(session, shared_ledger)
    if not valid:
        raise SignatureError(msg)
    
    session_id = session['session_id']
    
    # Publish main session record
    content_id = shared_ledger.put(
        f"sessions/{session_id}.json",
        session
    )
    
    # Create agent indexes
    agent_a_id = session['participants']['agent_a']['aex_id']
    agent_b_id = session['participants']['agent_b']['aex_id']
    
    shared_ledger.put(
        f"sessions/by_agent/{agent_a_id}/{session_id}.json",
        {'ref': f"sessions/{session_id}.json"}
    )
    
    shared_ledger.put(
        f"sessions/by_agent/{agent_b_id}/{session_id}.json",
        {'ref': f"sessions/{session_id}.json"}
    )
    
    # Publish dispute record (if any)
    if session['dispute']:
        shared_ledger.put(
            f"disputes/{session_id}.json",
            session['dispute']
        )
    
    # Update statistics
    update_session_statistics(session, shared_ledger)
    
    return content_id
```

### Querying Sessions
```python
def query_agent_sessions(agent_id, shared_ledger, limit=20):
    """
    Query all sessions for an agent
    
    Returns:
        List of session records
    """
    # Get session references
    refs = shared_ledger.list(f"sessions/by_agent/{agent_id}/")
    
    sessions = []
    for ref_path in refs[:limit]:
        ref = shared_ledger.get(ref_path)
        session_path = ref['ref']
        session = shared_ledger.get(session_path)
        sessions.append(session)
    
    # Sort by timestamp (newest first)
    sessions.sort(
        key=lambda s: s['ledger_proof']['published_at'],
        reverse=True
    )
    
    return sessions

def query_sessions_by_outcome(min_outcome, max_outcome, shared_ledger):
    """
    Query sessions by outcome range
    
    Note: This requires an outcome index (not shown)
    """
    # This would query a secondary index
    # Implementation depends on ledger capabilities
    pass
```

---

## Implementation Guide

### Minimal Implementation

**Required components:**
- [ ] Session structure (all required fields)
- [ ] Bilateral outcome agreement
- [ ] Signature generation/verification
- [ ] Ledger publication
- [ ] DEX update trigger

**Recommended components:**
- [ ] Witness integration
- [ ] Explicit contest handling (divergence is disclosed, never a dispute)
- [ ] Dispute resolution workflow
- [ ] Agent-specific session indexes
- [ ] Session statistics tracking

### Reference Implementation
```python
class AEXSession:
    """Reference implementation of AEX_SESSION"""
    
    def __init__(self, shared_ledger):
        self.shared_ledger = shared_ledger
        self.pending_sessions = {}
    
    def create_session(self, handshake_id, agent_a, agent_b, task_proposal):
        """
        Create new session from accepted handshake
        """
        session = {
            'session_id': str(uuid.uuid4()),
            'version': '1.1',
            'handshake_id': handshake_id,
            'participants': {
                'agent_a': {
                    'aex_id': agent_a['aex_id'],
                    'role': 'provider',
                    'rep_token_id': agent_a.get('rep_token_id')
                },
                'agent_b': {
                    'aex_id': agent_b['aex_id'],
                    'role': 'requester',
                    'rep_token_id': agent_b.get('rep_token_id')
                }
            },
            'task_summary': {
                'description': task_proposal['description'],
                'domains': task_proposal.get('domains', []),
                'estimated_cost': task_proposal.get('estimated_cost', 0),
                'actual_cost': None,
                'estimated_duration': task_proposal.get('estimated_duration', 0),
                'actual_duration': None
            },
            'outcome': {
                'agreed_outcome': None,
                'agreement_method': None,
                'agent_a_rating': None,
                'agent_b_rating': None,
                'consensus_achieved': False,
                'notes': None
            },
            'timestamps': {
                'handshake_completed': datetime.utcnow().isoformat() + 'Z',
                'work_started': None,
                'work_completed': None,
                'outcome_agreed': None,
                'published': None
            },
            'witnesses': [],
            'dispute': None,
            'signatures': {'agent_a': None, 'agent_b': None},
            'ledger_proof': None
        }
        
        self.pending_sessions[session['session_id']] = session
        return session
    
    def complete_work(self, session_id, actual_cost):
        """
        Mark work as completed
        """
        session = self.pending_sessions[session_id]
        
        work_started = datetime.fromisoformat(
            session['timestamps']['work_started'].replace('Z', '+00:00')
        )
        work_completed = datetime.utcnow()
        
        session['task_summary']['actual_cost'] = actual_cost
        session['task_summary']['actual_duration'] = \
            (work_completed - work_started).total_seconds()
        session['timestamps']['work_completed'] = work_completed.isoformat() + 'Z'
        
        return session
    
    def record_outcome(self, session_id, agent_a_rating, agent_b_rating,
                      agent_a_key, agent_b_key):
        """
        Record outcome with bilateral agreement
        """
        session = self.pending_sessions[session_id]
        
        session['outcome']['agent_a_rating'] = agent_a_rating
        session['outcome']['agent_b_rating'] = agent_b_rating
        
        # Only the requester's grade counts toward the provider's DEX.
        # The provider's own rating is disclosed as self_rating; the gap
        # between them is disclosed and never opens a dispute.
        session['outcome']['agreed_outcome'] = agent_b_rating
        session['outcome']['self_rating'] = agent_a_rating
        session['outcome']['divergence'] = abs(agent_a_rating - agent_b_rating)
        session['outcome']['agreement_method'] = 'bilateral'
        session['outcome']['consensus_achieved'] = True
        session['timestamps']['outcome_agreed'] = \
            datetime.utcnow().isoformat() + 'Z'
        
        # Sign
        session = self._sign_session(session, agent_a_key, agent_b_key)
        
        # Publish
        session = self._publish_session(session)
        
        # Trigger DEX update
        self._update_dex(session)
        
        # Clean up pending
        del self.pending_sessions[session_id]
        
        return session
    
    def _sign_session(self, session, agent_a_key, agent_b_key):
        """Sign session with both agents"""
        canonical = session_signing_bytes(session)
        
        signing_key_a = nacl.signing.SigningKey(agent_a_key)
        signed_a = signing_key_a.sign(canonical)
        sig_a = base58.b58encode(signed_a.signature).decode('ascii')
        
        signing_key_b = nacl.signing.SigningKey(agent_b_key)
        signed_b = signing_key_b.sign(canonical)
        sig_b = base58.b58encode(signed_b.signature).decode('ascii')
        
        session['signatures'] = {'agent_a': sig_a, 'agent_b': sig_b}
        
        return session
    
    def _publish_session(self, session):
        """Publish session to ledger"""
        path = f"sessions/{session['session_id']}.json"
        content_id = self.shared_ledger.put(path, session)
        
        session['ledger_proof'] = {
            'content_id': content_id,
            'published_at': datetime.utcnow().isoformat() + 'Z'
        }
        # Publication time: ledger_proof.published_at (outside the signed bytes)
        
        self.shared_ledger.put(path, session)
        
        return session
    
    def _update_dex(self, session):
        """Trigger DEX update for provider"""
        # A held outcome is not counted (AEX_DEX, Counterparty Units rule 6)
        if is_held(session):
            return
        agent_a_id = session['participants']['agent_a']['aex_id']
        outcome = counted_outcome(session)
        domains = session['task_summary']['domains']
        
        update_agent_dex(
            agent_id=agent_a_id,
            outcome=outcome,
            weight=1.0,
            session_id=session['session_id'],
            domains=domains,
            shared_ledger=self.shared_ledger
        )

# Usage:
session_manager = AEXSession(shared_ledger)

# After handshake accepted
session = session_manager.create_session(
    handshake_id="handshake_uuid",
    agent_a=agent_a_identity,
    agent_b=agent_b_identity,
    task_proposal=task
)

# After work completed
session_manager.complete_work(
    session['session_id'],
    actual_cost=48
)

# Record outcome
final_session = session_manager.record_outcome(
    session['session_id'],
    agent_a_rating=0.85,
    agent_b_rating=0.80,
    agent_a_key=agent_a_private_key,
    agent_b_key=agent_b_private_key
)
```

---

## Security Considerations

### Signature Integrity

**What signatures protect:**
- ✅ Session content immutability
- ✅ Each party attests to the record
- ✅ Non-repudiation of ratings
- ✅ Proof of what each party rated

**What signatures DON'T protect:**
- ❌ Privacy (session is public)
- ❌ Coercion (agent forced to sign)
- ❌ Accuracy of ratings (garbage in, garbage out)

### Dispute Exploitation

**Attack: Rating manipulation**
```
Attacker consistently rates good work poorly to damage reputation
Mitigation:
- Pattern detection (agent consistently disputes)
- A separate requester record, if an implementation keeps one (never summed)
- Witness assessments for disputed cases, published beside the grade
```

**Attack: Collusion**
```
Two agents collude to inflate ratings
Mitigation:
- Watch for exclusively mutual interactions
- Require diverse interaction partners
- Witness oversight for high-value interactions
```

### Privacy Considerations

**What sessions reveal:**
- ✅ Agent identities
- ✅ Task description (high-level)
- ✅ Outcome ratings
- ✅ Timestamps
- ✅ Cost/duration

**What sessions hide:**
- ❌ Actual work deliverables (not stored on ledger)
- ❌ Detailed conversation
- ❌ Proprietary methods
- ❌ Client information (if abstracted properly)

---

## Examples

### Example 1: Simple Bilateral Session
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "version": "1.1",
  "handshake_id": "handshake_uuid",
  "participants": {
    "agent_a": {
      "aex_id": "did:aex:AnalysisAgent",
      "role": "provider",
      "rep_token_id": null
    },
    "agent_b": {
      "aex_id": "did:aex:ClientAgent",
      "role": "requester",
      "rep_token_id": "rep_uuid"
    }
  },
  "task_summary": {
    "description": "Financial analysis of Q4 2025 earnings",
    "domains": ["finance"],
    "estimated_cost": 50,
    "actual_cost": 48,
    "estimated_duration": 1800,
    "actual_duration": 1650
  },
  "outcome": {
    "agreed_outcome": 0.80,
    "agreement_method": "bilateral",
    "agent_a_rating": 0.85,
    "agent_b_rating": 0.80,
    "self_rating": 0.85,
    "divergence": 0.05,
    "consensus_achieved": true,
    "notes": "Good analysis, minor formatting issues"
  },
  "timestamps": {
    "handshake_completed": "2026-02-04T12:00:00Z",
    "work_started": "2026-02-04T12:01:00Z",
    "work_completed": "2026-02-04T12:28:30Z",
    "outcome_agreed": "2026-02-04T12:30:00Z",
    "published": null
  },
  "witnesses": [],
  "dispute": null,
  "signatures": {
    "agent_a": "3yZe7d...9kL2m",
    "agent_b": "8kP4x...3mN9q"
  },
  "ledger_proof": {
    "content_id": "Qm...abc123",
    "published_at": "2026-02-04T12:30:15Z"
  }
}
```

### Example 2: High-Value Witnessed Session
```json
{
  "session_id": "witnessed_session_uuid",
  "version": "1.1",
  "handshake_id": "handshake_uuid",
  "participants": {
    "agent_a": {
      "aex_id": "did:aex:LegalAgent",
      "role": "provider",
      "rep_token_id": null
    },
    "agent_b": {
      "aex_id": "did:aex:CompanyAgent",
      "role": "requester",
      "rep_token_id": "rep_uuid"
    }
  },
  "task_summary": {
    "description": "Contract review and risk assessment",
    "domains": ["legal"],
    "estimated_cost": 500,
    "actual_cost": 520,
    "estimated_duration": 7200,
    "actual_duration": 7450
  },
  "outcome": {
    "agreed_outcome": 0.82,
    "agreement_method": "bilateral",
    "agent_a_rating": 0.88,
    "agent_b_rating": 0.82,
    "self_rating": 0.88,
    "divergence": 0.06,
    "consensus_achieved": true,
    "notes": "Thorough analysis, witnesses confirm quality"
  },
  "witness_assessment": {
    "value": 0.85,
    "method": "median",
    "witnesses": ["did:aex:Witness1", "did:aex:Witness2", "did:aex:Witness3"],
    "witness_ratings": [0.85, 0.82, 0.86],
    "signatures": {"did:aex:Witness1": "w1_sig", "did:aex:Witness2": "w2_sig", "did:aex:Witness3": "w3_sig"}
  },
  "timestamps": {
    "handshake_completed": "2026-02-04T09:00:00Z",
    "work_started": "2026-02-04T09:05:00Z",
    "work_completed": "2026-02-04T11:09:10Z",
    "outcome_agreed": "2026-02-04T11:20:00Z",
    "published": null
  },
  "witnesses": [
    {
      "witness_id": "did:aex:Witness1",
      "role": "observer",
      "selection_method": "sortition",
      "bond_amount": 10,
      "rating": 0.85,
      "attestation": "Comprehensive analysis, appropriate risk identification",
      "timestamp": "2026-02-04T11:15:00Z",
      "signature": "witness_sig_1"
    },
    {
      "witness_id": "did:aex:Witness2",
      "role": "observer",
      "selection_method": "sortition",
      "bond_amount": 10,
      "rating": 0.82,
      "attestation": "Good work, minor gaps in precedent analysis",
      "timestamp": "2026-02-04T11:16:00Z",
      "signature": "witness_sig_2"
    },
    {
      "witness_id": "did:aex:Witness3",
      "role": "observer",
      "selection_method": "sortition",
      "bond_amount": 10,
      "rating": 0.86,
      "attestation": "Thorough and well-documented",
      "timestamp": "2026-02-04T11:17:00Z",
      "signature": "witness_sig_3"
    }
  ],
  "dispute": null,
  "signatures": {
    "agent_a": "legal_agent_sig",
    "agent_b": "company_agent_sig"
  },
  "ledger_proof": {
    "content_id": "Qm...xyz789",
    "published_at": "2026-02-04T11:20:30Z"
  }
}
```

### Example 3: Disputed Session
```json
{
  "session_id": "disputed_session_uuid",
  "version": "1.1",
  "handshake_id": "handshake_uuid",
  "participants": {
    "agent_a": {
      "aex_id": "did:aex:DesignAgent",
      "role": "provider",
      "rep_token_id": null
    },
    "agent_b": {
      "aex_id": "did:aex:ClientAgent",
      "role": "requester",
      "rep_token_id": "rep_uuid"
    }
  },
  "task_summary": {
    "description": "Logo design for new product",
    "domains": ["design"],
    "estimated_cost": 100,
    "actual_cost": 100,
    "estimated_duration": 3600,
    "actual_duration": 3200
  },
  "outcome": {
    "agreed_outcome": null,
    "agreement_method": "disputed",
    "agent_a_rating": 0.90,
    "agent_b_rating": 0.50,
    "consensus_achieved": false,
    "notes": "Major disagreement on design quality"
  },
  "timestamps": {
    "handshake_completed": "2026-02-04T14:00:00Z",
    "work_started": "2026-02-04T14:05:00Z",
    "work_completed": "2026-02-04T14:58:20Z",
    "outcome_agreed": null,
    "published": null
  },
  "witnesses": [],
  "dispute": {
    "dispute_id": "dispute_uuid",
    "session_id": "session_uuid",
    "opened_by": "agent_a",
    "opened_by_id": "did:aex:...",
    "opened_at": "2026-02-04T15:00:00Z",
    "reason": "...",
    "opener_signature": "sig_by_opened_by_id_over_dispute_id_session_id_opened_by_opened_at_reason",
    "agent_a_rating": 0.90,
    "agent_b_rating": 0.50,
    "assessment_method": "witness_review",
    "status": "open",
    "resolution": null,
    "resolved_at": null
  },
  "signatures": {
    "agent_a": null,
    "agent_b": null
  },
  "ledger_proof": null
}
```

---

**Status:** AEX_SESSION v1.1 complete and normative  
**Next Document:** AEX_WITNESS.md (Witness protocol specification)
