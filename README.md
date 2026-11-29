<div align="center">

```
██████╗  █████╗ ███████╗███████╗██╗    ██╗ ██████╗ ██████╗ ██████╗
██╔══██╗██╔══██╗██╔════╝██╔════╝██║    ██║██╔═══██╗██╔══██╗██╔══██╗
██████╔╝███████║███████╗███████╗██║ █╗ ██║██║   ██║██████╔╝██║  ██║
██╔═══╝ ██╔══██║╚════██║╚════██║██║███╗██║██║   ██║██╔══██╗██║  ██║
██║     ██║  ██║███████║███████║╚███╔███╔╝╚██████╔╝██║  ██║██████╔╝
╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝ ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═════╝
                                                   ZIP & PDF EDITION
```

**`RECOVER`** · **`RECLAIM`** · **`RESTORE`**

[![Python](https://img.shields.io/badge/Python-3.8%2B-58a6ff?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-3fb950?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-d29922?style=flat-square)](#)
[![GUI](https://img.shields.io/badge/GUI-Tkinter%20Dark%20Mode-58a6ff?style=flat-square)](#)
[![Threads](https://img.shields.io/badge/Multi--threaded-Up%20to%2064%20workers-3fb950?style=flat-square)](#)

*A multi-threaded brute-force & wordlist password recovery tool with a sleek dark GUI.*

</div>

---

## 〉 MISSION BRIEFING

You encrypted it. You forgot it. Now you need it back.

**PasswordRecover** is a local, offline password recovery tool for **ZIP archives** and **PDF documents**. No cloud, no telemetry, no nonsense — just raw compute and smart wordlist strategies running on your machine.

Built for **sysadmins locked out of old backups**, **researchers auditing their own files**, and **anyone who has ever stared at a password prompt and gone completely blank**.

---

## 〉 SYSTEM CAPABILITIES

```
┌─────────────────────────────────────────────────────────────────┐
│  TARGET FORMATS   │  ZIP (standard + AES)  ·  PDF               │
│  ATTACK VECTORS   │  Wordlist  ·  Brute-force  ·  Hybrid        │
│  CONCURRENCY      │  Up to 64 worker threads                     │
│  WORD MUTATIONS   │  l33t  ·  reverse  ·  append  ·  case       │
│  CHARSETS         │  9 presets from digits-only to full ASCII    │
│  INTERFACE        │  Dark GUI  ·  Real-time log  ·  Live stats   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 〉 SCREENSHOTS

> *Dark GUI with real-time activity log, speed counter, and result panel.*

```
╔══════════════════════════════════════════════════════════════════╗
║  🔓  PasswordRecover       ZIP & PDF brute-force / wordlist      ║
╠══════════════════╦═══════════════════════════════════════════════╣
║  TARGET FILE     ║  ● Running…                       4,821 pw/s  ║
║  ─────────────── ║  ████████████████████░░░░░░░░░░░░░░░░░░░░░░  ║
║  backup.zip  [⌂] ║  ┌────────┐  ┌──────────┐  ┌────────────┐   ║
║  ○ Auto  ● ZIP   ║  │ Tried  │  │ Elapsed  │  │   Rate     │   ║
║                  ║  │ 24,105 │  │   5s     │  │ 4,821/s    │   ║
║  ATTACK MODE     ║  └────────┘  └──────────┘  └────────────┘   ║
║  ─────────────── ║                                               ║
║  Wordlist + suf  ║  ACTIVITY LOG                                 ║
║                  ║  [14:03:21] Starting attack on backup.zip     ║
║  WORDLIST A      ║  [14:03:21] Mode: Wordlist + suffix brute     ║
║  rockyou.txt […] ║  [14:03:22] Trying: 'password1'              ║
║                  ║  [14:03:24] Trying: 'admin2024'               ║
║  WORD MUTATION   ║  [14:03:26] ✓ Password found: summer2023!     ║
║  All variants    ║                                               ║
║                  ║  Result: summer2023!              [ Copy ]    ║
║  THREADS:  8     ║                                               ║
║  ▶ Start  ■ Stop ║                                               ║
╚══════════════════╩═══════════════════════════════════════════════╝
```

---

## 〉 ATTACK MODES

### `01` — Single Wordlist
Feed a wordlist. Apply mutations. Fire.

Pairs with any of 9 built-in mutation strategies:

| Mutation | Example (`hello`) |
|---|---|
| None | `hello` |
| Capitalize | `Hello` |
| l33tspeak | `h3ll0` |
| Reverse | `olleh` |
| Append 123 | `hello123` |
| Append year | `hello2023`, `hello2024`, `hello2025` |
| All variants | all of the above, in one pass |

---

### `02` — Wordlist + Suffix Brute
Every word from your list, followed by every suffix combination up to N characters.

```
wordlist: ["dragon", "shadow"]
charset:  digits (0–9)
max suf:  3

→ dragon, dragon0, dragon1, … dragon999
→ shadow, shadow0, shadow1, … shadow999
```

---

### `03` — Wordlist ✕ Wordlist (Cartesian)
Two lists. Every combination. Optional separator.

```
list_a: ["summer", "winter"]
list_b: ["2024",   "2025"]
sep:    "_"

→ summer_2024  summer_2025
→ winter_2024  winter_2025
```

---

### `04` — Pure Brute-Force
No wordlist. Just math.

```
charset: Alphanumeric (a-z A-Z 0-9)
length:  1 → 6

→ a, b, … z, A, … Z, 0, … 9,
   aa, ab, … ZZ, 00, … 99,
   aaa, … [all 6-char combinations]
```

Configure charset from 9 presets:

```
Lowercase (a-z)         Lowercase + Digits
Uppercase (A-Z)         Uppercase + Digits
Digits (0-9)            Alpha (a-z A-Z)
Special (!@#…)          Alphanumeric
                        Full Printable
```

---

## 〉 INSTALLATION

### Requirements

```bash
Python 3.8+
tkinter   # usually bundled with Python
```

### Install dependencies

```bash
pip install pyzipper pikepdf
```

| Package | Purpose |
|---|---|
| `pyzipper` | ZIP password recovery (standard + AES-256) |
| `pikepdf` | PDF password recovery |

> You can install just one if you only need ZIP *or* PDF support.

### Clone & run

```bash
git clone https://github.com/yourname/passwordrecover.git
cd passwordrecover
python passwordrecover.py
```

---

## 〉 QUICK START

```
1.  Click Browse…        →  select your locked .zip or .pdf
2.  Choose Attack Mode   →  start with "Single wordlist" if you have one
3.  Set Wordlist A       →  point to rockyou.txt or your own list
4.  Pick a Mutation      →  "All variants" covers most real-world passwords
5.  Set Threads          →  match your CPU core count for best throughput
6.  ▶ Start Attack       →  watch the log; result appears in the bottom bar
```

**Recommended wordlists:**
- [SecLists](https://github.com/danielmiessler/SecLists) — `Passwords/Common-Credentials/`
- [rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases) — classic 14M password list

---

## 〉 PERFORMANCE

Performance scales with thread count and I/O speed of the target file.

```
Threads    Approx. throughput (wordlist mode, SSD)
────────   ──────────────────────────────────────
 1          ~800 – 1,200 pw/s
 4          ~3,000 – 5,000 pw/s
 8          ~6,000 – 10,000 pw/s
16          ~10,000 – 18,000 pw/s   (diminishing returns past ~8)
```

> PDF cracking is CPU-bound. ZIP cracking (AES) is slower than standard ZIP due to the key derivation overhead. Set threads = CPU cores as a starting point.

---

## 〉 ARCHITECTURE

```
passwordrecover.py
│
├── CrackJob          dataclass holding all job parameters + runtime state
│
├── Generators
│   ├── gen_wordlist()               wordlist reader with mutation
│   ├── gen_brute()                  itertools.product over charset
│   ├── gen_wordlist_suffix_brute()  wordlist + brute suffix
│   └── gen_cartesian()              two-list cartesian product
│
├── Crackers
│   ├── try_zip()     pyzipper (AES) with zipfile fallback
│   └── try_pdf()     pikepdf
│
├── run_crack()       threaded worker pool + queue-based log/progress
│
└── App (tk.Tk)       dark GUI, polling loop, stat labels, result bar
```

---

## 〉 LEGAL & ETHICAL USE

```
⚠  USE RESPONSIBLY
```

This tool is designed for **recovering passwords from your own files** — backups you locked, documents you archived, archives a past-you encrypted and present-you has forgotten.

**Do not** use this tool on files you do not own or have explicit written permission to audit. Unauthorized access to computer systems is illegal in most jurisdictions.

The authors assume no liability for misuse.

---

## 〉 CONTRIBUTING

Pull requests welcome. Areas that could use help:

- [ ] `7z` and `RAR` archive support
- [ ] Rule-based mutation engine (Hashcat-style)
- [ ] Progress estimation for wordlist attacks
- [ ] CLI mode (headless, scriptable)
- [ ] GPU acceleration via OpenCL / CUDA

---

## 〉 LICENSE

MIT — see [`LICENSE`](LICENSE).

---

<div align="center">

*Built with Python · pyzipper · pikepdf · tkinter*

```
[ SIGNAL LOST ]
```

</div>
