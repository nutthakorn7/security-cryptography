---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 17"
---

<!-- Delivery: 100 minutes. 30 review quiz + 20 the basics again (slides 2 to 11) + 20 one station + 10 teach it to another pair + 15 practice questions (slide 13) + 5 revision list (slide 14). Pairs start their lab before the quiz, so the packages are installed when they need them. Commands and practice questions are in the Week 17 guide. Logic of the deck: four questions that every system must answer, one page for Weeks 1 to 6, one page for each week from 10 to 15, then see two of them again and practise choosing an answer. -->

# Week 17
## Review for the final written exam
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: nothing new today. We go back to the basics of every week first, and only then to the labs. Next question: how do we use the time? -->

---

## Today

- **The basics first:** four questions, then one page for each topic of the term
- Then **one station** with your partner, and you **teach it** to another pair
- Then **practice questions:** choose an answer, and say why the others are wrong

![Minutes 0 to 30 review quiz. Minutes 30 to 50 the basics again. Minutes 50 to 70 do one station with your partner. Minutes 70 to 80 teach it to another pair. Minutes 80 to 95 practice questions. Minutes 95 to 100 write your revision list.](img/w17-plan.svg)

```
final = 14 questions (Weeks 10 to 16) + 6 questions (one from each of Weeks 1 to 6)
```

- The final is **written, multiple choice**. There is no hands-on exam

<!-- About 30 seconds. The 14 + 6 split is already public in the Week 17 guide. The labs of the stations are already running. Logic: the picture shows that the basics come before the labs. Next question: what is the same in every week? -->

---

## Four questions to ask about any system

![Four cards. One: who can read it? Tools: encryption, and a slow KDF for passwords; labs in Weeks 2, 6, 13 and 14. Two: did someone change it? Tools: HMAC and the AES-GCM tag; labs in Weeks 3 and 4. Three: is it the right person? Tools: signature, certificate, fingerprint; labs in Weeks 5 and 12. Four: is it new? Tools: a new nonce, a new id, a new key; labs in Weeks 10, 11 and 15.](img/w17-four-questions.svg)

```
safe = secret and unchanged and right_person and new     # one "no" is enough to break it
```

- Every lab this term used good cryptography. Each time **one check was missing**
- One tool does not answer all four questions. That is why real systems use several

<!-- About 2 minutes. This page is the base for the rest of the class. Point at one red box and ask "which lab was this?" before you say the week. Two examples: encryption answers question 1, but it does not say who sent the message; a signature answers question 3, but a copy of a signed message still has a correct signature. Logic: when students know which question a tool answers, they can see which tool is missing. Next question: what were the missing checks in Weeks 1 to 6? -->

---

## Weeks 1 to 6 on one page

![Six columns. Week 1: one attacker was forgotten; write a threat model. Week 2: a fast hash with no salt; use a salt and a slow KDF. Week 3: SHA256 of secret plus data; use HMAC. Week 4: CBC has no check; use the GCM tag and obey it. Week 5: nobody checked who sent the public value; put a tag on it. Week 6: the error answer leaked; check the tag first and always give the same answer.](img/w17-first-half.svg)

```
v   = KDF(salt, password)            # Week 2    slow on purpose
tag = HMAC(secret, data)             # Week 3    not SHA256(secret + data)
c, tag = seal(k, nonce, message)     # Weeks 4 and 6    check the tag before you use the message
```

- **Check:** choose one red box. In one sentence, what could the attacker do?

<!-- About 2.5 minutes. Ask one student for each box, start with volunteers. Accept simple words. Week 1 has no code: it is the habit of naming what you protect, who attacks and what they can do. Logic: the same pattern repeats, a good tool and one missing check. Next question: how do we send a big file to somebody whose public key we have? -->

---

## Week 10: hybrid encryption

![Three rows. How it works: Bob makes a new AES key; RSA locks that key once with Alice’s public key; AES-GCM locks every message with the key and a nonce. What broke: the same nonce was used twice; the same strip covered both messages; Eve knows message 1 and reads message 2. The check: a new nonce for every message; a different strip each time; Eve gets only noise.](img/w17-w10.svg)

```
c1 xor c2 = m1 xor m2          # same k and same nonce: the strip cancels
```

