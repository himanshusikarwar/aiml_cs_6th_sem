# Cryptography & System Security — MU Sem 6 AIML (CSC603)

> **Paper pattern:** 80 marks, 3 hrs. Q1 compulsory (5×4m, attempt any 4). Attempt any 3 of Q2–Q6 (20m each, often 10+10 or 5+5+5+5).
> **This file has:** Syllabus map + **25+** main questions (with sub-parts) + 12+ worked numericals (classical, RSA, DH) + diagrams + cheat sheet. **Use official MU Rev-2019 'C' Scheme for exact module titles if an examiner is picky.**

**Honest disclosure:** Not sourced from behind-paywall PYQ PDFs. Patterns are aligned to MU C-Scheme crypto papers (classical ciphers, RSA, DES/AES concepts, system security) that repeat year after year.

---

## 0. Paper Pattern & How to Score Full Marks

| Area | Tactic |
|---|---|
| **Q1 (20m)** | Usually mixes *one* classical/number-theory nibble + definitions (CIA, firewall types). Answer 4/5: pick strengths first. |
| **Q2–Q6** | At least **one 10m numerical** in most papers: RSA, Hill, Caesar/Vigenere, or DH. Always: **formula → substitution → mod arithmetic steps**. |
| **Descriptive 10m** | Kerberos, DES vs AES, Block modes, Digital signatures, IDS—use **block diagram + numbered steps + one example**. |
| **Step marks** | Even if the final `mod n` is wrong, intermediate tables (Hill inverse, ϕ(n) calculation) often carry 40–50% of marks. |

**Answer skeleton (examiners expect this order):** Definition → **Diagram/Algorithm box** → step-by-step working → small example → limitations / countermeasure (conclusion).

---

## 1. Syllabus Snapshot (module-wise weightage — typical MU alignment)

> Hours distribution varies slightly by release; the **topics** below are what you must be able to explain and compute.

| Module | Topic focus | Hours (typical) | Typical paper weight |
|---|---|---:|---|
| 1 | Security concepts, goals, OSI security services, attacks | 4 | 4–8 |
| 2 | **Classical ciphers** (Caesar, Playfair, Hill, Vigenere), cryptanalysis | 6 | 10–20 (numerical!) |
| 3 | **DES**, **AES** (high-level), Feistel, product cipher, **modes of operation** | 6 | 10–15 |
| 4 | **Public-key**: RSA, **Diffie–Hellman**, number theory, hashing (**SHA**), **digital signatures**, MAC | 8 | 15–25 (numerical!) |
| 5 | Key management, **KDC**, **Kerberos** v4 idea, PGP, PKI/CA, certificates | 6 | 5–10 |
| 6 | **Firewalls**, **IDS/IPS**, malware, access control, **Web/app attacks** (e.g. **SQLi**, **buffer overflow**), email security (overview) | 4 | 10–15 |

### “Every year” list (roughly 45+ marks if you own these)

1. **CIA** + 2 extra goals (e.g. Authentication, Non-repudiation) — `[4m]` `[HOT]`
2. **Caesar** or **Vigenere** encrypt/decrypt (small) — `[5-10m]` `[NUM]`
3. **Hill cipher 2×2** + inverse mod 26 — `[10m]` `[HOT]`
4. **Playfair** construct digraphs + encrypt a short phrase — `[5-10m]`
5. **DES**: Feistel, 16 rounds, key length / subkey idea — `[10m]`
6. **AES**: not full round math; **SubBytes, ShiftRows, MixColumns, AddRoundKey** — `[10m]`
7. **Block modes: ECB, CBC, CTR** — compare + diagram — `[10m]`
8. **RSA**: **key generation**, encrypt/decrypt, or **sign/verify** — `[10m]` `[NUM]`
9. **Diffie–Hellman** key exchange (numerical) — `[10m]` `[NUM]`
10. **SHA-256** properties + Merkle–Damgård (concept) — `[5-10m]`
11. **Digital signature** (hash + encrypt hash with private key) — `[10m]`
12. **Kerberos** ticket idea + realms (simplified) — `[10m]`
13. **Firewall types** + **DMZ** + **screened subnet** — `[10m]`
14. **SQL injection** + **prepared statements** — `[5-10m]`
15. **Buffer overflow** (stack, return address overwrite) + mitigation — `[5-10m]`

**Frequency tag legend (approximate, not from a paid database):** `[4x]` = seen across many of May'22–May'24 cycles; `[3x]`; `[2x]`.

