# Term Project Report — CryptoVault (Secure Build)

> Fill in every section. Keep the headings. Total **100 pts** + up to **5 bonus** (see rubric at the end).
> This is **team work** (3 normally, 2 where needed). Do not share your report or code with other teams.
> This is a **"build it right"** project: you are graded on **correct composition of primitives**, not
> features or polish. Each section below maps to a rubric line — for every primitive, show *where in the
> code* it lives and *why* your choice avoids the exact failure mode its weekly lab demonstrated.

## Cover

| Field | Value |
|---|---|
| Team name | |
| Members (name + ID) | |
| App name & one-line description | |
| Tech stack (language / framework) | |
| Repository URL | |
| Demo video link (5 minutes or less; anyone with the link can view it) | |
| Date | |

## AI-tool usage disclosure
*Academic integrity: state how you used any AI tools (ChatGPT, Copilot, etc.) — e.g. searching, coding, translating, drafting. "None" is a valid answer.*

| Tool | How it was used |
|---|---|
| | |

---

## 1. Design Doc — System & Trust Boundary  *(part of §Demo & report clarity, 10 pts)*
*(one diagram + ~1 page)*

- **What the app does:** the vault/note-sharing flow in one paragraph.
- **Diagram (insert image):** client(s), server, data store; where each key lives and for how long;
  the **trust boundary** — mark exactly where plaintext (and the symmetric key protecting an entry)
  is *never* allowed to appear (server memory? network? disk?).
- **Key inventory:** for every key/secret (password-derived key, per-entry data key, sharing
  keypair, signing key, TLS material) state: how it's derived/generated, where it's stored, and who
  can see it.

---

## 2. Password KDF  *(13 pts — Wk2)*

| Field | Value |
|---|---|
| Encryption-key KDF chosen | Argon2id / scrypt / PBKDF2 |
| Parameters | e.g. Argon2id m=…, t=…, p=… / scrypt N=…, r=…, p=… / PBKDF2 iterations=… |
| Where in code | `file:line` |
| Salt handling | per-user, random, length |

- **Why this is correct:** why these parameters resist offline guessing, how the salt is stored,
  and how the KDF output becomes an encryption key of the required length. If you also use bcrypt
  to verify logins, describe it separately; do not use the stored bcrypt hash as the AEAD key.
- **Failure mode avoided (Wk2):** why you did **not** use a raw/fast hash (MD5/SHA-256/HMAC-as-KDF) —
  the exact thing that made the Wk2 leaked-DB crack fast.

---

## 3. AEAD at Rest  *(15 pts — Wk4 / Wk6)*

| Field | Value |
|---|---|
| AEAD construction | AES-GCM / ChaCha20-Poly1305 |
| Nonce strategy | how uniqueness-per-encryption is guaranteed |
| Where in code | encrypt `file:line`, decrypt `file:line` |
| What is authenticated (AAD) | |

- **Why this is correct:** how a fresh, unique nonce is guaranteed for **every** encryption, and how
  tampering is detected on decrypt (tag verification).
- **Failure modes avoided (Wk4/Wk6):** why not raw CBC (bit-flip malleability), and why not a
  fixed/counter-reused nonce (GCM nonce-reuse analysis in Wk10). Wk6 itself demonstrates
  CBC without a MAC versus the supplied GCM control.

---

## 4. Key Exchange / Key Wrapping for Sharing  *(15 pts — Wk5 / Wk10)*

| Field | Value |
|---|---|
| Method | ECDH/X25519 agreement / RSA-OAEP wrap / hybrid |
| Where in code | `file:line` |
| How B's public key is authenticated | (guards against the Wk5 MITM) |

- **Why this is correct:** trace the shared entry's data key from A to B and show it is **never**
  transmitted or stored in the clear — only wrapped/agreed.
- **Failure modes avoided (Wk5/Wk10):** how a MITM can't silently substitute keys (Wk5), and correct
  RSA-OAEP / hybrid use — no reused ephemeral, no textbook RSA (Wk10).

---

## 5. Digital Signatures on Shared Entries  *(15 pts — Wk3 / Wk11)*

| Field | Value |
|---|---|
| Signature scheme | Ed25519 / ECDSA(+low-S) / RSA-PSS |
| What is signed | the entry, or a manifest of it |
| Verify on receipt | `file:line` |

