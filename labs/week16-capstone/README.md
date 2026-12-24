# Week 16 — CryptoVault studio

**Kind:** team studio, 100 minutes. No worksheet and no flag. It adds no marks of its own: the work counts in the
[CryptoVault project](../../project/README.md) (15%).

**Bring:** a laptop with your team's code, Docker or whatever your app needs, and three test accounts (for example `alice`, `bob` and
`mallory`, who plays the attacker).
**No code yet? Come anyway.** Path C below is for you, and you will leave with something that works.

## What to do in class

| Minutes | Do this |
|---|---|
| 0–10 | Week 15 quiz |
| 10–25 | The basics: what each control is for, which key does what, and what Bob checks |
| 25–35 | Fill in **Table 1** together |
| 35–75 | Build and test. Choose your path below and use **Table 2**. The instructor visits every team once |
| 75–95 | Peer review with a partner team, 10 minutes each way. Use the **review card** |
| 95–100 | Write your **fix list** |

Give everyone one job: one person runs the app, one person changes the data, one person writes the results.
In a team of two, the person who changes the data also writes.

## Choose your path

| Path | Your team today | What to do from minute 35 to 75 |
|---|---|---|
| **A** | Sharing already works | Run all six tests, then fix what failed |
| **B** | Only your own notes work | Run tests 1 and 2. Then build in this order: lock the note key for Bob, sign, Bob's checks |
| **C** | No code yet | Follow the steps below |

**Path C, step by step**

1. **Draw the design page (10 minutes).** Three boxes: Alice's laptop, the server, Bob's laptop. In each box write which keys are
   there and what can be read there. This is Section 1 of your report.
2. **Lock one note (15 minutes).** Your app asks for a password, makes the key `kA` with the code in
   [Code you can start from](#code-you-can-start-from), locks one note with AES-GCM and saves it in a file. Save three things: the
   salt, the nonce and the ciphertext. They are bytes, and a JSON file only takes text: turn them into text with `b64e` and back with
   `b64d` from [`week13-e2e-encryption/common.py`](https://github.com/nutthakorn7/security-cryptography/blob/master/labs/week13-e2e-encryption/common.py). The whole program is about 25 lines.
3. **Open it again (5 minutes).** Stop the app and start it again. Read the **saved** salt, type the password, and show the note. When AES-GCM
   reports an error (`InvalidTag`), show a sentence such as "wrong password, or this note was changed".
4. **Run tests 1 and 2 (10 minutes).** Now you have something to show at minute 75.

## Table 1 — Where is each control in our code?

Copy this table into your report. You need it there anyway.
**No code yet?** Write which function or library you will use, and leave "File and line" empty.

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
| 2 | Stop the app. Change one letter in the **middle** of the saved ciphertext to a different letter. Start the app and open the note | The app refuses to open it | 4, 6 |
| 3 | Give Alice a different public key and say it is Bob's | The app, or your fingerprint check, shows that it is not Bob's key | 5 |
| 4 | **a)** Change one letter in the middle of a shared note after Alice signs it. **b)** Send a note that says "from Alice" but is signed by a third user | Bob's app refuses both | 11 |
| 5 | Run the server with a certificate that your client does not trust | The client stops before it sends anything | 12 |
| 6 | Send the same share to Bob twice | Bob's app accepts it once only | 11 |

**How to do each test**

- **Test 1:** log in with one wrong letter in the password.
- **Test 2:** open the saved file in a text editor, change one letter in the middle of the ciphertext, and save the file.
- **Test 3:** in Alice's saved data, replace Bob's public key with Mallory's public key. Let the app show "Bob's" fingerprint, and
  compare it with the fingerprint that Bob reads from his own screen.
