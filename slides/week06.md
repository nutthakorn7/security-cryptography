---
marp: true
theme: default
paginate: true
header: "Cryptography and Network Security · Week 6"
---

# Week 6
## AEAD — a yes/no answer can leak a secret
Cryptography and Network Security · Nutthakorn Chalaemwongwan

<!-- Lab week: short talk, then the lab. Hook: ask "if a server never shows you the secret, only says ok or error, can you still read the secret?" Let them say no. The lab shows you can, in a few seconds. Bring a laptop with Docker; one guided path, no math. -->

---

## Today

- A **10-minute quiz** on Week 5 to start (one question at a time)
- The story so far: **MAC, CBC and DH** each fixed one problem and showed the next one
- **AEAD**: what it is, what it promises, what it needs
- **Padding**: how the last block is filled, and how the server checks it
- 🔓 **Lab:** read a secret **without the key** from `200` / `403` answers, then see an **AEAD (AES-GCM)** server give nothing away

<!-- Roadmap. Spine line to say out loud: "the server never shows the secret, and it still leaks it". The first third of the class is the story and the definition of AEAD; the lab comes after the padding picture. Logic of the deck: each of Weeks 3 to 5 solved one problem and left another; AEAD is the answer that joins them (secrecy and integrity in one operation); then padding shows what happens when the check is missing or chatty; the lab shows both servers. Each slide answers one question and ends with the next. -->

---

## The story so far: one problem at a time

![The story of Weeks 3 to 6. Week 3, MAC: a keyed hash H(k, m) can be extended, fixed by HMAC. Week 4, CBC: a ciphertext can be changed with no error, fixed by adding a tag. Week 5, Diffie-Hellman: no check on who answers, fixed by a tag on each public value. Week 6, padding check: the answer of the check leaks the secret, fixed by an AEAD, which does the encryption and the check together.](img/w6-recap.svg)

- **Week 3 (MAC):** a hash with the key in front can be **extended**; HMAC fixes it
- **Week 4 (CBC):** encryption alone has **no check**: a ciphertext can be changed; add a tag
- **Week 5 (DH):** a shared key, but **with whom**? Add a tag on each public value
- **Week 6:** even a check can **leak** through its answer. What joins all of this is the **AEAD**

```
tag = HMAC(k, m)                 # W3  integrity, no secrecy
c   = enc(k, iv, m)              # W4  secrecy, no integrity
K   = g^(ab) mod p               # W5  a key, but no identity
(c, t) = seal(k, n, m, ad)       # W6  secrecy and integrity, together
```

<!-- Tell it as a story, one week per breath. W3: a MAC says "this was not changed", but the tempting H(key + message) can be extended. W4: encryption hides the message but does not stop changes, so CBC needs a check. W5: even the key exchange needs a check, on who is answering. W6: all three weeks added a check; today we ask what a check tells the attacker through its answers, and meet the one operation that does encryption and the check together: AEAD. Logic: each fix exposed the next problem; the next three slides take the first three problems one at a time, then the definition. Next question: what exactly went wrong with the MAC? -->

---

## Problem 1 — MAC (Week 3): the key in front is not enough

![Alice sends a message m with the tag H of k then m. The attacker knows m, the tag and the length of k but not k. The attacker restarts the hash from the tag, adds data x and forges a valid tag for m, padding and x. The fix is HMAC, where the inner hash is never shown.](img/w6-mac-problem.svg)

- A **MAC** is a short **tag** made from a **key** and a message. The receiver, who has the key, recomputes it: it shows the message was **not changed** and came from someone with the key. It does **not hide** the message
- Tempting but wrong: `tag = H(k ‖ m)`. For MD5, SHA-1 and SHA-256 the tag **is** the hash's internal state, so an attacker restarts from it: **length extension**
- The fix is **HMAC**: two nested hashes, and the inner result is never shown

```
tag  = H(k ‖ m)                                  # wrong: the attacker computes H(k ‖ m ‖ pad ‖ x) without k
tag  = HMAC(k, m) = H((k ⊕ opad) ‖ H((k ⊕ ipad) ‖ m))     # right
```

<!-- Week 3 recap in the detail the AEAD definition needs. A MAC answers one question: was this message changed by someone without the key? It gives integrity and authenticity, not secrecy, and it does not stop an old message being sent again (replay). Length extension: a Merkle-Damgard hash (MD5, SHA-1, SHA-2) outputs its internal state, so the output of H(k || m) lets anyone keep hashing; the attacker needs only the length of k (or tries a few). HMAC hashes twice with two derived keys, so the first hash result is not visible. Logic: integrity needs a keyed check done right. Next question: and if we also want to hide the message, is encrypting it enough? -->

