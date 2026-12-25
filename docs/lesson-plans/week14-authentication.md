# Lesson Plan — Week 14: User authentication and password exposure

**02005104 · Cryptography and Network Security · Year 4 · Semester 2 AY2026 · Lecture**
**Contact time: 100 minutes.** Kind: HYBRID.
Lab/analysis: [`labs/week14-authentication`](../../labs/week14-authentication/README.md) · slides: `slides/week14.md`.

## Objectives and preparation

Show the toy challenge-response distinction and compare its limits with a real PAKE and phishing-resistant authentication.

The environment switch labelled PAKE enables a toy demonstration, not a full PAKE. The server still has password-derived verification material.

Project: in the Week 14 milestone each team shows its own notes working: the right password opens a note, a wrong password is refused (KDF + AEAD). No separate marks.

Images, dependencies and long readings are preparation; confirm the environment before class.
Students may consult the supplied helper after explaining the bounded manual checkpoint. Only
authorized local targets/test data are used. An unavailable environment is handled with a
prepared trace/code example and documented follow-up, not a fabricated successful result.

## In-class run sheet

| Minutes | Activity |
|---|---|
| 0–10 | Administer the scored Week 13 retrieval quiz after its lesson; briefly review Week 13 key trust. The Week 14 quiz waits until Week 15. |
| 10–30 | Teach the basics first with the slides (what a login proves, what a careful server stores, how to prove a secret without sending it), then brief the mechanism, safety scope and expected evidence. |
| 30–45 | Run the ordinary password mode; capture where the raw password reaches the server. |
| 45–65 | Run the toy challenge-response mode; capture a fresh nonce/proof and successful authentication without raw-password transmission. |
| 65–80 | Test/explain freshness and compare stolen-verifier/offline-guessing risk with OPAQUE, TOTP and FIDO2. |
| 80–95 | Compare results/control and distinguish replay protection, offline-guessing resistance and phishing resistance. |
| 95–100 | Save evidence and submit the in-class checkpoint. While students start their form (from minute 90), visit each CryptoVault team for about 1 minute: its notes lock and open (Week 14 milestone). |

**Core artifact:** Password logging versus a fresh challenge/proof exchange.

## Assessment and after-class work

Worksheet 14 is **100 raw points → 2.5 course points**, one of 12 equally weighted worksheets:

| Part | Conventional | AIR-Sec |
|---|---:|---:|
| Core work / observation | 20 | 20 |
| Control verification / limitations | 20 | 20 |
| Reproducible evidence / reasoning | 20 | 20 |
| Conventional technical written questions | 40 | — |
| Audit-the-AI | — | 20 |
| Explain-in-Plain-English | — | 10 |
| Prompt Problem | — | 10 |
| **Total** | **100** | **100** |

Everyone completes shared 60; finish only the assigned form's 40. Week 1 shared work is
analysis/diagram/proof, with no Docker or flag requirement; Week 10 is a guided Docker lab with no
personal flag. Week 12 code/testing belongs in
shared 60. Preserve and complete the full assigned question text outside class as needed:
Retain the optional SSO question (Q8, no marks) and the full comparison question (Conventional Q4: TOTP and FIDO2 / WebAuthn). Real OPAQUE protects against precomputation and permits client-side hardening; server plus credential compromise can still permit offline dictionary attacks (RFC 9807 § 10.11).

The quiz remains inside the course's 10% quiz/participation component. Reproduction checks and
short explanations are feedback/authenticity checks within work, with no extra viva score or
automatic AIR-only gate. Use name/ID and cite tools/sources equally in both forms. Flags are
accepted only where the target provides them; a personal flag is required only if configured
and issued, never assumed from a shared default.

## Instructor checks and reflection

- Check that the vulnerable/control experiment produces distinct, interpretable results before class.
- Check evidence, code and explanations together; an output string alone is not full understanding.
- Keep all further-reading questions available; do not turn extension work into an unannounced requirement.
- Record attendance, time actually taken, environment failures, misconceptions and corrections after teaching.
- This 100 minute allocation is a plan; do not claim a human timing pilot has been completed.

See [agenda](../../AGENDA.md), [assessment policy](../../syllabus.md) and [submission rules](../../SUBMISSION.md).
