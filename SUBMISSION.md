# คู่มือ Lab Cryptography ทั้ง 11 สัปดาห์และการส่งงาน

คู่มือสำหรับนักศึกษา: วิธีรัน Lab หลัก 11 สัปดาห์ หลักฐานที่ต้องเก็บ และช่องทางส่งงาน ใช้สารบัญเลือกสัปดาห์ที่กำลังเรียนได้ทันที

**Platforms:** the **course platform** (material, quizzes, hand-in) + **GitHub** (your code fixes).

| What | Where |
|---|---|
| Course material — worksheets, lab guides | **`learn.zcr.ai/learn/cryptography`** — no sign-in needed |
| Weekly quiz | **`learn.zcr.ai/quiz`** — the one-time quiz code the instructor gives you |
| Worksheet PDFs, project report | **`learn.zcr.ai/submit`** — the submission code in your `[02005104 Crypto]` KMITL email |
| Code fixes (Wk12 only) | **GitHub** — your own fork of this course's repo (not needed before Week 12) |

> **Hand in on the course platform only.** Google Classroom carries announcements and the weekly
> outline. Nothing is submitted there, and there is no Google Form for this course. The instructor
> keeps copies of what you hand in on the platform as course evidence, so never upload work twice.

This course has its **own** GitHub repo, separate from the companion
`software-security` course's, with its own 20-week, 100-minute timetable and assessment policy.
For Week 12, fork *this* course's repo (not the other one); work submitted against the wrong course cannot be graded here. The
platform files every quiz and every hand-in under the course it belongs to, so the code issued
to you for this course is what puts your work in *this* class.

All offensive work is on the provided sandbox targets only — see this course's own ethics &
authorized-use policy, [`ETHICS.md`](ETHICS.md).

---

## One-time setup (before Week 2)
**From Week 2, every lab starts with `cd labs/weekNN-…`, so you need the repository's files on your own
machine before Week 2. You do not need a GitHub account or a fork until Week 12. Week 1 needs no Docker
target, and the course pages can be read without this step.**
(ก่อน Week 2 ต้องมีไฟล์ของ repo ในเครื่อง ไม่ต้องมีบัญชี GitHub และไม่ต้อง fork จนถึง Week 12)

1. Install **Docker Desktop** (or Docker Engine with Compose v2), open it, and wait until it says
   **Engine running**: <https://www.docker.com/products/docker-desktop/>
2. Get the files. The easiest way needs no account: open
   <https://github.com/nutthakorn7/security-cryptography>, click the green **Code** button, choose
   **Download ZIP**, and unzip it. You get a folder named `security-cryptography-master`.
   (If you already use git, `git clone https://github.com/nutthakorn7/security-cryptography.git` works
   too: the repo is public, so no fork is needed.)
3. Each week, open a Terminal inside that week's folder, for example `labs/week02-hash`.
   **Windows:** open the folder in File Explorer, right-click an empty spot, choose **Open in Terminal**
   (no such menu? hold Shift, right-click, choose **Open PowerShell window here**).
   **Mac:** open Terminal, type `cd` and a space, drag the folder into the window, press Enter.
4. Read the material at **`learn.zcr.ai/learn/cryptography/`** — no sign-in needed.
5. **Week 12 only:** before Week 12, create a GitHub account and **fork** the repo above, then clone
   *your fork* (`git clone https://github.com/<your-github-username>/security-cryptography.git`) and
   push your branch `wk12` from there. The ZIP is not a git repository, so use `git clone` for Week 12.
6. Keep your codes private. Your **submission codes** are in your `[02005104 Crypto]` KMITL email
   (ask the instructor for a printed slip if you cannot find it), and the instructor gives out the
   **quiz code**. These codes are the only credential you need, and they are what files your work under
   *this* course. There is no account to create and no password to remember.

---

## Weekly LAB — how to do & submit

**Read this before assuming "edit the code, commit a fix" — most weeks in this course don't work
that way.** Unlike `software-security` (which ships a `solution_skeleton.py` per week for you to
complete), this course's `fixed_app.py`/reference-fixed mode is **already fully built** for every
week except one. Most weeks you *confirm* the fix works and *explain why* — you don't write it.

**Do it (most weeks):**
1. Stand up the week's target: `docker compose up` (or the command in that lab's README).
2. Work through the **worksheet** (`labs/week<NN>…/worksheet.md`): for each task record the
   **payload/command**, a **screenshot** of the result, and the requested explanation. The
   "Audit the AI" section does require you to **rewrite a flawed snippet** — but that rewrite goes
   *in the worksheet itself*, not as a code commit.

