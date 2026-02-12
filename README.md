
# Post-Quantum Secure Messaging Proof-of-Concept (v3)

A simple interactive demonstration of quantum-resistant end-to-end encrypted messaging using **ML-KEM-512** (NIST FIPS 203, formerly Kyber-512), **HKDF-SHA256** with explicit context binding, and **AES-256-GCM**.

This POC shows a single round-trip exchange (Bob → Alice → Bob) with manual copy-paste of hex values to simulate two parties exchanging data over an insecure channel.

**Key features in v3**
- Robust hex input handling with validation and retries
- HKDF context binds both Alice's public key **and** the KEM ciphertext for stronger security
- Programmatic shared-secret equality check
- Bidirectional messaging with user-defined messages
- Clear comments on performance and cryptographic choices

**Note**: This uses the pure-Python `kyber-py` reference implementation for educational transparency. It is **slow** (hundreds of milliseconds per ML-KEM operation). Real-world deployments should use optimized libraries such as **liboqs** (with hardware acceleration) which achieve sub-millisecond performance on modern devices.

## Requirements

- Python 3.8+
- `kyber-py` ≥ 0.1.2 (pure-Python ML-KEM implementation)
- `pycryptodome` ≥ 3.12 (for AES-GCM, HKDF, SHA256)

## Installation

```bash
pip install kyber-py pycryptodome
```

Save the script as `pq_secure_messaging_v3.py` (or any name you prefer).

## Usage

Run the script in a single terminal:

```bash
python pq_secure_messaging_v3.py
```

The script guides you step-by-step:

1. **Alice** generates a keypair and displays her public key (copy it).
2. **Bob** pastes Alice's public key, enters a message, and the script outputs:
   - KEM ciphertext (to send to Alice)
   - Encrypted message payload (nonce || tag || ciphertext)
3. **Alice** pastes the KEM ciphertext and encrypted payload, sees Bob's decrypted message, then sends a reply.
4. **Bob** pastes Alice's reply payload and sees the decrypted response.

All communication is simulated by copying and pasting hex strings. In a real application these would be transmitted over any channel (Wi-Fi, cellular, etc.).

## Architecture

### Cryptographic Primitives

- **Key Encapsulation**: ML-KEM-512 (IND-CCA2 secure KEM)
  - Alice generates `(pk_A, sk_A)`
  - Bob runs `encaps(pk_A) → (ss, ct)`
  - Alice runs `decaps(sk_A, ct) → ss`
- **Key Derivation**: HKDF-SHA256
  - Input key material: shared secret `ss`
  - Context info: fixed string + Alice's public key + KEM ciphertext (explicit binding)
  - Output: 256-bit AES key
- **Symmetric Encryption**: AES-256-GCM
  - Provides confidentiality + authenticity
  - Random 96-bit nonce per message (safe as long as nonces are never reused with the same key)

### Message Flow

```
Alice                     Bob
  |  (pk_A)  ----copy/paste--->  |
  |                         encaps(pk_A) → (ss_B, ct)
  |  (ct + enc_msg)  <---copy/paste---  |
decaps(ct) → ss_A
derive_key(ss_A) == derive_key(ss_B)
decrypt(enc_msg) → plaintext
encrypt(reply) → enc_reply
  |  enc_reply  ----copy/paste--->  |
                     decrypt(enc_reply) → reply
```

Both parties derive the **same** AES key thanks to context binding, and AES-GCM provides integrity/authenticity.

### Security Properties Achieved

- Post-quantum confidentiality (ML-KEM-512)
- Authenticated encryption for each message (AES-GCM)
- Explicit binding prevents key-substitution or ciphertext-swapping attacks

**Limitations (intentional for a simple POC)**:
- No long-term entity authentication (unauthenticated KEM)
- Single static symmetric key (no forward secrecy after the initial exchange)
- Manual nonce management (safe in this demo but requires care in production)

## Future Enhancements and Improvements

1. **Performance**
   - Replace `kyber-py` with `liboqs-python` or native bindings for <1 ms operations on mobile/desktop CPUs.
   - Use hardware-accelerated implementations (ARM Crypto extensions, AVX2, etc.).

2. **Forward Secrecy & Ratcheting**
   - Integrate a double-ratchet style mechanism (e.g., similar to Signal Protocol) using additional ML-KEM or ML-DSA operations per message or per session.
   - Add ephemeral ML-KEM keypairs for each direction.

3. **Authentication**
   - Pre-share long-term public keys signed with ML-DSA (FIPS 204) or use a PQ signature scheme for initial authentication.
   - Add identity binding to the HKDF context.

4. **Real Networking**
   - Split into client/server or peer-to-peer modes using sockets, WebSockets, or a messaging framework (e.g., `asyncio` + `quart`).
   - Build a simple terminal chat or GUI (Tkinter, PyQt) with two windows.

5. **Hybrid Cryptography (Optional Transition)**
   - Combine X25519 + ML-KEM-512 for hybrid KEM to maintain compatibility and performance until full PQ rollout.

6. **Standard Compliance**
   - Align with emerging standards such as HPKE (RFC 9180) with PQ KEMs or the upcoming MLS (Messaging Layer Security) PQ profiles.

7. **Additional Features**
   - Message history / replay protection
   - Out-of-order delivery handling
   - Key rotation UI
   - Unit tests and formal verification hooks

This POC serves as an educational starting point for building real quantum-resistant messaging applications.
```
