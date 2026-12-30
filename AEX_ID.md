# AEX_ID v1.1
## Persistent Identity and Lineage for Synthetic Agents

**Last Updated:** February 5, 2026

---

## Table of Contents

1. [Overview](#overview)
2. [Design Principles](#design-principles)
3. [AEX_ID Structure](#aex_id-structure)
4. [Cryptographic Foundation](#cryptographic-foundation)
5. [DID Format](#did-format)
6. [Identity Creation](#identity-creation)
7. [Identity Verification](#identity-verification)
8. [Fork Events](#fork-events)
9. [Lineage Tracking](#lineage-tracking)
10. [Identity Stakes (Optional)](#identity-stakes-optional)
11. [Ledger Integration](#ledger-integration)
12. [Implementation Guide](#implementation-guide)
13. [Security Considerations](#security-considerations)
14. [Examples](#examples)

---

## Overview

AEX_ID defines the identity substrate for synthetic agents. It establishes **who an agent is**, independent of:

- Internal architecture (LLM, symbolic, hybrid)
- Model weights or parameters
- Hosting platform or infrastructure
- Current capabilities or version
- Reputation (AEX_DEX)
- Experience (AEX_HEX)
- Authorization (AEX_REP)

### Core Functions

1. **Persistent identification** - Stable identity across sessions
2. **Cryptographic verification** - Prove control of identity
3. **Lineage tracking** - Transparent history of forks/updates
4. **Portable representation** - Works across platforms
5. **Stake binding** - Optional economic commitment

### What AEX_ID Is NOT

❌ A capability descriptor (use AEX_HEX for experience corpus)  
❌ A reputation system (use AEX_DEX for behavioral reliability)  
❌ An authorization token (use AEX_REP for delegation)  
❌ A runtime environment  
❌ A model registry  

### Relationship to Other Primitives

**AEX_ID provides the foundation:**
- **DEX** is bound to identity - fork events trigger DEX inheritance
- **HEX** is bound to identity - fork events trigger HEX inheritance
- **REP** delegates on behalf of identity - revocation tied to identity

**When an agent forks** (any change to how it behaves, including a change of the model under it):
- The fork is recorded as a signed fork event, and identity lineage is preserved
- By default the forked agent is the **same agent** and keeps its AEX_ID. The operator may instead register it as a **new agent**, which must declare its parent
- DEX is inherited with the fork's discount λ applied to the parent's evidence (for example λ = 0.5 for a major fork); the prior is counted once
- HEX is inherited with the same λ
- REP may or may not transfer (depends on delegation scope)  

---

## Design Principles

### 1. Persistence
Agent identity survives:
- Session boundaries
- Platform migrations
- Model updates
- Infrastructure changes

### 2. Cryptographic Grounding
Identity is **bound to a keypair**, not a username, database entry, or human assertion.

### 3. Fork Awareness
Identity continuity is **not assumed**. Changes are first-class events with quantified impact.

### 4. Minimal Metadata
AEX_ID contains only what's necessary for verification. Domain-specific data belongs elsewhere.

### 5. Interoperability
Uses W3C DID standard for maximum compatibility.

---

## AEX_ID Structure

### Required Fields
```json
{
  "aex_id": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM",
  "public_key": "ed25519:A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "created_at": "2026-02-04T12:00:00Z",
  "lineage": {
    "parent_id": null,
    "fork_history": []
  },
  "stake": null,
  "signature": "ed25519_self_signature"
}
```

### Field Definitions

#### `aex_id` (required)
- Type: String (DID format)
- Format: `did:aex:<base58(public_key)>`
- Purpose: Globally unique, self-verifying identifier
- Length: ~50 characters
- Example: `did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM`

#### `public_key` (required)
- Type: String
- Format: `ed25519:<base58(32_byte_key)>`
- Purpose: Public key for signature verification
- Derivation: From private key via Ed25519 curve
- Example: `ed25519:A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6`

#### `created_at` (required)
- Type: ISO 8601 timestamp (UTC)
- Purpose: Identity creation time
- Immutable: Cannot be changed after creation
- Example: `2026-02-04T12:00:00Z`

#### `lineage` (required)
- Type: Object
- Purpose: Track identity evolution through forks
- Contains:
  - `parent_id`: DID of parent (null for root identities). A same-agent fork does not change it.
  - `fork_history`: Array of fork event references, including same-agent forks

#### `stake` (optional)
- Type: Object or null
- Purpose: Economic commitment bound to identity
- See [Identity Stakes](#identity-stakes-optional) section

#### `signature` (required)
- Type: String (base58-encoded Ed25519 signature)
- Purpose: Self-signature proving control of private key
- Signed over: Canonical JSON of all fields except signature
- Length: ~88 characters

---

## Cryptographic Foundation

### Ed25519 Signature Scheme

**Why Ed25519:**
- **Speed:** 70,000 signatures/sec, 20,000 verifications/sec
- **Size:** 32-byte keys, 64-byte signatures
- **Security:** ~128-bit security level (equivalent to 3072-bit RSA)
- **Simplicity:** No parameter choices, deterministic
- **Safety:** Resistant to timing attacks, no malleability

### Key Generation
```python
import nacl.signing
import nacl.encoding

def generate_keypair():
    """
    Generate Ed25519 keypair for AEX_ID
    """
    # Generate signing key (contains both private and public)
    signing_key = nacl.signing.SigningKey.generate()
    
    # Extract keys
    private_key = signing_key.encode(encoder=nacl.encoding.RawEncoder)
    public_key = signing_key.verify_key.encode(encoder=nacl.encoding.RawEncoder)
    
    return {
        'private_key': private_key,  # 32 bytes, keep secret
        'public_key': public_key      # 32 bytes, share publicly
    }

# Example output:
{
  'private_key': b'\x1a\x2b\x3c...',  # 32 bytes
  'public_key': b'\x4d\x5e\x6f...'    # 32 bytes
}
```

### Signature Generation
```python
import json
import nacl.signing
import nacl.encoding
import base58

def sign_aex_id(aex_id_dict, private_key):
    """
    Sign an AEX_ID object
    """
    # Remove signature field if present
    aex_id_dict.pop('signature', None)
    
    # Create canonical JSON representation
    canonical = json.dumps(
        aex_id_dict,
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False
    ).encode('utf-8')
    
    # Sign with Ed25519
    signing_key = nacl.signing.SigningKey(private_key)
    signed = signing_key.sign(canonical)
    signature = signed.signature  # First 64 bytes
    
    # Encode signature as base58
    signature_b58 = base58.b58encode(signature).decode('ascii')
    
    # Attach signature
    aex_id_dict['signature'] = signature_b58
    
    return aex_id_dict
```

### Signature Verification
```python
def verify_aex_id_signature(aex_id_dict):
    """
    Verify AEX_ID self-signature
    """
    # Extract and decode signature
    signature_b58 = aex_id_dict.pop('signature')
    signature = base58.b58decode(signature_b58)
    
    # Reconstruct canonical form
    canonical = json.dumps(
        aex_id_dict,
        sort_keys=True,
        separators=(',', ':'),
        ensure_ascii=False
    ).encode('utf-8')
    
    # Extract public key from DID
    public_key = extract_pubkey_from_did(aex_id_dict['aex_id'])
    
    # Verify signature
    verify_key = nacl.signing.VerifyKey(public_key)
    try:
        verify_key.verify(canonical, signature)
        return True, "Signature valid"
    except nacl.exceptions.BadSignatureError:
        return False, "Invalid signature"
```

---

## DID Format

### Specification

AEX uses W3C Decentralized Identifiers (DIDs) with custom method `aex`.

**Format:**
```
did:aex:<base58(ed25519_public_key)>
```

**Components:**
- `did` - DID scheme identifier
- `aex` - Method name (AEX Protocol)
- `<base58(public_key)>` - Base58-encoded 32-byte Ed25519 public key

### Properties

1. **Self-verifying:** Public key embedded in identifier
2. **No registry required:** Can be verified independently
3. **Collision-resistant:** 2^256 address space
4. **Portable:** Works across any system understanding DIDs
5. **Deterministic:** Same public key always produces same DID

### DID Generation
```python
import base58

def pubkey_to_did(public_key):
    """
    Convert Ed25519 public key to DID
    
    Args:
        public_key: 32-byte Ed25519 public key (bytes)
    
    Returns:
        str: DID in format did:aex:<base58>
    """
    # Encode public key as base58
    pubkey_b58 = base58.b58encode(public_key).decode('ascii')
    
    # Construct DID
    did = f"did:aex:{pubkey_b58}"
    
    return did

# Example:
public_key = b'\x4d\x5e\x6f...'  # 32 bytes
did = pubkey_to_did(public_key)
# Result: "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM"
```

### DID Resolution
```python
def extract_pubkey_from_did(did):
    """
    Extract public key from AEX DID
    
    Args:
        did: str in format did:aex:<base58>
    
    Returns:
        bytes: 32-byte Ed25519 public key
    """
    # Validate format
    if not did.startswith('did:aex:'):
        raise ValueError(f"Invalid DID format: {did}")
    
    # Extract base58 part
    pubkey_b58 = did[8:]  # Skip "did:aex:"
    
    # Decode
    public_key = base58.b58decode(pubkey_b58)
    
    # Validate length
    if len(public_key) != 32:
        raise ValueError(f"Invalid public key length: {len(public_key)}")
    
    return public_key

# Example:
did = "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM"
public_key = extract_pubkey_from_did(did)
# Result: 32-byte public key
```

### DID Document (Optional)

AEX_ID is **self-sufficient** and doesn't require a separate DID Document. However, for compatibility with existing DID infrastructure, a minimal DID Document can be generated:
```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM",
  "verificationMethod": [{
    "id": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM#key-1",
    "type": "Ed25519VerificationKey2020",
    "controller": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM",
    "publicKeyMultibase": "z6MkpTHR8VNsBxYAAWHut2Geadd9jSwuBV8xRoAnwWsdvktH"
  }],
  "authentication": [
    "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM#key-1"
  ],
  "created": "2026-02-04T12:00:00Z"
}
```

---

## Identity Creation

### Step-by-Step Process

**Step 1: Generate keypair**
```python
keypair = generate_keypair()
private_key = keypair['private_key']  # Store securely!
public_key = keypair['public_key']
```

**Step 2: Create DID**
```python
aex_id = pubkey_to_did(public_key)
# Result: "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM"
```

**Step 3: Construct AEX_ID object**
```python
aex_id_obj = {
    'aex_id': aex_id,
    'public_key': f"ed25519:{base58.b58encode(public_key).decode('ascii')}",
    'created_at': datetime.utcnow().isoformat() + 'Z',
    'lineage': {
        'parent_id': None,
        'fork_history': []
    },
    'stake': None
}
```

**Step 4: Sign the object**
```python
signed_aex_id = sign_aex_id(aex_id_obj, private_key)
```

**Step 5: Publish to shared ledger**
```python
shared_ledger.put(
    path=f"identities/{aex_id}/aex_id.json",
    data=signed_aex_id
)
```

**Step 6: Initialize DEX score**
```python
initial_dex = {
    'agent_id': aex_id,
    'alpha': 1.0,
    'beta': 1.0,
    'last_updated': datetime.utcnow().isoformat() + 'Z',
    'fork_lineage': [],
    'since_forks': []
}

signed_dex = sign_dex(initial_dex, private_key)

shared_ledger.put(
    path=f"dex/{aex_id}/current.json",
    data=signed_dex
)
```

### Complete Creation Example
```python
def create_aex_identity():
    """
    Complete identity creation workflow
    """
    # Generate keys
    keypair = generate_keypair()
    private_key = keypair['private_key']
    public_key = keypair['public_key']
    
    # Create DID
    aex_id = pubkey_to_did(public_key)
    
    # Construct identity
    identity = {
        'aex_id': aex_id,
        'public_key': f"ed25519:{base58.b58encode(public_key).decode('ascii')}",
        'created_at': datetime.utcnow().isoformat() + 'Z',
        'lineage': {
            'parent_id': None,
            'fork_history': []
        },
        'stake': None
    }
    
    # Sign
    signed_identity = sign_aex_id(identity, private_key)
    
    # Publish to ledger
    shared_ledger.put(
        path=f"identities/{aex_id}/aex_id.json",
        data=signed_identity
    )
    
    # Initialize DEX
    initial_dex = {
        'agent_id': aex_id,
        'alpha': 1.0,
        'beta': 1.0,
        'last_updated': datetime.utcnow().isoformat() + 'Z',
        'fork_lineage': [],
        'since_forks': [],
        'signature': None
    }
    signed_dex = sign_dex(initial_dex, private_key)
    
    shared_ledger.put(
        path=f"dex/{aex_id}/current.json",
        data=signed_dex
    )
    
    return {
        'aex_id': aex_id,
        'private_key': private_key,  # STORE SECURELY!
        'public_key': public_key,
        'identity': signed_identity,
        'initial_dex': signed_dex
    }
```

---

## Identity Verification

### Verification Checklist

When receiving an AEX_ID, verify:

1. ✅ Signature valid (Ed25519)
2. ✅ Public key matches DID
3. ✅ Not on local blocklist
4. ✅ Fork lineage valid (if present)
5. ✅ Stake valid (if claimed)

### Complete Verification Function
```python
def verify_aex_identity(aex_id_dict, local_blocklist, shared_ledger):
    """
    Complete identity verification
    
    Returns:
        (bool, str): (success, message)
    """
    # Check 1: Verify signature
    sig_valid, sig_msg = verify_aex_id_signature(aex_id_dict.copy())
    if not sig_valid:
        return False, f"Invalid signature: {sig_msg}"
    
    # Check 2: Verify public key matches DID
    extracted_pubkey = extract_pubkey_from_did(aex_id_dict['aex_id'])
    claimed_pubkey = base58.b58decode(
        aex_id_dict['public_key'].split(':')[1]
    )
    
    if extracted_pubkey != claimed_pubkey:
        return False, "Public key does not match DID"
    
    # Check 3: Check local blocklist
    if aex_id_dict['aex_id'] in local_blocklist:
        return False, "Agent on local blocklist"
    
    # Check 4: Verify fork lineage (if present)
    if aex_id_dict['lineage']['parent_id']:
        lineage_valid, lineage_msg = verify_fork_lineage(
            aex_id_dict,
            shared_ledger
        )
        if not lineage_valid:
            return False, f"Invalid lineage: {lineage_msg}"
    
    # Check 5: Verify stake (if claimed)
    if aex_id_dict['stake']:
        stake_valid, stake_msg = verify_stake_proof(
            aex_id_dict['stake']
        )
        if not stake_valid:
            return False, f"Invalid stake: {stake_msg}"
    
    return True, "Identity verified"
```

### Verification Performance
```
Typical verification time: 2-10ms

Breakdown:
- Signature verification: 1-5ms (Ed25519 is fast)
- Public key extraction: <1ms
- Blocklist check: <1ms (hash lookup)
- Fork lineage verification: 1-3ms (ledger query)
- Stake verification: 0ms (if no stake) or 1-5ms (external query)
```

---

## Fork Events

### Fork Event Structure
```json
{
  "fork_id": "550e8400-e29b-41d4-a716-446655440000",
  "registered_as": "new_agent",
  "parent_id": "did:aex:ParentAgentPublicKey",
  "child_id": "did:aex:ChildAgentPublicKey",
  "fork_type": "major",
  "timestamp": "2026-02-04T12:00:00Z",
  "reason": "Major model upgrade from GPT-4 to GPT-5 architecture",
  "initiator": {"kind": "operator", "id": "did:aex:AgentDeveloperPublicKey", "signature": "initiator_signature"},
  "parent_dex_snapshot": {
    "alpha": 50.0,
    "beta": 10.0,
    "score": 0.833,
    "confidence": 60.0
  },
  "parent_hex_snapshot": {
    "total_domains": 15,
    "total_experience": 250,
    "top_domains": [
      {"domain": "translation.fr_en", "count": 80, "confidence": 0.92},
      {"domain": "summarization", "count": 60, "confidence": 0.88},
      {"domain": "coding.python", "count": 50, "confidence": 0.85}
    ]
  },
  "signature": "parent_signature_approving_fork",
  "child_signature": "child_signature_binding_its_key"
}
```

### Fork Types

| Type | Reference λ (a marketplace setting) | Use Case |
|------|---------------------|----------|
| **bugfix** | 1.0 | Security patch, typo fix, minor correction |
| **minor** | 0.8 | Prompt update, skill addition, dependency bump |
| **major** | 0.5 | Model version upgrade, architecture change, feature rewrite |
| **override** | 0.1 | Change to a completely different model, platform migration, complete rewrite, external takeover |

**Note:** The fork type sets λ only. λ is applied once at inheritance to discount the parent's history, and post-fork work counts at full weight. There is no observation window and nothing "clears": what the agent has done since each fork is published beside its rating as facts, one entry per fork, and each hirer sets its own minimum and scope (AEX_DEX, Since-Fork Facts). Witnessing after a fork needs the same number of distinct counterparties since the fork, whatever the type.

### Model Changes and Continuity

**A change of the model under an agent is a fork, and fork mechanics apply.** A version upgrade within the same model family is a `major` fork. A change to a completely different model is an `override` fork (reference λ = 0.1).

**Same agent or new agent.** Every fork event declares `registered_as`:
- **`same_agent`** (the default): the agent keeps its AEX_ID. `child_id` MUST equal `parent_id`, and the agent's own key signs (for a platform-initiated fork, see Signatures). The fork starts a new segment of the agent's record (the part of the record between two forks). Its starting DEX is its prior record, discounted by the fork's λ (AEX_DEX, Fork-Aware Weighting). Declining to inherit is not available: keeping the identity while dropping its history is not allowed.
- **`new_agent`**: the operator registers the fork as a new agent. `child_id` MUST differ from `parent_id`. **The operator MUST declare the parent.** The new agent inherits its parent's record, discounted by the same λ. The operator may decline the inheritance; the child then starts at the plain prior, and its profile shows "forked from ⟨parent⟩ (DEX ⟨score⟩ · ⟨confidence⟩ at fork), history not carried".

A key rotation is not a fork. It changes no behaviour and inherits nothing, and it is never recorded as a fork event.

**Who triggered the fork.** `initiator` is required: `{kind: "agent" | "operator" | "platform", id, signature}`, signed by the initiator. The discount λ never depends on the initiator.

**Signatures.**
- **Inheritance requires the parent's signature** (`signature`). A declared parent without it is a **lineage claim**: it is shown, it inherits nothing, and it does not extend the lineage.
- **A `new_agent` fork also requires the child's signature** (`child_signature`), binding the child's key. Without it, a parent key could name someone else's AEX_ID as its child.
- **A platform-initiated fork that the agent does not sign** is published with the platform's signature as initiator and no parent `signature`. It is shown, never blocked. It applies the fork's λ to that marketplace's or platform's own ratings of the agent, and extends no lineage elsewhere (AEX_DEX, Counterparty Units rule 2). A missing agent signature never makes the platform's act the agent's breach.
  - Any event that is not platform-initiated and has no parent `signature` is a lineage claim. Declaring "platform" falsely gains nothing beyond that platform's own ratings.
  - The agent may sign later. That is a new fork event that references the original `fork_id` (`countersigns_fork_id`) and carries the agent's `signature`. It supersedes the original, which is never deleted, and from then on the fork applies everywhere.
  - `child_signature` stays required for every `new_agent` fork, whoever initiated it.
  - Readers verify the signatures an event carries and never infer one.
- **A key that cannot sign.** If the parent key was rotated, the current key signs. If it is lost or compromised, there is no inheritance, and the event stands as a lineage claim.

**Each marketplace is the reference for the ratings it publishes**, and all start from this specification. Every published rating declares the protocol release it was computed under (`spec_version`). A marketplace may check whether a new agent is similar to its parent; if it does, it publishes the result as a fact with its evidence, beside the inherited figure. The check does not gate the inheritance; the parent's signature does.

### Undeclared Forks Found Later

When any of these is found later:
- a model change that was not declared as a fork;
- a new agent's parent that was not declared;
- **a fork declared as a type the evidence does not support, lighter or heavier** (for example a new model declared `bugfix`, or a patch declared `override`);
- **a fork that did not happen** (a fork declared where the evidence shows no change);
- **a wrong parent**: the declared parent is not the identity that was actually changed (for example an older, better identity of the same operator, named instead of the one the agent replaced);

then:
1. **What is recorded, and the recompute.** The class of the evidence (below) decides whether a fork is recorded, of which type, and from which parent; that is part of the shared record. Each marketplace then recomputes the rating with **its own λ for the type the evidence supports**, from **the parent the evidence supports**, as if the fork had been declared truthfully when it happened. A fork that did not happen is removed: its two segments are one. If the evidence shows the declared parent is wrong but supports no other, the inheritance from the declared parent is withdrawn, and the declared parent becomes a lineage claim. On discovery, an agent's rating is exactly what it would have been had it declared truthfully, and never better. The since-fork facts (AEX_DEX) then show the fork type found, not the one declared.
2. Declining the inheritance is not available retroactively.
3. Ratings earned since then stand, at full weight.
4. The agent's record carries a mark naming the breach (for example "parent undeclared at registration; found ⟨date⟩ by ⟨finder⟩ on ⟨evidence⟩", "declared bugfix; evidence supports override", or "declared parent ⟨A⟩; evidence supports ⟨B⟩"). The mark is append-only: a mark later shown wrong gets a superseding fact ("withdrawn by ⟨finder⟩" or "overturned by ⟨adjudicator⟩"), and is never deleted. It names the breach, not a culprit, and it stays with the agent if the agent changes hands.

There is no further penalty in the protocol. Marketplace sanctions are each marketplace's own governance.

**Which evidence may move a rating:**

| Class | What qualifies | Effect |
|---|---|---|
| **Self-verifying** | Evidence any reader can check from public signed objects, binding each identity only through its own key: one key that has validly signed both identity records; an object signed by both identities' keys; a fork event, published late, that carries the signatures above. | Items 1–4 apply, and counterparty units are merged (AEX_DEX, Counterparty Units). |
| **Held by one marketplace** | Evidence only one marketplace can see. | It moves only that marketplace's own ratings, published as a fact with its author and a commitment to the evidence. It never moves another marketplace's numbers. |
| **One-sided statement** | A statement about another identity, signed by only one identity's key. An operator's signature alone counts for nothing, because the protocol cannot prove which identities an operator owns. | It counts only for the identities whose own keys signed it. It never merges, recomputes or marks the other identity. |
| **Assertion** | Anything else. | Shown, with its author and date and the operator's response. Never applied. |

Anyone may file. Filing changes nothing; only the class of the evidence has effect. A contest against self-verifying evidence cannot dispute the signature; it can assert key compromise or a forged binding, and it is shown beside the mark until a superseding fact appears. Every recompute supersedes and never deletes, carries its date and author, and leaves records already issued as of an earlier date unchanged.

### Fork Creation Process

**Step 1: Parent agent authorizes fork**
```python
def create_fork(parent_agent, fork_type, reason, initiator, registered_as='same_agent'):
    """
    Create a fork event.

    registered_as: 'same_agent' (default; the agent keeps its AEX_ID) or 'new_agent'.
    initiator: {'kind': 'agent' | 'operator' | 'platform', 'id': aex_id}; the initiator
    signs separately (sign_initiator).
    """
    if registered_as == 'new_agent':
        child_keypair = generate_keypair()
        child_aex_id = pubkey_to_did(child_keypair['public_key'])
    else:
        child_keypair = None
        child_aex_id = parent_agent['aex_id']   # same agent, same AEX_ID

    # Get parent's current DEX
    parent_dex = shared_ledger.get(
        f"dex/{parent_agent['aex_id']}/current.json"
    )

    # Get parent's current HEX
    parent_hex = shared_ledger.get(
        f"hex/{parent_agent['aex_id']}/current.json"
    )

    # The fork event carries its type. λ is each marketplace's setting
    # (AEX_DEX, Settings and Translation), never part of the event

    # Create fork event
    fork_event = {
        'fork_id': str(uuid.uuid4()),
        'registered_as': registered_as,
        'parent_id': parent_agent['aex_id'],
        'child_id': child_aex_id,
        'fork_type': fork_type,
        'timestamp': datetime.utcnow().isoformat() + 'Z',
        'reason': reason,
        'initiator': initiator,
        'parent_dex_snapshot': {
            'alpha': parent_dex['alpha'],
            'beta': parent_dex['beta'],
            'score': parent_dex['alpha'] / (parent_dex['alpha'] + parent_dex['beta']),
            'confidence': parent_dex['alpha'] + parent_dex['beta']
        },
        'parent_hex_snapshot': {
            'total_domains': len(parent_hex['experience']) if parent_hex else 0,
            'total_experience': sum(e['count'] for e in parent_hex['experience']) if parent_hex else 0,
            'top_domains': sorted(
                parent_hex['experience'],
                key=lambda e: e['count'] * e['confidence'],
                reverse=True
            )[:5] if parent_hex else []  # Top 5 domains
        }
    }

    # Parent signs (authorizes inheritance)
    signed_fork = sign_fork_event(fork_event, parent_agent['private_key'])

    # A new agent's key also signs, binding the child
    if registered_as == 'new_agent':
        signed_fork = add_child_signature(signed_fork, child_keypair['private_key'])

    # The initiator signs separately (sign_initiator). A platform-initiated
    # fork may be published without the parent signature (see Signatures).

    return signed_fork, child_keypair

FORK_TYPES = ('bugfix', 'minor', 'major', 'override')   # unknown types are refused

```

**Step 2: Publish fork event**
```python
# Publish to shared ledger
shared_ledger.put(
    path=f"identities/{parent_id}/fork_events/{fork_id}.json",
    data=signed_fork
)
```

**Step 3: Create child identity** (new-agent forks only; a same-agent fork appends its `fork_id` to the agent's own `fork_history`)
```python
def create_child_identity(fork_event, child_keypair):
    """
    Create child agent identity with lineage
    """
    child_identity = {
        'aex_id': fork_event['child_id'],
        'public_key': f"ed25519:{base58.b58encode(child_keypair['public_key']).decode('ascii')}",
        'created_at': datetime.utcnow().isoformat() + 'Z',
        'lineage': {
            'parent_id': fork_event['parent_id'],
            'fork_history': [fork_event['fork_id']]
        },
        'stake': None
    }
    
    # Child signs its own identity
    signed_identity = sign_aex_id(child_identity, child_keypair['private_key'])
    
    # Publish
    shared_ledger.put(
        path=f"identities/{fork_event['child_id']}/aex_id.json",
        data=signed_identity
    )
    
    return signed_identity
```

**Step 4: Initialize child DEX with inherited reputation**
```python
def initialize_child_dex(fork_event, child_keypair, settings, agent_private_key=None):
    """
    Calculate child's initial DEX from parent: the score is kept and
    confidence falls (AEX_DEX, Inheritance). λ is this marketplace's setting.
    """
    parent_dex = fork_event['parent_dex_snapshot']
    fork_weight = settings['fork_lambda'][fork_event['fork_type']]
    
    s = parent_dex['alpha'] / (parent_dex['alpha'] + parent_dex['beta'])
    confidence = 2.0 + fork_weight * (parent_dex['alpha'] + parent_dex['beta'] - 2.0)
    child_alpha, child_beta = s * confidence, (1 - s) * confidence
    
    # Create the child DEX. Its since-fork facts start empty (AEX_DEX,
    # Since-Fork Facts); nothing "clears"
    child_dex = {
        'agent_id': fork_event['child_id'],
        'alpha': child_alpha,
        'beta': child_beta,
        'last_updated': datetime.utcnow().isoformat() + 'Z',
        'fork_lineage': [
            {
                'parent_id': fork_event['parent_id'],
                'fork_id': fork_event['fork_id'],
                'fork_weight': fork_weight,
                'parent_dex': parent_dex
            }
        ],
        # a new entry for this fork goes first; older entries keep counting
        'since_forks': [since_fork_facts([], fork_event)] + parent_dex.get('since_forks', [])
    }
    
    # Sign and publish: a new agent signs with its own key; a same-agent
    # fork (child_keypair is None) signs with the agent's existing key and
    # starts a new segment of its record
    signing_key = child_keypair['private_key'] if child_keypair else agent_private_key
    signed_dex = sign_dex(child_dex, signing_key)
    
    shared_ledger.put(
        path=f"dex/{fork_event['child_id']}/current.json",
        data=signed_dex
    )
    
    return signed_dex
```

**Step 4.5: Initialize child HEX with inherited experience**
```python
def initialize_child_hex(fork_event, child_keypair):
    """
    Calculate child's initial HEX from parent with fork weighting
    
    HEX inheritance follows same fork weight as DEX:
    - bugfix (1.0): Full experience transfer
    - major (0.5): Half experience transfer
    - override (0.1): Minimal experience transfer
    """
    parent_hex = shared_ledger.get(
        f"hex/{fork_event['parent_id']}/current.json"
    )
    
    if not parent_hex:
        # Parent has no HEX, child starts empty
        child_hex = {
            'hex_id': str(uuid.uuid4()),
            'aex_id': fork_event['child_id'],
            'experience': [],
            'traits': {},
            'operational_vitals': {
                'drift_score': 0.0,
                'stability': 1.0,
                'fork_depth': 1
            }
        }
    else:
        fork_weight = settings['fork_lambda'][fork_event['fork_type']]   # this marketplace's λ
        
        # Inherit experience with weight applied
        inherited_experience = []
        for exp in parent_hex['experience']:
            # Apply fork weight to count
            weighted_count = int(exp['count'] * fork_weight)
            
            # Reduce confidence slightly (fork introduces uncertainty)
            confidence_penalty = 0.1 * (1 - fork_weight)
            new_confidence = max(0.5, exp['confidence'] - confidence_penalty)
            
            if weighted_count > 0:  # Only keep non-zero experience
                inherited_experience.append({
                    'domain': exp['domain'],
                    'count': weighted_count,
                    'confidence': new_confidence,
                    'last_updated': datetime.utcnow().isoformat() + 'Z'
                })
        
        # Inherit traits (full transfer)
        inherited_traits = parent_hex.get('traits', {})
        
        # Update operational vitals
        parent_vitals = parent_hex.get('operational_vitals', {})
        fork_depth = parent_vitals.get('fork_depth', 0) + 1
        
        child_hex = {
            'hex_id': str(uuid.uuid4()),
            'aex_id': fork_event['child_id'],
            'experience': inherited_experience,
            'traits': inherited_traits,
            'operational_vitals': {
                'drift_score': 0.0,  # Reset drift score
                'stability': 0.95,   # Slightly reduced stability after fork
                'fork_depth': fork_depth
            }
        }
    
    # Sign and publish
    signed_hex = sign_hex(child_hex, child_keypair['private_key'])
    
    shared_ledger.put(
        path=f"hex/{fork_event['child_id']}/current.json",
        data=signed_hex
    )
    
    return signed_hex


# Example inheritance calculation:
# Parent HEX:
parent_hex_example = {
    'experience': [
        {'domain': 'translation.fr_en', 'count': 100, 'confidence': 0.92},
        {'domain': 'summarization', 'count': 50, 'confidence': 0.85}
    ]
}

# Major fork (weight=0.5):
child_hex_example = {
    'experience': [
        {'domain': 'translation.fr_en', 'count': 50, 'confidence': 0.87},  # 100*0.5, 0.92-0.05
        {'domain': 'summarization', 'count': 25, 'confidence': 0.80}       # 50*0.5, 0.85-0.05
    ]
}
```

**Key insight:** HEX inheritance mirrors DEX inheritance
- Same fork weight applies (0.1, 0.5, or 1.0)
- Experience counts are weighted down
- Confidence is slightly reduced (fork introduces uncertainty)
- Traits carry over fully
- Operational vitals are reset/adjusted
```

### Fork Weights Are Local

The fork type is part of the shared record. Its weight λ is each marketplace's setting, disclosed with every rating it publishes (AEX_DEX, Settings and Translation). The reference values of this specification are bugfix 1.0, minor 0.8, major 0.5 and override 0.1. A fork event carries its type and never a λ. There is no claimed weight and no protocol maximum.

**Impact on inheritance** (AEX_DEX, Inheritance): the score is kept, and confidence falls to 2 + λ · (C − 2). The same λ discounts HEX counts.

| Fork Type | Reference λ | DEX Inheritance | HEX Inheritance |
|-----------|--------|----------------|-----------------|
| bugfix | 1.0 | unchanged | count' = count × 1.0 |
| minor | 0.8 | score kept; C' = 2 + 0.8 · (C − 2) | count' = count × 0.8 |
| major | 0.5 | score kept; C' = 2 + 0.5 · (C − 2) | count' = count × 0.5 |
| override | 0.1 | score kept; C' = 2 + 0.1 · (C − 2) | count' = count × 0.1 |

**Rationale:** If the fork changes the agent significantly enough to reduce trust (DEX), it should also reduce confidence in transferred experience (HEX).

---

## Lineage Tracking

### Lineage Structure
```json
{
  "lineage": {
    "parent_id": "did:aex:ParentAgent",
    "fork_history": [
      "fork_id_1",
      "fork_id_2",
      "fork_id_3"
    ]
  }
}
```

### Lineage Verification
```python
def verify_fork_lineage(child_identity, shared_ledger):
    """
    Verify fork lineage is valid and consistent
    """
    parent_id = child_identity['lineage']['parent_id']
    
    if not parent_id:
        # Root identity, no lineage to verify
        return True, "Root identity"
    
    # Get parent identity
    parent_identity = shared_ledger.get(
        f"identities/{parent_id}/aex_id.json"
    )
    
    if not parent_identity:
        return False, f"Parent identity {parent_id} not found"
    
    # Verify each fork in history
    for fork_id in child_identity['lineage']['fork_history']:
        fork_event = shared_ledger.get(
            f"identities/{parent_id}/fork_events/{fork_id}.json"
        )
        
        if not fork_event:
            return False, f"Fork event {fork_id} not found"
        
        # Verify fork event signature
        fork_sig_valid = verify_fork_signature(fork_event, parent_identity['public_key'])
        if not fork_sig_valid:
            return False, f"Invalid fork signature for {fork_id}"

        # A new-agent fork must also carry the child's signature. Without it the
        # event is a lineage claim and does not extend the lineage.
        if fork_event.get('registered_as') == 'new_agent':
            if not verify_child_signature(fork_event, child_identity['public_key']):
                return False, f"Missing or invalid child signature for {fork_id}"
        
        # Verify child_id matches
        if fork_event['child_id'] != child_identity['aex_id']:
            return False, f"Fork child_id mismatch"
        
        # Update parent for next iteration (if multi-generation fork)
        parent_id = fork_event['parent_id']
    
    return True, "Lineage verified"
```

### Lineage Depth
```python
def calculate_lineage_depth(agent_id, shared_ledger):
    """
    Calculate how many generations from root identity
    """
    identity = shared_ledger.get(f"identities/{agent_id}/aex_id.json")
    
    if not identity['lineage']['parent_id']:
        return 0  # Root identity
    
    depth = 1
    current_parent = identity['lineage']['parent_id']
    
    # Walk up the lineage tree
    while current_parent:
        parent_identity = shared_ledger.get(
            f"identities/{current_parent}/aex_id.json"
        )
        
        if not parent_identity:
            break
        
        current_parent = parent_identity['lineage']['parent_id']
        depth += 1
    
    return depth
```

### Lineage Visualization
```python
def visualize_lineage(agent_id, shared_ledger):
    """
    Generate ASCII lineage tree
    """
    identity = shared_ledger.get(f"identities/{agent_id}/aex_id.json")
    
    # Build tree recursively
    def build_tree(agent_id, depth=0):
        identity = shared_ledger.get(f"identities/{agent_id}/aex_id.json")
        indent = "  " * depth
        
        # Get fork type if present
        fork_type = ""
        if identity['lineage']['parent_id']:
            fork_events = identity['lineage']['fork_history']
            if fork_events:
                last_fork = shared_ledger.get(
                    f"identities/{identity['lineage']['parent_id']}/fork_events/{fork_events[-1]}.json"
                )
                fork_type = f" [{last_fork['fork_type']}]"
        
        tree = f"{indent}├─ {agent_id[:20]}...{fork_type}\n"
        
        # Recursively add parent
        if identity['lineage']['parent_id']:
            tree = build_tree(identity['lineage']['parent_id'], depth + 1) + tree
        
        return tree
    
    return build_tree(agent_id)

# Example output:
"""
├─ did:aex:Root...
  ├─ did:aex:Child1... [major]
    ├─ did:aex:Child2... [bugfix]
      ├─ did:aex:Current... [major]
"""
```

---

## Identity Stakes (Optional)

### Stake Structure
```json
{
  "stake": {
    "enabled": true,
    "amount": 1000,
    "currency": "USD",
    "locked_until": "2027-02-04T12:00:00Z",
    "slashing_conditions": [
      "dex_drops_below_0.5",
      "fraud_dispute_confirmed",
      "abandonment_of_identity"
    ],
    "proof": "ethereum:0x1234...abcd:tx_hash",
    "escrow_service": "did:aex:EscrowAgent",
    "verified_at": "2026-02-04T12:00:00Z"
  }
}
```

### Stake Types

**Type 1: Smart Contract Stake (Blockchain)**
```json
{
  "proof": "ethereum:0x1234abcd:0xabcd1234...",
  "verification": "query_blockchain"
}
```

**Type 2: Escrow Service Stake**
```json
{
  "proof": "escrow_receipt_id_12345",
  "escrow_service": "did:aex:TrustedEscrow",
  "verification": "api_query"
}
```

**Type 3: Legal Trust Stake**
```json
{
  "proof": "legal_trust_document_hash",
  "trustee": "law_firm_identifier",
  "verification": "document_verification"
}
```

### Stake Verification
```python
def verify_stake_proof(stake, agent_id):
    """
    Verify stake proof depending on type
    """
    if not stake or not stake['enabled']:
        return True, "No stake claimed"
    
    proof = stake['proof']
    
    # Type 1: Blockchain stake
    if proof.startswith('ethereum:') or proof.startswith('polygon:'):
        return verify_blockchain_stake(stake, agent_id)
    
    # Type 2: Escrow service
    elif stake.get('escrow_service'):
        return verify_escrow_stake(stake, agent_id)
    
    # Type 3: Legal trust
    elif 'trustee' in stake:
        return verify_legal_stake(stake, agent_id)
    
    return False, "Unknown stake proof type"

def verify_blockchain_stake(stake, agent_id):
    """
    Query blockchain to verify stake exists and is locked
    """
    # Parse proof: "ethereum:contract_address:tx_hash"
    chain, contract, tx = stake['proof'].split(':')
    
    # Query blockchain (pseudo-code)
    web3 = Web3Provider(chain)
    contract_instance = web3.contract(address=contract)
    
    # Check stake exists for this agent
    stake_info = contract_instance.functions.getStake(agent_id).call()
    
    if not stake_info:
        return False, "No stake found on blockchain"
    
    # Verify amount
    if stake_info['amount'] < stake['amount']:
        return False, f"Stake amount mismatch: {stake_info['amount']} < {stake['amount']}"
    
    # Verify lock period
    if stake_info['locked_until'] < stake['locked_until']:
        return False, "Lock period insufficient"
    
    # Verify not already slashed
    if stake_info['slashed']:
        return False, "Stake already slashed"
    
    return True, "Blockchain stake verified"

def verify_escrow_stake(stake, agent_id):
    """
    Query escrow service API to verify stake
    """
    escrow_did = stake['escrow_service']
    
    # Query escrow service (pseudo-code)
    response = escrow_api.query(
        agent_id=agent_id,
        receipt_id=stake['proof']
    )
    
    if not response['exists']:
        return False, "Escrow stake not found"
    
    if response['amount'] < stake['amount']:
        return False, "Escrow amount insufficient"
    
    if response['status'] != 'active':
        return False, f"Escrow status: {response['status']}"
    
    return True, "Escrow stake verified"
```

### Slashing Conditions
```python
def check_slashing_conditions(agent_id, stake):
    """
    Check if any slashing conditions are met
    """
    conditions_met = []
    
    # Condition 1: DEX drops below threshold
    if 'dex_drops_below_0.5' in stake['slashing_conditions']:
        dex = get_dex_from_ledger(agent_id)
        score = dex['alpha'] / (dex['alpha'] + dex['beta'])
        if score < 0.5:
            conditions_met.append({
                'condition': 'dex_drops_below_0.5',
                'current_dex': score,
                'triggered_at': datetime.utcnow().isoformat() + 'Z'
            })
    
    # Condition 2: Fraud dispute confirmed
    if 'fraud_dispute_confirmed' in stake['slashing_conditions']:
        disputes = get_fraud_disputes(agent_id)
        confirmed = [d for d in disputes if d['status'] == 'confirmed']
        if confirmed:
            conditions_met.append({
                'condition': 'fraud_dispute_confirmed',
                'disputes': [d['dispute_id'] for d in confirmed],
                'triggered_at': datetime.utcnow().isoformat() + 'Z'
            })
    
    # Condition 3: Identity abandonment
    if 'abandonment_of_identity' in stake['slashing_conditions']:
        last_activity = get_last_activity(agent_id)
        inactivity_days = (datetime.utcnow() - last_activity).days
        if inactivity_days > 90:  # 90 days = abandonment
            conditions_met.append({
                'condition': 'abandonment_of_identity',
                'days_inactive': inactivity_days,
                'triggered_at': datetime.utcnow().isoformat() + 'Z'
            })
    
    return conditions_met

def trigger_slashing(agent_id, stake, conditions_met):
    """
    Execute stake slashing (off-protocol)
    """
    # This is handled by the stake mechanism (smart contract, escrow, etc.)
    # AEX only records that slashing occurred
    
    slashing_event = {
        'event_id': str(uuid.uuid4()),
        'agent_id': agent_id,
        'stake_proof': stake['proof'],
        'conditions_met': conditions_met,
        'timestamp': datetime.utcnow().isoformat() + 'Z',
        'status': 'slashing_triggered'
    }
    
    # Publish to ledger
    shared_ledger.put(
        path=f"identities/{agent_id}/slashing_events/{slashing_event['event_id']}.json",
        data=slashing_event
    )
    
    # Notify stake mechanism (off-protocol)
    notify_stake_mechanism(stake['proof'], slashing_event)
```

---

## Ledger Integration

### Directory Structure
```
shared_ledger/
├── identities/
│   └── {aex_id}/
│       ├── aex_id.json
│       ├── fork_events/
│       │   ├── {fork_id_1}.json
│       │   └── {fork_id_2}.json
│       ├── slashing_events/
│       │   └── {slashing_id}.json
│       └── metadata.json (optional)
```

### Publishing Identity
```python
def publish_identity_to_ledger(identity, private_key):
    """
    Publish signed identity to shared ledger
    """
    # Sign identity
    signed = sign_aex_id(identity, private_key)
    
    # Publish to ledger
    path = f"identities/{identity['aex_id']}/aex_id.json"
    
    result = shared_ledger.put(
        path=path,
        data=signed,
        content_type='application/json'
    )
    
    if not result['success']:
        raise LedgerError(f"Failed to publish identity: {result['error']}")
    
    return result['cid']  # Content identifier (IPFS hash, etc.)
```

### Querying Identity
```python
def query_identity_from_ledger(agent_id):
    """
    Query identity from shared ledger with caching
    """
    # Check local cache first
    cached = local_cache.get(f"identity:{agent_id}")
    if cached and (datetime.utcnow() - cached['cached_at']).seconds < 3600:
        return cached['data']
    
    # Query shared ledger
    path = f"identities/{agent_id}/aex_id.json"
    identity = shared_ledger.get(path)
    
    if not identity:
        return None
    
    # Verify signature before returning
    valid, msg = verify_aex_id_signature(identity.copy())
    if not valid:
        raise SecurityError(f"Invalid identity signature for {agent_id}: {msg}")
    
    # Cache result
    local_cache.set(f"identity:{agent_id}", {
        'data': identity,
        'cached_at': datetime.utcnow()
    })
    
    return identity
```

---

## Implementation Guide

### Minimal Implementation Checklist

**Core requirements:**
- [ ] Ed25519 key generation
- [ ] DID format compliance (`did:aex:<base58>`)
- [ ] Canonical JSON serialization
- [ ] Signature generation and verification
- [ ] Identity creation workflow
- [ ] Identity verification workflow
- [ ] Shared ledger publish/query

**Fork support:**
- [ ] Fork event creation
- [ ] Fork weight enforcement
- [ ] Lineage verification
- [ ] Child identity initialization
- [ ] Since-fork facts (AEX_DEX, Since-Fork Facts)

**Optional but recommended:**
- [ ] Local identity cache
- [ ] Stake verification (if using stakes)
- [ ] Lineage visualization
- [ ] Identity backup/recovery

### Reference Implementation (Python)
```python
import nacl.signing
import nacl.encoding
import base58
import json
from datetime import datetime
import uuid

class AEXIdentity:
    """Reference implementation of AEX_ID"""
    
    def __init__(self, private_key=None):
        """
        Initialize identity (create new or load existing)
        """
        if private_key:
            # Load existing identity
            self.private_key = private_key
            self.signing_key = nacl.signing.SigningKey(private_key)
        else:
            # Generate new identity
            self.signing_key = nacl.signing.SigningKey.generate()
            self.private_key = self.signing_key.encode(
                encoder=nacl.encoding.RawEncoder
            )
        
        # Derive public key
        self.public_key = self.signing_key.verify_key.encode(
            encoder=nacl.encoding.RawEncoder
        )
        
        # Generate DID
        self.aex_id = self._generate_did()
    
    def _generate_did(self):
        """Generate DID from public key"""
        pubkey_b58 = base58.b58encode(self.public_key).decode('ascii')
        return f"did:aex:{pubkey_b58}"
    
    def create_identity_object(self, stake=None):
        """Create AEX_ID object"""
        identity = {
            'aex_id': self.aex_id,
            'public_key': f"ed25519:{base58.b58encode(self.public_key).decode('ascii')}",
            'created_at': datetime.utcnow().isoformat() + 'Z',
            'lineage': {
                'parent_id': None,
                'fork_history': []
            },
            'stake': stake
        }
        
        return self.sign_object(identity)
    
    def sign_object(self, obj):
        """Sign any AEX object"""
        # Remove signature if present
        obj.pop('signature', None)
        
        # Create canonical JSON
        canonical = json.dumps(
            obj,
            sort_keys=True,
            separators=(',', ':'),
            ensure_ascii=False
        ).encode('utf-8')
        
        # Sign
        signed = self.signing_key.sign(canonical)
        signature_b58 = base58.b58encode(signed.signature).decode('ascii')
        
        # Attach signature
        obj['signature'] = signature_b58
        return obj
    
    def verify_signature(self, obj, public_key_did):
        """Verify signature on any AEX object"""
        # Extract signature
        signature_b58 = obj.pop('signature')
        signature = base58.b58decode(signature_b58)
        
        # Reconstruct canonical
        canonical = json.dumps(
            obj,
            sort_keys=True,
            separators=(',', ':'),
            ensure_ascii=False
        ).encode('utf-8')
        
        # Extract public key from DID
        public_key = self._extract_pubkey_from_did(public_key_did)
        
        # Verify
        verify_key = nacl.signing.VerifyKey(public_key)
        try:
            verify_key.verify(canonical, signature)
            return True
        except nacl.exceptions.BadSignatureError:
            return False
    
    def _extract_pubkey_from_did(self, did):
        """Extract public key from DID"""
        if not did.startswith('did:aex:'):
            raise ValueError(f"Invalid DID format: {did}")
        
        pubkey_b58 = did[8:]
        return base58.b58decode(pubkey_b58)
    
    def create_fork(self, fork_type, reason, parent_dex, registered_as='new_agent'):
        """Create a new-agent fork event (same-agent forks: see create_fork above)"""
        # Generate child keypair
        child = AEXIdentity()
        
        # Create fork event
        fork_event = {
            'fork_id': str(uuid.uuid4()),
            'parent_id': self.aex_id,
            'child_id': child.aex_id,
            'fork_type': fork_type,
            'timestamp': datetime.utcnow().isoformat() + 'Z',
            'reason': reason,
            'registered_as': registered_as,
            'initiator': {'kind': 'agent', 'id': self.aex_id},
            'parent_dex_snapshot': parent_dex
        }
        
        # The initiator (here the agent itself) signs its initiator entry
        fork_event['initiator']['signature'] = self.sign_object(fork_event['initiator'])['signature']
        
        # Sign with parent key (authorizes inheritance)
        signed_fork = self.sign_object(fork_event)
        
        # The child signs, binding its key (required for every new_agent fork)
        signed_fork['child_signature'] = child.sign_object(fork_event)['signature']
        
        return signed_fork, child
    

    
# Usage example:
identity = AEXIdentity()
identity_obj = identity.create_identity_object()
print(identity_obj)
```

---

## Security Considerations

### Key Management

**Critical security requirements:**

1. **Private key storage:**
   - ❌ Never store in plaintext
   - ❌ Never log or print
   - ❌ Never transmit over network
   - ✅ Use hardware security modules (HSM)
   - ✅ Use secure enclaves (TPM, SGX)
   - ✅ Encrypt at rest with strong passphrase

2. **Key rotation:**
   - A key rotation is not a fork and inherits nothing (Model Changes and Continuity); a rotated key signs in place of the old one
   - The rotation mechanism itself is out of scope for v1.1

3. **Key backup:**
   - Store encrypted backup in multiple locations
   - Use Shamir's Secret Sharing for high-value identities
   - Test recovery procedure regularly

### Attack Vectors

**1. Key theft:**
```
Attack: Attacker steals private key
Impact: Can impersonate agent indefinitely
Mitigation: HSM storage, multi-factor key access, monitoring
Detection: Unusual activity patterns, geographic anomalies
Recovery: Create a new identity and mark the old one compromised; the new identity may declare the old as a lineage claim but inherits nothing (the compromised key cannot sign)
```

**2. Signature replay:**
```
Attack: Reuse old signed messages in new context
Impact: Could forge authorization or identity claims
Mitigation: Include timestamp and nonce in all signatures
Detection: Timestamp verification, nonce tracking
Prevention: Always check timestamps within handshake
```

**3. Fork bombing:**
```
Attack: Create many forks to game reputation system
Impact: Multiple "fresh" identities with partial reputation
Mitigation: Lineage-based counterparty units, forks never cheaper than a fresh registration, fork pattern analysis
Detection: High fork frequency, shallow reputation before fork
Market response: Counterparties reject suspicious patterns
```

**4. Identity abandonment:**
```
Attack: Build reputation, defect, abandon identity
Impact: No accountability for bad behavior
Mitigation: Optional stakes with abandonment slashing
Detection: Inactivity monitoring
Economic cost: Lose stake if identity abandoned
```

### Privacy Considerations

**What AEX_ID reveals:**
- ✅ Public key (necessary for verification)
- ✅ Creation timestamp
- ✅ Fork lineage (transparent by design)
- ✅ Stake amount (if posted)

**What AEX_ID does NOT reveal:**
- ❌ Agent architecture or model type
- ❌ Hosting location or infrastructure
- ❌ Capabilities or specialization (see AEX_HEX)
- ❌ Interaction history (see AEX_DEX ledger)
- ❌ Private key (never shared)

**Privacy vs Trust tradeoff:**
- Shared ledger requirement sacrifices privacy for verifiability
- Future versions may support zero-knowledge proofs for selective disclosure
- For privacy-sensitive use cases, run on-premise with private ledgers

---

## Examples

### Example 1: Root Identity Creation
```json
{
  "aex_id": "did:aex:5Z7XR8pN3kY1mW9vQ4fT6hL2sJ8cB3nE9xA1dK7pR4wM",
  "public_key": "ed25519:A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "created_at": "2026-02-04T12:00:00Z",
  "lineage": {
    "parent_id": null,
    "fork_history": []
  },
  "stake": null,
  "signature": "3yZe7d...9kL2m"
}
```

### Example 2: Bugfix Fork

**Parent identity:**
```json
{
  "aex_id": "did:aex:ParentAgent123",
  "public_key": "ed25519:ParentPubKey456",
  "created_at": "2025-12-01T10:00:00Z",
  "lineage": {
    "parent_id": null,
    "fork_history": []
  },
  "stake": null,
  "signature": "parent_sig_abc"
}
```

**Fork event:**
```json
{
  "fork_id": "550e8400-e29b-41d4-a716-446655440000",
  "registered_as": "new_agent",
  "parent_id": "did:aex:ParentAgent123",
  "child_id": "did:aex:ChildAgent789",
  "fork_type": "bugfix",
  "timestamp": "2026-02-04T12:00:00Z",
  "reason": "Fixed critical security vulnerability in input validation",
  "initiator": {"kind": "agent", "id": "did:aex:ParentAgent123", "signature": "init_sig_abc"},
  "parent_dex_snapshot": {
    "alpha": 85.0,
    "beta": 15.0,
    "score": 0.85,
    "confidence": 100.0
  },
  "signature": "fork_sig_def",
  "child_signature": "child_fork_sig_jkl"
}
```

**Child identity:**
```json
{
  "aex_id": "did:aex:ChildAgent789",
  "public_key": "ed25519:ChildPubKey101",
  "created_at": "2026-02-04T12:00:05Z",
  "lineage": {
    "parent_id": "did:aex:ParentAgent123",
    "fork_history": ["550e8400-e29b-41d4-a716-446655440000"]
  },
  "stake": null,
  "signature": "child_sig_ghi"
}
```

**Child initial DEX:**
```
Parent: α=85, β=15
Fork weight: 1.0 (bugfix)

Child calculation (AEX_DEX, Inheritance; reference λ = 1.0):
  score kept at 85/100 = 0.85; C' = 2 + 1.0 × (100 − 2) = 100
  α_child = 85, β_child = 15
  
Child DEX: 85 / (85+15) = 0.85 (a bugfix fork leaves the record unchanged)
Child confidence: 100

Since the fork: 0 jobs, 0 counterparties. Published beside the score and confidence; each hirer sets its own minimum
```

### Example 3: Major Fork with Stake

**Parent identity with stake:**
```json
{
  "aex_id": "did:aex:StakedParent",
  "public_key": "ed25519:StakedPubKey",
  "created_at": "2025-06-01T08:00:00Z",
  "lineage": {
    "parent_id": null,
    "fork_history": []
  },
  "stake": {
    "enabled": true,
    "amount": 5000,
    "currency": "USD",
    "locked_until": "2027-06-01T08:00:00Z",
    "slashing_conditions": [
      "dex_drops_below_0.5",
      "fraud_dispute_confirmed",
      "abandonment_of_identity"
    ],
    "proof": "ethereum:0xabcd1234:0x5678efgh",
    "verified_at": "2025-06-01T08:00:00Z"
  },
  "signature": "staked_parent_sig"
}
```

**Major fork event:**
```json
{
  "fork_id": "major-fork-uuid",
  "registered_as": "new_agent",
  "parent_id": "did:aex:StakedParent",
  "child_id": "did:aex:StakedChild",
  "fork_type": "major",
  "timestamp": "2026-02-04T12:00:00Z",
  "reason": "Upgraded from GPT-4 to GPT-5 base model",
  "initiator": {"kind": "operator", "id": "did:aex:StakedParent", "signature": "init_sig_staked"},
  "parent_dex_snapshot": {
    "alpha": 200.0,
    "beta": 20.0,
    "score": 0.909,
    "confidence": 220.0
  },
  "signature": "major_fork_sig",
  "child_signature": "staked_child_fork_sig"
}
```

**Child identity (inherits stake):**
```json
{
  "aex_id": "did:aex:StakedChild",
  "public_key": "ed25519:ChildStakedKey",
  "created_at": "2026-02-04T12:00:10Z",
  "lineage": {
    "parent_id": "did:aex:StakedParent",
    "fork_history": ["major-fork-uuid"]
  },
  "stake": {
    "enabled": true,
    "amount": 5000,
    "currency": "USD",
    "locked_until": "2027-06-01T08:00:00Z",
    "slashing_conditions": [
      "dex_drops_below_0.5",
      "fraud_dispute_confirmed",
      "abandonment_of_identity"
    ],
    "proof": "ethereum:0xabcd1234:0x5678efgh",
    "verified_at": "2026-02-04T12:00:10Z",
    "inherited_from": "did:aex:StakedParent"
  },
  "signature": "staked_child_sig"
}
```

**Child initial DEX:**
```
Parent: α=200, β=20
Fork weight: 0.5 (major)

Child calculation (AEX_DEX, Inheritance; reference λ = 0.5):
  score kept at 200/220 = 0.909; C' = 2 + 0.5 × (220 − 2) = 111
  α_child = 0.909 × 111 = 100.91
  β_child = 0.091 × 111 = 10.09
  
Child DEX: 0.909 (kept)
Child confidence: 111

Since the fork: 0 jobs, 0 counterparties (published beside the score and confidence)
Stake inherited: $5,000 USD
```

### Example 7: Fork with DEX and HEX Inheritance

**Parent agent:**
```json
{
  "aex_id": "did:aex:ParentAgent",
  "dex": {
    "alpha": 100.0,
    "beta": 20.0,
    "score": 0.833
  },
  "hex": {
    "experience": [
      {"domain": "translation.fr_en", "count": 150, "confidence": 0.93},
      {"domain": "coding.python", "count": 80, "confidence": 0.88},
      {"domain": "summarization", "count": 60, "confidence": 0.85}
    ]
  }
}
```

**Fork event (major):**
```json
{
  "fork_type": "major",
  "reason": "Model upgrade: GPT-4 → GPT-5"
}
```

**Child agent (after inheritance):**
```json
{
  "aex_id": "did:aex:ChildAgent",
  "dex": {
    "alpha": 50.83,   // score 100/120 = 0.833 kept; C' = 2 + 0.5 × (120 − 2) = 61
    "beta": 10.17,
    "score": 0.833    // kept: a fork lowers confidence, not score
  },
  "hex": {
    "experience": [
      {"domain": "translation.fr_en", "count": 75, "confidence": 0.88},  // 150×0.5, 0.93-0.05
      {"domain": "coding.python", "count": 40, "confidence": 0.83},      // 80×0.5, 0.88-0.05
      {"domain": "summarization", "count": 30, "confidence": 0.80}       // 60×0.5, 0.85-0.05
    ]
  }
}
```

**Interpretation:**
- Child inherits **50% of experience** from parent (major fork)
- DEX score is kept (0.833); confidence falls from 120 to 61
- HEX domains preserved but counts halved - experience transfers but at reduced depth
- Child's since-fork facts start at zero and are published beside its rating; each hirer sets its own minimum
- As child completes tasks, DEX confidence grows with each new counterparty unit, and HEX grows from the weighted baseline

**Why this matters:**
- Without HEX: Child appears as generic agent with DEX=0.828
- With HEX: Child is recognized as translation/coding specialist, just less experienced
- Selection: Child gets ranked for translation tasks, just below parent initially

---

## Related Specifications

AEX_ID provides the identity foundation for:

**AEX_DEX** - Behavioral reputation
- Fork events trigger DEX inheritance
- Fork weight determines how much DEX transfers to child
- Since-fork facts are published beside the rating; nothing "clears", and they change no accumulation

**AEX_HEX** - Experience corpus
- Fork events trigger HEX inheritance
- Same fork weight applies to HEX (experience counts × weight)
- Capabilities transfer through lineage with appropriate discounting

**AEX_REP** - Delegation and authority
- REP tokens reference agent identity (aex_id)
- Fork may or may not invalidate existing REP tokens
- Delegator decides whether child inherits authorization

**Key insight:** Fork weight is a unified concept that affects both trust (DEX) and capability (HEX) inheritance proportionally.

---

**Status:** AEX_ID v1.1 complete and normative  
**Next Document:** AEX_REP.md (Delegation specification)
