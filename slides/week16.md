---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 16"
---

<!-- Delivery: 100 minutes. 10 quiz (Week 15) + 15 basics + 10 self-check + 40 build and test + 20 peer review + 5 fix list. Slides 2 to 10 are the 15 minutes of basics: the times in the notes add up to about 14. Slide 9 stays on the screen while teams work, slide 11 comes at minute 75, slide 12 at minute 95. No new marks: feedback goes into the existing CryptoVault rubric (15%). Logic of the deck: what each control is for, which key does what, who may read what, whose public key it is, then how one shared note travels, what Bob checks, how to test it, and only then the studio work. Each slide answers one question and ends with the next. -->

# Week 16
## CryptoVault studio: put it together, then try to break it
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Say: there is no new attack today. Every part was a lab this term. The new skill is joining the parts without leaving a gap. Next question: what is the plan for today? -->

---

## Today

- **The basics first:** what each control is for, which key does what, and who may read what
- Then follow **one shared note** from Alice to Bob, and see what Bob checks
- **Studio:** find each control in your own code, then run **six tests** that try to break it
- A **partner team** tries your app, and you leave with a short **fix list**

![Minutes 0 to 10 quiz. Minutes 10 to 25 the basics. Minutes 25 to 35 self-check with Table 1. Minutes 35 to 75 build and test, and the teacher visits each team. Minutes 75 to 95 peer review. Minutes 95 to 100 fix list.](img/w16-plan.svg)

```
done = built(control) and tested(control)
```

<!-- About 30 seconds. Stress the second half of the equation: a control that was never tested does not count as done. Logic: the picture gives the time plan so nobody spends the work block on the user interface. Next question: what was each of the five controls for? -->

---

## Five controls, five jobs

- A **vault** is an app that keeps notes locked, and lets you share one note with one other person
- A **control** is one protection. Each one stops **one** kind of attack from your labs
- No control can do the job of another one. That is why the vault needs all five

```
vault = KDF + AEAD + wrap + sign + TLS     # take one away: its attack works again
```

![Five cards. One, slow KDF, Week 2: turns a password into a key; stops fast guessing. Two, AEAD, Weeks 4 and 6: hides the note and notices changes; stops a changed ciphertext. Three, wrap, Weeks 5, 10 and 13: locks the note key for Bob only; stops a server that reads the key. Four, signature, Week 11: shows whose key signed; stops a fake sender. Five, TLS, Week 12: talks to the right server; stops Eve in the middle.](img/w16-jobs.svg)

<!-- About 2 minutes. Foundation page: only repeat what they already did. Point at a red box and ask "which lab was this?" before you say the week. Common mix-up: AEAD notices a change, but it does not tell you who made the note; that is the job of the signature. TLS protects the road, not the server's disk. Logic: five attacks, five different answers. Next question: the app uses more than one key, so which key does what? -->

---

## Two keys, two jobs

![Top row: Alice types a password. A slow KDF with a salt makes the key kA. kA locks her own things on her laptop: her private keys and her own notes. kA never leaves the laptop. Bottom row: for a shared note, the app makes a new random key kNote. kNote locks this one note. Then kNote itself is locked with Bob’s public key and travels with the note.](img/w16-two-keys.svg)

```
kA    = KDF(password, salt)      # the same every time she types the right password
kNote = random 32 bytes          # new for every shared note
```

- Save the **salt** (it is not secret). Never save the password or `kA`

<!-- About 2 minutes. This is the page that confuses students most, so go slowly. kA comes from the password and stays with Alice. kNote is random, belongs to one note, and is the thing that Bob gets. Ask: "why not just send Bob kA?" (he could open all her notes and her private keys). Every user also has two key pairs: one to lock things for them, one to sign. Logic: one key per job, so losing one note key loses one note. Next question: where may these keys be, and where never? -->

---

## Who can read what?

![Three boxes. Alice’s laptop can read the note, kNote and kA. The server holds only the locked package and the signature; it still sees the names, the time and the size. Bob’s laptop can read the note and kNote. The note and the bare key never appear outside the two laptops.](img/w16-who-sees.svg)

- **Trust boundary** = the line that a readable note or a bare key must never cross
- The server is only a postman with a storage room. It keeps locked boxes

```
server_sees = names, time, size, locked package     # never the note, never a bare key
```
- This picture, with the names of **your** app, is the first page of your report

<!-- About 1.5 minutes. Connect to Week 13: with TLS only, the server could read everything. Be honest about what is left: the server still sees who shares with whom, when, and how big the note is. Teams with no code draw exactly this picture first. Logic: the drawing tells you where each control must sit. Next question: Alice locks kNote with Bob's public key, but how does she know the key is Bob's? -->

---

## Is this really Bob's key?

- A **fingerprint** is a short hash of a public key, easy to read aloud
- Bob reads his fingerprint to Alice by phone or in person. Alice compares **all of it** with her screen

![The server sends Alice a public key and says it is Bob’s. Alice’s app shows the fingerprint 84b0 cc9f 7315 f79b. Bob reads his own fingerprint aloud: f2ea 0093 0360 b23b. They are different, so this is not Bob’s key and Alice must not share.](img/w16-fingerprint.svg)

```
fingerprint(pub) = first 32 hex digits of SHA-256(pub)
```