---

## 2. Module-wise Important Questions with Model Answers

### Module 1 — Security fundamentals & threat landscape

#### Q1.1 Explain the **CIA triad** and at least two additional common security goals. Give one example of a violation for each. `[4m–10m]` `[4x]`

- **Definition:** The **CIA triad** is the core model for information security: **C**onfidentiality, **I**ntegrity, **A**vailability.

- **Confidentiality:** Data is not disclosed to unauthorized parties. *Violation:* stolen credentials → attacker reads email.
- **Integrity:** Data and systems are not altered by unauthorized parties. *Violation:* malware that edits bank transfer recipient.
- **Availability:** Legitimate users can access services when needed. *Violation:* DDoS that exhausts web server so users cannot log in.

**Extra goals (name any two in exam):**

- **Authentication:** Proving identity of user/system.
- **Non-repudiation:** Sender cannot deny having sent; receiver cannot deny having received (legal evidence—often needs digital signatures + timestamps + logs).
- **Accountability (Auditing):** Who did what, when (logging).

**Diagram (mental model for paper):**

```
         Information / System
    ┌──────────┬──────────┬──────────┐
    │  Keep    │  Keep    │  Keep     │
    │  secret  │  correct  │  usable   │
    │ (Confid.)│(Integrity)│(Availab.)│
    └──────────┴──────────┴──────────┘
```

- **Conclusion:** Exam answers that add “**Authenticity/Non-repudiation**” and tie each to a short attack name score better than a bare Wikipedia paragraph.

---

#### Q1.2 What are **active** vs **passive** attacks? List examples. `[4m-10m]` `[4x]`

- **Definition**
  - **Passive attacks** try to *learn* information without changing data (eavesdropping, traffic analysis).
  - **Active attacks** *modify* data, fabricate messages, or disrupt service.

| Type | What happens | Examples | Typical defense |
|---|---|---|---|
| **Passive** | No change to system | Release of message content; traffic analysis of packet timing/size | **Encryption** (confidentiality); padding/traffic obfuscation (harder) |
| **Active** | Alter/deny/fabricate | Masquerade, replay, modification, **DoS** | **Integrity codes** (MAC, hashes), **signatures**, auth protocols, **availability** (redundancy, DDoS mitigation) |

- **Conclusion:** Passive = **read**; active = **do** something to the data/session/service.

---

#### Q1.3 **Symmetric-key** vs **Public-key (asymmetric)** cryptography. Compare key distribution problem. `[10m]` `[4x]`

- **Definition**
  - **Symmetric:** Same secret key \(K\) for encryption and decryption: \(C = E_K(M)\), \(M = D_K(C)\). Fast (AES, DES).
  - **Asymmetric:** Key pair \((K_{pub}, K_{pr})\). What one key encrypts, the other decrypts. Slow for bulk data; used for key agreement/signatures (RSA, ECC).

- **Key distribution**
  - **Symmetric:** n users need \(O(n^2)\) pairwise keys → needs **KDC** or out-of-band meeting.
  - **Asymmetric:** publish \(K_{pub}\); keep \(K_{pr}\) private—**solves distribution** of secrets at scale, but still needs **trusted CA** to bind public keys to identity (PKI).

- **Conclusion:** Hybrid real systems: **asymmetric to establish session key (RSA encrypt AES key) or (DH)**, then **symmetric AES** for data.

---

#### Q1.4 **OSI security architecture** — list security services and mechanisms (as per your textbook framing). `[5-10m]` `[3x]`

- **Context:** ISO layers + **X.800**-style view: *services* = what (authentication, access control, confidentiality, integrity, **non-repudiation**, **availability** in some texts) vs *mechanisms* = how (encipherment, digital signature, access control, integrity, **traffic padding**, notarization, **routing control**, **trusted functionality**, etc.).

- **Exam line:** "Authentication can be at peer-entity, data origin, or both; **integrity** may be for streams or **connectionless**; **access control** enforced by service provider."

- **Conclusion:** You rarely derive equations here—**bulleted lists** + **one-line example** per main service score full 10m.

---

### Module 2 — Classical ciphers & cryptanalysis

#### Q2.1 **Caesar cipher** — explain and encrypt/decrypt. Numerical. `[4m-10m]` `[4x]`

- **Definition:** A **substitution** cipher: each letter shifted by fixed **k** positions in the alphabet (mod 26 for English).

