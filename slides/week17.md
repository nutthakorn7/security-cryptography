---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 17"
---

<!-- Delivery: 100 minutes. 30 review quiz + 10 four Jeopardy clues + 40 two stations + 15 explain one mistake + 5 revision list. Station commands are in the Week 17 guide. Start Docker before the quiz. Logic of the deck: what the final asks, the one pattern of Weeks 10 to 15, the two stations, how to turn a mistake into a good answer. -->

# Week 17
## Review for the final written exam
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: nothing new today. The final is one written paper in Week 18. Week 19 is only a make-up sitting for the midterm. Next question: how do we use the time? -->

---

## Today

![Minutes 0 to 30 review quiz. Minutes 30 to 40 four Jeopardy clues. Minutes 40 to 80 two stations of about 18 minutes. Minutes 80 to 95 explain one mistake. Minutes 95 to 100 write your revision list.](img/w17-plan.svg)

```
final = 14 questions (Weeks 10 to 16) + 6 questions (one from each of Weeks 1 to 6)
```

- The final is **written**: there is no hands-on exam
- The stations help you **see** the ideas again, so you can explain them

<!-- The 14 + 6 split is public in the Week 17 guide. Start Docker now, before the quiz, so the stations start on time. Next question: what do Weeks 10 to 15 have in common? -->

---

## Six weeks, six missing checks

![Week 10: a nonce was repeated. Week 11: the bank counted signature bytes. Week 12: the certificate was not checked. Week 13: the server could read. Week 14: the password was sent. Week 15: a one-time key signed twice.](img/w17-map.svg)

```
broken = good_primitive and missing_check
```

- For each box, say the **fix** in one short sentence

<!-- Cold-call one student per box. Fixes: W10 a new nonce for every message. W11 use an id made from the message, not from the signature bytes, and refuse high-S. W12 check the chain and the name. W13 encrypt on Alice's device for Bob's key. W14 send a proof instead of the password, and know that a toy proof still allows offline guessing. W15 one key, one signature. Next question: can we see two of them again? -->

---

## Two stations, about 18 minutes each

![Station A: the twin signature. Pay with the original, then with the twin, at the vulnerable bank and at the fixed bank. Station B: the one-time key. Sign two opposite messages, forge the admin message, then see the fixed server refuse.](img/w17-stations.svg)

- Exact commands: **Week 17 guide**, Station A and Station B
- At each station write **three lines**: what was accepted, why, and what stops it

```
station_note = (what_happened, why, control)
```

<!-- Half the class starts at A, half at B, then swap. Both labs need a fresh start: docker compose down, then up -d. Station B allows one signing pair per start, so a second try needs down and up again. If Docker fails, use the example output in the Week 11 and Week 15 worksheets. Next question: how do I turn this into an exam answer? -->

---

## From a mistake to a good answer

| Weak answer | Better answer |
|---|---|
| "It is not secure" | "The nonce was used twice with the same key" |
| "Use better encryption" | "Make a new random nonce for every message" |
| "Hackers can read it" | "Eve can read message 2 if she knows message 1" |

```
answer = name the missing check + what the attacker can do + the fix
```

<!-- Take one wrong answer from today's quiz (no names) and repair it on the board with the three parts. Then each pair repairs one of their own. Next question: what do I revise tonight? -->

---

## Before you leave

- Write the **three weeks** you are least sure about
- For each one, read its **takeaway slide** and do one worksheet question again without looking
- Check Classroom for the exam **date, time and room**, and for the CryptoVault deadline

<!-- Do not announce dates here: the academic office announces the exam. Logic: a short personal list is more useful than reading everything again. -->
