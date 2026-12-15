---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 19"
---

<!-- DRAFT. Deck for the midterm make-up sitting. Eligibility, the exact date, time and room are NOT decided yet: the instructor announces them in Classroom, so none is printed here. The midterm is the Week 8 written exam only (the Week 9 practical was cancelled on 13 December 2026), so the make-up is one written paper. Delivery: individual, closed book. Show slides 2, 3, 5 and 6 while students sit down; slide 4 is a revision aid posted before the sitting. Logic of the deck: say what the sitting is, what it covers, what is different about the paper, the six ideas behind Weeks 1 to 6, and what to prepare. Each slide answers one question and ends with the next. -->

# Week 19
## Midterm make-up
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: this is a second sitting of the midterm only. It is not a second final and it adds no new marks. Logic: the title fixes the purpose so that nobody expects new content or a team practical (the old Week 19 practical was cancelled and its 15 points moved to the Week 18 written exam). -->

---

## A second sitting of the midterm

![Week 19 is a second chance at the midterm only: the Week 8 written exam, 20 course points. It is not a second final and adds no new marks.](img/w19-what.svg)

```
marks = W8 written = 20         # the midterm; the make-up adds nothing on top
```

- The **Week 8** written exam (20 course points)
- No practical part: the Week 9 practical was cancelled
- **Weeks 1 to 6 only**, no new marks

<!-- Source: SUBMISSION.md exam table and docs/lesson-plans/week19-final-practical.md. How the make-up result is used (replace, combine) is set by the instructor and announced in Classroom: do not state it. Logic: first what it is; the next slide says how the paper differs from the first time. -->

---

## A different paper, announced in Classroom

![A new parallel paper and key held by the instructor, not the paper of the original sitting. The instructor announces eligibility, date, time and room in Classroom.](img/w19-format.svg)

- A new parallel paper and key, **held by the instructor**
- Not the paper of the first sitting
- Who may sit, the date, the time and the room: **announced in Classroom**
- Individual work

<!-- Source: the W19 lesson plan. Nothing here is guessed: until the announcement exists, answer "it will be in Classroom". Logic: after "what is it", students ask "is it the same paper"; the next slide shows the six ideas the papers draw on. -->

---

## What the papers draw on: Weeks 1 to 6

![Week 1 threat model. Week 2 salted slow hash. Week 3 HMAC. Week 4 tag check before trust. Week 5 a tag on the public value. Week 6 one failure answer.](img/w19-weeks.svg)

```
h   = KDF(salt, password)           # W2
tag = HMAC(k, m)                    # W3   not SHA256(k + m)
t' == tag(k, nonce, c') ?           # W4   check first, then decrypt
open(k, nonce, c, t, ad) = p or FAIL    # W6   one failure answer
```

<!-- The same six ideas as the callbacks on the final (Week 18 deck). Week 5: put a tag on the public value (tA = HMAC(AUTH_KEY, A)); it covers the sender's public value only. Logic: this is the revision map; the next slide says what to prepare. -->

---

## Before you come

![Check the Classroom announcement for who may sit, the date, the time and the room. Bring your student ID and a blue or black pen. The exam is closed book.](img/w19-before.svg)

- Read the **Classroom** announcement: who, date, time, room
- Bring your **student ID**
- Bring a **blue or black pen**; closed book, no devices

<!-- Logic: the last thing students need is a checklist; the takeaway repeats the one line. -->

---

## Takeaway

![Weeks 1 to 6, the midterm written exam again, a new paper, no new marks.](img/w19-takeaway.svg)

- Week 19 is the **midterm make-up**, not a second final
- Weeks 1 to 6, **a new written paper**, no new marks
- Everything else is **announced in Classroom**

<!-- Cold-call: "what does Week 19 cover?" (the Week 8 written exam, Weeks 1 to 6). "Does it add marks?" (no). Logic: three facts are all a student must leave with. -->
