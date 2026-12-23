---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 20"
---

<!-- Delivery: 100 minutes. 15 return work + 30 common mistakes + 30 project feedback + 20 reflection + 5 close. No new marks. Fill slide 3 with real mistakes from the marked papers before class, without names. Logic of the deck: how the class runs, what most people missed, the one idea to keep, a short reflection. -->

# Week 20
## Feedback and goodbye
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: today is about understanding your results and what to keep. Nothing new is graded. -->

---

## Today

![Minutes 0 to 15 work is returned. Minutes 15 to 45 common mistakes. Minutes 45 to 75 project feedback. Minutes 75 to 95 your reflection. Minutes 95 to 100 close.](img/w20-plan.svg)

- Check your returned work. Is a mark **added up** wrongly? Tell the instructor today
- Results are private: do not read out other people's marks

<!-- Explain the marking scheme first, then give time to read. Next question: what did most of us miss? -->

---

## What many of us missed

| Common mistake | Say it like this instead |
|---|---|
| "A nonce must be secret" | "A nonce may be public, but it must not repeat with the same key" |
| "Encrypted means nobody changed it" | "Encryption hides. A **tag** or a **signature** shows changes" |
| "HTTPS means the server cannot read it" | "HTTPS protects the road. The server still reads. **End-to-end** hides it from the server" |
| "A valid signature means it is new" | "A signature shows who signed. A **number** stops repeats" |

<!-- These four are the mistakes the labs were built around. Replace or add rows with the real ones from the marked papers before class. Ask students to explain each pair in their own words. Next question: is there one idea behind all of them? -->

---

## The one idea to keep

![A good primitive plus a missing check equals a broken system. A good primitive plus every check equals a system you can defend.](img/w20-pattern.svg)

```
secure_system = good_primitives + every_check + tests
```

<!-- Every lab broke a good primitive by leaving out one check. Cold-call: "name one week and its missing check". Next question: what will you do with it? -->

---

## Your reflection (10 minutes, not graded)

1. One thing I can explain now that I could not explain in November
2. One lab that surprised me, and why
3. One place outside class where I now look for a missing check
4. One question I still have

<!-- Collect on paper or in Classroom, names optional. Read a few aloud only with permission. -->

---

## Where to go next

- Keep your CryptoVault: fix one item from your last fix list
- Practise on **legal** targets only: your own computer, course labs, or sites made for practice
- Use well-known libraries. **Do not write your own cipher** for real data

<!-- Close with thanks and any approved follow-up. Remind them that the ethics policy still applies after the course. -->