---

## Problem 2 — CBC (Week 4): encryption is not integrity

![The attacker flips bits D in ciphertext block C1. Decrypting block 1 gives garbage. Block 2 is decrypted from the untouched C2 and then XORed with the changed C1, so P2 changes by exactly D, the change the attacker chose. The server shows no error because CBC has no check. The fix is to add a tag.](img/w6-cbc-problem.svg)

- **CBC** hides the message one 16-byte block at a time: `P_i = D(C_i) ⊕ C_(i−1)`
- Flip bits **Δ** in `C_(i−1)`: block `i` changes by **exactly Δ**, and the block before turns into garbage
- Knowing the layout, an attacker changes a field (a role, a vote, an amount) **without the key**, and the server sees **no error**
- The cure: a **tag** that is checked **before** the data is used (Week 4: GCM)

```
P2  = D(C2) ⊕ C1
P2' = D(C2) ⊕ (C1 ⊕ Δ) = P2 ⊕ Δ          # the attacker picks Δ, so picks the change
```

<!-- Week 4 recap in detail. Secrecy and integrity are different goals: CBC gives only the first. The weakness is not in AES, it is that decryption always "works": any ciphertext decrypts to something. The damage to the block before is the price of the change, and a format check does not stop it when the damaged field is not checked. Logic: an encrypted message needs a check on the ciphertext. Next question: the key itself: how do two people get one, and how do they know who they share it with? -->

---

## Problem 3 — DH (Week 5): a key, but with whom?

![Alice sends A to a relay and Bob sends B to the relay. The relay runs two separate Diffie-Hellman exchanges, so Alice shares key K1 with the relay and the relay shares key K2 with Bob. It decrypts with K1, reads, and encrypts again with K2, and neither Alice nor Bob notices. The fix is a tag on each public value, made with a pre-shared AUTH_KEY that the relay does not have.](img/w6-dh-problem.svg)

- **Diffie–Hellman:** Alice sends `A = g^a mod p`, Bob sends `B = g^b mod p`, and both compute `K = g^(ab) mod p`. An eavesdropper sees only `A` and `B` (going back is the discrete logarithm problem)
- But DH does **not say who** you are talking to. A **relay** in the middle runs **two** handshakes (`K1` with Alice, `K2` with Bob), reads the message and encrypts it again
- The cure: a **tag on each public value**, made with a key shared in advance (`AUTH_KEY`). The relay cannot make it, so both sides stop

```
K  = B^a mod p = A^b mod p = g^(ab) mod p          # the shared key
K1 = g^(a·r1)    K2 = g^(r2·b)                      # the relay holds two keys, nobody notices
tA = HMAC(AUTH_KEY, A)                              # Alice sends (A, tA); the relay cannot make a good tag
```

<!-- Week 5 recap in detail. DH removes the need to send a key, but anyone can answer: the relay does one handshake with each side. Worksheet Week 5: the vulnerable run prints RELAY INTERCEPTED, the fixed run prints AUTH FAILED. The tag only needs a secret shared beforehand; the session key is still a fresh DH every time, so recorded traffic stays safe if AUTH_KEY leaks later. Logic: a key exchange needs authentication. Next question: so we need secrecy, a check on the ciphertext and a check on the key; is there one operation that gives the first two? -->

---

## What is an AEAD?

![seal takes a key K, a nonce N, a plaintext P and associated data A and returns a ciphertext C and a tag T. open takes K, N, A, C and T and returns either the plaintext P or FAIL.](img/w6-aead-what.svg)

- **AEAD** = **A**uthenticated **E**ncryption with **A**ssociated **D**ata (RFC 5116 §2)
- **Authenticated encryption:** one algorithm that gives **secrecy** (nobody reads `P`) **and** **integrity** (nobody changes it unseen), together
- **Associated data `A`:** extra data (a header, a sender id, a message number) that stays **readable** but is **authenticated**
- **Definition:** a pair of functions, `seal` and `open`. `open` gives back `P` **only if** `K`, `N`, `A`, `C`, `T` are exactly what `seal` produced. For anything else it gives **FAIL**, never a damaged `P`

```
(C, T) = seal(K, N, P, A)             # key K, nonce N, plaintext P, associated data A  →  ciphertext C, tag T
P  or  FAIL = open(K, N, A, C, T)
open(K, N, A, C, T) = P  when (C, T) = seal(K, N, P, A)         # correctness: what seal made, open accepts
```

