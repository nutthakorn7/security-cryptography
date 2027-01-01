# Term Project — CryptoVault

**Teams of 3 normally, 2 where needed. All members are in the same class group (C4R1 or C4R2). 15% of the final grade.**

This is a **"build it right," not "find the bug"** project. Several weekly labs gave you a
broken construction to diagnose and repair; the review and exam weeks used different formats.
CryptoVault instead asks you to **design and build a correct system from scratch**, composing the
primitives you fixed all term so that none of the classic failure modes (fast-hash passwords, raw
CBC, reused nonces, a symmetric key sent in the clear, an unauthenticated channel) reappear in your
own code. Grading rewards **correct composition** — using each primitive for what it's actually
for, and wiring them together so the whole pipeline holds — over feature count or polish.

## The brief

Teams design and build a small **encrypted vault / note-sharing app**: a user stores secrets
(notes, credentials, small files) protected by a password, and can share an individual vault entry
with another registered user without ever exposing it to the server or to the network in plaintext
— or exposing the symmetric key that protects it.

The build must correctly use, **together**:

1. **Password-derived encryption key via a slow KDF** — use Argon2id, scrypt or PBKDF2 with a
   unique salt, explicit output length and justified work factor. A raw or fast hash
   (MD5/SHA-256, or HKDF/HMAC alone applied to a password) is an automatic finding here — that's
   the failure Wk2 (hash-cracking) demonstrated. Bcrypt is suitable for password **verification**
   in a legacy login design, but a bcrypt password hash is not the AEAD key; derive the encryption
   key separately with a password-based KDF. See the
   [cryptography.io KDF documentation](https://cryptography.io/en/stable/hazmat/primitives/key-derivation-functions/)
   and [OWASP password-storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
2. **AEAD for data at rest** — AES-GCM (or ChaCha20-Poly1305) encrypting every stored vault entry,
   with a **fresh, unique nonce per encryption** — never raw CBC, never a fixed or counter-reused
   nonce. This is Wk4 (CBC bit-flip) and Wk6 (CBC padding-oracle / GCM control) applied constructively instead
   of destructively.
3. **A key-exchange or asymmetric step for sharing** — when User A shares a vault entry with User
   B, the symmetric key that protects that entry must reach B via ECDH/X25519 key agreement or
   public-key wrapping (RSA-OAEP or hybrid encryption), never transmitted or stored in the clear.
   This is the constructive counterpart to Wk5 (DH MITM) and Wk10 (hybrid encryption).
4. **Digital signatures on shared entries** — when an entry is shared, the sender signs it (or a
   manifest of it) so the recipient can verify authenticity and integrity, and the recipient can attribute it to the verified signing key, subject to key custody and the trust model. This is Wk3 (MAC/length-extension) and Wk11 (ECDSA
   malleability) applied to a real integrity guarantee — use a proper signature scheme, not `hash(secret + message)`. For ECDSA, low-S
   canonicalizes only the `(r,s)`/`(r,n−s)` twin pair; fresh signatures can have other low-S
   values. Bind replay/idempotency checks to an authenticated application transaction ID or
   nonce and spent-state, rather than relying on signature-byte hashes.
5. **TLS (or an equivalent authenticated transport)** for every client–server link — no
   plaintext-HTTP fallback, no client that skips certificate validation. This is Wk12 (cert-bypass
   MITM) applied correctly.
6. **Stretch goal — crypto-agility note.** A short written note (½–1 page) on what would have to
   change in your design to be PQC-ready: which primitive(s) above are broken by Shor's algorithm
   vs. merely weakened by Grover's, and what you'd swap in (e.g. ML-KEM for the key-exchange step,
   a hash-based or lattice signature for step 4). Ties back to Wk15 (PQC/Lamport). Not required for
   full marks on the core rubric, but required for the crypto-agility bonus (see rubric).

You may pick any tech stack. A CLI tool, a local web app, or a client-server pair are all fine —
the constraint is on the cryptographic composition, not the framework.

## Deliverables

1. **Design doc** — one diagram + one page: what each primitive protects, where keys live and
   how long, and the trust boundary between client and server (who can see plaintext, and when).
2. **Working build** — the vault app implementing all five core primitives (1–5 above) together,
   in a repo with commits that let the team's contributions be traced.
3. **Self-audit** — for each of the five core primitives, a short note (a few sentences each)
   citing *where in the code* it's implemented and *why* the specific choice (KDF, AEAD mode,
   key-exchange method, signature scheme, transport) is correct — i.e., show you know what could
   have gone wrong (the corresponding weekly lab's failure mode) and why your build avoids it.
4. **Crypto-agility note** *(stretch)* — the PQC note described in item 6 above.
5. **Demo** — a walkthrough of create entry → share → verify/decrypt, narrating the primitive
   at each step. Use the **Week 16** studio for work-in-progress feedback and clarification.
   Submit the final **video no longer than 5 minutes before Week 18**, with the build and report
   (put the video link, unlisted YouTube or Google Drive viewable by anyone with the link, in the report PDF);
   it is graded asynchronously using the existing project rubric. Any remaining clarification
   uses **Week 20**. The **Week 19 100 minute session is reserved for the midterm make-up exam** and
   contains no project Q&A. No particular class headcount is assumed.

## Suggested timeline

| Milestone | Due |
|---|---|
| Team formed: write your names on the team sheet in class | Week 10, Mon 11 Jan 2027 |
| Design page on paper: bring it to class (see below) | Week 11, Mon 18 Jan 2027 |
| Your own notes work: the app locks a note with a key made from a password, and opens it again (KDF + AEAD) | Week 14, Mon 8 Feb 2027, show it in class |
| Capstone studio: sharing with a signature works, TLS is started; test the app and review another team | Week 16, Wed 24 Feb 2027 |
| Final build, report/self-audit and ≤5 minute demo video; optional crypto-agility note | Sun 7 Mar 2027, 23:59 ICT |
| Remaining project clarification and feedback | Week 20 |

The Week 10, 11 and 14 checkpoints are for feedback and add no separate marks.

These dates replace the earlier ones (Weeks 7, 11 and 14). A team that was formed in Week 7 stays together.

**The design page (one sheet of paper per team):**

1. Draw three boxes: Alice's laptop, the server, Bob's laptop.
2. In each box, write which keys are there and what can be read there.
3. Draw an arrow for each thing that moves between the boxes, and write its name on the arrow.
4. Under the drawing, answer: How do we make a key from the password? How do we lock a note? Where do we keep the nonce?
5. Write "add later" next to the signature and TLS. You learn signatures in Week 11 and TLS in Week 12.

If you already made a design page for Week 7, bring that one.

The design page comes first because every later part uses the keys you choose there. It becomes Section 1 of your
report.

**For 8 February, your program does four things:**

1. Ask for a password. Make a new random salt, and turn the password and the salt into a 32-byte key with Scrypt. Example code: the `Scrypt` part of the
   [cryptography.io KDF page](https://cryptography.io/en/stable/hazmat/primitives/key-derivation-functions/).
2. Lock one note with AES-GCM and a new random 12-byte nonce. Example code from Week 4: [`fixed_app.py`](https://github.com/nutthakorn7/security-cryptography/blob/master/labs/week04-aes-modes/fixed_app.py).
3. Save the salt, the nonce and the locked note in a file. Never save the password or the key.
4. Stop the program and start it again. Read the file, ask for the password, and open the note. A wrong password must show a clear message, not the note.

Start the team's code repository after Week 12, when everyone has a GitHub account. Make it **private**, and
add your teammates and the instructor (`nutthakorn7`) as collaborators. Do not use your Week 12 fork: everyone
can see it. The optional crypto-agility note comes after PQC (Week 15).

## Rubric (100 pts)

This project weights **correct composition of primitives** heavily — a build that implements all
five correctly but has a plain UI scores far better than a polished app that gets one primitive
wrong (e.g. a fast hash, a reused nonce, or a symmetric key sent unencrypted). Each primitive is
graded against the specific failure mode its weekly lab exists to teach.

| Criterion | Pts |
|---|---|
| Password-derived encryption key — Argon2id/scrypt/PBKDF2, correctly parameterized, no raw/fast hash (Wk2) | 13 |
| AEAD at rest — AES-GCM/ChaCha20-Poly1305, verified-unique nonce per encryption, no raw CBC (Wk4/Wk6) | 15 |
| Key exchange / key wrapping for sharing — symmetric key never transmitted or stored in the clear (Wk5/Wk10) | 15 |
| Digital signatures — real signature scheme, verified on receipt, malleability-safe (Wk3/Wk11) | 15 |
| Transport security — TLS or equivalent securing the sharing link between users, no validation-skipping fallback (Wk12) | 12 |
| **End-to-end composition** — the full share-an-entry flow (KDF → AEAD → key exchange → signature → TLS) is secure as a whole, not just primitive-by-primitive; self-audit correctly explains each choice | 20 |
| Demo & report clarity (design doc + self-audit write-up) | 10 |

**Total: 100.** Crypto-agility note *(stretch)*: **+5 bonus**, added on top and capped so the
total cannot exceed 100 — it lets a team recover points lost elsewhere, but a team that nails the
100-point rubric does not need it for full marks.

**Deadline and late work:** the final build, report and video are due **Sunday 7 March 2027,
23:59 ICT**, before the Week 18 class. Late work loses 10% of the project score for each day late
(a part day counts as a day), down to 0; late uploads close Wednesday 17 March 2027, 23:59 ICT.

**How to submit:** one member of the team uploads the report PDF at `learn.zcr.ai/submit`, with the "Project" submission code
from that member's KMITL email. In "Your note", write the student ID of every member and the AI tools that the team used. The
report holds the link to the team's private repository and the link to the video.

## Peer-contribution evaluation (individual fairness)

The project is graded team work, with an individual adjustment for documented contribution:
- At submission, **each member sends a private comment on the “CryptoVault — Private Peer
  Contribution Ratings” assignment in
  Classroom**, naming the team and rating themselves and every teammate as *Full / Most / Some /
  Little*, each with a one-line reason. Do not put ratings in the shared team report or a class
  comment. The self-rating is used to identify discrepancies, not to calculate the member's mark.
- For each member, convert **ratings received from teammates** to factors: Full = ×1.1, Most =
  ×1.0, Some = ×0.9, Little = ×0.8. Average the received factors, then calculate that member's
  project course points as `min(100, team_raw × average_peer_factor) × 0.15`. The team raw score
  includes any bonus and is first capped at 100. A missing or unsupported rating is reviewed by
  the instructor against contribution notes and commit history; no automatic penalty is applied.
- The instructor discusses a disputed low rating before using it. Each member's commit history
  corroborates who did what; a "single paste-everything" contribution is a red flag.

This protects diligent students and removes the "carry a free-rider" problem — the reason team
weight is kept bounded while individual mastery (weekly labs, quizzes, exams) is graded
separately.

## Report

Write up the self-audit and design doc using the fill-in report template
[`REPORT-TEMPLATE.md`](https://github.com/nutthakorn7/security-cryptography/blob/master/project/REPORT-TEMPLATE.md) — it mirrors `software-security/project/REPORT-TEMPLATE.md`'s
section-by-section rubric mapping, adapted for CryptoVault: one section per core primitive (design doc
→ KDF → AEAD → key exchange → signatures → transport → end-to-end composition → crypto-agility note →
conclusion), each mapped to its rubric points and the weekly failure mode it must avoid, plus an
AI-tool usage disclosure. Private peer-contribution ratings are collected separately.

All work stays within this course's ethics policy — see [`../ETHICS.md`](../ETHICS.md) (authorized
targets only; here, that means your own team's app and your own test accounts, never another
team's deployment without permission).
