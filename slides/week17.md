---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 17"
---

<!-- Delivery: 100 minutes. 30 review quiz + 45 mock exam (slide 3 stays on the screen) + 20 check the ten answers together (slide 4, and slides 5 to 12 when an answer needs its week) + 5 revision list (slide 15). The mock paper is printed and is not in this repository. Slides 13 and 14 and the practice questions in the guide are for home. Logic of the deck: say what the mock exam is and how to check an answer, then four questions that every system must answer, one page for Weeks 1 to 6 and one page for each week from 10 to 15, so that every answer has its basics on a page. -->

# Week 17
## Mock exam and review for the final
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: nothing new today. You try half of a final under exam rules, and then we go through every answer with the basics of its week. Next question: how do we use the time? -->

---

## Today

- **Review quiz** first (25 points)
- Then a **mock exam**: half of a final, on paper, with the rules of the final. It has **no marks**
- Then we **check every answer** together, with the basics of its week

![Minutes 0 to 30 review quiz. Minutes 30 to 75 mock exam: 10 questions on paper. Minutes 75 to 95 check the answers together. Minutes 95 to 100 write your revision list. At home: two lab stations and six practice questions.](img/w17-plan.svg)

```
final = 14 questions (Weeks 10 to 16) + 6 questions (one from each of Weeks 1 to 6)
```

- The final is **written, multiple choice**. There is no hands-on exam

<!-- About 30 seconds. The 14 + 6 split is already public in the Week 17 guide. Logic: the picture shows that checking the answers is part of the class, not homework. Next question: what are the rules of the mock exam? -->

---

## The mock exam: the rules of the final

![Three boxes. The paper: 10 questions, 5 of 2 points and 5 of 8 points. The rules: 45 minutes, closed book, work alone, one best answer from A to E. After it: you mark your own paper, and it gives no marks for the course.](img/w17-mock.svg)

```
mock  = 10 questions in 45 minutes = 5 x 2 points + 5 x 8 points
final = 20 questions in 90 minutes = 10 x 2 points + 10 x 8 points
```

- Read the **points** first: an 8-point question needs more thinking
- About **4 minutes** for each question. Not sure? Choose one, mark the question, come back later
- A wrong answer loses nothing, so **never leave a question empty**

<!-- Minute 30. Hand out the paper face down in the last minutes of the quiz. This slide stays on the screen for the 45 minutes. Explain an English word if a student asks, but do not help with the content. Logic: exam day should not be the first time that a student sees the form of the paper. Next question: how do we check an answer? -->

---

## After the mock: how we check an answer

![Three steps. One: before you read the options, say what broke. Two: find the option that adds the missing check. Three: cross out the others and say why. Three kinds of wrong option: stronger but not the problem; true but does not stop this attack; hides something that is not a secret.](img/w17-choose.svg)

> Bob’s program uses **the time in seconds** as the nonce. It sends two messages in the same second, with the same key. What is the **best** fix?
>
> **A** a longer RSA key · **B** a new random nonce for every message · **C** use the time in minutes · **D** lock the AES key with RSA again

```
best_answer = the option that adds the missing check
```

- We check **all ten answers** in this way. Mark your own paper

<!-- Minute 75. Do this example together in 2 minutes: hide the options, let the class say what broke, then show them. The guide has the full explanation of this example. Then the ten answers of the mock exam, about 1.5 minutes each: the class holds up a letter, one student says what broke, and you say why the other options are wrong. When an answer needs it, jump to the page of its week (slides 5 to 12). The answers and the reasons are in the teaching script only. Logic: a wrong option is often a true sentence about a different problem. Next question: what is the same in every question? -->

---

## Four questions to ask about any system

![Four cards. One: who can read it? Tools: encryption, and a slow KDF for passwords; labs in Weeks 2, 6, 13 and 14. Two: did someone change it? Tools: HMAC and the AES-GCM tag; labs in Weeks 3 and 4. Three: is it the right person? Tools: signature, certificate, fingerprint; labs in Weeks 5 and 12. Four: is it new? Tools: a new nonce, a new id, a new key; labs in Weeks 10, 11 and 15.](img/w17-four-questions.svg)

```
safe = secret and unchanged and right_person and new     # one "no" is enough to break it
```

- Every lab this term used good cryptography. Each time **one check was missing**
- One tool does not answer all four questions. That is why real systems use several

