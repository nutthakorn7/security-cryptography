# Weekly Agenda — Cryptography and Network Security

**02005104 · Year 4 · 1 credit · Semester 2 AY2026 · Lecture · 100 minutes × 20 weeks.**
The class emphasizes practical work. Preparation and full written answers extend outside class;
the tables below specify the work that must fit inside each contact slot. This is a planned
budget, not a claim that students have completed a timed pilot.

## Ordinary teaching weeks

| Minutes | Activity |
|---|---|
| 0–10 | Retrieval quiz/review of previously taught material |
| 10–20 | Short concept and safety briefing |
| 20–80 | Core laboratory or practical analysis |
| 80–95 | Control comparison, reasoning and feedback |
| 95–100 | Save evidence and submit the in-class checkpoint |

From **Week 10** every deck teaches the basics of the topic before the lab: 10–30 basics and
briefing, 30–80 core laboratory. Weeks **11 and 15** instead use 30–90 for the stateful core and
90–100 for evidence, feedback and checkpoint submission. Work within the slot includes before/after evidence; installation,
image downloads, lengthy background and full-form written answers do not consume the core.
Week 1 uses an ungraded orientation diagnostic/review in its first ten minutes. Weekly banks test that week's
content at the next teaching session: W1 bank opens W2, W6 opens W7, W15 opens W16.

## Weekly core and artifacts

| Wk | In-class core | Artifact | Total min |
|---:|---|---|---:|
| 1 | Environment check; threat model; choose primitives; test a changed attacker assumption; Snake Oil Bingo (AIR-Sec analyses its claims) | Diagram, assumptions and corrected design | 100 |
| 2 | Weak-hash dictionary recovery; persistent-session login; KDF comparison | Recovery/session outputs and KDF limits | 100 |
| 3 | Change a signed cookie by hand; supplied forgery script; HMAC rejection | Refused cookie, flag and before/after result | 100 |
| 4 | Change an encrypted CBC token and see it accepted (guest → admin by supplied script); GCM rejection | Accepted/rejected tamper outputs | 100 |
| 5 | Unauthenticated DH MITM versus authenticated exchange | Interception and abort traces | 100 |
| 6 | Ask the CBC server about changed messages (200 vs 403); supplied script reads the secret; GCM gives the same answer | Oracle answers, recovered secret and GCM control | 100 |
| 7 | Review quiz; selected Jeopardy clues; 30-minute written practice exam (ungraded); CryptoVault teams, design plan and KDF/AEAD milestone (moved to Weeks 10–14 on 2026-12-24) | Review answers, practice-exam self-marking and milestone demonstration | 100 |
| 8 | Written midterm (20 course points): 80 writing in a 90-minute sitting, closed book | Individual script | 90 |
| 9 | No session: the individual practical was cancelled; the midterm is the Week 8 written exam only | — | — |
| 10 | CryptoVault announcement and team sheet; hybrid-encryption diagram, nonce counterexample and corrected design | Diagram, calculation/proof and limitations | 100 |
| 11 | Fresh signature and twin 10; how the bank finds repeats 10; vulnerable submission 15; fixed controls 15; explanation 10; CryptoVault design page handed in | (r,s)/(r,n−s), transaction IDs and control | 100 |
| 12 | Disabled TLS validation; all students write/test client context | Code, trusted-peer success and MITM rejection | 100 |
| 13 | Server plaintext versus client-encrypted relay | Server output, recipient success and key-trust limits | 100 |
| 14 | Password exposure versus toy challenge/proof; CryptoVault check: own notes lock and open (KDF + AEAD) | Freshness and exposure comparison; PAKE limitations | 100 |
| 15 | Fresh Lamport key; complementary signatures; forge; single-use control | Signature derivation and control rejection | 100 |
| 16 | CryptoVault studio; every team demonstrates its sharing flow at peer review; scheduled clarification | WIP evidence, feedback and action list | 100 |
| 17 | Review quiz; mock exam with the rules of the final (10 questions, 45 minutes, no marks); every answer checked against the basics of its week | Self-marked mock paper and revision list | 100 |
| 18 | Written final (25 course points): 90 writing + 10 administration | Individual script | 100 |
| 19 | Make-up exam for the midterm written exam; no new marks, no project Q&A | Individual script | 100 |
| 20 | Returned work, feedback, project clarification and closure | Reflection/action list; no new grade category | 100 |

LAB weeks 2/3/4/6/15 and HYBRID Week 11 may produce real flags. Weeks 5/12/13/14 produce
before/after traces, not invented flags. Week 1 is shared practical analysis and Week 10 is a guided
Docker lab; neither has a flag. A personal flag/automatic roster check must never be assumed to be live.

## Shared practical and worksheet forms

