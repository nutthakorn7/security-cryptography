# Lesson Plan — Week 3: MACs and length extension

**02005104 · Cryptography and Network Security · Year 4 · Semester 2 AY2026 · Lecture**
**Contact time: 100 minutes.** Kind: LAB.
Lab/analysis: [`labs/week03-macs`](../../labs/week03-macs/README.md) · slides: `slides/week03.md`.

## Objectives and preparation

See a signature catch a hand-changed cookie, run the supplied forgery against a secret-prefix SHA-256 MAC, and show why the same script does not forge HMAC.

Students pull the image before class; the script runs inside the container, so no host Python is needed. Arbitrary injected usernames are not the intended route.

Images, dependencies and long readings are preparation; confirm the environment before class.
Students may consult the supplied helper after explaining the bounded manual checkpoint. Only
authorized local targets/test data are used. An unavailable environment is handled with a
prepared trace/code example and documented follow-up, not a fabricated successful result.

## In-class run sheet

| Minutes | Activity |
|---|---|
| 0–10 | Retrieval quiz on Week 2 (hash functions); recall previously taught material. |
| 10–20 | Brief the mechanism, safety scope and expected evidence. |
| 20–35 | A1: obtain an ordinary cookie, decode it, and see a hand-changed cookie refused. |
| 35–60 | A2: run the supplied `exploit.py` inside the container, record the flag, and say in plain words what it started from. |
| 60–80 | A3: read the HMAC rejection, find the one-line difference in `make_cookie`, and answer the HMAC and comparison questions. |
| 80–95 | Compare results/control, explain the mechanism and limits, receive feedback; begin the assigned form. |
| 95–100 | Save evidence and submit the in-class checkpoint. |

**Core artifact:** A forged secret-prefix MAC and rejected HMAC control.

## Assessment and after-class work

Worksheet 3 is **100 raw points → 2.5 course points**, one of 12 equally weighted worksheets:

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
Padding arithmetic is not part of this KOSEN-level version; short-tag, timing, KMAC and key-rotation questions are optional reading.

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