- **Check:** Eve can see every nonce. Is that a problem?
- **Also in Week 10:** why RSA locks only short data, and what XOR does

<!-- About 2 minutes. Read the blue row first, then the red one, then the green one, and do the same on the next five pages. The strip is the stream of random-looking bytes that AES makes from the key and the nonce. Logic: the key was never broken, the nonce was repeated. Next question: Bob can lock a message, but how does he show that it is from him? The answer to the check is in the teaching script. -->

---

## Week 11: signatures

![Three rows. How it works: the owner signs with the private key; the signature is a pair r and s; anyone checks it with the public key. What broke: the bank used a hash of the signature as the payment id; Eve made the twin, r and n minus s; the id was new, so the bank paid again. The check: refuse the twin with the low-S rule; make the id from the signed message, which holds its own number; the second payment is refused.](img/w17-w11.svg)

```
txid = hash(pk, m)             # not hash(signature): the twin has a different signature
```

- **Check:** Low-S refuses the twin. Which kind of repeat does it **not** stop?
- **Also in Week 11:** signature or MAC, and how Schnorr proves a secret without sending it

<!-- About 2 minutes. The signature is valid both times, so the bank is right about who. It is wrong about new. Low-S stops the twin only, the id from the message stops every repeat. Logic: who and new are two different questions. Next question: whose public key is it? The answer to the check is in the teaching script. -->

---

## Week 12: TLS and certificates

![Three rows. How it works: a key exchange gives both sides a shared key; the certificate ties a name to a public key and a CA signed it; the server proves that it has the private key. What broke: Alice did not check the certificate; the encrypted channel ended at Eve; Eve read the secret. The check: did a CA that Alice trusts sign it; is the name bob; one no means stop before any secret is sent.](img/w17-w12.svg)

```
ok = chain(cert, ca) and name(cert) == "bob"      # both, before any secret
```

- **Check:** Eve’s certificate also says “bob”. Why does Alice still stop?
- **Also in Week 12:** forward secrecy, and how to read a certificate error

<!-- About 2 minutes. The channel was encrypted in both runs. Only the other end was different. Anyone can write a name in a certificate, so the signature of a trusted CA is what counts. Logic: the lock on the door does not tell you who is in the room. Next question: the server is the right one, so can it read the message? The answer to the check is in the teaching script. -->

---

## Week 13: end-to-end encryption

![Three rows. How it works: Bob’s phone makes a key pair; only the public key leaves the phone; Alice locks the message on her own phone. What broke: the app used HTTPS only; HTTPS ends at the server; the server read and saved the message. The check: lock with Bob’s public key before sending; the server stores only locked data; compare the safety number outside the app, to be sure that the key is Bob’s.](img/w17-w13.svg)

```
server_sees = E(pk_B, m)       # with HTTPS only: server_sees = m
```

- **Check:** Which device holds the key that opens the message?
- **Also in Week 13:** Base64 is not encryption, PGP, and how Signal helps

<!-- About 2 minutes. HTTPS did its job, but its job ends at the server. The last green box is the limit of the lab: the lab never asked whether the public key was really Bob’s. Logic: whoever holds the opening key can read. Next question: the server should not read my messages, but should it get my password? The answer to the check is in the teaching script. -->

---

## Week 14: login

![Three rows. How it works: at sign-up the server stores a salt and a verifier v, made by a slow KDF; at login it sends a new nonce; the client answers with an HMAC of v and the nonce. What broke: the password was sent inside TLS; TLS ends at the server; the password was in the server’s log. The check: send the nonce and the proof, never the password; the log shows no password; still weak: a thief can guess offline, and a stolen v logs in.](img/w17-w14.svg)

```
v = KDF(salt, password)        proof = HMAC(v, nonce)
```

- **Check:** Why does the server send a **new** nonce for every login?
- **Also in Week 14:** what a real PAKE adds, and TOTP or FIDO2

<!-- About 2 minutes. The orange box is the honest part: the lab login is a small model, not a finished product. Logic: a secret that was never sent cannot be written in a log. Next question: all of this uses public keys, so what happens when a big quantum computer exists? The answer to the check is in the teaching script. -->

---

## Week 15: post-quantum

