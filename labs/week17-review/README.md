# Week 17 — Mock exam and review for the final written exam

**Kind:** mock exam and review, 100 minutes. Nothing new, no worksheet and no flag to submit. Slides: `slides/week17.md`.

**The final is one written exam in Week 18** (25 course points): 20 multiple-choice questions, 14 from Weeks 10–16 and 6 from
Weeks 1–6, one per week. There is no hands-on exam. Week 19 is only a make-up sitting for the midterm.

## What to do

1. **Before class:** read the part "The basics again" on this page, and the takeaway slide of each week from 10 to 15. Bring a pen,
   and your phone or laptop for the quiz. You do not need Docker in class.
2. **In class:** follow the table below.
3. **After class:** revise your three weakest weeks with the parts "At home" on this page. Finish CryptoVault: the deadline is in
   Classroom.

![Minutes 0 to 30 review quiz. Minutes 30 to 75 mock exam: 10 questions on paper. Minutes 75 to 95 check the answers together. Minutes 95 to 100 write your revision list. At home: two lab stations and six practice questions.](img/w17-plan.svg)

| Minutes | Do this |
|---|---|
| 0–30 | Review quiz (25 points) |
| 30–75 | Mock exam: 10 questions on paper, with the rules of the final, no marks |
| 75–95 | Check the ten answers together, and mark your own paper |
| 95–100 | Write your revision list |

## The mock exam

The mock exam is **half of a final**: the same kind of questions and the same rules. It gives no marks for the course. It shows you
what to revise.

![Three boxes. The paper: 10 questions, 5 of 2 points and 5 of 8 points. The rules: 45 minutes, closed book, work alone, one best answer from A to E. After it: you mark your own paper, and it gives no marks for the course.](img/w17-mock.svg)

| | Mock exam (Week 17) | Final (Week 18) |
|---|---|---|
| Questions | 10 | 20 |
| Writing time | 45 minutes | 90 minutes |
| Points | 5 questions × 2 and 5 questions × 8 = 50 | 10 × 2 and 10 × 8 = 100, which is 25 course points |
| Rules | closed book, work alone, one best answer from A to E, a wrong answer loses nothing | the same |

1. Read the **points** first. An 8-point question needs more thinking than a 2-point question.
2. Use about **4 minutes** for each question. If you are not sure, choose one answer, mark the question and come back later.
3. Never leave a question empty.

The topics of the mock exam are the topics of the final. The questions are different.

## How to choose the best answer

![Three steps. One: before you read the options, say what broke. Two: find the option that adds the missing check. Three: cross out the others and say why. Three kinds of wrong option: stronger but not the problem; true but does not stop this attack; hides something that is not a secret.](img/w17-choose.svg)

**Example.** Bob's program uses the time in seconds as the nonce. It sends two messages in the same second, with the same key. What is
the **best** fix?

| Option | Is it the best fix? |
|---|---|
| A) A longer RSA key | No. Stronger, but not the problem: the strip that covers the messages is still the same |
| **B) A new random nonce for every message** | **Yes.** It adds the missing check: a nonce is used only once |
| C) Use the time in minutes, not in seconds | No. Now even more messages get the same nonce |
| D) Lock the AES key with RSA again | No. It is still the same AES key with the same nonce |

## The basics again

Every lab this term used good cryptography. Each time **one check was missing**. Ask these four questions about any system:

![Four cards. One: who can read it? Tools: encryption, and a slow KDF for passwords; labs in Weeks 2, 6, 13 and 14. Two: did someone change it? Tools: HMAC and the AES-GCM tag; labs in Weeks 3 and 4. Three: is it the right person? Tools: signature, certificate, fingerprint; labs in Weeks 5 and 12. Four: is it new? Tools: a new nonce, a new id, a new key; labs in Weeks 10, 11 and 15.](img/w17-four-questions.svg)

![Six columns. Week 1: one attacker was forgotten; write a threat model. Week 2: a fast hash with no salt; use a salt and a slow KDF. Week 3: SHA256 of secret plus data; use HMAC. Week 4: CBC has no check; use the GCM tag and obey it. Week 5: nobody checked who sent the public value; put a tag on it. Week 6: the error answer leaked; check the tag first and always give the same answer.](img/w17-first-half.svg)