- **Test 4a:** do the same as in Test 2, but in the shared note, after Alice signed it.
- **Test 4b:** make a package that says "from alice", but sign it with Mallory's private key. Deliver it to Bob.
- **Test 5:** start your server with `impostor.crt` and `impostor.key` ([how to make them](#certificates-for-tls)).
- **Test 6:** keep a copy of one share. Deliver the same copy to Bob a second time.

Two tips:

- **Do not change the last letter** of a ciphertext. In Base64 the last letter can have spare bits, so another letter may mean the
  same bytes, and then the app is right to open the note. Do not touch the quotes or commas either.
- **Test 4 needs both halves.** AES-GCM also notices a changed note, so half **a** can pass without any signature check. Only half
  **b** shows that Bob's app really checks who signed.

Two quick looks that take one minute each:

- Save the **same note twice**. The two ciphertexts must be **different**. If they are the same, your nonce repeats.
- Give two users the **same password**. What you store for them must be **different**. If it is the same, your salt is missing.

**Not finished yet?** Do the tests in this order: 1 and 2 first, then 4, 3, 5, 6. If your sharing part does not work yet, tests 1 and 2 are your goal for today.

**Example of a good test note:**

> Test 2. We changed the 10th character of the ciphertext in `notes.json` from `A` to `B`. The app showed "This note was changed" and did not show any text. **Pass.**

## Code you can start from

You already have most of the code. Read it, understand it, and write your own version for your app.

| Control | Where to look |
|---|---|
| 1 Slow KDF | The code below. The Week 2 lab used bcrypt to **check** a password, which does not give you a key |
| 2 AEAD | `hybrid_encrypt` and `hybrid_decrypt` in [`week13-e2e-encryption/common.py`](https://github.com/nutthakorn7/security-cryptography/blob/master/labs/week13-e2e-encryption/common.py): the `AESGCM` lines |
| 3 Lock the key for Bob | The same two functions: the `padding.OAEP` lines |
| 4 Signature | The code below |
| 5 TLS | `build_client_context` in [`week12-secure-transport/alice.py`](https://github.com/nutthakorn7/security-cryptography/blob/master/labs/week12-secure-transport/alice.py): the `FIXED` part only |

Any language is fine. The examples use Python with the `cryptography` package (`python3 -m pip install cryptography`).

**Password to key**

```python
import os
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt

def kdf(password, salt):
    return Scrypt(salt=salt, length=32, n=2**17, r=8, p=1).derive(password.encode())

salt = os.urandom(16)                    # once, when the user signs up. Save it
kA = kdf("green-tiger-81", salt)         # 32 bytes: an AES-256 key
```

At the next login, read the **saved** salt. A new salt gives a different key, and the right password stops working.

**Sign and check**

```python
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

alice_private = Ed25519PrivateKey.generate()
alice_public = alice_private.public_key()

package = b"everything that Bob receives, as bytes"
sig = alice_private.sign(package)

try:
    alice_public.verify(sig, package)    # says nothing when it is right
    print("signature is right")
except InvalidSignature:
    print("refused: the signature is wrong")
```

Sign the **same bytes** that you send. If you build the JSON again on Bob's side, a different space or order makes a right signature fail.

### Certificates for TLS

The Week 12 lab has a small program that makes test certificates. Copy
[`gen_certs.py`](https://github.com/nutthakorn7/security-cryptography/blob/master/labs/week12-secure-transport/gen_certs.py) into your project folder and run it once:

- Mac: `CERT_DIR=mycerts SERVER_NAME=localhost python3 gen_certs.py`
- Windows (PowerShell): `$env:CERT_DIR="mycerts"; $env:SERVER_NAME="localhost"; py gen_certs.py`

| File in `mycerts` | Who uses it |
|---|---|
| `ca.crt` | Your client: this is the CA it trusts |
| `bob.crt`, `bob.key` | Your server, every day |
| `impostor.crt`, `impostor.key` | Your server, only for Test 5 |

```python
import ssl

ctx = ssl.create_default_context(cafile="mycerts/ca.crt")   # checks the certificate AND the name
ctx.verify_flags &= ~ssl.VERIFY_X509_STRICT                 # needed for these test certificates on Python 3.13 or newer
```

The last line only turns off an extra check of the file format. The certificate check and the name check stay **on**.
Never put the `.key` files in Git.

**Fingerprint of a public key**

```python
import hashlib
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat

data = alice_public.public_bytes(Encoding.DER, PublicFormat.SubjectPublicKeyInfo)
print(hashlib.sha256(data).hexdigest()[:32])
```

If a user has two public keys, one to lock notes and one to check signatures, put the bytes of both together and hash them once.

## Review card (for the partner team)

Test another team's app only **with their permission** and only on their test accounts ([ethics policy](../../ETHICS.md)).

Look at the **app**, not at the code. Do not copy or photograph another team's code: each team writes its own.

**Three teams together?** Each team shows for 6 minutes, and each of the other two teams runs **one** test.
**Path B or C?** Show tests 1 and 2 on your own notes. That is a complete review for today.

| | |
|---|---|
| Team we reviewed | |
| We saw one note shared from start to end | yes / no / not built yet |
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
| `if verify(...)` is never true | In many libraries `verify` gives nothing back when the signature is right, and an error when it is wrong | Use `try` and `except`, as in the example above |
| The right password stops working after a restart | The app made a new salt at login | Save the salt at sign-up and read it back |
| `Missing Authority Key Identifier` with the **right** certificate | Python 3.13 and newer are stricter than the Week 12 certificates | Add the `verify_flags` line from [Certificates for TLS](#certificates-for-tls). Do **not** use `verify=False` |
| The app stops with a long error message in a test | A crash is not a pass: the user does not know what happened | Catch the error and say why you refuse |
| `verify=False` in the client | Anyone can pretend to be the server (Week 12) | Trust your own test CA and keep the name check on |
| Keys or passwords are in the Git repository | Everyone who can open the repository can read them, and old versions stay in its history | Remove them, make **new** keys, and add the files to `.gitignore` |

## After class

Submit the build, the report PDF and a video of 5 minutes or less as described in the [project brief](../../project/README.md).
The deadline is in the CryptoVault post in Classroom.
