<!--
  ░░ HEDYFAKE // CYBER SECURITY LAB ░░
  kalau kamu membaca source ini: halo, pengamat.
  semua animasi di sini murni SVG + CSS — tanpa JavaScript.
-->

<div align="center">

<img src="./cyberpunk-banner.svg" alt="HEDYFAKE — Cyber Security Lab" width="100%">

<br>

<img src="https://img.shields.io/badge/STATUS-ONLINE-00FF9D?style=for-the-badge&labelColor=030712" alt="Status: online">
<img src="https://img.shields.io/badge/MODE-AUTHORIZED%20RESEARCH-00F5FF?style=for-the-badge&labelColor=030712" alt="Mode: authorized research">
<img src="https://img.shields.io/badge/SCOPE-REQUIRED-FF4FD8?style=for-the-badge&labelColor=030712" alt="Scope: required">
<img src="https://komarev.com/ghpvc/?username=HedyFake&label=SINYAL%20DITERIMA&color=7C3CFF&style=for-the-badge" alt="Jumlah kunjungan profil">

<sub><code>SECURITY RESEARCH</code> · <code>TOOL DEVELOPMENT</code> · <code>AUTOMATION</code> · <code>OSINT</code> · <code>DIGITAL FORENSICS</code></sub>

<br><br>

<a href="#-whoami"><kbd> 🧬 WHOAMI </kbd></a>&nbsp;
<a href="#-project-map"><kbd> 📡 PROJECTS </kbd></a>&nbsp;
<a href="#-metodologi"><kbd> 🧪 METODOLOGI </kbd></a>&nbsp;
<a href="#-security-stack"><kbd> 🧰 STACK </kbd></a>&nbsp;
<a href="#-lab-rules"><kbd> 🚧 RULES </kbd></a>&nbsp;
<a href="#-roadmap"><kbd> 🚀 ROADMAP </kbd></a>

</div>

<img src="./glitch-divider.svg" width="100%" alt="">

## 🧬 WHOAMI

<img src="./terminal-console.svg" alt="Terminal HedyFake: whoami, boot security lab, lalu echo Build. Break. Analyze. Learn. Secure." width="100%">

Portofolio ini adalah **laboratorium belajar keamanan siber** saya. Fokusnya bukan mengoleksi tool, melainkan merangkai workflow yang utuh: **scope → discovery → analisis → validasi evidence → triage → reporting**.

<p align="center">
<code>SCRIPT</code> ➜ <code>RECON</code> ➜ <code>SECURITY TESTING</code> ➜ <code>AUTOMATION</code> ➜ <code>EVIDENCE</code> ➜ <code>REPORTING</code> ➜ <code>AI-ASSISTED ANALYSIS</code> ➜ <b><code>SECURITY WORKFLOW</code></b>
</p>

> [!NOTE]
> **Mindset:** tool yang bagus bukan cuma bisa menjalankan command. Tool yang bagus menghasilkan **proses yang bisa diulang**, **evidence yang bisa diperiksa**, dan **laporan yang bisa dipahami manusia**.

| ❌ Bukan sekadar… | ✅ Tapi… |
|---|---|
| menjalankan subdomain tool | reconnaissance yang punya scope dan tujuan |
| daftar vulnerability | finding lengkap dengan evidence & confidence |
| chatbot | AI sebagai lapisan triage yang divalidasi manusia |
| dump JSON | laporan yang bisa dibaca dan ditindaklanjuti |
| mencari informasi | OSINT yang bertanggung jawab |
| mengambil data | riset privasi berbasis consent |
| otomatisasi tanpa batas | automation yang tetap punya batasan & scope |

<img src="./glitch-divider.svg" width="100%" alt="">

## 📡 PROJECT MAP

<img src="./project-grid.svg" alt="Peta 5 project: AISCAN, nucleiweb, TrackMe, CamHack, Photo" width="100%">