**Do it (Week 12 only — the one week with a real code-writing task):** in addition to the above,
`alice_student.py` ships with its one fix function stubbed as `raise NotImplementedError`. Write
the real implementation yourself (see Step 7 of that lab's worksheet for the right code, Step 8 for
the 3-line fix, and the file's own docstring), verify it against `docker-compose.student-task.yml`, then:
1. In your fork, create a branch `wk12`.
2. Commit your completed `alice_student.py` to that branch, push it, and paste the **commit link**
   (https://github.com/YOUR-NAME/security-cryptography/commit/HASH) in the grey box of Step 12 of
   your answer sheet. Your fixed function goes in Step 8.

**Submit:**
| Part | Where | What | Weeks |
|------|-------|------|------|
| Worksheet | **`learn.zcr.ai/submit`** | the completed worksheet exported to **PDF** (screenshots embedded). You can replace it any time before the deadline; uploading or replacing a file after the deadline makes the hand-in late. | all |
| Code fix | **GitHub** | push branch `wk12`, open a PR (or paste the commit link in the worksheet) | Wk12 only |

**File name:** `Wk<NN>_<StudentID>.pdf`  (e.g. `Wk04_65123456.pdf`)
**Deadline:** 23:59 Thai time (ICT) on the Sunday before the next week's class (KOSEN rule), unless the instructor announces otherwise. The exact date is in your codes email and in the week's Classroom post.
**Late work:** loses 10% of the item's score for each day late (a part day counts as a day), down to 0. The platform takes late uploads for 10 days, until the score would reach 0, and marks them late. Uploading or replacing a file after the deadline also counts as late.
**Grading:** each teaching worksheet is **100 points = common practical 60 + assigned-format 40**.
Common: main task/observations 20 + controls/tests/limitations 20 + reproducible evidence/reasoning 20.
Conventional: ordinary written questions 40. AIR-Sec: Audit-the-AI 20 + Explain-in-Plain-English 10
+ Prompt Problem 10. Complete one assigned 40-point section, not both.
**Your form is set by the last digit of your student ID, and the mapping alternates every week from Week 3.**
In Weeks 1, 2, 4, 6, 10, 12 and 14 (and every even-numbered week) odd = Conventional and even = AIR-Sec; in Weeks 3, 5, 11, 13 and 15
(every odd-numbered week from Week 3) odd = AIR-Sec and even = Conventional. Each week's worksheet and Classroom post state that
week's mapping, and the answer-sheet files are named by form (`WkNN_Answer_Sheet_Conventional`, `WkNN_Answer_Sheet_AIR-Sec`).
Write your form in the worksheet's Group field.
The 12 worksheets
(W1–6, W10–15) contribute equally at **2.5 course points each**, totalling 30%.
W1 earns the common 60 through cases, diagrams, experiments or code analysis; no Docker/flag
is required. W10 earns it through a guided Docker lab (no personal flag). Viva verifies understanding within the existing rubric, with no additional marks
or automatic fail gate. Preparation/extension items remain available outside the in-class core.

### Flags and evidence, by week type

`course-plan-19weeks.md` classifies the amount of runnable work, not a separate grading rule.
Both worksheet formats submit the common practical evidence.

| Weeks | Activity | Evidence |
|---|---|---|
| W2, W3, W4, W6, W11, W15 | Flag-bearing target | Commands/payloads, actual result and flag where printed, plus fixed/control tests and reasoning |
| W5, W12, W13, W14 | Protocol/log demonstration | Relevant vulnerable/fixed logs, successful/failed control behaviour and explanation |
| W10 | Guided Docker demo, no personal flag | Commands and results from your own run (`demo.py`), plus the written part for your form |
| W1 | Conceptual/case/code analysis | Case/diagram/experiment or code proof and reasoning; no required Docker target or flag |

Local targets may print a shared placeholder flag; it is not a personalized attribution mechanism.
Use any cohort-specific flag only when actually issued by the instructor. These instructions do
not assert that a CTFd instance or automatic flag checks are live. Put required results in the
worksheet PDF with your name/Student ID and submit through the course platform. The evidence
must be your own; a flag alone does not establish that you performed or understood the task.

---

## คู่มือ Lab ทั้ง 11 สัปดาห์

คู่มือนี้รวบรวม Lab ที่รันได้ของรายวิชา Cryptography: **W02–W06 และ W10–W15** ใช้คู่กับใบงานประจำสัปดาห์ ไม่ใช่เฉลยหรือใบงานทดแทน ส่วน W01 เป็นกิจกรรมแนวคิด, W07/W17 เป็นทบทวน, W08/W18 เป็นสอบ, W09 ไม่มีคาบ, W19 เป็นสอบซ่อมกลางภาค, W16 เป็น CryptoVault studio และ W20 เป็นคืนผล/สะท้อนการเรียนรู้ จึงไม่อยู่ใน 11 Lab ในรายการนี้

**กติกาส่งงานที่ใช้:** ส่งใบงาน PDF ทุกสัปดาห์ที่ [ส่งงานบนเว็บ](https://learn.zcr.ai/submit) ชื่อ `Wk<NN>_<StudentID>.pdf` ภายในวันอาทิตย์ 23:59 น. (เวลาไทย) ก่อนวันเรียนของสัปดาห์ถัดไป (กติกา KOSEN) เว้นแต่ผู้สอนประกาศเปลี่ยน วันที่แน่นอนดูได้ในอีเมลรหัสและโพสต์ของสัปดาห์นั้นใน Classroom ส่งช้าหักวันละ 10% ของคะแนนงานนั้น (เกินมาไม่ถึงวันนับเป็นหนึ่งวัน) จนเหลือ 0 เว็บรับงานส่งช้าได้อีก 10 วันหลังกำหนดส่ง การอัปโหลดหรือเปลี่ยนไฟล์หลังกำหนดส่งนับว่าส่งช้า เฉพาะ **W12** มีงานแก้โค้ดที่ต้อง commit/ส่งลิงก์ GitHub เพิ่ม หาก README เก่าระบุ GitHub หรือ Classroom ต่างจากหน้านี้ ให้ยึดหัวข้อ Weekly LAB ด้านบนและประกาศผู้สอน Google Classroom ใช้แจ้งข่าวและสรุปรายสัปดาห์เท่านั้น ไม่ต้องส่งงานที่นั่น ผู้สอนเก็บสำเนางานจากเว็บส่งงานไว้เป็นหลักฐานของรายวิชาเอง

### เตรียมเครื่องและวิธีใช้คำสั่ง

ติดตั้ง Docker Desktop หรือ Docker Engine พร้อม Compose v2 แล้วโหลดไฟล์ของ repository ตาม One-time setup ด้านบน (ZIP หรือ `git clone` ไม่ต้อง fork ยกเว้น W12 ซึ่งต้องใช้ Git และบัญชี GitHub) เปิด Docker ให้พร้อมก่อนเริ่ม **W02 และ W03 ไม่ต้องใช้ Python บนเครื่อง** เพราะสคริปต์รันใน container ส่วนสัปดาห์ที่สั่งให้รัน `python exploit.py` บนเครื่องต้องมี Python 3 ด้วย

จากโฟลเดอร์หลัก `security-cryptography` สร้าง Python environment **ครั้งเดียว** สำหรับสัปดาห์ที่รันสคริปต์บนเครื่อง (ข้ามได้ถ้าตอนนี้ทำแค่ W02–W03):

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests ecdsa
docker compose version
docker info
```

คำสั่งในคู่มือนี้ใช้ terminal แบบ bash/zsh บน macOS/Linux; บน Windows ใช้ WSL2 พร้อมเปิด Docker Desktop integration สำหรับ WSL หรือปรับคำสั่ง activate ให้ตรง shell ของตนเอง เมื่อเปิด terminal ใหม่ ให้กลับมาโฟลเดอร์ repo แล้ว `source .venv/bin/activate` อีกครั้ง ไม่ต้องสร้าง environment ใหม่

**ทุกชุดคำสั่งประจำสัปดาห์เริ่มจากโฟลเดอร์หลักของ repo** หากอยู่ใน `labs/weekNN-...` ของสัปดาห์ก่อน ให้ `cd ../..` ก่อนเลือกสัปดาห์ถัดไป W02 และ W03 รันสคริปต์ใน container ด้วย `docker compose exec` ส่วน Lab ที่ให้รัน `python exploit.py` สคริปต์รันบนเครื่องของนักศึกษา และ target รันใน Docker; ไม่ต้องติดตั้ง Flask หรือ bcrypt บนเครื่องเพื่อรันสคริปต์เหล่านี้

- **Vulnerable** คือโหมดสำหรับสังเกตปัญหา; **fixed** คือ reference สำหรับเปรียบเทียบผล ยังต้องอ่านข้อจำกัดของแต่ละ demo และอธิบายเหตุผลด้วยตนเอง
- `up -d` รันเบื้องหลัง; ดูความพร้อมด้วย `docker compose ps -a` และ `docker compose logs` การติดตั้ง dependency ใน container ครั้งแรกอาจใช้เวลา
- `logs -f` ติดตาม log ต่อเนื่อง กด **Ctrl-C เพื่อหยุดดู log เท่านั้น** container ยังอยู่ จึงเก็บหลักฐานเพิ่มได้ก่อน `down`
- Lab ที่มี Compose หลายไฟล์ให้รัน **ทีละโหมด** ตามใบงาน: W05 ต้อง `down` โหมดเดิมก่อนเริ่มโหมดใหม่ ส่วน W12, W13 และ W14 ทำต่อเนื่องได้ ไม่ต้อง `down` คั่น
- เก็บหลักฐานก่อน `down`; การเริ่มใหม่จะล้าง state ในหน่วยความจำ เช่นยอดถอนใน W11 ถ้าใช้ `grep -c` แล้วได้ `0` จะมี exit status 1 ตามปกติของ grep ไม่ใช่หลักฐานว่า Lab เสีย และต้องตรวจด้วยว่า client รันจบ/มี log สำเร็จหรือปฏิเสธตามคาด ไม่ใช่ยังไม่เริ่ม
- ใช้เฉพาะ target ที่จัดไว้ใน Lab ตาม [ETHICS.md](ETHICS.md)

### เช็กลิสต์ PDF ที่ใช้ทุกสัปดาห์

1. ชื่อ–รหัสนักศึกษา สัปดาห์ และวันที่ทำงาน
2. คำสั่งหรือ payload ที่ใช้จริง พร้อมผลจาก vulnerable และ fixed ตามใบงาน
3. ภาพหน้าจอหรือ log ที่แสดง flag/ผลลัพธ์ที่สัปดาห์นั้นกำหนด ไม่ใช้เพียงภาพว่า container เปิดอยู่
4. คำอธิบายผลด้วยคำของตนเอง: ทุกคนทำปฏิบัติร่วม 60 คะแนน แล้วทำเฉพาะส่วนที่ได้รับมอบหมาย — Conventional questions 40 หรือ AIR-Sec: Audit-the-AI 20 + EiPE 10 + Prompt Problem 10 ไม่ต้องทำสองรูปแบบรวมกัน **ดูรูปแบบของตนจากเลขท้ายรหัสนักศึกษา ซึ่งสลับทุกสัปดาห์ตั้งแต่ W03: ใน W01, W02, W04, W06, W10, W12, W14 ลงท้ายเลขคี่ทำ Conventional ลงท้ายเลขคู่ทำ AIR-Sec ส่วนใน W03, W05, W11, W13, W15 ลงท้ายเลขคี่ทำ AIR-Sec ลงท้ายเลขคู่ทำ Conventional** (0 นับเป็นเลขคู่) ให้ยึดตามใบงานของสัปดาห์นั้น และเขียนรูปแบบของตนในช่อง Group ของใบงาน รายการด้านล่างเป็นเช็กลิสต์หลักฐาน ไม่ใช่คำถามทั้งหมด
5. เปิดเผยการใช้ AI; viva ใช้ตรวจความเข้าใจภายใต้คะแนนส่วนเดิม ไม่มีคะแนนเพิ่มหรือเกณฑ์ตกอัตโนมัติ

ใช้ชื่อ–รหัสนักศึกษาใน PDF และแสดงคำสั่ง ผลรัน หรือภาพ/log ให้ทำซ้ำและอธิบายได้ทั้งสองรูปแบบ หากงานเฉพาะกำหนดให้ระบุพารามิเตอร์หรือหลักฐานที่ออกให้เฉพาะคน ให้แนบตามโจทย์นั้น ไม่บังคับ identity stamp หรือ flag ส่วนบุคคลกับทุกกิจกรรม Flag ให้บันทึกค่าจากการรันจริง; placeholder ไม่ใช่หลักฐานระบุตัวบุคคล


### ภาพรวมก่อนเริ่ม

| สัปดาห์ | Lab | สิ่งที่เก็บ | ช่องทางหลัก |
|---|---|---|---|
| W02 | Hash: MD5 เทียบ bcrypt | flag + หลักฐาน login/ผล crack | PDF |
| W03 | MACs: length extension เทียบ HMAC | flag + cookie/ผล reject | PDF |
| W04 | AES modes: CBC bit-flipping เทียบ GCM | flag + token/ผล reject | PDF |
| W05 | Key exchange: DH MITM เทียบ authenticated DH | log สองโหมด | PDF |
| W06 | AEAD: padding oracle เทียบ GCM | flag + plaintext/ผล oracle | PDF |
| W10 | Hybrid encryption: nonce ใหม่เทียบ nonce ซ้ำ | ผล `demo.py` สี่แบบ + สองบรรทัดโค้ด | PDF |
| W11 | ECDSA ลายเซ็นแฝด: ถอนซ้ำเทียบ low-S | flag + ผล `bank.py` | PDF |
| W12 | TLS certificate validation | log + โค้ด `alice_student.py` | PDF + GitHub |
| W13 | E2E encryption | server/client log สองโหมด | PDF |
| W14 | Authentication: password เทียบ challenge-response | log สองโหมด | PDF |
| W15 | PQC: Lamport one-time signature | flag + หลักฐานการใช้ key ซ้ำ | PDF |


## W02 — Hash: เดารหัสผ่านจาก MD5 และเทียบกับ bcrypt

**เรียนรู้อะไร:** ใช้รายการคำศัพท์ (wordlist) โจมตีไฟล์รหัสผ่านที่รั่วออกมาซึ่งเก็บเป็น MD5 โดยไม่มี salt แล้วใช้รหัสผ่านที่หาได้เข้าสู่ระบบ จากนั้นดูว่าวิธีเดียวกันใช้กับ bcrypt ไม่ได้ เพื่ออธิบายผลของ salt และการ hash ที่ช้า

เอกสาร: [README](labs/week02-hash/README.md) · [Worksheet](labs/week02-hash/worksheet.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์รันใน container จึงไม่ต้องลง Python บนเครื่อง

```bash
cd labs/week02-hash
docker compose up -d
docker compose logs vulnerable
docker compose exec vulnerable python crack.py
docker compose exec vulnerable python login.py sunshine2021
docker compose exec vulnerable python exploit.py
```

แอป vulnerable อยู่ที่ `http://localhost:8094` และ fixed อยู่ที่ `http://localhost:8095` ครั้งแรกต้องรอหลายนาที ให้ `docker compose logs vulnerable` ขึ้นบรรทัด `Running on http://127.0.0.1:8094` ก่อนรันสามคำสั่งหลัง (ถ้าใช้ Docker ไม่ได้ ใช้ <https://learn.zcr.ai/sim/hash-crack> แทน) เก็บหลักฐานให้ครบก่อนปิด:

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:**

- `crack.py` แสดงรหัสผ่านที่เดาได้ครบ 8 จาก 8 คนในเวลาน้อยกว่าหนึ่งวินาที
- `login.py` แสดงว่าเข้าสู่ระบบเป็น admin ได้และได้ flag ส่วนคำขอที่ไม่มี session cookie ถูกปฏิเสธด้วย `403`
- `exploit.py` ลงท้ายด้วยบรรทัด `PASS` สองบรรทัด: vulnerable ได้ flag และ fixed (bcrypt) ไม่เจอรหัสผ่านเลย

**หลักฐานส่งใน PDF** (ตรงกับใบตอบของสัปดาห์นี้):

- ผลของ `crack.py` และหนึ่งประโยคว่าทำไมจึงเร็ว
- ผลของ `login.py` (flag และบรรทัด `403`) และหนึ่งประโยคว่าทำไมคำขอที่สามถูกปฏิเสธ
- สองบรรทัด `PASS` ของ `exploit.py` และคำตอบข้อ a, b, c: ทำไมไฟล์ MD5 ทั้งไฟล์ถูกเดาพร้อมกัน, bcrypt เพิ่มอะไรสองอย่าง, และรหัสผ่านที่อยู่ใน wordlist ยังเดาได้ในที่สุดไหมและแพงตรงไหน

## W03 — MACs: Length extension และ HMAC

**เรียนรู้อะไร:** เห็นว่าลายเซ็นจับคุกกี้ที่แก้เองได้ แล้วรันสคริปต์ที่ให้มาเพื่อดูว่า MAC แบบ `SHA256(secret || message)` ถูกปลอมได้ และการปลอมแบบเดียวกันไม่ผ่าน HMAC-SHA256

เอกสาร: [README](labs/week03-macs/README.md) · [Worksheet](labs/week03-macs/worksheet.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์รันใน container จึงไม่ต้องลง Python บนเครื่อง ใช้ค่าตั้งต้นของ lab เพื่อให้ความยาว secret ตรงกับสมมติฐานของสคริปต์

```bash
cd labs/week03-macs
docker compose up -d
docker compose logs
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
```

vulnerable อยู่ที่ `http://localhost:8092` และ fixed อยู่ที่ `http://localhost:8093` รอจน log ขึ้น `Running on http://127.0.0.1:8092` และ `:8093` ครบทั้งสองบรรทัด เก็บหลักฐานให้ครบก่อนปิด:

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:** คุกกี้ที่แก้เองถูกปฏิเสธด้วย `bad signature` สคริปต์ทำให้ vulnerable ยอมรับและคืน flag ส่วน fixed ปฏิเสธด้วย HTTP `403`

**หลักฐานส่งใน PDF:**

- ค่า cookie `data`/`sig` และข้อความหลัง decode
- ผล `bad signature` จากคุกกี้ที่แก้เอง
- บรรทัด `PASS` ทั้งสองบรรทัด พร้อม flag
- บรรทัด `sig =` ของทั้งสองไฟล์ พร้อมอธิบายด้วยคำของตนเองว่าทำไม HMAC จึงหยุดการปลอมนี้

## W04 — AES Modes: CBC เทียบกับ GCM

**เรียนรู้อะไร:** เห็นว่าโทเค็นที่เข้ารหัสด้วย CBC ถูกแก้ได้โดยไม่รู้กุญแจและเซิร์ฟเวอร์ไม่รู้ตัว รันสคริปต์ที่ให้มาเพื่อเปลี่ยนสิทธิ์ guest เป็น admin แล้วดูว่า GCM ปฏิเสธโทเค็นที่ถูกแก้ เพื่ออธิบายว่าทำไมการเข้ารหัสอย่างเดียวไม่พอและ tag ช่วยอย่างไร

เอกสาร: [README](labs/week04-aes-modes/README.md) · [Worksheet](labs/week04-aes-modes/worksheet.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์รันใน container จึงไม่ต้องลง Python บนเครื่อง

```bash
cd labs/week04-aes-modes
docker compose up -d
docker compose logs | grep "Running on"
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
```

vulnerable อยู่ที่ `http://localhost:8096` และ fixed อยู่ที่ `http://localhost:8097` รอจน log ขึ้น `Running on http://127.0.0.1:8096` และ `:8097` ครบทั้งสองบรรทัด ส่วนคำสั่ง `curl` ของขั้น login, whoami และการแก้โทเค็นอยู่ในใบงานทีละขั้น เก็บหลักฐานให้ครบก่อนปิด:

Windows: ใช้ `docker compose logs | findstr /C:"Running on"` แทน `grep` และใช้ `curl.exe` แทน `curl` ในใบงาน ทุกครั้งที่เปิด lab ต้องต่ออินเทอร์เน็ต เพราะ container ติดตั้งแพ็กเกจใหม่ทุกครั้งที่เริ่ม ถ้ารอเกิน 2 นาทีแล้วไม่ขึ้น ให้พิมพ์ `docker compose ps -a` และ `docker compose logs` แล้ว screenshot ให้อาจารย์ดู

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:** `/whoami` ของโทเค็น CBC ตอบ `guest` แม้เปลี่ยนตัวอักษรแรกของโทเค็น สคริปต์ทำให้ vulnerable เห็นสิทธิ์เป็น `admin` และคืน flag ส่วน fixed (GCM) ปฏิเสธโทเค็นที่ถูกแก้ด้วย `invalid or tampered token` (HTTP `403`) และไม่ให้ flag

**หลักฐานส่งใน PDF:**

- โทเค็น CBC ของตนเองและผล `/whoami` ก่อนแก้ กับผลหลังเปลี่ยนตัวอักษรแรก
- ผลสคริปต์: บรรทัด `/whoami` ก่อนและหลังแก้ และบรรทัด `PASS` แรกพร้อม flag
- ผล GCM ปฏิเสธโทเค็นที่เปลี่ยนตัวอักษรแรก และบรรทัด `PASS` ที่สอง
- บรรทัดโค้ดที่ใช้ `modes.CBC` และ `AESGCM` พร้อมอธิบายด้วยคำของตนเองว่าทำไม CBC ยอมรับโทเค็นที่ถูกแก้ แต่ GCM ปฏิเสธ

## W05 — Key Exchanges: MITM ต่อ Diffie–Hellman

**เรียนรู้อะไร:** สังเกต relay ทำ DH แยกกับ Alice และ Bob เพื่ออ่านและส่งต่อข้อความ เปรียบเทียบกับโหมดที่ Alice/Bob ตรวจ HMAC ของ public key ก่อนสร้าง session key ส่วน small-subgroup attack เป็นหัวข้ออ่านเพิ่มเติม ไม่มีคะแนนและไม่ใช่การโจมตีที่ demo นี้รัน

เอกสาร: [README](labs/week05-key-exchanges/README.md) · [Worksheet](labs/week05-key-exchanges/worksheet.md)

**เตรียมก่อนเรียน:** เปิด Docker Desktop ให้ขึ้น **Engine running** แล้วเปิด Terminal/PowerShell ในโฟลเดอร์ `labs/week05-key-exchanges` ตามขั้นตอน Windows/Mac ในใบงาน ใช้ Docker ทั้งหมด ไม่ต้องรัน Python client บนเครื่อง และไม่มีพอร์ตที่เปิดให้เข้าผ่าน `localhost` เริ่มจาก vulnerable mode:

```bash
docker compose -f docker-compose.vulnerable.yml up --build
```

เมื่อเห็น log ครบ ให้เก็บหลักฐาน vulnerable ก่อน กด **Ctrl-C** เพื่อหยุดบริการ แล้วปิดชุดนี้ก่อนเริ่ม fixed:

```bash
docker compose -f docker-compose.vulnerable.yml down
docker compose -f docker-compose.fixed.yml up --build
```

เมื่อเห็นผลของทั้ง Alice และ Bob ให้เก็บหลักฐาน กด **Ctrl-C** แล้วตรวจและเก็บหลักฐานคำสั่งต่อไปนี้ **ก่อน** `down`:

```sh
docker compose -f docker-compose.fixed.yml logs | grep -c "RELAY INTERCEPTED"
```

บน Windows PowerShell ใช้คำสั่งนี้แทน:

```powershell
(docker compose -f docker-compose.fixed.yml logs | Select-String -SimpleMatch "RELAY INTERCEPTED" | Measure-Object).Count
```

ต้องพิมพ์ `0` เมื่อไม่มีบรรทัดดังกล่าว ทั้งนี้ `grep -c` บน Mac/Linux คืน exit code `1` เมื่อไม่พบข้อความ แม้พิมพ์ `0` ซึ่งเป็นพฤติกรรมปกติสำหรับการตรวจนี้ หลังเก็บหลักฐานทั้งหมดแล้วจึงปิด:

```bash
docker compose -f docker-compose.fixed.yml down
```

**ผลที่ต้องตรวจ:** vulnerable มี log `RELAY: completed independent DH handshake...` สองครั้งก่อน `RELAY INTERCEPTED: ...` และ Bob ได้ข้อความเดียวกัน ส่วน fixed ต้องมี `AUTH FAILED - ABORTING` จาก **ทั้ง Alice และ Bob** ไม่มี `RELAY INTERCEPTED` และการนับข้างต้นได้ `0` การที่ Alice/Bob จบด้วย nonzero ใน fixed mode เป็นผลที่คาดหวังจากการปฏิเสธ MITM

**หลักฐานส่งใน PDF:**

- log vulnerable แบบเห็นลำดับ handshake ทั้งสอง การดักอ่านข้อความ และข้อความที่ Bob ได้รับ พร้อมคำสั่งและบริบทที่ทำซ้ำได้
- คำอธิบายหนึ่งบรรทัดตามโจทย์ว่า relay ต้องทำสอง handshake เพราะอะไร
- log fixed ที่เห็นการปฏิเสธจาก Alice และ Bob พร้อมผลนับ `RELAY INTERCEPTED` ที่พิมพ์ `0`
- ส่วนเฉพาะรูปแบบที่ได้รับมอบหมาย: Conventional ตอบ Q1–Q4 รวม 40 คะแนน; AIR-Sec ส่ง Audit-the-AI 20, EiPE อธิบาย relay ที่ถือสอง secret 10, และ Prompt Problem 10 พร้อม prompt/คำตอบ AI เต็มฉบับ/คำวิจารณ์ตามใบงาน ทั้งสองแบบส่งปฏิบัติร่วม 60 คะแนน

สัปดาห์นี้ส่ง **หลักฐาน log แทน flag** ไม่ต้องสร้างหรือแก้โค้ด fixed เอง บริการทั้งหมดสื่อสารใน Docker network

## W06 — AEAD: Padding oracle เทียบกับ AES-GCM

**เรียนรู้อะไร:** เห็นว่าเซิร์ฟเวอร์ CBC ที่ไม่เคยบอกข้อความลับ ก็ยังหลุดข้อมูลผ่านคำตอบสองแบบ (`200` กับ `403`) รันสคริปต์ที่ให้มาเพื่ออ่านข้อความลับโดยไม่มีกุญแจ แล้วดูว่า GCM ตอบเหมือนเดิมทุกกรณีจึงไม่หลุดอะไร เพื่ออธิบายว่า tag ที่ตรวจก่อนและคำตอบเดียวกันทุกครั้งช่วยอย่างไร

เอกสาร: [README](labs/week06-aead/README.md) · [Worksheet](labs/week06-aead/worksheet.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์รันใน container จึงไม่ต้องลง Python บนเครื่อง

```bash
cd labs/week06-aead
docker compose up -d
docker compose logs | grep "Running on"
docker compose exec vulnerable python ask.py vuln end
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
```

vulnerable อยู่ที่ `http://localhost:8098` และ fixed อยู่ที่ `http://localhost:8099` รอจน log ขึ้น `Running on http://127.0.0.1:8098` และ `:8099` ครบทั้งสองบรรทัด ส่วนคำสั่ง `ask.py` ที่เหลืออยู่ในใบงานทีละขั้น เก็บหลักฐานให้ครบก่อนปิด:

Windows: ใช้ `docker compose logs | findstr /C:"Running on"` แทน `grep` และใช้ `curl.exe` แทน `curl` ในใบงาน ทุกครั้งที่เปิด lab ต้องต่ออินเทอร์เน็ต เพราะ container ติดตั้งแพ็กเกจใหม่ทุกครั้งที่เริ่ม ถ้ารอเกิน 2 นาทีแล้วไม่ขึ้น ให้พิมพ์ `docker compose ps -a` และ `docker compose logs` แล้ว screenshot ให้อาจารย์ดู

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:** เซิร์ฟเวอร์ CBC ตอบ `200 ok` เมื่อไม่แก้ และเมื่อแก้ตัวอักษรแรก แต่ตอบ `403 bad padding` เมื่อแก้ตัวอักษรใกล้ท้าย สคริปต์อ่านข้อความลับจากคำตอบเหล่านี้และพิมพ์ flag ส่วนเซิร์ฟเวอร์ GCM ตอบ `200` เมื่อไม่แก้ และ `403 decryption failed` ทุกครั้งที่แก้ ไม่ว่าแก้ตรงไหน สคริปต์จึงไม่ได้สัญญาณและกู้ข้อความไม่ได้

**หลักฐานส่งใน PDF:**

- สี่บรรทัดจาก `ask.py vuln start` และ `vuln end` (คำตอบ `200` และ `403`)
- เจ็ดบรรทัดจาก `exploit.py`: ข้อความที่อ่านได้ทีละบล็อก บรรทัด `Recovered plaintext` บรรทัด `PASS` แรกพร้อม flag และสองบรรทัดของ GCM
- บรรทัด `answer:` ของ `ask.py fixed original`, `fixed start`, `fixed end`
- บรรทัดโค้ดที่ใช้ `pkcs7_valid(plaintext)` และ `_aesgcm.decrypt` พร้อมอธิบายด้วยคำของตนเองว่าทำไมคำตอบ `200` / `403` ของ CBC หลุดข้อมูล แต่ GCM ไม่หลุด

## W10 — Hybrid encryption: nonce ใหม่เทียบ nonce ซ้ำ

**เรียนรู้อะไร:** เห็น Bob ส่งข้อความหา Alice ด้วย hybrid encryption (RSA ล็อกกุญแจ AES แล้ว AES-GCM เข้ารหัสข้อความ) แล้วเห็นว่าถ้า Bob ใช้ nonce ซ้ำ Eve ที่ดักฟังอ่านข้อความลับได้โดยไม่มีกุญแจ แต่ถ้า nonce ใหม่ทุกข้อความ Eve อ่านไม่ออก

เอกสาร: [README](labs/week10-hybrid-encryption/README.md) · [Worksheet](labs/week10-hybrid-encryption/worksheet.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์รันใน container

```bash
cd labs/week10-hybrid-encryption
docker compose up -d
docker compose logs | grep "lab ready"
docker compose exec lab python demo.py good
docker compose exec lab python demo.py reuse
docker compose exec lab python demo.py attack reuse
docker compose exec lab python demo.py attack good
```

Windows: ใช้ `docker compose logs | findstr /C:"lab ready"` แทน `grep` ทุกครั้งที่เปิด lab ต้องต่ออินเทอร์เน็ต ไม่มีพอร์ตที่เปิดออกนอกเครื่อง

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:** แบบ `good` ได้ `nonces equal? NO` และ Eve ได้ `nothing readable` แบบ `reuse` ได้ `nonces equal? YES` และ Eve อ่านข้อความที่สองได้ (`Secret: FLAG{same_nonce_leaks_it}`) ค่า nonce เป็นเลขสุ่ม ไม่เหมือนกันทุกเครื่อง เป็นเรื่องปกติ

**หลักฐานส่งใน PDF:** สี่บรรทัดจาก `demo.py good`, ห้าบรรทัดจาก `reuse` กับ `attack reuse`, สามบรรทัดจาก `attack good`, สองบรรทัดโค้ด `nonces = ` และคำตอบสั้น ๆ ด้วยคำของตนเองว่าทำไม nonce ซ้ำจึงอันตราย

## W11 — Signatures: ลายเซ็นแฝด `(r, n−s)` ถอนเงินซ้ำ

**ทำอะไร:** ทดลองว่าลายเซ็น ECDSA มี "ลายเซ็นแฝด" ที่ใช้ได้เหมือนกัน และธนาคารจำลองที่ใช้ hash ของลายเซ็นเป็นเลขรายการจะจ่ายซ้ำ แล้วเปรียบเทียบกับธนาคารที่ปฏิเสธ high-S ส่วน ZKP (Schnorr) เป็นกิจกรรมอธิบายในใบงาน

[อ่านใบงาน W11](labs/week11-signatures-zkp/worksheet.md) · [README W11](labs/week11-signatures-zkp/README.md)

**คำสั่งรันจาก repo root:** ต้องมี Docker เท่านั้น สคริปต์ `bank.py` รันใน container ทำให้ไม่ต้องลง Python และไม่ต้องใช้ `curl`

```bash
cd labs/week11-signatures-zkp
docker compose up -d
docker compose logs | grep "Running on"
docker compose exec vulnerable python bank.py vuln sign
docker compose exec vulnerable python bank.py vuln pay original
docker compose exec vulnerable python bank.py vuln pay original
docker compose exec vulnerable python bank.py vuln pay twin
docker compose exec vulnerable python bank.py fixed sign
docker compose exec vulnerable python bank.py fixed pay original
docker compose exec vulnerable python bank.py fixed pay twin
```

Vulnerable ใช้ `localhost:8102`; fixed ใช้ `localhost:8103` ทำทุกขั้นต่อเนื่องโดยไม่เปิด lab ใหม่คั่นกลาง เพราะยอดถอนและกุญแจจะถูกรีเซ็ต Windows: ใช้ `docker compose logs | findstr /C:"Running on"` แทน `grep` ทุกครั้งที่เปิด lab ต้องต่ออินเทอร์เน็ต

```bash
docker compose down
cd ../..
```

**ผลที่ต้องตรวจ:** `vuln pay original` ครั้งแรกได้ `200` ยอดรวม `100`, ส่งซ้ำได้ `409`, `vuln pay twin` ได้ `200` ยอดรวม `200` พร้อม `double_spend_detected` และ flag ส่วน `fixed pay original` ได้ `200` ยอดรวม `100` และ `fixed pay twin` ได้ `403`

**หลักฐานส่งใน PDF:** สามบรรทัดจาก `vuln sign`, สามบรรทัด `answer:` ของ `vuln pay`, สองบรรทัด `answer:` ของ `fixed pay`, สองบรรทัดโค้ด `is_low_s` และคำตอบสั้น ๆ ด้วยคำของตนเอง

**ขอบเขตที่ต้องอธิบาย:** low-S กัน**ลายเซ็นแฝดคู่นี้** แต่ไม่ได้ทำให้ข้อความกับ key หนึ่งคู่มีลายเซ็นที่ถูกต้องได้เพียงค่าเดียว เลขรายการจึงควรมาจากข้อความที่เซ็น ไม่ใช่จากลายเซ็น

## W12 — Secure Transport / TLS

**ทำอะไร:** เปรียบเทียบ client ที่ยอมรับ certificate ของผู้แอบอ้าง กับ client ที่ตรวจ trust chain และ hostname แล้วเติมฟังก์ชันตรวจ certificate ของตนเอง นี่คือสัปดาห์เดียวในคู่มือนี้ที่ต้องส่งโค้ดแก้จริง

[อ่านใบงาน W12](labs/week12-secure-transport/worksheet.md) · [README W12](labs/week12-secure-transport/README.md)

**รันจาก repo root (ต่อเนื่องกัน ไม่ต้องปิดคั่น):**

```bash
cd labs/week12-secure-transport
docker compose -f docker-compose.vulnerable.yml build
docker compose -f docker-compose.vulnerable.yml run --rm alice
docker compose -f docker-compose.vulnerable.yml logs mitm
docker compose -f docker-compose.fixed.yml run --rm alice
docker compose -f docker-compose.fixed.yml logs mitm
```

**งานโค้ด:** สร้าง branch `wk12` ใน fork ของตนเอง แล้วแก้ `build_client_context()` ใน `alice_student.py` (3 บรรทัด ดูตัวอย่างบรรทัดที่ถูกในใบงานขั้นที่ 8) จากนั้นทดสอบกับผู้แอบอ้างและกับ Bob ตัวจริง แล้วบันทึก commit:

```bash
git switch -c wk12
# แก้ alice_student.py ด้วย editor แล้วกดบันทึกก่อนรันชุดนี้
docker compose -f docker-compose.student-task.yml run --rm --build alice
docker compose -f docker-compose.student-task.yml up -d bob
docker compose -f docker-compose.student-task.yml run --rm --no-deps -e PEER_HOST=bob alice
# เก็บหลักฐานทั้งสองผลก่อนล้าง demo certificates
docker compose -f docker-compose.vulnerable.yml down -v
docker compose -f docker-compose.fixed.yml down -v
docker compose -f docker-compose.student-task.yml down -v
git add alice_student.py
git commit -m "Complete W12 certificate validation"
git rev-parse HEAD
git push -u origin wk12
```

ถ้ามี branch `wk12` อยู่แล้ว ใช้ `git switch wk12` แทนการสร้างซ้ำ เปิด PR หรือแนบ commit link ตาม Weekly LAB ด้านบน `down -v` ในชุดนี้ลบ volume certificate ที่สร้างสำหรับ Lab เพื่อไม่ให้ certificate เก่าค้างข้ามโหมด เก็บหลักฐานก่อนลบเสมอ

**ตรวจผลและส่ง:** PDF ต้องมี vulnerable log `MITM INTERCEPTED:` ที่อ่านข้อความได้, fixed/student log `CERT VERIFICATION FAILED - ABORTING` พร้อมเหตุผล certificate ไม่ได้รับความเชื่อถือ (และ log ของ Eve ใน fixed ที่เขียนว่า `intercepted NOTHING`), ผลทดสอบกับ Bob ตัวจริงที่ขึ้น `TLS handshake succeeded`, คำอธิบายว่า encryption อย่างเดียวไม่ยืนยันตัวตน server และ ฟังก์ชัน `build_client_context()` ที่แก้แล้ว (Step 8) ใส่ commit hash และลิงก์ PR/commit ของ `alice_student.py` ใน PDF ด้วย

TLS port `8443` อยู่ภายใน Docker network ไม่ต้องเปิด browser ที่ port นี้บนเครื่อง การที่ client ออกด้วย exit 1 หลังปฏิเสธ certificate เป็นผลที่คาดหมาย ต้องดูข้อความปฏิเสธที่ระบุไว้ ไม่ใช่ยอมรับ Python traceback หรือปิด validation เพื่อให้ login ผ่าน

## W13 — End-to-End Encryption

**ทำอะไร:** สังเกตว่า provider เห็น plaintext เมื่อใด แล้วเปรียบเทียบการเข้ารหัสฝั่ง client ซึ่งทำให้ server เห็น ciphertext ขณะที่ Bob ถอดข้อความได้

[อ่านใบงาน W13](labs/week13-e2e-encryption/worksheet.md) · [README W13](labs/week13-e2e-encryption/README.md)

**รันจาก repo root:** ต้องมี Docker เท่านั้น ไม่ต้องเขียนโค้ด ทำต่อเนื่องกันได้โดยไม่ต้อง `down` คั่นกลาง

```bash
cd labs/week13-e2e-encryption
docker compose -f docker-compose.vulnerable.yml build
docker compose -f docker-compose.vulnerable.yml up -d --build
docker compose -f docker-compose.vulnerable.yml logs server
docker compose -f docker-compose.vulnerable.yml logs bob
docker compose -f docker-compose.fixed.yml up -d --build
docker compose -f docker-compose.fixed.yml logs server
docker compose -f docker-compose.fixed.yml logs bob
docker compose -f docker-compose.fixed.yml run --rm --entrypoint grep alice -n "payload = " alice.py
docker compose -f docker-compose.vulnerable.yml down
docker compose -f docker-compose.fixed.yml down
```

**ตรวจผลและส่งใน PDF:** vulnerable มี `SERVER SAW:` เป็นข้อความอ่านได้และ `BOB RECEIVED:`; fixed มี `SERVER SAW:` เป็น ciphertext/base64 แต่ `BOB DECRYPTED:` อ่านข้อความเดิมได้ ตรวจ **server log เท่านั้น** ว่าไม่มี secret ที่อ่านได้ พร้อมอธิบายว่าใครถือ key และใครเห็น plaintext ในแต่ละโหมด คำสั่ง `logs` นี้ใช้ได้ทั้ง Terminal และ PowerShell; ผลรันสมมติว่า Alice ได้ public key ของ Bob จริง ไม่ได้พิสูจน์การป้องกัน server ที่สับเปลี่ยน key

บริการใช้ port `8080` ภายใน Docker ไม่มี host port ให้เปิด browser Demo นี้จำลองขอบเขต TLS-only เทียบ E2EE โดยไม่ได้เปิด TLS จริง และยังเชื่อถือ public key ที่ server ส่งให้ Alice จึงต้องแยกคำถามเรื่องความถูกต้องของ public key ออกจากการซ่อนข้อความใน log

## W14 — User Authentication

**ทำอะไร:** เปรียบเทียบการส่ง password ตรง ๆ กับ simplified challenge-response ที่ส่ง nonce/proof แล้วอภิปรายทางเลือก authentication ในใบงาน ได้แก่ PAKE, TOTP, FIDO2/WebAuthn และ SSO

**ไม่ต้องมีอุปกรณ์ FIDO สำหรับรัน Lab นี้** FIDO2/WebAuthn เป็นหนึ่งหัวข้อเปรียบเทียบ ตัว demo หลักรัน client/server ใน Docker

[อ่านใบงาน W14](labs/week14-authentication/worksheet.md) · [README W14](labs/week14-authentication/README.md)

**รันจาก repo root:** ต้องมี Docker เท่านั้น ไม่ต้องเขียนโค้ด ทำต่อเนื่องกันได้โดยไม่ต้อง `down` คั่นกลาง (สองโหมดอยู่ใน project เดียวกัน ใช้ `down` ครั้งเดียวตอนจบ)

```bash
cd labs/week14-authentication
docker compose -f docker-compose.vulnerable.yml build
docker compose -f docker-compose.vulnerable.yml up -d --build
docker compose -f docker-compose.vulnerable.yml logs server
docker compose -f docker-compose.vulnerable.yml logs client
docker compose -f docker-compose.fixed.yml up -d --build
docker compose -f docker-compose.fixed.yml logs server
docker compose -f docker-compose.fixed.yml logs client
docker compose -f docker-compose.fixed.yml run --rm --entrypoint grep client -n "USERNAME," client.py
docker compose -f docker-compose.fixed.yml down
```

**ตรวจผลและส่งใน PDF:** vulnerable มี `SERVER SAW PASSWORD:` และ `LOGIN OK`; fixed มี `SERVER SAW: nonce=... proof=...` ใน server log และ `LOGIN OK` ใน client log พร้อมระบุว่าไม่พบ password และ `SERVER SAW PASSWORD` ใน server log ของรอบ fixed และคัดลอกสองบรรทัดใน `client.py` ที่ต่างกัน (บรรทัดที่ส่ง password กับบรรทัดที่ส่ง nonce/proof) คำสั่งใช้ได้ทั้ง Mac Terminal และ Windows PowerShell อธิบายว่า password อยู่ฝั่งใด ข้อมูลใดเดินทางผ่าน network และใครเห็นอะไร

โหมด fixed นี้แสดงเพียงว่า **ไม่ได้ส่ง password ตรง ๆ** ไม่ใช่ PAKE สมบูรณ์ และการไม่เห็น password ตัวอักษรใน log ไม่ได้พิสูจน์ว่าผู้ถือ transcript เดารหัสผ่านแบบ offline ไม่ได้ หลีกเลี่ยงการสรุปเกินขอบเขตของ demo บริการใช้ port `8080` ภายใน Docker ไม่มี host port

## W15 — Post-Quantum Cryptography / Lamport OTS

**ทำอะไร:** สังเกตความเสียหายจากใช้ Lamport one-time signing key ซ้ำ แล้วเปรียบเทียบ reference ที่ยอมให้เซ็นเพียงครั้งเดียว เชื่อมผลกับแนวคิด hash-based signatures และ crypto-agility

[อ่านใบงาน W15](labs/week15-pqc/worksheet.md) · [README W15](labs/week15-pqc/README.md)

**รันจาก repo root:** ต้องมี Docker เท่านั้น ไม่ต้องใช้ Python หรือ curl บนเครื่อง คำสั่งทั้งหมดอยู่ในใบตอบของแต่ละฟอร์ม:

```bash
cd labs/week15-pqc
docker compose up -d
docker compose logs | grep "Running on"
docker compose exec vulnerable python lamport.py sign 00000000
docker compose exec vulnerable python lamport.py sign ffffffff
docker compose exec vulnerable python lamport.py both 0
docker compose exec vulnerable python lamport.py forge
docker compose exec -e FIXED_HOST=fixed vulnerable python exploit.py
# เก็บผลและทำใบงานก่อนหยุด
docker compose down
```

Vulnerable ใช้ `localhost:8100`; fixed ใช้ `localhost:8101` รอจน log ขึ้น `Running on http://127.0.0.1:8100` และ `:8101` ครบทั้งสองบรรทัดก่อนพิมพ์คำสั่ง `lamport.py` (ถ้ายังไม่ครบ รอ 30 วินาทีแล้วพิมพ์คำสั่ง `logs` อีกครั้ง) Windows: ใช้ `docker compose logs | findstr /C:"Running on"` แทน `grep`

**ตรวจผลและส่งใน PDF:** flag ที่ได้จริง, preimages ทั้งสองค่าของอย่างน้อยหนึ่ง bit พร้อมตรวจ SHA-256 เทียบ public key ตามใบงาน, คำสั่งและผล `/admin`, หลักฐาน fixed ปฏิเสธการเซ็นครั้งที่สองด้วย 403 และคำอธิบายว่าเหตุใดคำว่า one-time จึงเป็นข้อกำหนดของ scheme

**ทางเลือก HNDL:** ภายใน `labs/week15-pqc/hndl/` มี companion Lab เรื่อง harvest-now-decrypt-later สำหรับฝึกเพิ่มเติมหลังงาน Lamport หลัก ไม่เพิ่มคะแนนและไม่ใช้แทนงาน Lamport

```bash
# เริ่มจาก repo root
cd labs/week15-pqc/hndl
docker compose up -d
python -m pip install -r requirements.txt
python exploit.py
# เก็บ capture/ผลเปรียบเทียบตามใบงาน HNDL ก่อนหยุด
docker compose down
```

อ่าน README/worksheet ในโฟลเดอร์ HNDL ก่อนทำ ใช้ ports `8120/8121`; tiny RSA จำลองการที่ classical KEM ถูกทำลายในภายหลัง ไม่ได้รัน Shor จริง ส่ง capture, ผล classical เทียบ hybrid และคำอธิบายตามใบงานเมื่อได้รับมอบหมาย

### ก่อนกดส่ง

ตรวจว่า PDF มีหลักฐานตามสัปดาห์นั้นครบ มีคำสั่ง/ผลและบริบทที่ทำซ้ำได้ อธิบาย vulnerable/fixed และข้อจำกัดด้วยตนเอง ทำปฏิบัติร่วม 60 และส่วนเฉพาะรูปแบบ 40 ที่ได้รับมอบหมายครบ ใส่ AI disclosure และใช้ชื่อไฟล์ `Wk<NN>_<StudentID>.pdf` สำหรับ W12 ตรวจเพิ่มว่าลิงก์ commit/PR เปิดได้และตรงกับโค้ดที่ทดสอบ แล้วส่งที่ [learn.zcr.ai/submit](https://learn.zcr.ai/submit) ด้วย submission code ในอีเมล `[02005104 Crypto]` ของตนเอง


---

## QUIZ — how it works
- **On the course platform:** go to **`learn.zcr.ai/quiz`** and enter the **one-time quiz code**
  the instructor gives you. The code is yours alone and works once.
- **Weekly quiz:** a short **~10-min quiz at the start of teaching weeks after W1 orientation** (6 Q: 5 MCQ + 1 short, **individual**). Low-stakes — the **lowest 1–2 are dropped**.
- **Cumulative review quizzes:** two bigger 25-pt quizzes in the **review weeks** (W7 pre-midterm, W17 pre-final).
- No separate file to submit — the quiz **is** the submission. Questions come one at a time and
  the quiz only moves forward, so answer each one before you continue.

---

## EXAMS

Every exam is individual and fits its sitting. The midterm is a written exam only: the Week 9
practical was cancelled (13 December 2026). The W19 make-up sitting is individual too.

| Exam | Covers | Time, weight and hand-in |
|---|---|---|
| W8 Midterm written | W1–6 | Monday 28 December 2026, 14:00–15:30, rooms C4/1 and C4/2; 80 minutes of writing, closed book; 20 course points; answers written on the printed paper |
| W18 Final written | Cumulative, emphasis W10–16 | 90-minute paper + 10-minute administration; 25 course points; paper or instructor-assigned quiz |
| W19 Make-up exam | Midterm written (W8) only | Make-up sitting for the midterm written exam (20 course points); eligibility and format announced by the instructor; adds no new marks |

Midterm totals 20 and final totals 25 course points (all in the W18 written exam). Project Q&A is in W16/W20; it does not share
the W19 make-up sitting.

## TERM PROJECT — CryptoVault

- Teams of 3; teams of 2 where necessary for class enrolment. Project weight: **15%**.
- Use [project/REPORT-TEMPLATE.md](project/REPORT-TEMPLATE.md), export the report to PDF and submit
  through the course platform. Link the team's GitHub code, design and self-audit.
- Milestones: W10 team (Mon 11 Jan) → W11 design page on paper (Mon 18 Jan) → W14 own notes lock and open, KDF+AEAD (Mon 8 Feb) →
  W16 studio (Wed 24 Feb). These are for feedback and add no separate marks.
- Submit the final report/code and a **video of at most 5 minutes before W18** (Sunday 7 March 2027, 23:59 ICT). Put the video link
  (unlisted YouTube, or Google Drive viewable by anyone with the link) in the report PDF. Project clarification
  takes place in W16/W20; no live project demonstration is added to the W19 make-up sitting.
- The existing optional crypto-agility bonus is +5 raw points capped at 100. HNDL is optional and
  adds no new mandatory marks. See [project/README.md](project/README.md) for the full rubric.
- Each member sends their own peer-contribution ratings as a **private comment** on the
  “CryptoVault — Private Peer Contribution Ratings” assignment in Classroom, not in the shared
  report or a class comment.
  The published scale and individual-score formula are in [project/README.md](project/README.md).

---

## Rules for every submission
- **Name + Student ID** on every file; teamwork only where stated (worksheets/quizzes/written exams and the W19 make-up are individual; CryptoVault is team-graded with peer-contribution scaling — see `project/README.md`).
- **AI-tool disclosure:** state how you used any AI tool (search, code, translate) — a section is built into the worksheet/report.
- **Late:** −10% of the item's score for each day late (a part day counts as a day), down to 0 (see `syllabus.md`); submit what you have.

---

## Academic Integrity & Anti-Cheating

Submit your own evidence and reasoning. Discussing concepts and helping a classmate debug their
own setup are allowed. Disclose AI assistance; do not submit another student's answers, code,
screenshots or flags as your own. Team work is allowed only for the project.

Name and Student ID belong on every PDF. Include commands/results and enough context to reproduce
the required task. Task-specific issued flags/parameters apply only when actually assigned;
automatic personalized flags, screenshot stamps and code-similarity enforcement are not assumed
for every activity. W12's code must be attributable to the student's own fork/commit.

The instructor may ask you to reproduce or explain a result. Such checks verify the submitted
work within its existing rubric, with no additional viva score or automatic fail gate.
Violations follow [ETHICS.md](ETHICS.md) and KOSEN's academic-integrity process.
