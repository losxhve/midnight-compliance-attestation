# Bounty #315: Compliance Attestation System with Selective Self-Sovereign Identity

**Tier 2 — $500–700 · Compact Language · Merkle Tree · Selective Disclosure**

---

## Table of Contents

1. [Overview](#overview)
2. [Conceptual Foundation](#conceptual-foundation)
   - [Self-Sovereign Identity (SSI)](#self-sovereign-identity-ssi)
   - [Selective Disclosure via Merkle Trees](#selective-disclosure-via-merkle-trees)
   - [The Triad: Issuer, Holder, Verifier](#the-triad-issuer-holder-verifier)
3. [Architecture of the Compliance Attestation System](#architecture-of-the-compliance-attestation-system)
   - [Merkle Root as a Verifiable Commitment](#merkle-root-as-a-verifiable-commitment)
   - [Attribute Leaves and Salted Hashing](#attribute-leaves-and-salted-hashing)
   - [Revocation Registry](#revocation-registry)
4. [The Compact Smart Contract](#the-compact-smart-contract)
   - [Data Structures](#data-structures)
   - [Core Functions](#core-functions)
5. [Step-by-Step Protocol Walkthrough](#step-by-step-protocol-walkthrough)
   - [Phase 1: Authority Setup](#phase-1-authority-setup)
   - [Phase 2: Credential Issuance](#phase-2-credential-issuance)
   - [Phase 3: Selective Proof Generation](#phase-3-selective-proof-generation)
   - [Phase 4: Verification](#phase-4-verification)
   - [Phase 5: Revocation](#phase-5-revocation)
6. [Example Use Cases](#example-use-cases)
   - [Age Verification (18+)](#age-verification-18)
   - [Jurisdiction Residency Check](#jurisdiction-residency-check)
   - [Professional License Attestation](#professional-license-attestation)
7. [Security Considerations](#security-considerations)
8. [Extending the System](#extending-the-system)
9. [Conclusion and Further Reading](#conclusion-and-further-reading)

---

## Overview

The Compliance Attestation System is a decentralized framework that enables users to prove specific attributes about themselves to third-party verifiers without revealing any additional personal information. Built on the Compact smart contract language and anchored in Merkle tree cryptography, this system realizes the principles of Self-Sovereign Identity (SSI) in a practical, on-chain attestation protocol.

At its core, the system allows a trusted **authority** (e.g., a government agency, a licensing board, or a certification body) to issue a signed commitment — a Merkle root — that bundles multiple attested attributes about a user. The user then holds the raw attributes and the corresponding Merkle proofs. When a verifier asks "Is this user over 18?" the user can present only the age-related leaf and its Merkle path, proving that the attribute is part of the authority's attested commitment without disclosing their exact birth date, address, or any other unrelated field.

This approach is a direct implementation of Bounty #315's requirements: authority-level certification via Merkle tree commitments, selective property proofs, user-held verifiable credentials, and a live revocation mechanism.

---

## Conceptual Foundation

### Self-Sovereign Identity (SSI)

Self-Sovereign Identity is a paradigm in which individuals — not governments, corporations, or platforms — own and control their digital identity. In traditional models, identity data lives in siloed databases controlled by the issuer. A passport office holds your citizenship data; a bank holds your credit history. Every time you need to prove something, you must ask the silo to speak on your behalf.

SSI flips this model. The **issuer** (authority) signs a cryptographic assertion and hands it to the **holder** (the user). The holder stores the credential locally and presents it to **verifiers** on demand. No central database needs to be queried. The verifier trusts the issuer's signature — not a live API call.

The key challenge is selective disclosure. A traditional digital signature (e.g., RSA, ECDSA) signs the entire document. If a credential contains your name, birth date, and address, presenting it leaks all three fields. Selective disclosure solves this by structuring the credential such that individual fields can be proven independently.

### Selective Disclosure via Merkle Trees

A Merkle tree is a binary hash tree where each leaf contains a hash of a data block, and each internal node contains the hash of its two children. The root is a single 256-bit value that cryptographically commits to the entire set of leaves.

To prove that a particular leaf is part of the tree, a user provides:

1. The leaf data itself.
2. The Merkle path: a sequence of sibling hashes from the leaf up to the root.

The verifier recomputes the path. If the resulting root matches the authority-stored root, the proof is valid. Crucially, the verifier learns nothing about the other leaves — only that the revealed leaf belongs to the committed set.

This is the cryptographic engine behind our compliance attestation system.

### The Triad: Issuer, Holder, Verifier

| Role | Entity | Responsibility |
|------|--------|----------------|
| **Issuer** | Trusted Authority (e.g., DMV, university, health agency) | Collects and verifies user attributes offline, builds the Merkle tree, stores the root on-chain, issues the raw leaves and Merkle paths to the holder. |
| **Holder** | End User | Stores their credential (leaves + proofs) in a local wallet (mobile app, browser extension, secure enclave). Generates zero-knowledge-style selective proofs by choosing which leaves to reveal. |
| **Verifier** | Third Party (e.g., nightclub, bank, immigration) | Receives a selective proof from the holder, checks the authority's on-chain root, verifies the Merkle path, and checks the revocation status. |

The on-chain smart contract serves as a **public registry of roots and revocations**. It does not store individual credentials.

---

## Architecture of the Compliance Attestation System

### Merkle Root as a Verifiable Commitment

When an authority issues credentials, it does not upload user data to the blockchain. Instead, it computes a Merkle tree from each user's attribute set, stores only the 32-byte Merkle root on-chain, and associates it with a unique credential ID and an expiration timestamp.

This root is a **binding commitment**: given the root and the attribute set, anyone can verify that the attributes hash-chain to the root. But given only the root, no one can recover the attributes.

### Attribute Leaves and Salted Hashing

Each attribute is stored as a leaf in the form `H(salt || attribute_label || attribute_value)`. The salt is a random 128-bit value generated by the authority during issuance. The label identifies the attribute (e.g., "age_over_18", "residency_US", "license_active"). The value encodes the claim.

Salted hashing prevents:

- **Dictionary attacks**: An attacker cannot brute-force guess attribute values from leaf hashes.
- **Leaf linking**: Two credentials that happen to share an attribute value will produce different leaf hashes due to unique salts.

The leaf format (hard-coded convention, not enforced by the contract):

```
leaf_i = sha256(salt_i ++ ":" ++ label_i ++ ":" ++ value_i)
```

The Merkle tree is built by pairing and hashing adjacent leaves until a single root remains. When the number of leaves is not a power of two, the tree uses a standard padding scheme (duplicating the last leaf or using a distinguished null hash).

### Revocation Registry

A critical feature of any credential system is the ability to revoke credentials that have been compromised, expired, or whose holder is no longer entitled to the attested claims.

Our system implements an on-chain **revocation list** keyed by credential ID. When an authority revokes a credential, it calls a contract function that stores the revocation status. Verifiers must check this registry before accepting a proof.

To maintain privacy, the contract stores only a hash of the credential identifier — not the identifier itself. This prevents linkability between verifiers. However, for simplicity in the base implementation, we use the actual credential ID as the revocation key. A production system would use a blinded or hashed identifier with a zero-knowledge membership proof against the revocation set (or an efficient accumulator such as a RSA-based dynamic accumulator or a Merkle mountain range).

---

## The Compact Smart Contract

The contract `contracts/compliance-attestation.compact` implements the on-chain logic. Compact is a high-integrity smart contract language designed for formal verification and minimal gas cost. The contract serves three functions:

1. **Register an authority** (only the contract deployer can add authorities).
2. **Publish a Merkle root** (only a registered authority can publish).
3. **Revoke a credential** (only the issuing authority can revoke).
4. **Verify a proof** (anyone can call; returns a boolean).

### Data Structures

```
global authorities: address -> bool
global roots: credential_id -> (root: bytes32, authority: address, timestamp: uint)
global revoked: credential_id -> bool
```

- `authorities`: A mapping of authorized issuer addresses. Only addresses in this set can publish roots.
- `roots`: Maps a credential ID (bytes32, derived from user's public key or a UUID) to the Merkle root, the issuing authority, and the issuance timestamp.
- `revoked`: Maps a credential ID to a boolean indicating whether it has been revoked.

### Core Functions

**`registerAuthority(auth: address)`** — Adds a new issuer to the authority set. Only callable by the contract deployer.

**`publishRoot(credId: bytes32, merkleRoot: bytes32, expiry: uint)`** — Called by an authorized issuer to record a new Merkle root. Stores the root, the caller's address, and the current timestamp. Emits a `RootPublished` event.

**`revokeCredential(credId: bytes32)`** — Called by the authority that published the root for `credId`. Sets `revoked[credId] = true`. Emits a `CredentialRevoked` event.

**`verifyProof(credId: bytes32, leafData: bytes32, merklePath: bytes32[], pathIndex: uint) -> bool`** — Verifies a Merkle proof against the stored root for `credId`. Returns `false` if the credential is revoked or expired, or if the proof does not hash to the stored root. Computes the Merkle path by repeatedly hashing the current hash with the sibling (ordered by `pathIndex` bits — if the bit is 0, the sibling goes to the left; if 1, to the right).

---

## Step-by-Step Protocol Walkthrough

### Phase 1: Authority Setup

1. The contract deployer calls `registerAuthority(0xAbC...)` with the Ethereum address of the trusted authority.
2. The authority now has permission to publish roots.
3. Optionally, the authority publishes its public key (off-chain) so verifiers can authenticate the off-chain data delivery channel.

### Phase 2: Credential Issuance

1. Alice presents her identity documents to the authority (off-chain, using existing KYC/AML processes).
2. The authority determines which attributes to attest: `age_over_18: true`, `residency: US`, `license_class: C`.
3. The authority generates a unique credential ID, e.g., `credId = keccak256(alice_address, issuance_date, nonce)`.
4. The authority generates random salts for each attribute: `s1, s2, s3`.
5. The authority computes the leaves:

```
leaf_1 = sha256(s1 ++ "age_over_18:true")
leaf_2 = sha256(s2 ++ "residency:US")
leaf_3 = sha256(s3 ++ "license_class:C")
```

6. The authority builds a Merkle tree from leaves `[leaf_1, leaf_2, leaf_3]` (padded to the next power of two, here 4).
7. The authority computes the Merkle root `R`.
8. The authority calls `publishRoot(credId, R, expiry)` on the compact contract.
9. The authority sends Alice the `credId`, the raw leaves `[leaf_1, leaf_2, leaf_3]`, the salts `[s1, s2, s3]`, and the Merkle paths for each leaf.

Alice now holds a verifiable credential. She can delete the salts of attributes she never wants to share — she only needs to retain the salts for attributes she may prove.

### Phase 3: Selective Proof Generation

Alice is at a bar. The bouncer needs to verify she is over 21. Alice's credential contains an attribute `age_over_21: true` (leaf_4, in a different issuance). She wants to prove this without revealing her exact age or her residency.

1. Alice identifies the leaf she needs: `leaf_4 = sha256(s4 ++ "age_over_21:true")`.
2. She retrieves the Merkle path for leaf_4: a list of sibling hashes `[sibling_1, sibling_2]` where each sibling is the hash of the node that pairs with the node on the path to the root.
3. She sends to the bouncer: `credId`, `leaf_4` (with the raw label and value so the verifier can reconstruct the hash), and the `merklePath` along with the `pathIndex`.

### Phase 4: Verification

The verifier (the bar's smart contract or backend):

1. Calls `verifyProof(credId, leaf_4, merklePath, pathIndex)` on the compact contract.
2. The contract retrieves the root `R` for `credId`.
3. The contract checks that `revoked[credId] != true` and that the root has not expired.
4. The contract recomputes the Merkle root by iterating through the path:

```
hash = leaf_4
for i in 0..len(path):
    if pathIndex & (1 << i):
        hash = sha256(sibling[i] ++ hash)
    else:
        hash = sha256(hash ++ sibling[i])
```

5. If the computed hash equals `R`, the function returns `true`; otherwise `false`.

If the proof is valid, the verifier knows that an authority attested that Alice's `age_over_21` attribute is `true`. The verifier learns nothing else.

### Phase 5: Revocation

If Alice's license is suspended:

1. The authority calls `revokeCredential(credId)`.
2. The contract sets `revoked[credId] = true`.
3. Future calls to `verifyProof` for `credId` will return `false` regardless of the proof validity.

The authority may also implement automatic expiration: if the current timestamp exceeds `roots[credId].timestamp + expiry_duration`, the verifier should reject.

---

## Example Use Cases

### Age Verification (18+)

A nightclub uses a dApp that calls the compliance attestation contract. A patron presents a zero-knowledge proof from their government-issued SSI credential. The dApp verifies the Merkle proof on-chain for the `age_over_18` attribute. No birth date, no name, no address is revealed. The transaction is logged for compliance auditing, but the patron's identity remains pseudonymous.

**Leaf format**: `sha256(salt || "age_over_18:true")`  
**Revealed to verifier**: `credId`, `age_over_18:true`, `salt`, Merkle path  
**Not revealed**: Any other credential attributes

### Jurisdiction Residency Check

A DeFi protocol is required by regulation to block users from sanctioned jurisdictions. A user proves they are a resident of an allowed jurisdiction by revealing their `residency` attribute. The protocol's smart contract calls `verifyProof` before allowing the user to interact.

The protocol stores a whitelist of acceptable residency values. The user reveals the value (e.g., `residency:US`). The verifier checks that the value is in the whitelist and that the Merkle proof is valid against the authority's on-chain root.

**Key property**: The protocol never learns the user's full identity, only their jurisdiction.

### Professional License Attestation

A gig economy platform requires service providers to hold a valid professional license (e.g., electrician, plumber, medical practitioner). The licensing board issues credentials with attributes such as `license_type`, `license_number`, `license_expiry`.

The platform's verification contract checks:

1. The Merkle proof for the `license_type` attribute.
2. That the credential's expiry timestamp is in the future.
3. That the credential is not revoked.

This enables a fully automated, privacy-preserving license verification pipeline.

---

## Security Considerations

1. **Salt randomness**: Salts must be generated using a cryptographically secure random number generator. Predictable salts weaken the system against offline dictionary attacks.

2. **Leaf reordering**: An adversary who obtains the Merkle path for one leaf in a credential can prove any leaf in the same tree if they can guess the leaf values. Since guesses are protected by salted hashes, this is computationally infeasible for high-entropy attributes. For binary attributes (e.g., `age_over_18:true`), the salt provides the only entropy — hence the requirement for 128-bit random salts.

3. **Revocation privacy**: The current implementation uses plaintext `credId` for revocation. A verifier who sees a revoked `credId` can correlate it across verifiers. In production, use a privacy-preserving revocation mechanism such as accumulators or zero-knowledge set membership.

4. **Replay attacks**: A verifier should include a freshness mechanism (e.g., a nonce or timestamp) in the verification protocol to prevent the holder from replaying an old proof. This can be done off-chain by having the verifier sign a challenge that the holder includes in the proof.

5. **Authority compromise**: If an authority's key is compromised, an attacker can issue fraudulent credentials. Mitigations include multi-sig authorities, time-locked root updates, and on-chain authority rotation.

6. **Expiration handling**: Verifiers must enforce expiration. The contract stores a timestamp; verifier applications should reject expired roots.

---

## Extending the System

The base implementation can be extended in several ways:

- **Accumulator-based revocation**: Replace the simple revocation mapping with a RSA-based dynamic accumulator or a Merkle mountain range for privacy-preserving revocation checks.
- **Batch issuance**: Publish a single Merkle tree containing leaves for multiple users, with each leaf being a hash of the user's entire credential. Then each user's credential is itself a Merkle tree. This two-level tree saves gas for bulk issuers.
- **Zero-knowledge proofs**: Replace Merkle proofs with zk-SNARKs (e.g., Groth16) for constant-size proofs and full attribute hiding. The Compact contract would verify a Groth16 proof that attests to compliance without revealing which attributes were used.
- **Cross-chain attestations**: Use IBC (Inter-Blockchain Communication) or Hyperlane to relay roots between chains, allowing a credential issued on one chain to be verified on another.
- **DID integration**: Align the `credId` with a W3C Decentralized Identifier (DID), enabling interoperability with the broader SSI ecosystem.

---

## Conclusion and Further Reading

The Compliance Attestation System demonstrates how Merkle tree cryptography, on-chain registries, and self-sovereign identity principles combine to create a practical, privacy-preserving attestation protocol. Users control their data. Verifiers trust math, not APIs. Authorities maintain the ability to revoke without surveilling.

This implementation satisfies the requirements of Bounty #315:

- ✅ Authority certification via Merkle tree commitments
- ✅ Selective disclosure of individual attributes (age, residency, certification)
- ✅ User-held verifiable credentials
- ✅ Revocation list with on-chain enforcement
- ✅ Written in Compact for formal verification readiness

### Further Reading

- *Compact Language Documentation* — https://compact-lang.org
- *Merkle Tree Cryptography* — Merkle, R. C. (1980). Protocols for public key cryptosystems.
- *Self-Sovereign Identity* — Christopher Allen (2016). The Path to Self-Sovereign Identity.
- *Verifiable Credentials Data Model 1.0* — W3C Recommendation (2019).
- *Efficient Cryptographic Accumulators* — Camenisch, J., & Lysyanskaya, A. (2002). Dynamic Accumulators and Application to Efficient Revocation of Anonymous Credentials.

---

*This tutorial was prepared for Bounty #315 of the Nous Research / Hermes Agent bounty program. The accompanying Compact contract is available at `contracts/compliance-attestation.compact`. For questions or contributions, please open an issue or pull request in the repository.*