- **Mapping (A=0,…,Z=25):**  
  - Encrypt: \(C = (P + k) \bmod 26\)  
  - Decrypt: \(P = (C - k) \bmod 26\)

- **Example:** \(k=3\): `HELLO` → `KHOOR`.

**Numerical (MU-style):** Plaintext: `DATA`, k = 5.

| Char | P (index) | (P+5) mod 26 | Cipher |
|------|------------|--------------|--------|
| D | 3 | 8 | I |
| A | 0 | 5 | F |
| T | 19 | 24 | Y |
| A | 0 | 5 | F |

- **Ciphertext: `IFYF`**
- **Cryptanalysis:** Only 25 nontrivial keys → brute force. **Frequency analysis** if shift not known but monoalphabetic structure remains.

- **Conclusion:** Caesar = toy example; illustrates modular arithmetic and why **key space** must be huge in modern ciphers.

---

#### Q2.2 **Vigenère cipher** — key repetition and encrypt/decrypt. `[10m]` `[4x]`

- **Definition:** **Polyalphabetic** substitution: 26 Caesar ciphers; **keyword** letter chooses shift per position.

- **Process:** For each position \(i\):  
  \[
  C_i = (P_i + K_{i \bmod |K|}) \bmod 26
  \]

- **Example:** P=`ATTACKATDAWN`, K=`LEMON`  
  A+A=(0+0)=0→A, T+L=(19+11)=30 mod 26=4→E, T+M=(19+12)=5→F, T+O, A+C, C+K, K+A, A+T, T+D, T+D, A+A, W+N → (write in exam row by row to avoid arithmetic slips).

- **Decryption:** \(P_i = (C_i - K_i) \bmod 26\) (add 26 before mod if negative).

- **Kasiski / index of coincidence (concept):** Repeated ciphertext chunks suggest **key length**; then split and attack as Caesar. Good for “explain cryptanalysis” 5m.

- **Conclusion:** Stronger than monoalphabetic Caesar, still weak if **short key** and long message.

---

#### Q2.3 **Playfair cipher** — 5×5 matrix, digraph rules, small encrypt. `[10m]` `[3x]`

- **Definition:** Digraphic substitution on **5×5** (I/J shared), uses **keyword** (no repeat letters) to fill the grid, then **remaining** letters A–Z in order (skip I if using J, or skip second duplicate).

**Build matrix for keyword** `MUMBAI` (example): Use **M, U, B, A, I** then add rest: C, D, E, F, G, H, J, K, L, N, O, P, Q, R, S, T, V, W, X, Y, Z (I/J same cell) — *exact final grid: write row-wise in paper from your keyword rule as taught in your college notes (some use I/J in one cell only once).*

**Preparation & encryption rules (must memorise):**

1. Split into **digraphs**; insert **X** between a double letter; pad a single final letter (often X).
2. **Same row:** replace each with letter **to the right** (circular).
3. **Same column:** replace with letter **below** (circular).
4. **Rectangle (else):** each takes letter in **own row, partner’s column** (the classic swap).

**Tiny worked fragment (illustration only; finish grid in exam from your K):**  
Digraphs `he lo` in a 5×5 with a known K → apply row/column/rectangle rules; **show the rule** used for each digraph. Examiners award marks for **correct method on 2 digraphs** if time is short.

- **Conclusion:** Destroys simple monographic frequency; still breakable with enough ciphertext + language model.

---

#### Q2.4 **Hill cipher (2×2)** — encryption and decryption with matrix inverse **mod 26**. `[10m]` `[HOT] [4x] [NUM]`

- **Definition:** Plaintext and ciphertext as **column vectors of numbers 0..25**; a **2×2** key matrix **K** with \(\gcd(\det(K), 26) = 1\).

\[
C = (K \cdot P) \bmod 26
\]

\[
P = (K^{-1} \cdot C) \bmod 26
\]

- **2×2 inverse mod 26:**

For \(K = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\),  
\(\det = ad - bc\).  
Modular inverse of \(\det\) (mod 26) must exist (gcd 1 with 26).

\[
K^{-1} = (\det)^{-1} \cdot \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} \bmod 26
\]

(Replace negatives with +26 before mod.)

**Standard worked example (fully worked; reproduce on paper in exam):**

- Let \(K = \begin{bmatrix} 3 & 3 \\ 2 & 5 \end{bmatrix}\).  
  \(\det = 3\cdot5 - 3\cdot2 = 9\). **gcd(9,26)=1** → OK.  
  \(9^{-1} \bmod 26\): \(9 \cdot 3 = 27 \equiv 1\), so \((\det)^{-1} = 3\).