![Three rows. How it works: the private key has two secret tokens for each bit; the public key is the hash of every token; a signature shows one token for each bit. What broke: one key signed two opposite messages; both tokens of every bit were known; the attacker signed the admin message. The check: a key signs one message only; the second request is refused with 403; the attacker knows only half of the key.](img/w17-w15.svg)

```
sig[i] = sk[i][bit_i(m)]       # one token for each bit, and only one message for each key
```

- **Check:** After one signature, how many tokens of each bit are still secret?
- **Also in Week 15:** Shor and Grover, harvest now and decrypt later, and the four families

<!-- About 2 minutes. Say the big picture in one breath: Shor breaks RSA and elliptic curves, Grover only makes search faster, so AES and SHA need longer sizes. Then read the three rows. Logic: the mathematics was fine, the usage rule was missing. Next question: can you name all six missing checks without looking? The answer to the check is in the teaching script. -->

---

## Your turn: six weeks, six missing checks

![Week 10: a nonce was repeated. Week 11: the bank counted signature bytes. Week 12: the certificate was not checked. Week 13: the server could read. Week 14: the password was sent. Week 15: a one-time key signed twice.](img/w17-map.svg)

```
broken = good_tool and missing_check
```

- With your partner, 1 minute: say the **fix** for each box, without your notes
- Then: which of the **four questions** does each box belong to?

<!-- About 2 minutes. This replaces the old Jeopardy round. One minute in pairs, then ask one student for each box. Slides 5 to 10 have all the answers, so nobody needs a list. Logic: saying it without the notes shows what you really remember. Next question: can we see two of them again? -->

---

## Two stations: do one, teach one

![Minutes 50 to 70: half of the pairs do Station A, the twin signature from Week 11: pay with the original, then with the twin, at both banks. The other half do Station B, the one-time key from Week 15: sign two opposite messages, forge the admin message, then see the fixed server refuse. Minutes 70 to 80: each A pair sits with a B pair, and each pair teaches its station in 4 minutes.](img/w17-stations.svg)

- Commands: **Week 17 guide**, Station A or Station B. Your lab is already running
- Write **three lines**: what was accepted, why, and what stops it

```
teach = show(one screen) + say(three lines) + ask(one question)
```

<!-- Minute 50. Half of the pairs do A, half do B, 20 minutes. At minute 70 each A pair sits with a B pair: 4 minutes for each side and 2 minutes to move. The pair that teaches asks the listeners one question. Station B: the vulnerable server can sign again, but the fixed server signs only one message for each start, so to repeat the last command type docker compose down and then up -d. If Docker fails, use the example output in the Week 11 or Week 15 worksheet and write the same three lines. Logic: explaining to somebody is the best test of understanding. Next question: how do I use this in a multiple-choice question? -->

---

## From the lab to the answer

![Three steps. One: before you read the options, say what broke. Two: find the option that adds the missing check. Three: cross out the others and say why. Three kinds of wrong option: stronger but not the problem; true but does not stop this attack; hides something that is not a secret.](img/w17-choose.svg)

> Bob’s program uses **the time in seconds** as the nonce. It sends two messages in the same second, with the same key. What is the **best** fix?
>
> **A** a longer RSA key · **B** a new random nonce for every message · **C** use the time in minutes · **D** lock the AES key with RSA again

```
best_answer = the option that adds the missing check
```

- Now try the **six practice questions** in the Week 17 guide, in pairs

<!-- Minute 80. Do this example together, 3 minutes: hide the options, let the class say what broke, then show them. The guide has the full explanation of this example. Then the six practice questions, about 2 minutes each: pairs hold up a letter, then one pair explains why the other options are wrong. The answers are in the teaching script only. Logic: a wrong option is often a true sentence about a different problem. Next question: what do I revise first? -->

---

## Before you leave

- Write the **three weeks** you are least sure about
- For each one: read its **takeaway slide**, then answer one worksheet question again without looking
- Can you say the **four questions** and one lab for each? Then the big picture is there
- Look in Classroom for the exam **date, time and room**, and for the CryptoVault deadline

```
revise = [three weakest weeks]       # not everything again
```

<!-- Minute 95. Do not say an exam date, time or room here: the academic office announces them. Logic: a short personal list is more useful than reading everything again. -->
