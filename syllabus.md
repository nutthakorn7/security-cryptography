# Cryptography and Network Security — Course Syllabus

**Course code:** 02005104 · **Level:** Year 4 · **Credits:** 1
**Semester:** 2, Academic Year 2026 (2569) · **Programme:** Computer · **Type:** Compulsory
**Instructor:** Nutthakorn Chalaemwongwan
**Class format:** Lecture, with hands-on laboratory or practical analysis as the main in-class activity.
**Contact time:** 100 minutes per week, 20 weeks (2,000 scheduled minutes).
**Prerequisites:** Programming and basic discrete mathematics/number theory.

## Course description

Students select, misuse-test and correctly compose cryptographic mechanisms in controlled local
environments: hashes and password KDFs, MACs, AES modes, authenticated key exchange, AEAD,
hybrid encryption, signatures, secure transport, end-to-end messaging, authentication and
post-quantum migration. Practical evidence and explanations matter together. Conceptual Week 1
uses diagrams, calculations and counterexamples rather than a forced Docker/flag target; Week 10 is a
guided Docker lab with no personal flag.

## Learning outcomes

1. Select and justify a primitive for confidentiality, integrity, authenticity and freshness.
2. Analyse cryptographic misuse and demonstrate a bounded attack with reproducible evidence.
3. Use vetted libraries and verify that a correct construction rejects the original attack.
4. Explain protocol trust, key authentication, compromise limits and post-quantum migration.
5. Evaluate technical claims and communicate reasoning, including checking AI-generated claims.
6. Work ethically on authorized targets and disclose sources, tools and individual contributions.

## Teaching and workload

An ordinary teaching week uses **10 minutes retrieval quiz/review + 10 minutes briefing +
60 minutes practical work + 15 minutes feedback/reasoning + 5 minutes submission**. From Week 10
the basics of the topic are taught before the lab: **20 minutes basics and briefing + 50 minutes
practical work**, and the rest stays the same. Weeks 11 and 15 reserve 60 minutes for their stateful
practical and 10 minutes for evidence/feedback, after the same 10-minute quiz and 20-minute briefing. Installation, image pulls and long
readings happen before class; complete written answers and extension tasks after class. All
original questions remain available; only the named core sequence is planned inside the slot.
Week 1 has **no quiz** (it is an ungraded orientation); the first quiz, on Week 1's material, opens Week 2.
Week 12 includes a student-written `build_client_context()` and tests in both worksheet forms.

## Assessment

| Component | Weight | Mode and timing |
|---|---:|---|
| 12 worksheets: Weeks 1–6 and 10–15 | 30% | Individual; each worksheet contributes 2.5 course points |
| Midterm written, Week 8 | 20% | Individual, closed book; 80 minutes writing in a 90-minute sitting (Monday 28 December 2026, 14:00–15:30) |
| Final written, Week 18 | 25% | Individual; 90 minutes writing + 10 minutes administration |
| Make-up exam, Week 19 | 0% (no new marks) | Midterm written exam (Week 8) only; eligibility and format announced by the instructor |
| CryptoVault project | 15% | Teams of 3 normally, 2 where needed; see project brief |
| Quizzes and participation | 10% | Retrieval quizzes and class participation |
| **Total** | **100%** | |

### Two worksheet forms: shared 60 + assigned-form 40

Every student does the same core practical work. Each worksheet is scored out of 100:

| Scored part | Conventional | AIR-Sec |
|---|---:|---:|
| Core work / observation | 20 | 20 |
| Control verification / limitations | 20 | 20 |
| Reproducible evidence and reasoning | 20 | 20 |
| Conventional technical written questions | 40 | — |
| Audit-the-AI | — | 20 |
| Explain-in-Plain-English | — | 10 |
| Prompt Problem | — | 10 |
| **Total** | **100** | **100** |