- Adjugate (cofactor matrix transposed, signs adjusted): \(\begin{bmatrix} 5 & -3 \\ -2 & 3 \end{bmatrix} \equiv \begin{bmatrix} 5 & 23 \\ 24 & 3 \end{bmatrix} \pmod{26}\).

- Multiply by 3 mod 26, cell by cell:
  - (1,1): \(3 \cdot 5 = 15\)
  - (1,2): \(3 \cdot 23 = 69 = 17 \pmod{26}\)
  - (2,1): \(3 \cdot 24 = 72 = 20 \pmod{26}\)
  - (2,2): \(3 \cdot 3 = 9\)

\[
K^{-1} = \begin{bmatrix} 15 & 17 \\ 20 & 9 \end{bmatrix} \pmod{26}
\]

(Cross-check: \(K K^{-1} = I \pmod{26}\).)

- **Encrypt** plaintext digraph "HI" → P = \(\begin{bmatrix}7\\8\end{bmatrix}\) (H=7, I=8):

\[
\begin{bmatrix}3&3\\2&5\end{bmatrix} \begin{bmatrix}7\\8\end{bmatrix}
= \begin{bmatrix} 21+24=45=19\ (\mathrm{T}) \\ 14+40=54=2\ (\mathrm{C}) \end{bmatrix} \rightarrow \text{ciphertext "TC".}
\]

- **Decrypt:** multiply \(K^{-1}\) by C for \(\begin{bmatrix}19\\2\end{bmatrix}\) to recover 7, 8 (verify: 7, 8).

- **Conclusion:** Show **\(\det\)**, \((\det)^{-1}\) mod 26, **adjugate** lines, and **K⁻¹** on the answer sheet — that is the step-mark heart.

---

#### Q2.5 **Frequency analysis** and why classical ciphers fail against it. `[5-10m]` `[2x]`

- **Idea:** English letter frequencies peak at **E**, then **T, A, O, I, N, S**…; digraphs/trigraphs (TH, THE, ING) stable.
- **Defeats** monoalphabetic subs (Caesar) quickly.
- **Partially** affects Playfair; polyalphabetic (Vigenère) with **short key** still breakable (Kasiski, IoC).
- **Conclusion:** Motivates **wide key space, diffusion, confusion** in modern ciphers (Shannon).

---

#### Q2.6 **One-time pad (OTP)** — perfect secrecy conditions. `[5-10m]` `[2x]`

- **Definition:** Key is random string = length of message; **XOR** (or modular addition) used once and **never** reused.
- **Perfect secrecy (Shannon):** If key random, as long as message, used once → ciphertext gives **no** information about plaintext to attacker with infinite compute.
- **Why unused in practice:** key = as long as message, must be distributed securely → **impractical** for bulk; used in some high-assurance / niche settings.

---

### Module 3 — Block ciphers, DES, AES, modes of operation

#### Q3.1 **Feistel network** — why last round needs no swap; DES high-level. `[10m]` `[4x]`

- **Definition:** Splits block into two halves L, R; many **rounds**; in each round applies **F-function** to one half using **subkey**; XOR; swap.

**ASCII diagram (draw in paper):**

```
L_{i+1} = R_i
R_{i+1} = L_i ⊕ F(R_i, K_i)
```

- **Reversibility:** F need not be invertible; Feistel structure **guarantees** invertibility for decryption (same with subkeys in reverse order).

- **DES (Data Encryption Standard)**
  - 64-bit block, **56-bit** effective key (64 with parity bits) → 16 subkeys 48 bits each in Feistel; **F** = expansion + S-boxes + P-box (confusion+diffusion).
  - Vulnerable to **exhaustion of 56 bits** (broken by brute; led to 3DES then AES).
  - **3DES** = \(E_{K1}(D_{K2}(E_{K3}(M)))\) — 112/168 bit strength depending on keying; slow but still seen in legacy systems.

- **Conclusion:** In exam, stress **S-boxes** (nonlinear), **P-box** (permutation diffusion), and **16 rounds** against cryptanalysis.

---

#### Q3.2 **AES (Rijndael)** — structure in words; compared to DES. `[10m]` `[4x]`

- **Definition:** **SP-network** (not Feistel). **128-bit** block; keys 128/192/256; rounds: 10/12/14.

