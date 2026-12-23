---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 16"
---

<!-- Delivery: 100 minutes. 10 quiz (Week 15) and brief + 10 self-check + 55 build and test + 20 peer review + 5 save. Show slides 1 to 6 in about 8 minutes, leave slide 5 on screen while teams work. No new marks: feedback goes into the existing CryptoVault rubric (15%). Logic of the deck: what we join together, how one shared note travels, how to test it, how the class runs, how partners review. Each slide answers one question and ends with the next. -->

# Week 16
## CryptoVault studio: put it together, then try to break it
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: there is no new topic today. Every part was a lab this term. The new skill is joining the parts without leaving a gap. Next question: what are the parts? -->

---

## Today

- Join the **five controls** from this term into one working vault
- Run **six tests** that try to break your own vault
- Let a **partner team** try two of them
- Leave with a short list: **what to fix before you submit**

![Minutes 0 to 10 quiz and brief. Minutes 10 to 20 self-check. Minutes 20 to 75 build and test. Minutes 75 to 95 peer review. Minutes 95 to 100 save the plan.](img/w16-plan.svg)

```
done = built(control) and tested(control)
```

<!-- Stress the second half of the equation: a control that was never tested does not count as done. Logic: the picture gives the time plan so nobody spends 55 minutes on the user interface. Next question: how does one note travel through the five controls? -->

---

## One shared note, five controls

![Alice types a password. A slow KDF makes a key that unlocks her own private keys. AEAD locks the note with a new random note key. The note key is wrapped for Bob. Alice signs the package. TLS carries it to the server and on to Bob, who checks the signature first and then opens the note.](img/w16-flow.svg)

```
kA      = KDF(password, salt)                 # W2   a slow function
c, t    = seal(kNote, nonce, note)            # W4, W6, W10   new nonce every time
wrapped = wrap(pubBob, kNote)                 # W5, W10   only Bob can open
sig     = sign(privAlice, package)            # W11
send(package, sig) over TLS(checked cert)     # W12
```

- `kA` locks Alice's own keys and notes on disk. `kNote` locks one shared note
- `package` = nonce + ciphertext + tag + wrapped key + Bob's name + a share number

<!-- Walk one note from left to right. The two keys confuse students: kA comes from Alice's password and never leaves her side; kNote is random, one per note, and it is the thing that is wrapped for Bob. Bob's name and the share number are inside the signed package so that a package cannot be sent to someone else or replayed. Next question: what does Bob do when it arrives? -->

---

## When Bob receives it: check first, open second

```
if not verify(pubAlice, package, sig):   refuse
if share_number in already_seen:         refuse
kNote = unwrap(privBob, wrapped)
note  = open(kNote, nonce, c, t)         # fails if anything changed
save(share_number)
```

- **Check before you use.** This is the Week 6 rule again
- Where does `pubAlice` come from? If it comes from the network without a check, Mallory can swap it (Week 5)
- A simple answer for this project: the two users **compare a key fingerprint** outside the app

<!-- The order matters: signature, then repeat check, then decryption. The hard question is the public key. A real system uses certificates or a verified directory; for a student project, comparing a fingerprint by voice or in person is a fair answer if the report says so. Next question: how do we know our code really does this? -->

---

## Six tests: try to break your own vault

![Six tests. One: a wrong password must be refused. Two: a changed ciphertext must be refused. Three: a swapped public key must be noticed. Four: a changed or wrongly signed note must be refused. Five: a wrong certificate must be refused. Six: the same share sent twice must be accepted once.](img/w16-tests.svg)

```
pass(test) = the app refuses AND says so   # a crash is not a pass
```

- Write down: the test, what you did, what the app showed
- A test you cannot run yet goes on your **fix list**

<!-- Leave this slide on screen during the work block. Each test comes from one lab: 1 W2, 2 W4/W6, 3 W5, 4 W11, 5 W12, 6 W11. Visit each team once and ask them to run ONE test live. If a team has no sharing flow yet, tests 1 and 2 are the goal for today. Next question: how do we review each other? -->

---

## Peer review: 10 minutes each way

![Your team shares a note while the partner team watches. The partner team picks two of the six tests and runs them. They write pass or fail and one thing to fix. Then the teams swap.](img/w16-peer.svg)

- Show **one note shared from start to end**
- The partner team chooses **two tests** and runs them
- They write **pass or fail**, and **one thing to fix**
- Only test the partner team's app **with their permission**, on test accounts

<!-- Reviewers use the review card in the Week 16 guide. Comments do not change marks: they help the team fix things before the deadline. Remind them of the ethics policy. Next question: what do I do after class? -->

---

## Before you leave

- Save your test table and your fix list
- Decide **who fixes what**, and by which day
- Keep the last day for the **video (5 minutes or less)** and the report PDF
- The deadline is in the CryptoVault post in Classroom

```
ready = six tests written down + every teammate can explain one control
```

- Next week: **review for the final written exam**

<!-- The exact deadline is not printed here on purpose: Classroom and the portal hold it. Cold-call one member per team: "which control can you explain, and what breaks without it?" Logic: the project is graded on correct joining of parts, so a plain app with six honest test results is better than a pretty app with none. -->