- **Why this is correct:** the recipient verifies integrity and attribution to the authenticated signing key; explain the key-custody/trust assumptions. If ECDSA, state how low-S handles the twin pair, how signing nonces are generated and how
  application transaction IDs/nonces prevent duplicate authorization. Low-S alone is not a
  complete replay/idempotency control.
- **Failure modes avoided (Wk3/Wk11):** why not `hash(secret + message)` (length-extension forgery,
  Wk3), and how your design avoids duplicate authorization through signature malleability (Wk11).
  Discuss nonce-reuse key recovery separately as a distinct ECDSA implementation risk, not the
  attack performed by the Wk11 lab.

---

## 6. Transport Security  *(12 pts — Wk12)*

| Field | Value |
|---|---|
| Transport | TLS version / equivalent authenticated channel |
| Cert validation | how the client verifies the server cert & hostname |
| Where in code | `file:line` |

- **Why this is correct:** every client–server link is authenticated and encrypted; no plaintext-HTTP
  fallback.
- **Failure mode avoided (Wk12):** why your client does **not** skip certificate/hostname validation
  (the exact cert-bypass MITM from Wk12).

---

## 7. End-to-End Composition  *(20 pts — the heaviest criterion)*
*Show the WHOLE share-an-entry flow is secure as a system, not just primitive-by-primitive.*

- **Trace one full "share entry" operation** step by step: `KDF → AEAD(at rest) → key exchange/wrap
  → signature → TLS`, naming which primitive does what at each hop and which key is in play.
- **Composition argument:** why no plaintext and no bare symmetric key ever crosses the trust
  boundary you drew in §1 — end to end, including the server's view.
- **Where the seams are:** the one or two points where two primitives meet (e.g. the data key handed
  from AEAD to the key-wrap step) and why that hand-off is safe.

---

## 8. Crypto-Agility Note  *(stretch — +5 bonus, capped at 100)*
*(½–1 page — Wk15)*

- Which primitive(s) above are **broken by Shor's** (asymmetric: your key exchange + signatures) vs.
  merely **weakened by Grover's** (symmetric/hash: double the parameter).
- What you'd swap in to be PQC-ready (e.g. ML-KEM for the key-exchange step, a hash-based/lattice
  signature for §5) and what stays.

---

## 9. Conclusion & Reflection
- Residual risks and what you'd harden next.
- Lessons learned composing primitives you'd previously only *broken*.

---

## Team contribution summary
*List each member's work and matching commits in this shared report. Each member sends private
ratings separately through a private comment on the “CryptoVault — Private Peer Contribution
Ratings” Classroom assignment;
do not include ratings in the team report. See project/README.md for the rating scale and formula.*

---

## Grading rubric (100 + 5 bonus)

| Criterion | Pts | Section |
|---|---|---|
| Password-derived encryption key — slow KDF, correctly parameterized, no raw/fast hash (Wk2) | 13 | §2 |
| AEAD at rest — AES-GCM/ChaCha20-Poly1305, unique nonce, no raw CBC (Wk4/Wk6) | 15 | §3 |
| Key exchange / wrapping — symmetric key never in the clear (Wk5/Wk10) | 15 | §4 |
| Digital signatures — real scheme, verified, malleability-safe (Wk3/Wk11) | 15 | §5 |
| Transport security — TLS, no validation-skipping fallback (Wk12) | 12 | §6 |
| **End-to-end composition** — whole flow secure as a system; self-audit explains each choice | 20 | §7 |
| Demo & report clarity — design doc + self-audit write-up | 10 | §1, §9 |
| *Crypto-agility note (stretch)* | *+5* | §8 |

**Total: 100** (+5 bonus, capped so the total cannot exceed 100).

*All work stays within the [ethics policy](../ETHICS.md) — your own team's app and test accounts only.*

## Final submission logistics

Team of 3 normally, 2 where needed. Submit the final build, the report and a demo video of 5 minutes or less before
Week 18, by the deadline in the [project brief](README.md). Put the video link on the first page of this report; one member
then uploads the report PDF as the brief says. Identify each member's contribution and disclose tools and sources. Clarification and feedback use Weeks 16 and 20. The project is 15% of the course.