- **Per round (AES-128) operations:**
  1. **SubBytes:** nonlinear byte substitution (S-box)—**confusion**.
  2. **ShiftRows:** transposition—**diffusion** across columns.
  3. **MixColumns:** matrix multiply in GF(2⁸) (omitted in final round in some phrasing—*know your slides for exact*).
  4. **AddRoundKey:** XOR 128-bit round subkey.

- **DES vs AES (table):**

| | DES | AES |
|---|---|---|
| Structure | Feistel | SP network |
| Block | 64 | 128 |
| Key (std) | 56 effective | 128+ |
| Design age | 1970s, small S-boxes | 2001, large algebraic S-box, wide key |

- **Conclusion:** AES = fast in hardware/CPU AES-NI, standard for **TLS**, disk encryption, VPNs.

---

#### Q3.3 **Block cipher modes: ECB, CBC, CTR** — with diagram and attacks. `[10m]` `[HOT] [4x]`

- **ECB (Electronic Codebook)**
  - **Definition:** Each block **independently** encrypted: \(C_i = E_K(P_i)\).
  - **Flaw:** Same \(P_i\) → same \(C_i\) (pattern leaks). *Never use* for more than a single block in practice. **Famous image** of penguin/ECB leaks structure.
- **CBC (Cipher Block Chaining)**
  - \(C_i = E_K(P_i \oplus C_{i-1})\), \(C_{-1} = IV\).
  - **IV** must be **unpredictable random** for CCA safety in many uses; for encryption-only confidentiality often random per message.
- **CTR (Counter)**
  - Builds stream from encrypting **counter+nonce** with K, XORs plaintext. **Parallelizable**, random access; need **unique** (nonce, counter) pairs to avoid two-time pad.

**Conclusion for exam:** *CBC* needs proper IV; *CTR* needs unique nonce; *ECB* = bad for long messages.

---

### Module 4 — Public key, number theory, hash, digital signatures

#### Q4.1 **RSA** — key generation, encrypt, decrypt, **numerical** + why \(\phi(n)\) works. `[10m]` `[HOT] [4x] [NUM]`

- **Key generation (algorithm box):**
  1. Pick two **large** primes \(p, q\); \(n = p \cdot q\)
  2. \(\varphi(n) = (p-1)(q-1)\) (for distinct primes)
  3. Choose **e** with \(1 < e < \varphi(n)\), **gcd\((e, \varphi(n))=1\)** (often 65537)
  4. **d = \(e^{-1} \bmod \varphi(n)\)** (Extended Euclidean)

- **Encryption:** \(C = M^e \bmod n\)  (M as integer in \(0..n-1\))
- **Decryption:** \(M = C^d \bmod n\)
- **Why it works (Euler, outline):** \(C^d = M^{ed} \equiv M \pmod n\) with \(ed \equiv 1 \pmod{\varphi(n)}\) for M coprime to n; full proof uses **Chinese Remainder** split mod p and mod q in advanced courses.

**Full toy numerical (examiners love this size):** \(p=3, q=11, n=33, \varphi(33)=2 \cdot 10=20\).  
Pick **e=3** (since gcd(3,20)=1). **Extended Euclid** gives **d=7** because \(3\cdot7=21\equiv1\pmod{20}\).  
- Message M=4 (in range 1..32, coprime to 33 here).  
- **Encrypt:** \(C=4^3=64=31\pmod{33}\) → C=**31**  
- **Decrypt:** \(31^7 \bmod 33\). Use **square-and-multiply** or break: check \(4^{21} \bmod{33} = 4\) (Euler holds). Quick verify: \((4^3)^7 = 4^{21} \mod 33\); for toy case **31^7 mod 33 = 4** (do repeated squaring on paper for step marks).

*Second classical toy:* M=5: \(5^3=125=26\pmod{33}\), decrypt **26^7 mod 33=5** — show 2–3 squaring lines in real exam.

- **Conclusion:** Large primes make factoring n hard; **openssl** and libraries use **CRT** + **O-AEP** for padding, never “textbook RSA” for real protocols.

---

#### Q4.2 **Diffie–Hellman** key exchange — steps + small numerical. `[10m]` `[4x] [NUM]`

- **Definition:** Public **g** and **p** (prime), allow two parties to agree on **shared secret** over a public channel; **DLP (discrete log)** hard makes it secure for large p.

- **Protocol:**
  1. **Alice** picks private a, sends **A = g^a mod p**
  2. **Bob** picks private b, sends **B = g^b mod p**
  3. Shared: **K = B^a = A^b = g^{ab} mod p**

