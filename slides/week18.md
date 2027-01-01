---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 18"
---

<!-- DRAFT. Exam-day deck for the final written exam. Date, time and room are NOT known yet (the academic office announces them): none is printed here. Delivery: 100 minutes. 5 minutes identity, seating and rules, 90 minutes independent writing, 5 minutes collect scripts. Show slides 2, 3 and 8 while students sit down; the rest is a revision aid before the exam (posted a week earlier, not shown during the sitting). Logic of the deck: say what the exam is, what is on it, the one pattern behind every week, one line per week to recall it, how to choose an answer, the rules, and what comes after. Each slide answers one question and ends with the next. -->

# Week 18
## Final written exam
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: this is the whole final, 25 course points; Week 19 is not a second final. Bridge from Week 17 (review). Logic: the title slide fixes what the exam is so that nobody expects a practical. -->

---

## One sitting, 100 minutes

![Timeline of the final written exam: minutes 0 to 5 identity check, seating and rules; minutes 5 to 95 ninety minutes of independent writing; minutes 95 to 100 collect the scripts. The raw score out of 100 is scaled to 25 course points.](img/w18-run.svg)

```
points = raw / 100 * 25        # the whole final: 25 course points
```

- 5 minutes: identity, seat, rules
- **90 minutes:** independent writing
- 5 minutes: collect the scripts

<!-- Source: SUBMISSION.md exam table (90-minute paper + 10-minute administration, 25 course points, paper or instructor-assigned quiz) and the W18 lesson plan run sheet. Logic: the first question a student has is how long and how much it counts; the next slide says what is on the paper. -->

---

## What is on the paper

![The paper has 20 questions: 14 from Weeks 10 to 16, the emphasis of the final, and 6 callbacks, one each from Weeks 1 to 6.](img/w18-blueprint.svg)

```
questions = 14 + 6       # Weeks 10 to 16, plus one callback from each of Weeks 1 to 6
```

- **20 multiple-choice questions**: one best answer from A to E, 10 of 2 points and 10 of 8 points
- **14** questions from Weeks 10 to 16 (the emphasis)
- **6** callbacks, one each from Weeks 1 to 6
- Individual work; cumulative paper

<!-- Source: labs/week17-review/README.md (14 of 20 from Wk10-16 and six from Wk1-6, one callback per week; Wk16 integration appears in applied questions). Per-topic counts are instructor-held and not printed. Logic: after how long, students ask what to revise; the next slide gives the one pattern that links the 14 questions. -->

---

## One pattern, nine weeks

![Each week broke a sound primitive by leaving out one check. Week 4: CBC has no tag. Week 5: Diffie-Hellman does not say who answers. Week 6: a check that answers differently leaks. Week 10: a repeated nonce. Week 11: a signature has a twin. Week 12: the certificate was not checked. Week 13: the server can read. Week 14: the password lands in the log. Week 15: a one-time key used twice.](img/w18-spine.svg)

```
failure = primitive_ok and check_missing
```

- The cipher or signature was fine; **one check was missing**
- Find the missing check and most questions answer themselves

<!-- The spine of the course: "textbook-secure primitive, real-system failure". Cold-call a week and ask for the missing check. Logic: the same shape fits W4 to W15, so a student who knows the shape can reason about a case never seen. The next slides give one line per week so the shape can be filled in. -->

---

## Callbacks: Weeks 1 to 6

![One idea from each early week. Week 1 threat model: assets, attacker, boundary. Week 2: salted slow hash. Week 3: a MAC is HMAC of key and message, not a hash of key plus message. Week 4: check the tag before trusting. Week 5: put a tag on the public value. Week 6: one failure answer.](img/w18-callbacks.svg)

```
h   = KDF(salt, password)           # W2
tag = HMAC(k, m)                    # W3   not SHA256(k + m)
t' == tag(k, nonce, c') ?           # W4   check first, then decrypt
open(k, nonce, c, t, ad) = p or FAIL    # W6   one failure answer
```

<!-- Equations are the ones used on the W2 to W6 slides. W5: tA = HMAC(AUTH_KEY, A) and check t' == HMAC(AUTH_KEY, A') (the lab tag covers the sender's public value only). Logic: each callback asks for the idea, so one memorable line per week is enough; the next slide does the same for Weeks 10 to 15. -->

---

## The big six: Weeks 10 to 15

![Week 10: lock the key with RSA, lock the messages with AES-GCM, never repeat a nonce. Week 11: a valid signature has a twin, so the id comes from the message. Week 12: check the certificate chain and the name. Week 13: end-to-end means the server sees only ciphertext. Week 14: send a proof, not the password. Week 15: a one-time key signs once.](img/w18-big-six.svg)

```
c1 xor c2 = m1 xor m2               # W10  same key + same nonce
txid = hash(pk, m)                  # W11  not sha256(r + s): the twin
ok = chain(cert, ca) and name(cert) == "bob"    # W12
server_sees = E(pk_B, m)            # W13  end-to-end
request = (nonce, proof)            # W14  not the password
one key, one signature              # W15  Lamport
```

<!-- Equations are the ones from the W10 to W15 slides. W16 is the integration week: the same ideas combined in one design, assessed through the applied questions. Logic: the six lines are the ideas the 14 questions come from; the next slide says how to choose an answer. -->

---

## How to choose the best answer

![Four steps: read the points, say what broke before you read the options, find the option that adds the missing check, cross out the other options and say why.](img/w18-answer.svg)

```
best_answer = the option that adds the missing check
```

1. **Points:** 2 or 8? An 8-point question needs more thinking
2. **What broke:** say it before you read the options
3. **Missing check:** which option adds it?
4. **Cross out:** why is each other option wrong?

<!-- Every question has five options and one best answer. A wrong answer loses nothing, so no question stays empty. Three kinds of wrong option, as in Week 17: stronger but not the problem; true but does not stop this attack; hides something that is not a secret. Example to say aloud: AES-CBC is used and nothing checks that the token was not changed, so the best option is the one that checks a tag before the token is used; a longer key or a new IV is a wrong option of the first or second kind. Logic: the pattern slide says what to look for; this slide says how to use it on a multiple-choice question. -->

---

## Before you sit down

![Individual work, 90 minutes of writing plus 10 minutes of administration, paper or an instructor-assigned quiz, closed book. Week 19 is only the midterm make-up.](img/w18-rules.svg)

- **Individual** work
- 90 + 10 minutes; paper or an instructor-assigned quiz
- **Closed book**: no notes, no books
- Week 19 is only the **midterm make-up**, not a second final

<!-- Date, time and room are not known when this draft is written: fill them in when the academic office announces them, do not guess. The paper is closed book, like the mock exam of Week 17. Logic: the last practical questions (what may I bring, is there a second chance) before the takeaway. -->

---

## Takeaway

![Know the pattern, find the missing check before you read the options, choose the option that adds it.](img/w18-takeaway.svg)

- A sound primitive fails when **one check is missing**
- Name the missing check before you read the options
- Choose the option that adds it, and never leave a question empty

<!-- Land the spine. Cold-call: "name the missing check in Week 12" (the certificate was not checked). Then: "what does Week 19 cover?" (only the midterm written exam from Week 8). Logic: every question has a missing check behind it, so the takeaway is to find it first and then read the options. -->