| Node | Project | Domain | Highlight |
|:-:|---|---|---|
| `01` | **[AISCAN](https://github.com/HedyFake/AISCAN)** | Web Security · AI | Mass + Single scan, AI triage, secrets, evidence report |
| `02` | **[nucleiweb](https://github.com/HedyFake/nucleiweb)** | Automation | Nuclei job, background worker, JSONL, Telegram, reporting |
| `03` | **[TrackMe](https://github.com/HedyFake/TrackMe)** | Privacy Research | Awareness geolocation & informasi perangkat dari browser |
| `04` | **[CamHack](https://github.com/HedyFake/CamHack)** | Security Awareness | Riset izin kamera browser & user consent |
| `05` | **[Photo](https://github.com/HedyFake/Photo)** | OSINT · Forensics | Analisis metadata/EXIF & digital forensics |

### 🧠 AISCAN — AI-Assisted Security Scanning

<a href="https://github.com/HedyFake/AISCAN"><img src="https://img.shields.io/badge/NODE_01-AISCAN-00F5FF?style=flat-square&logo=github&labelColor=030712" alt="Repo AISCAN"></a>

Project utama di lab ini. AISCAN memisahkan mode **Mass Scan** dan **Single Scan**, lalu menyatukan reconnaissance, security modules, evidence, triage, dan AI-assisted reporting dalam satu alur.

| ⚡ MASS SCAN | 🎯 SINGLE SCAN |
|---|---|
| input `targets.txt` | satu URL / domain |
| parallel processing | focused testing |
| hasil digabung | tanpa mass enumeration |
| multi-target report | focused report |

```mermaid
flowchart LR
    A["RAW FINDINGS"] --> B["NORMALIZATION<br/>clean · dedupe · group"]
    B --> C["EVIDENCE<br/>request · response"]
    C --> D{{"AI ANALYSIS<br/>konteks · triage"}}
    D --> E["HUMAN VALIDATION<br/>verify · reject"]
    E --> F[("REPORT<br/>HTML · Markdown")]
    classDef n fill:#081A2A,stroke:#00F5FF,color:#D7F9FF
    classDef ai fill:#12051E,stroke:#FF4FD8,color:#FFFFFF
    classDef human fill:#1A1405,stroke:#FFD166,color:#FFD166
    class A,B,C,F n
    class D ai
    class E human
```

<details>
<summary><b>🔎 Security modules</b> — 18 area pengujian</summary>
<br>

| Input & Request | Access & Session | Exposure & Config |
|---|---|---|
| XSS | IDOR / authorization | Security headers |
| SQL Injection | Authentication | Secrets detection |
| LFI | Session security | Sensitive information exposure |
| SSRF | CSRF | Cryptography / transport security |
| Open Redirect | CORS | Content discovery |
| Hidden parameters | Business-logic checks | React Server Actions / Keycloak\* |

<sub>\* dijalankan pada workflow yang relevan.</sub>

</details>

<details>
<summary><b>🤖 AI-assisted analysis</b> — dari data mentah jadi penjelasan</summary>
<br>

AI dipakai sebagai lapisan **analisis/triage**, bukan pengganti evidence teknis. Setiap finding dijelaskan dengan:

- **apa** yang ditemukan
- **endpoint / komponen** yang terkait
- **evidence** yang tersedia
- **konteks risiko**
- kemungkinan **false positive**
- **rekomendasi** perbaikan
- **prioritas** investigasi

</details>

<details>
<summary><b>🔐 Secrets detection</b> — detect, classify, redact</summary>
<br>

Secret-scanning engine mencari indikasi credential, API key, atau token pada artefak yang dianalisis.

```text
DETECT ─► CLASSIFY ─► REDACT (bila perlu) ─► EVIDENCE ─► REPORT
```

Secret asli tidak pernah ditampilkan di README, issue publik, screenshot, atau laporan yang dibagikan tanpa kebutuhan dan izin.

</details>

<details>
<summary><b>🧱 Scope-first</b> — no scope, no active test</summary>
<br>

Allowlist dan batasan target membuat workflow lebih mudah dikontrol. Contoh konsep:

```yaml
# konfigurasi aktual menyesuaikan kebutuhan lab/project
authorized_domains:
  - example.com

allow_subdomains: true

excluded_paths:
  - /logout
  - /delete
  - /destroy
  - /remove
```

</details>

<details>
<summary><b>📑 Anatomi finding</b> — evidence-first reporting</summary>
<br>

Output yang baik bukan cuma `VULNERABLE`, tetapi:

```text
Finding
├── Category
├── Target
├── Endpoint
├── Evidence
├── Confidence
├── Context
├── Reproduction notes
├── Remediation
└── References
```

</details>

### ☢️ nucleiweb — Automation Pipeline

<a href="https://github.com/HedyFake/nucleiweb"><img src="https://img.shields.io/badge/NODE_02-nucleiweb-7C3CFF?style=flat-square&logo=github&labelColor=030712" alt="Repo nucleiweb"></a>

Mengubah Nuclei dari workflow command-line menjadi **pipeline automation**: web interface, job management, background worker, pemrosesan JSONL, reporting, dan notifikasi Telegram.

```mermaid
flowchart LR
    T(["TARGET"]) --> UI["WEB UI<br/>+ JOB"] --> W["WORKER"] --> N{{"NUCLEI"}} --> L["JSONL"]
    L --> P["PARSER"] & G["GROUPING"]
    P & G --> R["REPORT"]
    R --> WEB["WEB UI"] & TG["TELEGRAM"]
    classDef n fill:#081A2A,stroke:#7C3CFF,color:#D7F9FF
    classDef hot fill:#12051E,stroke:#FF4FD8,color:#FFFFFF
    class T,UI,W,L,P,G,R,WEB,TG n
    class N hot
```

**Yang dipelajari:** `job lifecycle` `target normalization` `workspace per job` `background processing` `nuclei execution` `stdout/stderr handling` `JSONL parsing` `finding grouping` `per-target report` `group report` `telegram notification` `error handling`

### 🔬 Privacy, Awareness & OSINT Research

> [!CAUTION]
> **TrackMe** dan **CamHack** adalah PoC *security-awareness*, **bukan** alat untuk melacak orang atau mengakses kamera orang lain. Keduanya hanya dijalankan pada perangkat, akun, dan lab yang **dimiliki sendiri atau sudah memberi izin eksplisit**. Tanpa consent, tidak ada data.

| | 🌍 [TrackMe](https://github.com/HedyFake/TrackMe) | 📷 [CamHack](https://github.com/HedyFake/CamHack) | 🔍 [Photo](https://github.com/HedyFake/Photo) |
|---|---|---|---|
| **Domain** | Privacy research | Security awareness | OSINT · digital forensics |
| **Pertanyaan riset** | Data apa yang di-expose browser setelah izin diberikan? | Apa yang sebenarnya terjadi saat user menekan *Allow* vs *Deny*? | Informasi apa yang ikut terbawa diam-diam di sebuah foto? |
| **Yang dipelajari** | Permission model, consent, data minimization | Permission prompt, social-engineering awareness, data lifecycle | EXIF, metadata, indikator lokasi, privacy review |
| **Pelajaran utama** | Sistem harus mengumpulkan data seminimal mungkin | Keamanan juga soal consent & perilaku user | Gambar membawa lebih banyak info daripada yang terlihat |

```mermaid
flowchart LR
    U(["USER"]) --> P{"BROWSER<br/>PERMISSION"}
    P -->|"DENY"| X["TIDAK ADA DATA"]
    P -->|"ALLOW · lab berizin"| L["AUTHORIZED LAB"] --> S["SECURITY ANALYSIS"] --> M["DATA MINIMAL<br/>+ CLEAN UP"]
    classDef n fill:#081A2A,stroke:#00FF9D,color:#D7F9FF
    classDef stop fill:#12051E,stroke:#FF4FD8,color:#FF4FD8
    class U,P,L,S,M n
    class X stop
```

<details>
<summary><b>🌍 TrackMe</b> — data yang bisa di-expose browser</summary>
<br>

```text
Browser
 ├── Permission
 ├── Geolocation ── latitude · longitude · accuracy · altitude · speed · heading
 ├── Device info ── platform · CPU cores · memory · screen · battery · user-agent
 └── Privacy awareness
```

Nilai belajarnya bukan "mendapatkan lokasi", tetapi memahami cara kerja permission, data apa yang di-expose browser, kenapa consent penting, dan bagaimana sistem seharusnya **meminimalkan pengumpulan data**.

</details>

<details>
<summary><b>📷 CamHack</b> — fokus riset</summary>
<br>

`browser camera permission` `user consent` `privacy` `security awareness` `web server behavior` `public tunneling concepts` `data lifecycle`

Keamanan tidak hanya soal vulnerability teknis. **User consent, social-engineering awareness, permission prompt, dan data handling** juga bagian dari security.

</details>

<details>
<summary><b>🔍 Photo</b> — workflow analisis gambar</summary>
<br>

```text
IMAGE ─► FILE INSPECTION ─► METADATA / EXIF ─► TECHNICAL ANALYSIS
      ─► OSINT INDICATORS ─► PRIVACY REVIEW ─► REPORT
```

**Indikator:** `EXIF` `camera information` `image dimensions` `file properties` `metadata` `potential location indicators` `software/editor info` `privacy-sensitive info` `forensic observations`

</details>

<img src="./glitch-divider.svg" width="100%" alt="">

## 🧪 METODOLOGI

<img src="./security-workflow.svg" alt="Pipeline riset: target, izin, scope, recon, testing, evidence, AI triage, human review, report. Scope tidak jelas berarti stop." width="100%">

| # | Prinsip | Dalam praktik |
|:-:|---|---|
| `01` | **Scope First** | `Target → Authorization → Scope → Rules → Testing`. Tanpa scope, tidak ada active test |
| `02` | **Evidence First** | Temuan tanpa evidence diperlakukan sebagai *sinyal* yang masih harus divalidasi |
| `03` | **Reproducibility** | `Target → Request → Response → Observation → Evidence → Finding` harus bisa ditelusuri ulang |
| `04` | **Fail Closed** | Scope tidak jelas? Workflow berhenti, bukan diam-diam memperluas target |
| `05` | **Human Review** | AI & automation membantu analisis; keputusan validitas finding tetap di tangan manusia |

> [!IMPORTANT]
> **AI digunakan sebagai alat bantu analisis. Evidence teknis tetap menjadi dasar validasi.**

<p align="center">
<sub><b>DON'T JUST RUN TOOLS</b></sub><br>
<code>understand the tool</code> → <code>understand the protocol</code> → <code>understand the evidence</code> → <code>automate the repetitive</code> → <code>keep humans in the loop</code> → <code>produce readable reports</code>
</p>

<img src="./glitch-divider.svg" width="100%" alt="">

## 🧰 SECURITY STACK

<img src="./security-stack.svg" alt="Security stack: Python, PHP, JavaScript, Shell, Nuclei, Subfinder, OSINT, EXIF, JSONL, Telegram, Git" width="100%">

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)

![Nuclei](https://img.shields.io/badge/Nuclei-111111?style=for-the-badge)
![OSINT](https://img.shields.io/badge/OSINT-00FF9D?style=for-the-badge&labelColor=030712)
![Web Security](https://img.shields.io/badge/Web%20Security-FF2D75?style=for-the-badge)
![Digital Forensics](https://img.shields.io/badge/Digital%20Forensics-7C3CFF?style=for-the-badge)
![JSONL](https://img.shields.io/badge/JSONL-111827?style=for-the-badge&logo=json&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

<details>
<summary><b>🧰 Research toolbox</b> — konsep & tool yang pernah dipakai di project</summary>
<br>

`Nuclei` `Subfinder` `CORS scanning` `XSS testing` `Open Redirect testing` `CSRF testing` `HTTP security analysis` `Secrets scanning` `Content discovery` `OSINT` `EXIF analysis` `Browser APIs` `Telegram Bot API` `ngrok / tunneling (lab)` `JSONL pipelines` `HTML reporting` `AI-assisted analysis`

</details>

<details>
<summary><b>🏆 Capability matrix</b> — apa yang saya bangun</summary>
<br>

| Capability | Contoh |
|---|---|
| 🔎 Recon | Domain/subdomain & endpoint discovery |
| 🛡 Web Security | CORS, XSS, SQLi, AuthZ, SSRF, LFI, CSRF |
| 🤖 AI | Penjelasan finding, triage, bantuan report |
| ⚙ Automation | Worker, pipeline, JSONL |
| 📊 Reporting | Report HTML / Markdown |
| 📱 Integration | Notifikasi Telegram |
| 🕵 OSINT | Analisis gambar & metadata |
| 🔐 Privacy | Riset permission & data exposure di browser |
| 🎥 Awareness | Riset permission webcam |
| 🧪 Validation | Finding berbasis evidence |

</details>

<img src="./glitch-divider.svg" width="100%" alt="">

## 🚧 LAB RULES

```diff
+ [01] OWN IT OR HAVE PERMISSION
+ [02] DEFINE SCOPE
+ [03] COLLECT MINIMUM NECESSARY DATA
+ [04] DO NOT EXPOSE SECRETS
+ [05] VALIDATE BEFORE REPORTING
+ [06] KEEP EVIDENCE
+ [07] REPORT RESPONSIBLY
+ [08] CLEAN UP AFTER TESTING
- [!!] NO SCOPE    →  NO ACTIVE TEST
- [!!] NO CONSENT  →  NO DATA
```

> [!WARNING]
> Project yang berhubungan dengan geolocation, webcam, tunneling, data mirip credential, atau active scanning **hanya digunakan pada environment yang memang diizinkan**.

<img src="./glitch-divider.svg" width="100%" alt="">

## 🚀 ROADMAP

| ✅ SUDAH JALAN | ⏳ BERIKUTNYA |
|---|---|
| Security tooling experiments | More modular security engines |
| Web scanning workflows | Better evidence correlation |
| Mass / Single scan separation | More automated regression tests |
| Evidence-based reporting | More defensive security tooling |
| JSONL processing | Better visualization |
| Telegram integration | More reproducible research labs |
| OSINT / metadata analysis | `░░░ menunggu sinyal ░░░` |
| Privacy / security-awareness research | `░░░ menunggu sinyal ░░░` |
| AI-assisted analysis | `░░░ menunggu sinyal ░░░` |

<img src="./glitch-divider.svg" width="100%" alt="">

## 📈 SIGNAL STATS

<div align="center">

<img src="https://streak-stats.demolab.com?user=HedyFake&theme=black-ice&hide_border=true&background=030712&ring=00F5FF&fire=FF4FD8&currStreakLabel=00FF9D" alt="GitHub streak HedyFake">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HedyFake/HedyFake/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/HedyFake/HedyFake/output/snake-light.svg">
  <img alt="Ular yang memakan grid kontribusi GitHub" src="https://raw.githubusercontent.com/HedyFake/HedyFake/output/snake-dark.svg" width="100%">
</picture>

<sub>🐍 ular ini memakan grid kontribusi setiap 12 jam. Dibangkitkan oleh GitHub Actions, bukan sihir.</sub>

</div>

<img src="./glitch-divider.svg" width="100%" alt="">

<div align="center">

**Tool** menemukan sinyal · **Automation** mempercepat kerja · **AI** membantu memahami data<br>
tetapi **scope, evidence, validasi, dan manusia** tetap menjadi fondasi.

</div>

<details>
<summary><sub>⚠ jangan dibuka</sub></summary>
<br>

```text
          .-""""""""-.
        .'   _    _   '.
       /    (o)  (o)    \        kamu membukanya.
      |        __        |       tentu saja kamu membukanya.
      |      .'  '.      |
       \     '.__.'     /        rasa penasaran + izin  = riset
        '.            .'         rasa penasaran − izin  = masalah
          '-........-'
                                 pilih yang pertama.
```

</details>

<div align="center">

<img src="./end-transmission.svg" alt="Transmisi berakhir. Build, Break, Analyze, Learn, Secure." width="100%">

[![AISCAN](https://img.shields.io/badge/AISCAN-Repository-00F5FF?style=for-the-badge&logo=github&labelColor=030712)](https://github.com/HedyFake/AISCAN)
[![nucleiweb](https://img.shields.io/badge/nucleiweb-Repository-7C3CFF?style=for-the-badge&logo=github&labelColor=030712)](https://github.com/HedyFake/nucleiweb)
[![TrackMe](https://img.shields.io/badge/TrackMe-Research-00FF9D?style=for-the-badge&logo=github&labelColor=030712)](https://github.com/HedyFake/TrackMe)
[![CamHack](https://img.shields.io/badge/CamHack-Awareness-FF4FD8?style=for-the-badge&logo=github&labelColor=030712)](https://github.com/HedyFake/CamHack)
[![Photo](https://img.shields.io/badge/Photo-OSINT-FFD166?style=for-the-badge&logo=github&labelColor=030712)](https://github.com/HedyFake/Photo)

</div>