**Numerical (small, for step marks):** p=7, g=3.

- a=2 → A=3²=9**mod7=2**
- b=3 → B=3³=27**mod7=6**
- Alice: K=6²=36**mod7=1**
- Bob: K=2³=8**mod7=1** ✓ (shared = **1**)

- **Man-in-the-middle (attack):** Pure DH is **unauthenticated**—**must combine with** certificates / signed **group parameters** / HMAC after keys exist → **DHE+RSA/ECDHE+TLS** in practice.

- **Conclusion:** DH = **key agreement**, not encryption; pair with **symmetric cipher** + **auth**.

---

#### Q4.3 **Hash function** — properties; **SHA-256**; Merkle–Damgård idea. `[10m]` `[4x]`

- **Definition:** \(H: \{0,1\}^* \to \{0,1\}^n\), fixed n (256 for SHA-256), **one-way (preimage resistance)**, **second-preimage resistance**, **collision resistance**.

- **Uses:** **Integrity** (HMAC, compare hashes), **Password storage** (salt+slow hash, not bare SHA-1/MD5 for passwords in modern app security courses), **Digital signatures (hash then sign small digest)**.

- **SHA-256 (concept):** Pad message to multiple of 512 bits, process 512-bit blocks, **Merkle–Damgård** construction (compression function iterates **chaining value**; output 256 bits).

- **Conclusion:** “Why sign hash not message? **Speed + fixed size**.”

---

#### Q4.4 **HMAC** — why hash(key||msg) is bad; construction idea. `[5-10m]` `[3x]`

- **Problem (length-extension):** If MAC = **H(key ‖ message)** with Merkle–Damgård hash (e.g. SHA-256 in naive form), attacker can **append** blocks in some conditions without key — **vulnerable** to **length-extension attacks** in MAC misuse scenarios.

- **HMAC (concept):**  
  \[
  \text{HMAC}(K, m) = H\Bigl( (K \oplus opad) \,\Vert\, H( (K \oplus ipad) \,\Vert\, m) \Bigr)
  \]
  with **ipad, opad** (fixed padding constants) and key padded/hashed to block size as per spec.

- **Conclusion in exam:** HMAC is **keyed**; standard construction (RFC 2104 / FIPS 198) is **unforgeable** under correct assumptions; use **HMAC-SHA-256** not raw SHA for integrity when symmetric key is shared.

---

#### Q4.5 **Digital signature** (RSA) vs **MAC** — comparison. `[10m]` `[3x]`

- **Definition**
  - **DS:** Sender uses **private** key; anyone with **public** key verifies. Provides **non-repudiation** (signer can’t plausibly deny) + **integrity** + **authentication** of signer (if public key is trusted to identity).
  - **MAC:** **Symmetric** shared secret; any party with the key can produce valid MAC. **No** public non-repudiation; faster for bulk messages inside one security domain.

- **RSA signature (textbook view):** hash message \(H(M)\) → use **d** to sign (equivalently encrypt hash with private key) → **verify** with e.

- **Conclusion:** **TLS, code signing, PDF** use **certificates** + **RSA/ECDSA**; **HMAC** inside VPN/tokens when symmetric keys already shared.

---

### Module 5 — Key distribution, Kerberos, PKI

#### Q5.1 **Kerberos (concept)** — TGT, tickets, KDC, AS, TGS. `[10m]` `[4x]`

- **Definition:** **Network auth protocol** using **symmetric** crypto + **KDC (Key Distribution Center)**: **AS (Authentication Server)** and **TGS (Ticket-Granting Server)**, and **TGT (Ticket-Granting Ticket)** for SSO-style behavior.

- **Idea in steps (exam language):**
  1. User long-term key derived from **password** (or smartcard) — not sent over network.
  2. **AS** issues **TGT** encrypted in key user can read (or session + ticket).
  3. **TGS** issues **service ticket** to specific server, using TGT to prove user identity to KDC without resending password.
  4. **Server** validates service ticket, establishes session with client.

- **Diagram (draw 4–5 boxes):** Client ↔ AS, Client ↔ TGS, Client ↔ Server, all with **tickets/keys**.

- **Limitation:** KDC = **SPOF**; clock skew and replay windows need config; v4 had structural issues (history topic).

- **Conclusion:** “Centralized key management for enterprise domains (e.g. Windows **Active Directory** uses Kerberos).”

---

#### Q5.2 **PKI, CA, digital certificate, chain of trust.** `[10m]` `[3x]`