| Week | Topic | Remember this |
|---|---|---|
| 10 | Hybrid encryption | RSA is slow and takes only short data, so it locks one AES key, and AES locks the messages. Never use the same nonce twice with the same key |
| 11 | Signatures and ZKP | A signature shows **who** signed. It does not show that the message is **new**. An ECDSA signature has a twin that is also valid, so do not use the signature bytes as an id |
| 12 | TLS and Noise | Encrypted does not mean encrypted **to the right person**. Check the certificate **and** the name |
| 13 | End-to-end encryption | TLS protects the road, but the server can still read. End-to-end encryption hides the text from the server. You still have to check whose key you use |
| 14 | Authentication | Sending the password, even inside TLS, gives it to the server. A simple challenge-response does not send it, but an attacker who records it can still **guess offline**. A real PAKE stops that |
| 15 | Post-quantum | A big quantum computer breaks RSA and elliptic curves. AES and SHA only need longer sizes. A Lamport key signs **one** message only |
| 16 | CryptoVault studio | Join the five controls, then test that each one really refuses |

## At home — two lab stations (optional, no marks)

You did these two labs in Weeks 11 and 15. Do them again on your own computer, about 20 minutes for each station.

1. Open **Docker Desktop** and wait until it says **Engine running**.
2. Open a Terminal in the folder of the station (help: Prep step 4 of the Week 11 or Week 15 worksheet):
   - **Station A:** `labs/week11-signatures-zkp`
   - **Station B:** `labs/week15-pqc`
3. Start the lab. It needs the internet every time it starts.

```bash
docker compose down
docker compose up -d
```

**You should see:** two lines that end in `Started`.

### Station A — The twin signature (Week 11)

In the Terminal of `labs/week11-signatures-zkp`, copy **one line at a time**.

```bash
docker compose exec vulnerable python bank.py vuln sign
docker compose exec vulnerable python bank.py vuln pay original
docker compose exec vulnerable python bank.py vuln pay twin
docker compose exec vulnerable python bank.py fixed sign
docker compose exec vulnerable python bank.py fixed pay original
docker compose exec vulnerable python bank.py fixed pay twin
```

**You should see:** the vulnerable bank answers `HTTP 200` to both payments (`total_withdrawn` 100, then 200). The fixed bank
answers `HTTP 200` to the original and `HTTP 403` to the twin.

The `403` line says **low-S**. A signature has two numbers, `r` and `s`. The twin has a different `s`: one of the two is small (low-S),
the other is large. The fixed bank accepts only the small one.

**Write three lines:** what the vulnerable bank accepted, why it thought the twin was new, and what stops it.

### Station B — The one-time key (Week 15)

Two words on the screen: a **preimage** is one secret token of the private key. The **admin message** is the one message that the
server never signs for you.

In the Terminal of `labs/week15-pqc`, copy **one line at a time**.

```bash
docker compose exec vulnerable python lamport.py sign 00000000
docker compose exec vulnerable python lamport.py sign ffffffff
docker compose exec vulnerable python lamport.py forge
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
```

**You should see:** `forge` ends with `HTTP 200` and a flag. The last command prints many lines. Look for
`fixed app REFUSED the 2nd /sign (status=403)`.

**Write three lines:** what the vulnerable server accepted, why, and what stops it.

**If something goes wrong**

- **If a command says it cannot reach the server or the bank:** the lab is still starting. Wait 30 seconds and type the same command
  again. If it does not work after 2 minutes, check Docker Desktop.
- **If you see `service "vulnerable" is not running`, or no `Started` lines:** the lab did not start. Check Docker Desktop and the
  internet. If the error says `port is already allocated`, close the other program or container that uses this port. Then repeat the
  station.
- **To repeat a station:** type `docker compose down`, then `docker compose up -d`. Wait 30 seconds and start again from the **first**
  command of the station. Both labs remember what you did.
- **If Station A prints `HTTP 409`:** you already sent this payment. Repeat the station.
- **If Station B prints `FAIL: first /sign unexpectedly refused`:** the fixed server has already signed once. Repeat the station as above.
- **If Docker does not work:** use the example output in the Week 11 or Week 15 worksheet and write the same three lines.

## Explain your station

Tell a friend, or say it aloud to yourself:

1. **Show** one screen: scroll up to the line where the attack worked.
2. **Say** your three lines.

When you are finished, type `docker compose down`.

## At home — practice questions (optional, no marks)

First cover the options and say what is wrong. Then choose **one** answer, and say why the other three do not help. Ask the
teacher if you are not sure about an answer.

**1. (Week 11)** A concert ticket says "seat 12, Friday" and is signed by the concert company. Alice sends a photo of her ticket to a
friend. Both of them come to the gate, and the signature is correct both times. What does the gate need?

- A) A longer signature key
- B) A list of the tickets that were already used
- C) Encryption of the ticket
- D) A second signature from the same company

**2. (Week 12)** A student repairs a program that did not check certificates. The program connects to Eve's server and now refuses.
"It works," says the student. What is the next test?

