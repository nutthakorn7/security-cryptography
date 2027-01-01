# Cryptography and Network Security — 20-Week Course Plan (KOSEN69)

**02005104 · Year 4 · 1 credit · Semester 2 AY2026 · Lecture · 100 minutes per week.**
Approved teaching and assessment policy, updated 2026-10-30. The legacy filename
`course-plan-19weeks.md` is retained to preserve existing links. See [syllabus.md](syllabus.md),
[SUBMISSION.md](SUBMISSION.md), and each week's full worksheet for the tasks and submission details.

## Practical teaching and the two worksheet formats

Every teaching week (W1–6, W10–15) includes a shared practical core. LAB and HYBRID weeks
use the runnable demonstrations; CONCEPTUAL W1 uses cases, diagrams, experiments and code
analysis without requiring a Docker target or flag; W10 is a guided Docker lab with no personal flag. Classification describes the activity,
not a different entitlement to practical marks.

| Component | Conventional | AIR-Sec |
|---|---:|---:|
| Main task and observations | 20 | 20 |
| Controls, tests and limitations | 20 | 20 |
| Reproducible evidence and reasoning | 20 | 20 |
| Ordinary written questions | 40 | — |
| Audit-the-AI | — | 20 |
| Explain-in-Plain-English | — | 10 |
| Prompt Problem | — | 10 |
| Total | 100 | 100 |

Students complete the common 60 plus the assigned format's 40, not both 40-point sections.
All original questions remain in the worksheets; preparation and extension questions are labelled
so the core practical task fits the class. Viva is formative/verification within the relevant
rubric, with no extra score or automatic fail gate. A shared placeholder flag is not proof of
personal attribution; commands/results and the student's explanation are required in both formats.

Normal 100-minute class: quiz/review 10 + brief 10 + practical 60 + debrief 15 + capture/exit 5.
Prepare dependencies/images before class where directed, and finish the selected written section
before the next class. From W10 the basics of the topic are taught before the lab:
quiz/review 10 + basics and brief 20 + practical 50 + debrief 15 + capture/exit 5. W11 and W15
reserve 60 minutes for their larger practical cores: quiz 10 + basics and brief 20 + practical 60 +
capture/exit 10. W11 obtains a fresh signature during class;
key-dependent captures made before a container restart cannot be reused.

## Week-by-week plan

| Week | Topic and practical core | Kind / class use |
|---|---|---|
| 1 | Intro and crypto threat modelling: in-class environment check; assets, trust boundaries, misuse cases and controls; quoted AI exhibit as the AIR-Sec audit; whole-class Snake Oil Bingo, whose claims AIR-Sec groups analyse | Conceptual; 100 minutes |
| 2 | Hashes: crack the unsalted MD5 demo data, contrast bcrypt cost and verify legitimate login | Lab; 100 minutes |
| 3 | MACs: forge `SHA256(secret || message)` by length extension, then test rejection by HMAC-SHA256 | Lab; 100 minutes |
| 4 | AES modes: CBC bit-flip from guest to admin; GCM detects tampering | Lab; 100 minutes |
| 5 | Key exchange: MITM unauthenticated DH versus a pre-shared-key HMAC-authenticated exchange; subgroup analysis | Hybrid; 100 minutes |
| 6 | AEAD: recover CBC-without-MAC plaintext via padding oracle; compare the uniform GCM rejection control | Lab; 100 minutes |
| 7 | Review W1–6 and cumulative quiz | Review; 100 minutes |
| 8 | Midterm written, W1–6 | 80 minutes of writing in a 90-minute sitting, closed book; 20 course points |
| 9 | No session: the midterm practical was cancelled (13 December 2026) | — |
| 10 | Hybrid encryption: reproduce GCM nonce-reuse leakage with the supplied `demo.py`, compare the two nonce lines and explain the fix; CryptoVault announcement and team sheet | Guided Docker lab, no personal flag; 100 minutes |
| 11 | ECDSA signature malleability: fresh signature and its twin 10, how the bank finds repeats 10, vulnerable POST 15, fixed positive/negative tests 15, reasoning 10 minutes; ZKP theory prepared/extended outside core; CryptoVault design page handed in | Hybrid; 60-minute practical within 100 |
| 12 | TLS: intercept the unverified client; every student implements and tests `build_client_context()` with trusted CA and hostname validation | Hybrid; 100 minutes; W12 code link required for both formats |
| 13 | E2E: server-visible plaintext versus client encryption, successful recipient decryption, trust/key-distribution caveats | Hybrid; 100 minutes |
| 14 | Authentication: password transmission versus a toy challenge-response; distinguish the toy from PAKE/OPAQUE guarantees; CryptoVault check: own notes lock and open (KDF + AEAD) | Hybrid; 100 minutes |
| 15 | PQC/Lamport OTS: collect 15, recover/forge 20, control 15, reasoning 10 minutes; HNDL optional | Lab; 60-minute practical within 100 |
| 16 | CryptoVault studio: integration and testing; every team demonstrates its sharing flow at peer review; existing practice practical challenges check understanding; project clarification | Project; 100 minutes |
| 17 | Cumulative quiz, then a mock exam with the rules of the final (10 questions, no marks) and every answer checked; two lab stations as optional work for home | Review; 100 minutes |
| 18 | Final written: cumulative with emphasis W10–16 | 90-minute paper + 10-minute administration; 25 course points |
| 19 | Make-up exam for the midterm written exam (Week 8) only | 100 minutes; no new marks, no project Q&A |
| 20 | Return exams, explain controls, course reflection and remaining project clarification | Feedback; 100 minutes; no extra graded worksheet |

