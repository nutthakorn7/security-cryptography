# Week 16 — CryptoVault studio

**Kind:** team studio, 100 minutes. No worksheet and no flag. It adds no marks of its own: the work counts in the
[CryptoVault project](../../project/README.md) (15%).

**Bring:** a laptop with your team's code, Docker or whatever your app needs, and two test accounts (for example `alice` and `bob`).

## What to do in class

| Minutes | Do this |
|---|---|
| 0–10 | Week 15 quiz, then a short brief |
| 10–20 | Fill in **Table 1** together |
| 20–75 | Build and test. Use **Table 2**. The instructor visits every team once |
| 75–95 | Peer review with a partner team, 10 minutes each way. Use the **review card** |
| 95–100 | Write your **fix list** |

## Table 1 — Where is each control in our code?

Copy this table into your report. You need it there anyway.

| # | Control | Question to answer | File and line | Done? |
|---|---|---|---|---|
| 1 | Password to key (slow KDF) | Which KDF, and does every user have a different random salt? | | |
| 2 | AEAD for saved notes | Where does the new nonce come from each time? | | |
| 3 | Sharing the note key | How is the key locked so that only Bob can open it? | | |
| 4 | Signature | What exactly is signed? Does Bob check it **before** opening the note? | | |
| 5 | TLS | Does the client check the certificate **and** the name? | | |

## Table 2 — Six tests

Run each test on **your own** app. "Pass" means the app **refuses and says so**. A crash, or no message, is a fail.

| # | What to do | Pass if | Week |
|---|---|---|---|
| 1 | Log in with a wrong password | You cannot open any note | 2 |
| 2 | Stop the app. Change one character in the saved ciphertext. Start the app and open the note | The app refuses to open it | 4, 6 |
| 3 | Give Alice a different public key and say it is Bob's | The app, or your fingerprint check, shows that it is not Bob's key | 5 |
| 4 | Change one character of a shared note after Alice signs it. Then try a note signed by a third user | Bob's app refuses both | 11 |
| 5 | Run the server with a certificate that your client does not trust | The client stops before it sends anything | 12 |
| 6 | Send the same share to Bob twice | Bob's app accepts it once only | 11 |

Two quick looks that take one minute each:

- Save the **same note twice**. The two ciphertexts must be **different**. If they are the same, your nonce repeats.
- Give two users the **same password**. What you store for them must be **different**. If it is the same, your salt is missing.

**Not finished yet?** Do the tests in this order: 1 and 2 first, then 4, 3, 5, 6. If your sharing part does not work yet, tests 1 and 2 are your goal for today.

**Example of a good test note:**

> Test 2. We changed the 10th character of the ciphertext in `notes.json` from `A` to `B`. The app showed "This note was changed" and did not show any text. **Pass.**

## Review card (for the partner team)

Test another team's app only **with their permission** and only on their test accounts ([ethics policy](../../ETHICS.md)).

| | |
|---|---|
| Team we reviewed | |
| We saw one note shared from start to end | yes / no |
| Test number ___ | pass / fail, and what we saw |
| Test number ___ | pass / fail, and what we saw |
| One thing that is good | |
| One thing to fix first | |

## Fix list

| What to fix | Who | By which day |
|---|---|---|
| | | |

## Common problems

| Problem | Why it is a problem | Fix |
|---|---|---|
| The key is `sha256(password)` | It is fast, so guessing is fast | Use Argon2id, scrypt or PBKDF2 with a random salt |
| The nonce is a fixed value in the code | The Week 10 attack works on your app | Make 12 new random bytes for every encryption, and save them with the ciphertext |
| The note key is sent to the server as it is | The server can read the note | Lock it for Bob: RSA-OAEP, or X25519 and then a KDF |
| The signature is checked after the note is opened | The app uses data before it knows who sent it | Check the signature first |
| `verify=False` in the client | Anyone can pretend to be the server (Week 12) | Trust your own test CA and keep the name check on |
| Keys or passwords are in the Git repository | Everyone with the link can read them | Remove them, make **new** keys, and add the files to `.gitignore` |

## After class

Submit the build, the report PDF and a video of 5 minutes or less as described in the [project brief](../../project/README.md).
The deadline is in the CryptoVault post in Classroom.