- A) Eve's server again, with a longer key
- B) The same connection without TLS
- C) The real server: the program must accept it
- D) That the program is faster than before

**3. (Week 13)** Bob's phone falls into the sea. He buys a new phone and logs in to the same chat app. The app uses end-to-end
encryption and has no backup. The server still has his old messages, but the new phone cannot open them. Why?

- A) The certificate of the server is too old
- B) The new phone does not know the nonces
- C) The server must decrypt the messages first
- D) The key that opens them was only on the old phone

**4. (Week 14)** A server uses the challenge-response login from the lab. A thief copies the server's user table: names, salts and
verifiers `v`. What can the thief do **at once**?

- A) Answer the server's challenge and log in as Alice
- B) Read all the passwords in the table
- C) Nothing, because the password was never sent
- D) Use an old proof again

**5. (Weeks 2 and 15)** Before the football final, Nok posts only a SHA-256 hash. After the game, Nok shows the text: "Blue wins 3-1",
followed by 30 random letters. Everybody computes the hash of this text, and it is the same. What does this show?

- A) The hash was encrypted until the end of the game
- B) Nok signed the text with a private key
- C) Nok did not change the text after posting the hash
- D) Nobody could copy the hash

**6. (Week 1)** A game makes a secret key of 256 bits. Its random number generator starts from the minute of the day, 0 to 1439. The
developer says: "256 bits, so nobody can guess it." What is wrong?

- A) 256 bits is too short
- B) There are only 1,440 different keys to try
- C) The generator is too slow
- D) The key is not encrypted

## More practice at home (optional, no marks)

Use this part for the weeks you are **least sure about**. Two or three rows are enough.

**Every row is a lab you already did.** Open that week's worksheet, follow its Prep steps, then do **only** the steps in the table. Some
of them are only reading. After each row, type the shut-down command from the end of that worksheet. The lab containers on your own
computer are the only target ([ethics rules](../../ETHICS.md)).

### Weeks 10 to 15

| # | Lab folder | Do these steps again | You should see | Then say it in your own words |
|---|---|---|---|---|
| 1 | `week10-hybrid-encryption` | 5 and 7 | `Eve read message 2 WITHOUT the key`, then `Eve got nothing readable` | What was the same in the first run and different in the second? |
| 2 | `week11-signatures-zkp` | 2, 5, 7 and 10 | the vulnerable bank pays the twin, the fixed bank answers `403` | What should the payment id be made from? |
| 3 | `week12-secure-transport` | 2 and 5 | `MITM INTERCEPTED: ...`, then `CERT VERIFICATION FAILED - ABORTING` | Eve's program did not change. What did? |
| 4 | `week13-e2e-encryption` | 2 and 5 | `SERVER SAW:` with a readable text, then with letters that nobody can read | Where is the message locked, and where is it opened? |
| 5 | `week14-authentication` | 2 and 5 | `SERVER SAW PASSWORD: ...`, then `SERVER SAW: nonce=... proof=...` | What does the server learn in the first login, and what in the second? |
| 6 | `week15-pqc` | 2, 4, 6 and 7 | the forged signature is accepted, then the fixed server refuses the second signature | Both servers use the same mathematics. What does the fixed server do differently? |

### Weeks 2 to 6

| # | Lab folder | Do these steps again | You should see | Then say it in your own words |
|---|---|---|---|---|
| 7 | `week02-hash` | 2 and 8 | 8 of 8 passwords found, then 0 of 8 | What two things did the second website change? |
| 8 | `week03-macs` | 5 and 8 | `bad signature`, then the forged cookie works on one website and not on the other | Why did your own change fail in step 5? |
| 9 | `week04-aes-modes` | 5 | `guest` becomes `admin` on one website, `403` on the other | The attacker had no key. What was missing? |
| 10 | `week05-key-exchanges` | 1, 2, 4, 5 and 6 | `RELAY INTERCEPTED: ...`, then `AUTH FAILED - ABORTING` | What did the relay not have in the second run? |
| 11 | `week06-aead` | 2 and 7 | `200` or `403`, then always `403` for a changed message | What is different in the answers of the two servers? |

**Finish with two sentences** for each row you did:

1. **What broke:** which check was missing?
2. **What stops it:** which control adds that check?

If you cannot write one of the sentences, read the takeaway slide of that week and try again.

## Covers

Weeks 10–16: [hybrid encryption](../week10-hybrid-encryption/), [signatures & ZKP](../week11-signatures-zkp/),
[secure transport](../week12-secure-transport/), [E2E encryption](../week13-e2e-encryption/),
[authentication](../week14-authentication/), [PQC](../week15-pqc/), [capstone studio](../week16-capstone/).
