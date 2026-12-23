# Week 17 — Review for the final written exam

**Kind:** review, 100 minutes. Nothing new, no worksheet and no flag to submit. Slides: `slides/week17.md`.

**The final is one written exam in Week 18** (25 course points): 14 questions from Weeks 10–16 and 6 questions from
Weeks 1–6, one per week. There is no hands-on exam. Week 19 is only a make-up sitting for the midterm.

## What to do

1. **Before class:** read the takeaway slide of each week from 10 to 15. Start Docker Desktop and check that you still have the
   folders `week11-signatures-zkp` and `week15-pqc` from the lab ZIP.
2. **In class:** follow the table below.
3. **After class:** revise your three weakest weeks. Finish CryptoVault: the deadline is in Classroom.

| Minutes | Do this |
|---|---|
| 0–30 | Review quiz (25 points) |
| 30–40 | Four Jeopardy clues in teams |
| 40–80 | Station A and Station B, about 18 minutes each |
| 80–95 | Explain one mistake and repair it |
| 95–100 | Write your revision list |

## Station A — The twin signature (Week 11)

Open a Terminal in `labs/week11-signatures-zkp`. Copy one line at a time.

```bash
docker compose down
docker compose up -d
docker compose exec vulnerable python bank.py vuln sign
docker compose exec vulnerable python bank.py vuln pay original
docker compose exec vulnerable python bank.py vuln pay twin
docker compose exec vulnerable python bank.py fixed sign
docker compose exec vulnerable python bank.py fixed pay original
docker compose exec vulnerable python bank.py fixed pay twin
```

**You should see:** the vulnerable bank answers `HTTP 200` to both payments (total 200). The fixed bank answers `HTTP 200` to the
original and `HTTP 403` to the twin.

**Write three lines:** what the vulnerable bank accepted, why it thought the twin was new, and what stops it.

Finish with `docker compose down`.

## Station B — The one-time key (Week 15)

Open a Terminal in `labs/week15-pqc`. Copy one line at a time.

```bash
docker compose down
docker compose up -d
docker compose exec vulnerable python lamport.py sign 00000000
docker compose exec vulnerable python lamport.py sign ffffffff
docker compose exec vulnerable python lamport.py forge
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
```

**You should see:** `forge` ends with `HTTP 200` and a flag. In the last command, the fixed server **refuses the second signature** (`403`).

**Write three lines:** what the attacker learned from two signatures, why one signature is not enough, and what stops it.

Finish with `docker compose down`.

> **If a command says "Connection refused":** the lab is still starting. Wait 20 seconds and type the same command again.
> **To repeat a station:** start again from `docker compose down`. Both labs remember what you did.
> **If Docker does not work:** use the example output in the Week 11 or Week 15 worksheet and write the same three lines.

## Recap — one line for each week

| Week | Topic | Remember this |
|---|---|---|
| 10 | Hybrid encryption | RSA is slow and takes only short data, so it locks one AES key, and AES locks the messages. Never use the same nonce twice with the same key |
| 11 | Signatures and ZKP | A signature shows **who** signed. It does not show that the message is **new**. An ECDSA signature has a twin that is also valid, so do not use the signature bytes as an ID |
| 12 | TLS and Noise | Encrypted does not mean encrypted **to the right person**. Check the certificate **and** the name |
| 13 | End-to-end encryption | TLS protects the road, but the server can still read. End-to-end encryption hides the text from the server. You still have to check whose key you use |
| 14 | Authentication | Sending the password, even inside TLS, gives it to the server. A simple challenge-response does not send it, but an attacker who records it can still **guess offline**. A real PAKE stops that |
| 15 | Post-quantum | A big quantum computer breaks RSA and elliptic curves. AES and SHA only need longer sizes. A Lamport key signs **one** message only |
| 16 | CryptoVault studio | Join the five controls, then test that each one really refuses |

**One question from each of Weeks 1 to 6:** what can the attacker do (1) · salt and slow hashing for passwords (2) · HMAC, not
`hash(secret + data)` (3) · encryption alone does not stop changes (4) · a key exchange needs a check of who is on the other side (5) ·
an error message can leak, and AEAD refuses changed data (6).

## Security Jeopardy (10 minutes, no marks)

Teams choose four clues from these topics: Week 10, 11, 12, 13, 14, 15, or "Weeks 1–6" (double points). A good answer says **why**,
not only the name.

## More practice (optional, no marks)

[`mock-ctf.md`](mock-ctf.md) has eleven practice tasks with hints, one for almost every lab of the term. Choose the weeks you are least
sure about. You do not need to do them all.

## Covers

Weeks 10–16: [hybrid encryption](../week10-hybrid-encryption/), [signatures & ZKP](../week11-signatures-zkp/),
[secure transport](../week12-secure-transport/), [E2E encryption](../week13-e2e-encryption/),
[authentication](../week14-authentication/), [PQC](../week15-pqc/), [capstone studio](../week16-capstone/).