<!-- The definition slide. RFC 5116 §2 describes the interface: encryption takes a key, a nonce, a plaintext and associated data and returns a ciphertext (the tag is part of it); decryption takes the key, nonce, associated data and ciphertext and returns the plaintext or the single symbol FAIL. We show the tag as a separate value T; some libraries glue it to C, it is the same thing. Three words to say: authenticated (a check is built in), encryption (secrecy), associated data (readable but protected). Do not name a cipher yet. Logic: the interface hides the engine: whoever uses it only has to supply the right inputs and obey FAIL. Next question: what exactly does the tag cover, and what must the program supply? -->

---

## What an AEAD promises, and what it needs

![The tag covers both the associated data, which stays readable, and the ciphertext, which is secret. It also depends on the key and the nonce. Changing any bit of the associated data, the ciphertext or the tag makes open answer FAIL. An AEAD needs a secret key, a new nonce for every message, and a program that obeys FAIL.](img/w6-aead-promises.svg)

- **Promises:** `P` stays **secret**; any change to `A`, `C` or `T` makes `open` give **FAIL**; a failure looks the **same** wherever the change was
- **Needs:** a **secret key**, a **new nonce for every message** under the same key (never repeat one), and a program that **checks first and obeys FAIL**
- **Two rules for the program:** **Rule 1:** check the **tag first**, before decrypting or using anything. **Rule 2:** give the **same answer** for every failure
- **Associated data is not secret:** use it for what the network must read but must not change (a header, a sender, a counter)

```
t' == tag(K, N, A, C) ?            # Rule 1: checked FIRST
no   ⇒   FAIL                      # Rule 2: one FAIL, nothing else
yes  ⇒   P = dec(K, N, C)          # only now is the plaintext used
```

<!-- Say the nonce rule plainly: a nonce is a number used once per message under one key; repeating it breaks the security of GCM badly (Week 4). Associated data example: a chat message header with the sender and a counter must be readable by the server, but if someone changes the counter the message must be rejected, so it goes in A, not in P. Rule 1 and Rule 2 are exactly what the lab shows. Logic: the promises are what we want; the needs are what the program must do; the two rules are the part a programmer can break. Next question: which algorithms do this? -->

---

## One interface, several engines