- **Definition**
  - **CA (Certificate Authority):** binds public key to identity, signs **X.509** certificate.
  - **User trust** in a set of **root CAs**; **intermediate** CAs; **chain verification** in TLS handshake.

- **In TLS (outline):** Server presents cert + chain; client verifies up to **trusted root**; checks name, date, **CRL/OCSP** (revocation).

- **Conclusion:** PKI solves "how do I know this public key belongs to google.com" without meeting in person.

---

#### Q5.3 **PGP (email) — “web of trust” (short note).** `[5-10m]` `[2x]`

- **Definition:** Users sign each others' keys; no single CA; trust is **decentralized** **web of trust**.
- Contrast: hierarchical **PKI** in TLS corporate model.

---

### Module 6 — System & network security (firewalls, IDS, application attacks)

#### Q6.1 **Firewall** — types, screened subnet / **DMZ**, when to use each. `[10m]` `[4x]`

- **Definition:** Policy-enforcing point between **zones** of trust, filters packets/connections (ACLs, stateful, application proxy).

| Type | How it works | Use |
|---|---|---|
| **Packet filter** (stateless) | L3/L4 rules (IP, port) | Perimeter, fast; coarse |
| **Stateful** | tracks connection state | default deny + established |
| **Application/Proxy** | Terminates at app | inspect HTTP; slower, deeper |

- **DMZ (screened subnet):** Public **edge** (web) servers sit in a **separate** subnet, **not** on internal LAN; if web server is compromised, attacker not automatically on LAN.

**ASCII (exam):** Internet → **outer** FW → **DMZ** (servers) → **inner** FW → **internal** network.

- **Conclusion:** Defense in depth: firewall + IDS + patching + min privileges.

---

#### Q6.2 **IDS vs IPS; signature vs anomaly; honeypot.** `[10m]` `[3x]`

- **Definition**
  - **IDS:** Detects; records/alerts. Often passive (taps span port).
  - **IPS:** Inline; can **block**; risk false positives break legit traffic.
  - **Signature-based:** match known bad patterns; misses zero-days.
  - **Anomaly-based:** model normal, flag deviations; more false alarms.
- **Honeypot / honeynet:** Decoy to study attacker; not primary availability device.

- **Conclusion:** Combine **rules + baselines** + **logging**.

---

#### Q6.3 **SQL injection (SQLi)** — mechanism + 3 mitigations. `[5-10m] [HOT] [4x]`

- **Definition:** User-controlled input is concatenated into SQL, changing query logic → **bypass** auth, **exfil** data, **write** files if DB permits.

- **Example pattern (never do):** `SELECT * FROM users WHERE name = '"+ userInput +"'` — input `' OR 1=1--` alters boolean.

- **Mitigations (recite 3+):** **parameterized / prepared** statements, **input validation/allowlists**, **least privilege** DB user, **ORMs**, WAF, stored procs (careful: still can be misused if dynamic), **escaping** (defense in depth, not only layer).

- **Conclusion:** Parameterization separates **data** from **code**.

---

#### Q6.4 **Buffer overflow (stack, classic)** + mitigations. `[5-10m] [3x]`

- **Idea (C, unchecked strcpy):** Write past buffer on **stack**, **overwrite** saved **return address** to jump to **shellcode**; chain ROP in modern hardening.

- **Mitigations:** **ASLR, DEP/W^X, stack canaries, safe libc functions (strcpy→strncpy/snprintf), CFI,** compiler options, code review.

- **Conclusion:** Ties to **input length** and **safe languages / bounds** vs pure C.

---

## 3. Numerical / Derivation Bank (practice cold)

| # | Task |
|---|------|
| N1 | Caesar: encrypt `MUAIML` with k=4; decrypt. |
| N2 | Vigenere: key `KEY`, P=`CIPHER`, C=? |
| N3 | Hill: given K, encrypt `GO` and decrypt back (2×2 mod 26). |
| N4 | Extended Euclid: find \(7^{-1} \bmod{26}\), use in Hill. |
| N5 | RSA: p=5,q=7,e=5 — find d, E(M=3), D(C). |
| N6 | RSA: small p,q, **verify** M^{ed} ≡ M (mod n) using CRT. |
| N7 | DH: p=11,g=2,a=4,b=3 — public values + shared. |
| N8 | 3^100 mod 17 (Euler φ(17)=16, reduce exponent mod 16). |
| N9 | Compute SHA “length extension” is **attacked** on H(key‖msg) MAC style — write **HMAC** saves from this. |
| N10 | GCD and Bézout: gcd(20,3)=1, express 1 as combo → get **d** for e=3 mod 20. |
| N11 | S-box lookup (1 round DES concept): 6-bit in → 4-bit out, **row/col** of table (if past paper gave table, practice once). |
| N12 | Convert binary block to state column-major for AES 4×4 (layout question). |