<!-- Slides 5 to 12 are the basics of the term: use them while you check the answers of the mock exam, and for revision at home. This page is the base for all of them. Point at one red box and ask "which lab was this?" before you say the week. Two examples: encryption answers question 1, but it does not say who sent the message; a signature answers question 3, but a copy of a signed message still has a correct signature. Logic: when students know which question a tool answers, they can see which tool is missing. Next question: what were the missing checks in Weeks 1 to 6? -->

---

## Weeks 1 to 6 on one page

![Six columns. Week 1: one attacker was forgotten; write a threat model. Week 2: a fast hash with no salt; use a salt and a slow KDF. Week 3: SHA256 of secret plus data; use HMAC. Week 4: CBC has no check; use the GCM tag and obey it. Week 5: nobody checked who sent the public value; put a tag on it. Week 6: the error answer leaked; check the tag first and always give the same answer.](img/w17-first-half.svg)

```
v   = KDF(salt, password)            # Week 2    slow on purpose
tag = HMAC(secret, data)             # Week 3    not SHA256(secret + data)
c, tag = seal(k, nonce, message)     # Weeks 4 and 6    check the tag before you use the message
```

- **Check:** choose one red box. In one sentence, what could the attacker do?

<!-- Use this page when an answer of the mock needs it. Ask one student for each box, start with volunteers. Accept simple words. Week 1 has no code: it is the habit of naming what you protect, who attacks and what they can do. Logic: the same pattern repeats, a good tool and one missing check. Next question: how do we send a big file to somebody whose public key we have? -->

---

## Week 10: hybrid encryption

![Three rows. How it works: Bob makes a new AES key; RSA locks that key once with Alice’s public key; AES-GCM locks every message with the key and a nonce. What broke: the same nonce was used twice; the same strip covered both messages; Eve knows message 1 and reads message 2. The check: a new nonce for every message; a different strip each time; Eve gets only noise.](img/w17-w10.svg)

```
c1 xor c2 = m1 xor m2          # same k and same nonce: the strip cancels
```

- **Check:** Eve can see every nonce. Is that a problem?
- **Also in Week 10:** why RSA locks only short data, and what XOR does

<!-- Use this page when an answer of the mock needs it. Read the blue row first, then the red one, then the green one, and do the same on the next five pages. The strip is the stream of random-looking bytes that AES makes from the key and the nonce. Logic: the key was never broken, the nonce was repeated. Next question: Bob can lock a message, but how does he show that it is from him? The answer to the check is in the teaching script. -->

---

## Week 11: signatures

![Three rows. How it works: the owner signs with the private key; the signature is a pair r and s; anyone checks it with the public key. What broke: the bank used a hash of the signature as the payment id; Eve made the twin, r and n minus s; the id was new, so the bank paid again. The check: refuse the twin with the low-S rule; make the id from the signed message, which holds its own number; the second payment is refused.](img/w17-w11.svg)

```
txid = hash(pk, m)             # not hash(signature): the twin has a different signature
```

- **Check:** Low-S refuses the twin. Which kind of repeat does it **not** stop?
- **Also in Week 11:** signature or MAC, and how Schnorr proves a secret without sending it

<!-- Use this page when an answer of the mock needs it. The signature is valid both times, so the bank is right about who. It is wrong about new. Low-S stops the twin only, the id from the message stops every repeat. Logic: who and new are two different questions. Next question: whose public key is it? The answer to the check is in the teaching script. -->

---

## Week 12: TLS and certificates

![Three rows. How it works: a key exchange gives both sides a shared key; the certificate ties a name to a public key and a CA signed it; the server proves that it has the private key. What broke: Alice did not check the certificate; the encrypted channel ended at Eve; Eve read the secret. The check: did a CA that Alice trusts sign it; is the name bob; one no means stop before any secret is sent.](img/w17-w12.svg)

```
ok = chain(cert, ca) and name(cert) == "bob"      # both, before any secret
```

- **Check:** Eve’s certificate also says “bob”. Why does Alice still stop?
- **Also in Week 12:** forward secrecy, and how to read a certificate error

<!-- Use this page when an answer of the mock needs it. The channel was encrypted in both runs. Only the other end was different. Anyone can write a name in a certificate, so the signature of a trusted CA is what counts. Logic: the lock on the door does not tell you who is in the room. Next question: the server is the right one, so can it read the message? The answer to the check is in the teaching script. -->

---

## Week 13: end-to-end encryption

![Three rows. How it works: Bob’s phone makes a key pair; only the public key leaves the phone; Alice locks the message on her own phone. What broke: the app used HTTPS only; HTTPS ends at the server; the server read and saved the message. The check: lock with Bob’s public key before sending; the server stores only locked data; compare the safety number outside the app, to be sure that the key is Bob’s.](img/w17-w13.svg)