<!-- About 1.5 minutes. The two fingerprints are real output from a test app. This is the Week 5 attack and the Week 13 safety number. If Alice skips this step, she locks the note for Mallory and every other control still says OK. For this project a fingerprint comparison is a fair answer if the report says so; real systems use certificates or a key directory that can be checked. A user with two public keys (one to lock, one to check signatures) hashes both together. Logic: a public key is not secret, but it must be the RIGHT one. Next question: we have all the parts, so how does one note travel? -->

---

## One shared note, five controls

![Alice types a password. A slow KDF makes a key that unlocks her own private keys. AEAD locks the note with a new random note key. The note key is wrapped for Bob. Alice signs the package. TLS carries it to the server and on to Bob, who checks the signature first and then opens the note.](img/w16-flow.svg)

```
kA      = KDF(password, salt)              # W2   opens Alice's own private keys
c, t    = seal(kNote, nonce, note)         # W4, W6, W10   new nonce every time
wrapped = wrap(pubBob, kNote)              # W5, W10, W13   only Bob can open it
sig     = sign(privAlice, package)         # W11
send(package, sig) over TLS                # W12   certificate and name checked
```

- `package` = nonce + ciphertext + tag + wrapped key + from Alice, to Bob + a share number

<!-- About 2 minutes. Walk one note from left to right and point at the line for each box. The code is a sketch, not Python you can run. Alice signs the whole package, so nobody can change the name or the share number later. The share number is new and random for every share; Bob needs it to notice a repeat. Next question: what does Bob do when it arrives? -->

---

## When Bob receives it: check first, open second

![A package arrives. Check one: is the signature right? Check two: is it for me? Check three: is the share number new? Check four: open it, did anything change? If all are fine, show the note and save the share number. If any check fails, refuse and say why.](img/w16-bob-checks.svg)

```
verify(pubAlice, package, sig)          # wrong: refuse
package.to == "Bob" ?                   # no: refuse
package.share_number is new ?           # no: refuse
kNote = unwrap(privBob, wrapped)
note  = open(kNote, nonce, c, t)        # changed: refuse
save(package.share_number)
```

<!-- About 2 minutes. The order matters: who sent it, is it for me, is it new, and only then open it. This is the Week 6 rule again: do not work with data that you have not checked. pubAlice is the key whose fingerprint Bob compared before, not a key that came inside the package. In many libraries verify gives an error when the signature is wrong and gives nothing back when it is right, so students must catch the error and not write "if verify(...)". Next question: how do we know our own code really does this? -->

---

## Six tests: try to break your own vault

![Six tests. One: a wrong password must be refused. Two: a changed ciphertext must be refused. Three: a swapped public key must be noticed. Four: a changed or wrongly signed note must be refused. Five: a wrong certificate must be refused. Six: the same share sent twice must be accepted once.](img/w16-tests.svg)

```
Test 2, one letter changed:  app says "this note was changed"      PASS
Test 2, one letter changed:  InvalidTag ... Traceback, app stops   NOT a pass
```

- **Pass** = the app **refuses and says why**. A crash is not a pass
- Write down: the test, what you did, what the app showed. No time for a test? Put it on the **fix list**

<!-- About 1 minute, then come back to this slide and leave it on the screen during the work block. Each test comes from one lab: 1 W2, 2 W4 and W6, 3 W5, 4 W11, 5 W12, 6 W11. Test 4 has two halves: a note changed after signing is also caught by the AEAD, so only the half "signed by a third user" proves that the app checks the signature. Next question: where does our team start? -->

---

## Studio: start where your team is

![Three paths. A: sharing works, so run all six tests, then fix. B: only your own notes work, so run tests 1 and 2, then build wrap and sign. C: no code yet, so draw the design page, then lock one note with a password, then run tests 1 and 2.](img/w16-paths.svg)

- Open the **Week 16 guide** (`labs/week16-capstone`). First **Table 1**, 10 minutes, all together
- One laptop runs the app, one person changes the data, one person writes the results
- The teacher comes to every team once. Have **one test** ready to show

<!-- About 1 minute, then start. Path C is a normal place to be, say it without blame: those teams still leave with a design page, a locked note and two tests. Teams of two: the person who changes the data also writes. Visit plan: 6 teams 8 minutes each, 7 teams 7 minutes each, from minute 25 to 75. Go back to slide 9 now. Next question, at minute 75: what does another team see when they try our app? -->

---

## Peer review: 10 minutes each way

![Your team shares a note while the partner team watches. The partner team picks two of the six tests and runs them. They write pass or fail and one thing to fix. Then the teams swap.](img/w16-peer.svg)

- Show **one note** from start to end. Path B and C teams show tests 1 and 2
- The partner team chooses **two tests**, runs them, and fills in the **review card**
- Three teams together? **6 minutes each**, and each partner runs **one** test
- Only test another team's app **with their permission**, on test accounts

<!-- Minute 75. Call the change at minute 85 (three teams: at 81 and 87). Reviewers use the review card in the Week 16 guide. Comments do not change marks: they help the team fix things before the deadline. Remind them of the ethics policy. Next question: what do I do after class? -->

---

## Before you leave

- Save your test table and your **fix list**
- Decide **who fixes what**, and by which day
- Keep the last day for the **video (5 minutes or less)** and the report PDF
- The deadline is in the CryptoVault post in Classroom

```
ready = six tests written down + every teammate can explain one control
```

- Next week: **review for the final written exam**

<!-- Minute 95. The exact deadline is not printed here on purpose: Classroom and the portal hold it. Ask one member per team: "which control can you explain, and what breaks without it?" Logic: the project is graded on correct joining of parts, so a plain app with six honest test results is better than a pretty app with none. -->