W12 is the only standalone code-fix commit submission. Code corrections/proofs for the W10
analysis are retained in the worksheet PDF/attachments. Full references and question sets remain
available; cryptocurrency items from an older course are unscored reference material, since
there is no dedicated teaching coverage in this schedule.

## Assessment and teams

| Assessment | Course points |
|---|---:|
| Twelve worksheets, 2.5 each | 30 |
| Midterm written | 20 |
| Final written | 25 |
| CryptoVault project | 15 |
| Quiz / participation | 10 |
| Total | 100 |

The syllabus ability matrix remains Basic 20 / Technical 70 / Interdisciplinary 10. There are no
practical exams, so all exam points are in the two written exams: midterm Basic 10 / Technical 10,
final Basic 5 / Technical 20. The final has 10 Basic questions of 2 points and 10 Technical
questions of 8 points (raw 100). This keeps exam component totals and the approved ability totals
consistent.

Use teams of 3, with teams of 2 where needed to fit the class; the actual enrolment is not
assumed. CryptoVault milestones: W10 team, W11 design page, W14 KDF+AEAD on the team's own notes,
W16 studio (sharing, signatures and transport), video/report/code before W18, clarification in W16/W20. The written
exams and the W19 make-up are individual. See the project rubric for contribution
scaling. The existing optional crypto-agility +5 bonus is capped at raw 100; HNDL adds no new
mandatory work or additional course-weight category.

## Technical boundaries to explain accurately

- HMAC is not broken by the secret-prefix MAC length-extension attack. Resuming an outer hash
  from its digest does not produce a valid HMAC for the fixed-format keyed construction.
- A 64-bit tag's random forgery probability and birthday collision bound describe different events.
- CBC without a MAC is the runnable padding-oracle target; MtE/E&M are comparison concepts,
  not separate implemented constructions in W6.
- DH needs peer authentication and group validation; primality of p alone does not eliminate
  small subgroups, and an HMAC key derived only from unauthenticated DH does not authenticate peers.
- XTS uses a position-dependent tweak; equal plaintext in different sectors is not the same
  equality case as repeated writes to the same location with the same key/tweak.
- W11 demonstrates ECDSA malleability, not recovery of a private key by nonce reuse. Low-S
  selects one representative of the `(r,s)` / `(r,n-s)` pair, not a unique signature for every
  message/key; replay protection still needs application-level transaction identity/state.
- The W14 toy does not transmit the password directly, but permits offline guessing from a
  transcript and is not a full PAKE. OPAQUE cannot prevent guessing after complete compromise
  of the server's credential data and keys; key stretching raises cost, and precomputation
  resistance is a different property.
- W15 Lamport key reuse is distinct from breaking a standardized post-quantum scheme. HNDL's
  tiny-RSA companion illustrates a later classical-KEM break; it does not run Shor's algorithm.

## Reuse and delivery status

Questions/concepts from the prior KOSEN68 offering are retained/adapted where relevant. Current
course identity and policy supersede old codes, essay-only control arms and longer exam timings.
The previous planning narrative is retained privately as historical reference, not current
instructions or evidence of external research registration. Any live deployment, cohort flag
issuance or research consent must be checked separately; local source changes alone do not publish
them. Authorized-use policy: [ETHICS.md](ETHICS.md).