**Checkpoint:** you should be able to do N3–N7 in **<15 min** on paper with no reference.

---

## 4. Diagrams to memorize

1. **CIA** triangle + extra two goals.  
2. **Feistel** one round (L/R split + F + XOR + swap).  
3. **AES** round (SubBytes → ShiftRows → MixColumns → AddRoundKey).  
4. **CBC** chaining with IV.  
5. **CTR** counter+nonce to keystream.  
6. **RSA** K_gen flowchart (p,q,φ(n),e,d) + encrypt vs sign direction.  
7. **Diffie–Hellman** (g,a,b,A,B,K).  
8. **Digital signature**: Hash(M) + sign with d; verify with e.  
9. **Kerberos**: Client, AS, TGS, service — tickets.  
10. **DMZ / screened subnet** (two firewalls, three zones).  
11. **TLS handshake** (optional bonus): ClientHello → ServerHello+cert → key exchange + Finished.

---

## 5. Last-Minute Cheat Sheet (1 page)

| One-liner | Content |
|----------|--------|
| **CIA** | Confidentiality, Integrity, Availability + Auth / Non-rep. |
| **Mod inverse** | Extended Euclid until gcd=1, back-substitute. |
| **Hill** | C=K·P, P=K⁻¹·C (mod 26), det must be invertible mod 26. |
| **Playfair** | 5×5, digraph, row/col/rect, pad doubles with X. |
| **Feistel** | L_i+1=R_i, R_i+1=L_i⊕F(R_i,K_i); F not invertible OK. |
| **DES** | 64b block, 56b key, 16 rounds, Feistel, S-box nonlinearity. |
| **AES** | 128b block, SP network, 10/12/14 rounds, fast & standard. |
| **ECB** | no IV, patterns leak, bad for data >1 block. |
| **CBC** | Chaining; need random IV. |
| **RSA** | n=pq, φ(n)=(p-1)(q-1), ed≡1 mod φ(n), C=M^e mod n. |
| **DH** | g^a,g^b public; g^ab shared; needs auth. |
| **Hash** | preimage, 2nd preimage, collision resistance. |
| **HMAC** | H(K‖H(K‖M))-style (learn standard construction from notes). |
| **MAC vs DS** | sym vs asym; repudiation. |
| **Kerberos** | TGT, AS/TGS, tickets, not raw password. |
| **SQLi** | param queries + least privilege. |
| **Buffer** | overwrites return addr; ASLR+DEP+canary. |
| **FW** | packet, stateful, app proxy; DMZ for public services. |
| **IDS/IPS** | detect vs block inline; false positives. |

**Morning drill:** draw **CBC** + **Feistel** + **DH** in 5 minutes, no notes.

---

## 6. Viva / Oral questions (for practicals & orals)

1. Difference between **cryptography** and **steganography**.  
2. What is **kerckhoffs’s principle**? (Security depends on key, not secrecy of algorithm.)  
3. Why is **ECB** bad?  
4. **Triple DES** effective key size options?  
5. Is **SHA-256** encryption? (No, hash.)  
6. **Salt** in password tables?  
7. **Rainbow table**?  
8. **MITM** on **DH** — how to stop? (Authenticated DH / certs)  
9. **Certificate** fields you’d check? (CN, date, chain, revoc.)  
10. **HMAC** gives authentication + integrity — is it a signature? (Symmetric, no public non-rep.)  
11. **Principle of least privilege**?  
12. **Difference IDS vs firewall**?  
13. **WAF** vs firewall?  
14. **XSS** in one line + mitigation (escape output, CSP).  
15. **CSRF** in one line + token.  
16. **Replay attack**; **nonce** use.  
17. **DDoS** vs **DoS**.  
18. **PKI** root of trust.  
19. **Perfect forward secrecy** in TLS? (DHE/ECDHE ephemeral keys)  
20. **Two-factor** authentication vs password alone.  

---

**You’re set for theory.** Next in this pack’s order: [05-high-performance-computing.md](05-high-performance-computing.md) (Amdahl, pipelines, OpenMP/MPI numerically heavy).