```
server_sees = E(pk_B, m)       # with HTTPS only: server_sees = m
```

- **Check:** Which device holds the key that opens the message?
- **Also in Week 13:** Base64 is not encryption, PGP, and how Signal helps

<!-- Use this page when an answer of the mock needs it. HTTPS did its job, but its job ends at the server. The last green box is the limit of the lab: the lab never asked whether the public key was really Bob’s. Logic: whoever holds the opening key can read. Next question: the server should not read my messages, but should it get my password? The answer to the check is in the teaching script. -->

---

## Week 14: login

![Three rows. How it works: at sign-up the server stores a salt and a verifier v, made by a slow KDF; at login it sends a new nonce; the client answers with an HMAC of v and the nonce. What broke: the password was sent inside TLS; TLS ends at the server; the password was in the server’s log. The check: send the nonce and the proof, never the password; the log shows no password; still weak: a thief can guess offline, and a stolen v logs in.](img/w17-w14.svg)

```
v = KDF(salt, password)        proof = HMAC(v, nonce)
```

- **Check:** Why does the server send a **new** nonce for every login?
- **Also in Week 14:** what a real PAKE adds, and TOTP or FIDO2

<!-- Use this page when an answer of the mock needs it. The orange box is the honest part: the lab login is a small model, not a finished product. Logic: a secret that was never sent cannot be written in a log. Next question: all of this uses public keys, so what happens when a big quantum computer exists? The answer to the check is in the teaching script. -->

---

## Week 15: post-quantum

![Three rows. How it works: the private key has two secret tokens for each bit; the public key is the hash of every token; a signature shows one token for each bit. What broke: one key signed two opposite messages; both tokens of every bit were known; the attacker signed the admin message. The check: a key signs one message only; the second request is refused with 403; the attacker knows only half of the key.](img/w17-w15.svg)

```
sig[i] = sk[i][bit_i(m)]       # one token for each bit, and only one message for each key
```

- **Check:** After one signature, how many tokens of each bit are still secret?
- **Also in Week 15:** Shor and Grover, harvest now and decrypt later, and the four families

<!-- Use this page when an answer of the mock needs it. Say the big picture in one breath: Shor breaks RSA and elliptic curves, Grover only makes search faster, so AES and SHA need longer sizes. Then read the three rows. Logic: the mathematics was fine, the usage rule was missing. Next question: can you name all six missing checks without looking? The answer to the check is in the teaching script. -->

---

## At home: six weeks, six missing checks

![Week 10: a nonce was repeated. Week 11: the bank counted signature bytes. Week 12: the certificate was not checked. Week 13: the server could read. Week 14: the password was sent. Week 15: a one-time key signed twice.](img/w17-map.svg)

```
broken = good_tool and missing_check
```

- Say the **fix** for each box, without your notes
- Then: which of the **four questions** does each box belong to?

<!-- For home, or for class if the answers are finished early: one minute in pairs, then ask one student for each box. Slides 7 to 12 have all the answers, so nobody needs a list. Logic: saying it without the notes shows what you really remember. Next question: can I see two of them again? -->

---

## At home: two lab stations

![Station A, the twin signature from Week 11: pay with the original, then with the twin, at both banks. Station B, the one-time key from Week 15: sign two opposite messages, forge the admin message, then see the fixed server refuse. At home, about 20 minutes for each station. Then explain it to a friend: what was accepted, why, and what stops it.](img/w17-stations.svg)

- Commands: **Week 17 guide**, Station A and Station B, on your own computer
- Write **three lines**: what was accepted, why, and what stops it
- Then try the **six practice questions** in the guide

```
explain = show(one screen) + say(three lines)
```

<!-- For home: no Docker is needed in class. Station B: the vulnerable server can sign again, but the fixed server signs only one message for each start, so to repeat the last command type docker compose down and then up -d. If Docker fails, the example output in the Week 11 or Week 15 worksheet is enough for the three lines. Logic: explaining to somebody is the best test of understanding. Next question: what do I revise first? -->

---

## Before you leave

- Mark your mock paper. Write the **three weeks** where you lost points or were not sure
- For each one: read its **takeaway slide**, then answer one worksheet question again without looking
- Can you say the **four questions** and one lab for each? Then the big picture is there
- Look in Classroom for the exam **date, time and room**, and for the CryptoVault deadline

```
revise = [three weakest weeks]       # not everything again
```

<!-- Minute 95. Do not say an exam date, time or room here: the academic office announces them. Logic: a short personal list is more useful than reading everything again. -->