![All AEAD algorithms share the seal and open interface. AES-GCM is fast with AES hardware and is today's lab server. ChaCha20-Poly1305 is fast without AES hardware and is used on phones and in TLS 1.3. AES-CCM is used on small devices such as Wi-Fi and Bluetooth Low Energy. Encrypt-then-MAC builds the same interface by hand from AES-CBC and HMAC.](img/w6-aead-family.svg)

- **AES-GCM** (NIST SP 800-38D): fast with AES hardware; **today's lab server**
- **ChaCha20-Poly1305** (RFC 8439): fast without AES hardware (phones), common in TLS 1.3
- **AES-CCM** (RFC 3610): small devices, for example Wi-Fi (CCMP) and Bluetooth LE
- **Encrypt-then-MAC:** the same interface built by hand (AES-CBC + HMAC: MAC over the IV and the ciphertext, two keys, verify first)
- Different insides, **same promises and same rules**. TLS 1.3 allows only AEAD cipher suites

```
aead = AESGCM(key)                       # or ChaCha20Poly1305(key), AESCCM(key)
c = aead.encrypt(nonce, p, ad)           # seal: ciphertext and tag together
p = aead.decrypt(nonce, c, ad)           # open: p, or an exception (FAIL)
```

<!-- The code is the Python cryptography library, the same one the lab server uses (_aesgcm.decrypt). AES-GCM-SIV (RFC 8452) also exists: it survives an accidental nonce repeat much better. Encrypt-then-MAC is the classic safe way to build an AEAD by hand: MAC over IV and ciphertext, separate keys, verify before decrypting; keep the detail for the optional Q2 of the worksheet. TLS 1.3 (RFC 8446 section 1.2 and appendix B.4) lists only AEAD suites: AES-GCM, ChaCha20-Poly1305 and AES-CCM. Logic: the engine can change, the interface and the rules do not. Next question: what happens when the check is missing, or when it talks? That is the padding oracle. -->

---

## Padding: filling the last block

![A 34-character message is cut into 16-byte blocks; the last block holds only two characters so 14 padding bytes, each with the value 14, fill it. After decrypting, the server checks the padding: valid gives 200 ok, invalid gives 403 bad padding.](img/w6-padding-blocks.svg)

- AES works on **16-byte blocks**, so the end of a message is **padded**
- Common rule (PKCS#7): pad with the **number of bytes added**, repeated
- After decrypting, the server **checks the padding**

```
n = 16 - len(m) % 16             # 34 bytes  ⇒  n = 14
padded = m + [n] * n             # 14 bytes, each with the value 14 (0x0e)
```

<!-- Worksheet step 1. RFC 5652 §6.3 defines this padding: k − (length mod k) bytes, each with that value, and a full block when the length is already a multiple of k. Our message is 34 bytes, so 14 bytes of 0x0e. Say: "padding is not a security feature, it only fills the block". Logic: the server must know where the message ends, so it reads the last byte as a count and checks it; that check is the part that will talk. Next question: what does it say when the check fails? -->

---

## The server's yes/no is a leak

![The attacker changes one letter of the ciphertext and sends it to the CBC server. The server decrypts it, with no tag to check, and checks only the padding. Valid gives 200 ok, invalid gives 403 bad padding. Two different answers are a yes or no question the attacker can ask again and again.](img/w6-oracle-yes-no.svg)

```python
if pkcs7_valid(plaintext):
    return jsonify({"status": "ok"}), 200
return jsonify({"error": "bad padding"}), 403
```

- The server **never shows the secret**, but `200` vs `403` is a **yes/no question**
- That is a **padding oracle** (CWE-204: different answers reveal inside information)

```
p = dec(k, c')                                  # c' = the ciphertext with one letter changed
status = 200 if pkcs7_valid(p) else 403         # a yes/no answer about p
```

<!-- Worksheet step 2: ask.py start (200), end (403). The answer depends on WHERE the letter was changed. Not leaking the plaintext is not the same as leaking nothing. CWE-204 (Observable Response Discrepancy) is the right label; CWE-208 is for timing differences. Logic: the status depends on p, and p depends on the letter the attacker changed, so each answer is one bit of information about p. Next question: how many bits do we need, and can the attacker choose them? -->

---

## Reading a secret with questions

![To find one hidden byte the helper script tries every value from 0 to 255 in one position of a forged block and asks the server each time. Almost all answers are 403; the one value that gets 200 tells the script what the hidden byte is. It repeats for each byte and each block.](img/w6-guess-bytes.svg)

- Like guessing a number: ask up to **256 times**, the one `200` gives the byte
- 16 bytes per block, 3 blocks: **a few thousand questions, a few seconds**
- **No key** is ever used

```
for g in 0 .. 255:
    c' = forge(c_prev, g)                  # change the last byte of the block before
    if ask(c') == 200:                     # the padding came out valid (ends in 0x01)
        D15 = g xor 0x01                   # the decryptor's last byte, no key used
        p15 = D15 xor c_prev[15]           # the hidden plaintext byte
questions ≈ 16 × 3 × 128 ≈ 6000 on average     # at most 16 × 3 × 256
```

```sim
padding-oracle
```

<!-- Worksheet steps 4 and 5. The helper (exploit.py) does the work; students never compute it. The optional Extension at the end of Part 2 has the formula for the curious: D(C_t)[15] = guess XOR 0x01, with a neighbour-byte re-check for the false positive. The sim uses a toy cipher, not real AES, with the same CBC and padding checks; say so out loud. Logic (equation): changing the last byte of the block before to g changes the last decrypted byte to D15 xor g (the W4 trick); the padding is valid exactly when that byte is 0x01, so a 200 means D15 = g xor 0x01, and then p15 = D15 xor c_prev[15]. Next question: is this only a classroom trick? -->

---

## This was not a toy

- **Vaudenay, 2002:** the first padding-oracle attack on CBC
- **POODLE, 2014:** padding oracle against SSL 3.0 (CVE-2014-3566)
- **Lucky Thirteen, 2013:** the **timing** version in TLS CBC (CVE-2013-0169)
- **TLS 1.3** keeps only **AEAD** algorithms (RFC 8446 §1.2)

![Timeline: 2002 Vaudenay, the first padding-oracle attack on CBC; 2013 Lucky Thirteen, the timing version in TLS CBC; 2014 POODLE against SSL 3.0; 2018 TLS 1.3 (RFC 8446) keeps only AEAD algorithms.](img/w6-real-world.svg)

<!-- Ground it. Real HTTPS broke this way. Lucky Thirteen shows that even when the error text is the same, response TIME can still differ, which is why "same message" alone is not the full fix. TLS 1.3 says the remaining symmetric algorithms are all AEAD; the RFC does not name CBC in that bullet. Logic: the same two-answer leak, found 2002 to 2014 in real protocols, is why the fix had to be a design change (AEAD), not a patch. Next question: what does the fix look like? -->

---

## The fix: an AEAD gives the same answer

![The attacker changes a letter near the start or near the end of a GCM ciphertext. The GCM server first checks the tag, which no longer matches, so it answers 403 decryption failed wherever the letter was changed. Only the untouched ciphertext gets 200 ok.](img/w6-gcm-same-answer.svg)

- Change a letter at the start or at the end: **the same `403`**
- Nothing to ask, **nothing to learn**
- The AEAD in today's lab is **AES-GCM**: the `:8099` server

```
t' == tag(k, nonce, c') ?                # checked FIRST, before any decrypting
no   ⇒   403 decryption failed           # the same for every change, at any position
yes  ⇒   p = dec(k, nonce, c)   ⇒   200 ok
```

<!-- Worksheet step 7: ask.py fixed original (200), start (403), end (403); step 5 already showed the helper getting no signal from GCM. Logic: the answer no longer depends on where the letter was changed, so the attacker gets no bit from it. Next question: is an AEAD all there is? -->

---

## An AEAD is not magic

- Ignore the tag error and carry on, and the AEAD protects nothing (Week 4, step 11)
- Reuse a **nonce** with the same key, and data leaks and tags can be forged (Week 4)
- Other different answers still leak: "user not found" vs "wrong password" (CWE-204)

![Three ways an AEAD can still fail: ignoring the tag error, repeating a nonce with the same key, and other different answers such as user not found versus wrong password.](img/w6-not-magic.svg)

```
answer(user, pw) = "no such user"  |  "wrong password"     # two answers ⇒ a leak (CWE-204)
answer(user, pw) = "login failed"                           # one answer for both
```

<!-- Keep it short. The lab repeats one identical shared message with a fixed key and nonce. Different personal flags under that same pair would break GCM's nonce-uniqueness rule across runs. The login message example is the classic CWE-204 case and is Conventional Q3's last bullet. Logic: an AEAD fixes this one leak; the rules (tag first, one answer) apply to every check in your own code. -->

---

## 🔓 Lab today — what to do

![Three lab steps. A1: ask the CBC server on port 8098 with a changed letter; the answer is 200 or 403 depending on where. A2: run the helper script and read the secret without the key. A3: ask the GCM server on port 8099; it answers 403 every time. Then hand in Wk06 student ID PDF at learn.zcr.ai/submit by Sunday 27 December 23:59.](img/w6-lab-flow.svg)

| Service | Port | Mode | Answers differ by where we change? |
|---|---|---|---|
| vulnerable | `:8098` | AES-256-CBC | **Yes** (200 or 403) |
| fixed | `:8099` | AES-256-GCM | **No** (403 always) |

- **Everyone (common 60):** A1 ask the CBC server with a changed letter · A2 run the script, read the secret · A3 see the AEAD server (GCM) give nothing
- **Your form (40):** student ID ends **odd** → Conventional · **even** → AIR-Sec
- **Answer sheet:** Classroom → Week 06 → open the file for your form, type in the grey boxes, then File → Download → PDF
- Hand in `Wk06_<StudentID>.pdf` at `learn.zcr.ai/submit`

<!-- Exact commands are in the worksheet: one known-good path, copy and run. The new helper ask.py avoids typing JSON. The shared demo flag is fine. Start Docker early; wait for Running on ...:8098 and :8099 in the logs. On Windows, use curl.exe. Logic: the three steps check the equations. A1: the status depends on where we change a letter (a yes/no). A2: asking 256 times per byte reads the secret. A3: GCM answers 403 every time, so there is nothing to read. -->

---

## Takeaway

- A server can **leak without showing the secret**: different answers are a yes/no question
- An **AEAD** (here AES-GCM) checks the tag first and answers the **same** every time
- It only helps if the program **checks the tag** and never reuses a nonce
- Next week: **review** of Weeks 1 to 6

![The CBC server answers 200 or 403 depending on where the letter was changed, so the answers leak the secret. The GCM server checks the tag first and answers 403 every time, so there is nothing to learn.](img/w6-takeaway.svg)

```
CBC server:   200 or 403, depends on where   ⇒   the secret leaks
GCM server:   403, the same every time       ⇒   nothing to learn
```

<!-- Land the spine: "not showing the secret is not the same as leaking nothing". Cold-call: "name one difference between how the CBC and GCM servers answered." Remind them to bring their answer sheets for Week 7. Logic: the answer of a check is data; make it the same for every failure and check the tag first. -->