Every teaching worksheet uses **common 60 + assigned-form 40**. Common 60 = core work 20 +
control/limitations 20 + reproducible evidence/reasoning 20. Conventional uses technical written
questions 40; AIR-Sec uses Audit-the-AI 20 + Explain-in-Plain-English 10 + Prompt Problem 10.
The 12 worksheets contribute 2.5 course points each, totaling 30. No extra viva points or
automatic AIR-only viva gate apply. Short explanations are feedback/authenticity checks within
the assessed work. See [syllabus](syllabus.md) for the full 100% and ability matrices.

## Special weeks

### Week 7 — review

| Minutes | Activity |
|---|---|
| 0–20 | Cumulative review quiz (6 questions, 8 points) |
| 20–30 | Selected Jeopardy clues targeting misconceptions |
| 30–40 | Hand out the one-page Weeks 1–6 study sheet; show how a real paper looks and how the marks are earned |
| 40–70 | Written practice exam, 30 minutes, exam conditions, ungraded (3 new questions, 30 marks) |
| 70–80 | Show the key; students mark their own paper |
| 80–95 | Teams form, hand in the design plan and demonstrate the CryptoVault KDF/AEAD milestone (moved to Weeks 10–14 on 2026-12-24) |
| 95–100 | Save repair plan and read exam logistics |

### Week 17 — mock exam and pre-final review

| Minutes | Activity |
|---|---|
| 0–30 | Cumulative 25-point review quiz |
| 30–75 | Mock exam with the rules of the final: 10 multiple-choice questions (5 × 2 points and 5 × 8 points), 45 minutes, closed book, individual, no course marks |
| 75–95 | How to choose the best answer: one worked example, then the ten answers, each checked against the basics of its week (slides 5–12); students mark their own paper |
| 95–100 | Write a revision list; look in Classroom for the exam details and the CryptoVault deadline |

The mock paper and its answers are held by the instructor. The two lab stations (Weeks 11 and 15), the practice questions and the
extra practice in the Week 17 guide are optional work for home and have no marks.

### Weeks 8 and 18 — written exams

**Week 8 (midterm):** a closed-book paper in a 90-minute sitting: 0–5 seat, identity and rules;
5–85 **80 minutes writing**; 85–90 collection. Nine written analysis items, raw 90, scaled to
**20 course points** (raw ÷ 90 × 20). The paper is printed and sat offline.

**Week 18 (final):** 0–5 administration; 5–95 **90 minutes writing**; 95–100 collection. The
final has **20 taught-topic MCQs** per form (10 Basic ×2 points, 10 Technical ×8 points), raw 100, scaled to **25 course points**.

No additional weekly quiz or lab for either exam.

### Weeks 9 and 19 — no practical exams

The Week 9 individual practical was cancelled on 13 December 2026: there is no Week 9 session and
the midterm is the Week 8 written exam only. The former Week 19 final team practical was
cancelled on 18 November 2026 and its 15 course points moved to the Week 18 written final.
Week 19 is a make-up sitting for the Week 8 written midterm only: a new parallel written paper
and key held by the instructor, with eligibility, date, time and room announced by the instructor.
It adds no marks. Exam papers, variants and answer keys remain instructor-held.

### Week 16 — CryptoVault studio

| Minutes | Activity |
|---|---|
| 0–10 | Scored Week 15 retrieval quiz |
| 10–25 | Basics: the job of each control, the two keys, the trust boundary, key fingerprints, Bob's checks and the six tests |
| 25–35 | Self-audit of the five controls and outstanding tests; divide work |
| 35–75 | Teams implement/test; instructor schedules focused clarification during the work; practice challenges available |
| 75–95 | Peer review: each team demonstrates its sharing flow to a partner team (three teams together: 6 minutes each) |
| 95–100 | Save remaining fixes and final-deliverable plan |

Every team demonstrates its existing sharing flow to its peer-review partner; a team without one
demonstrates tests 1 and 2 on its own notes. The instructor
schedules short checks with teams during the work block against the five required controls;
there is no full presentation to the whole class. Existing practice practical challenges
check understanding before the final assessment and add no marks. Team videos
are **≤5 minutes**, submitted before Week 18; final report/build/video are graded using the
project's existing 15%. Remaining clarification happens in Week 20. It never reduces the
Week 19 make-up sitting.

### Week 20 — feedback and closure

0–15 return work and explain criteria; 15–45 review mechanisms, common errors and control
verification; 45–75 focused project clarification/feedback; 75–95 reflection and remaining
questions; 95–100 closure. Use [Week 20 guide](labs/week20-feedback/README.md). No new worksheet/exam
category or automatic grade increase is created.

## Preparation and instructor verification

Pre-pull images and dependencies; check ports and browser/Python tools before each lab.
Weeks 11/15 require fresh process state before each independent attempt; a fresh server may
also mean fresh keys. Acquire signatures after the active server starts. Set aside the full
written question bank and AI critique for completion after the core rather than dropping text.
HNDL is optional enrichment, not an added scored prerequisite.

Validate each exam variant and its key before use, then record real completion times after
teaching. The older expanded plans and unused questions are retained privately as historical
reference; they do not define the current timetable. See individual [lesson plans](docs/lesson-plans/).
