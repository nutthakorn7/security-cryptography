# Lesson Plan — Week 6: AEAD and the CBC padding oracle

**02005104 · Cryptography and Network Security · Year 4 · Semester 2 AY2026 · Lecture**
**Contact time: 100 minutes.** Kind: LAB.
Lab/analysis: [`labs/week06-aead`](../../labs/week06-aead/README.md) · slides: `slides/week06.md`.

## Objectives and preparation

See that an unauthenticated CBC server that never shows the plaintext still leaks it through two different answers (`200` vs `403`), run the supplied script that reads the secret from those answers without the key, and show that the GCM server gives the same answer for every change.

Students pull the image before class; the scripts run inside the container, so no host Python is needed (`docker compose exec vulnerable python ask.py vuln end`; `docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py`; without the `-e` part `exploit.py` waits about a minute, then prints `FAIL: fixed app never came up`). `ask.py` is a small helper added for this lab so students never type JSON. The worksheet uses no byte offsets or hand XOR.

Project: no CryptoVault milestone this week; the project starts in Week 10 (team) and Week 11 (design page).

Images, dependencies and long readings are preparation; confirm the environment before class.
Students run the supplied helpers (`ask.py`, `exploit.py`) in worksheet steps 2, 5, 7 and 9; no manual byte work is asked. Only
authorized local targets/test data are used. An unavailable environment is handled with a
prepared trace/code example and documented follow-up, not a fabricated successful result. Without Docker, step 5 can use the simulator at `learn.zcr.ai/sim/padding-oracle` (a toy cipher, not real AES).

## In-class run sheet

| Minutes | Activity |
|---|---|
| 0–10 | Retrieval quiz on Week 5; recall previously taught material. While the quiz runs, students who finish start the lab in the background (Prep steps 4–6 of the answer sheet), because the containers need time to install packages. |
| 10–25 | Slides 1–9: the story of Weeks 3–5 (the problem each one left: MAC, CBC, DH), then what an AEAD is: the definition (`seal` / `open`), what it promises and needs, the family of engines. |
| 25–35 | Slides 10–13: padding, the `200` / `403` yes/no, why it is a leak, reading a secret with questions, and where it happened for real; safety scope and expected evidence. |
| 35–45 | A1: read the padding picture, ask the CBC server about a letter changed at the start and one near the end; record `200`, `403`. |
| 45–65 | A2: read the guess-the-byte picture, run the supplied `exploit.py` inside the container (CBC and GCM in one run), record the recovered secret, the flag and the GCM no-signal line. |
| 65–82 | A3: ask the GCM server three questions (`200`, `403`, `403`), compare the CBC and GCM code lines and explain why the tag check gives nothing away (slide 14). |
| 82–95 | Slides 15 and 17: the limits of an AEAD (ignored tag error, repeated nonce, other leaking messages); compare results/control and explain the confidentiality/integrity difference; receive feedback; begin the assigned form. |
| 95–100 | Save evidence (answer-sheet boxes for steps 2–10) and note what is left; the PDF is due Sunday 27 Dec 2026 23:59 ICT. |

**Core artifact:** Two CBC answers (`200`, `403`), the secret recovered from them, and three GCM answers (`200`, `403`, `403`) with no recovery.

## Assessment and after-class work

Worksheet 6 is **100 raw points → 2.5 course points**, one of 12 equally weighted worksheets:

| Part | Conventional | AIR-Sec |
|---|---:|---:|
| A1 — what the CBC server gives away (steps 2–3) | 20 | 20 |
| A2 — script reads the secret without the key (steps 5–6) | 20 | 20 |
| A3 — GCM gives nothing away + reasoning (steps 7–10) | 20 | 20 |
| Conventional technical written questions | 40 | — |
| Audit-the-AI | — | 20 |
| Explain-in-Plain-English | — | 10 |
| Prompt Problem | — | 10 |
| **Total** | **100** | **100** |

Everyone completes shared 60; finish only the assigned form's 40. Week 1 shared work is
analysis/diagram/proof, with no Docker or flag requirement; Week 10 is a guided Docker lab with no
personal flag. Week 12 code/testing belongs in
shared 60. Preserve and complete the full assigned question text outside class as needed:
Q2 (safe composition: Encrypt-then-MAC needs a MAC over IV and ciphertext, separate keys, and verification before decrypting), Q5 (associated data), Q6 (CBC malleability and the oracle), Q8 (choosing an AEAD) and the Extension (`D(C_t)[15] = guess XOR 0x01`) are optional reading with no marks.

The quiz remains inside the course's 10% quiz/participation component. Reproduction checks and
short explanations are feedback/authenticity checks within work, with no extra viva score or
automatic AIR-only gate. Use name/ID and cite tools/sources equally in both forms. Flags are
accepted only where the target provides them; a personal flag is required only if configured
and issued, never assumed from a shared default. This lab repeats the same shared demo message with a fixed key and nonce. Do not assign distinct flags under that key/nonce pair; real systems need nonce uniqueness across runs and processes too.

## Instructor checks and reflection

- Check that the vulnerable/control experiment produces distinct, interpretable results before class.
- Check evidence, code and explanations together; an output string alone is not full understanding.
- Keep all further-reading questions available; do not turn extension work into an unannounced requirement.
- Record attendance, time actually taken, environment failures, misconceptions and corrections after teaching.
- This 100 minute allocation is a plan; do not claim a human timing pilot has been completed.

See [agenda](../../AGENDA.md), [assessment policy](../../syllabus.md) and [submission rules](../../SUBMISSION.md).