For Week 1, the common 60 is practical analysis, diagrams, calculations or proofs, with
control/counterexample reasoning. For Week 10 it is the guided Docker lab. Neither week needs a flag. In Week 12 the code and its tests
are part of common 60. Students complete their assigned form, set by the last digit of the student ID. The mapping alternates every
week from Week 3: in even-numbered weeks an odd digit does Conventional and an even digit does AIR-Sec; in odd-numbered
weeks from Week 3 an odd digit does AIR-Sec and an even digit does Conventional (Weeks 1 and 2: odd = Conventional). The other form is not an additional 40 points. Score to course points as `worksheet score / 100 × 2.5`.

Feedback, reproduction checks and short oral explanations sample understanding within the
existing work. They add no separate viva points and create no automatic AIR-only grade gate.
Name/ID and ordinary academic integrity requirements apply equally. A personal flag is required
only if the instructor has actually configured and issued that instance; a shared default flag
alone proves neither identity nor understanding.

### Ability categories

| Ability category | Lab | Midterm | Final | Project | Quiz/participation | Total |
|---|---:|---:|---:|---:|---:|---:|
| Basic | 0 | 10 | 5 | 0 | 5 | 20 |
| Technical | 25 | 10 | 20 | 10 | 5 | 70 |
| Interdisciplinary | 5 | 0 | 0 | 5 | 0 | 10 |
| **Total** | **30** | **20** | **25** | **15** | **10** | **100** |

Component weights and ability categories are two views of the same marks; neither is
added twice. Item-level exam allocations are held with the instructor blueprint.

Each worksheet is due by 23:59 Thai time (ICT) on the Sunday before the next week's class (KOSEN
rule), and the project by 23:59 ICT on the Sunday before Week 18. Late work
loses 10% of the item's score for each day late (a part day counts as a day), down to 0, unless an
extension is approved. In-class quizzes have no late window; the existing lowest
1–2 quiz drop policy applies. Documented emergencies are handled individually.

## Weekly outline

| Week | Topic / class purpose |
|---:|---|
| 1 | Security mindset, threat modelling and primitive selection |
| 2 | Hash functions and password storage |
| 3 | MACs and length extension |
| 4 | AES modes and CBC malleability |
| 5 | Authenticated key exchange and DH MITM |
| 6 | AEAD and the CBC padding oracle |
| 7 | Review and bounded mock practical |
| 8 | Midterm written |
| 9 | No session: the Week 9 practical was cancelled; the midterm is the Week 8 written exam only |
| 10 | Asymmetric and hybrid encryption |
| 11 | Signatures/ZKP; ECDSA signature malleability |
| 12 | TLS/Noise; implement and test the client context |
| 13 | End-to-end encryption and key trust |
| 14 | Authentication; toy challenge-response and real PAKE limits |
| 15 | PQC; Lamport one-time key reuse; optional HNDL extension |
| 16 | CryptoVault studio, feedback and project clarification |
| 17 | Review quiz, mock exam with the rules of the final, checked answers |
| 18 | Final written |
| 19 | Make-up exam for the midterm; no project Q&A |
| 20 | Feedback, returned work, project clarification and closure |

Teams submit a **video no longer than five minutes before Week 18** (Sunday 7 March 2027, 23:59 ICT), alongside the final build
and report. Project clarification is scheduled in Weeks 16/20 and stays within the existing
project rubric. Cryptocurrency/UTXO/BFT legacy bank items are not scored in this syllabus.

See [AGENDA.md](AGENDA.md), [course specification](docs/course-specification.md),
[project brief](project/README.md) and [submission rules](SUBMISSION.md).

## References

- Boneh & Shoup, *A Graduate Course in Applied Cryptography*.
- OWASP Cryptographic Storage and Transport Layer Protection Cheat Sheets.
- NIST SP 800-38D; SP 800-56A; FIPS 203, 204 and 205.
- [RFC 9807: OPAQUE](https://www.rfc-editor.org/rfc/rfc9807.html), particularly § 10.11.
