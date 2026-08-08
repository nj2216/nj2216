# Jeevan N

Systems programmer & indie dev — RISC-V benchmarking, Linux kernel internals, and the occasional multiplayer game. [njeevan.vercel.app](https://njeevan.vercel.app)

---

## Linux Internals Practice

Hands-on exploration of Linux kernel subsystems from userspace — process lifecycle, signal handling, and raw syscall-level I/O, built one primitive at a time with no libc wrappers where it matters.

```bash
git clone https://github.com/nj2216/linux-programs
cd linux-programs && tree
```

[![Linux Internals](https://img.shields.io/badge/Linux-Internals-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/nj2216/linux-programs)
[![C](https://img.shields.io/badge/C-POSIX-00599C?style=flat-square&logo=c&logoColor=white)](https://github.com/nj2216/linux-programs)

**Covered so far:**
- **Process subsystem** — zombie & orphan processes, worker children, parent-child exit codes
- **Signals** — `sigaction()` rewrite, advanced signal handling
- **Syscalls** — `cat`, `cp`, `wc` reimplemented with raw `open()`/`read()`/`write()`/`lseek()`

---

## OpenRVBench

Open-source benchmark suite for RISC-V hardware — CPU, vector (RVV), memory, crypto, storage, network, AI, and thermal. Built for boards like the Orange Pi RV2 and VisionFive 2.

```bash
curl -fsSL https://raw.githubusercontent.com/nj2216/openrvbench/main/scripts/install.sh | bash
openrvbench run all
```

[![OpenRVBench](https://img.shields.io/badge/OpenRVBench-v1.0.0-6ee7b7?style=flat-square&logo=github)](https://github.com/nj2216/openrvbench)
[![RISC-V](https://img.shields.io/badge/RISC--V-rv64gcv-fcd34d?style=flat-square)](https://riscv.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-a5b4fc?style=flat-square)](https://github.com/nj2216/openrvbench/blob/main/LICENSE)

---

## Sabotage Studio

Browser-based asymmetric multiplayer party game with a host-authoritative peer-to-peer architecture — no server relay for game state.

```bash
git clone https://github.com/nj2216/sabostudio
cd sabostudio && npm install
```

| Layer | Technology |
|-------|-----------|
| Networking | PeerJS (P2P, host-authoritative) |
| Client | TypeScript |
| Architecture | Lobby → Game state machine |

[![Sabotage Studio](https://img.shields.io/badge/Sabotage_Studio-PeerJS-c084fc?style=flat-square&logo=javascript&logoColor=white)](https://github.com/nj2216/sabostudio)

---

## CineCut

Desktop app for trimming movie scenes, censoring audio, and filtering subtitle content — built with Electron, React, and FFmpeg.

| Layer | Technology |
|-------|-----------|
| Desktop shell | Electron 30 |
| UI | React 18 + Vite |
| State | Zustand |
| Video | FFmpeg via fluent-ffmpeg |
| Subtitles | Custom SRT parser |
| Build | electron-vite |

[![CineCut](https://img.shields.io/badge/CineCut-Electron-47848F?style=flat-square&logo=electron&logoColor=white)](https://github.com/nj2216/cinecut)

---

## Projects

| | Project | Stack |
|--|---------|-------|
| 🐧 | **[linux-internals-practice](https://github.com/nj2216/linux-programs)** — kernel subsystems from scratch (processes, signals, syscalls) | C, POSIX |
| 🔬 | **[OpenRVBench](https://github.com/nj2216/openrvbench)** — RISC-V benchmark suite | C++17, Python, CMake |
| 🕹️ | **[Sabotage Studio](https://github.com/nj2216/sabostudio)** — asymmetric multiplayer party game | TypeScript, PeerJS |
| 🎬 | **[CineCut](https://github.com/nj2216/cinecut)** — movie scene editor & censorship tool | Electron, React, FFmpeg |
| 🧠 | **[riscv-binary-intelligence](https://github.com/nj2216/riscv-binary-intelligence)** — RISC-V binary analysis toolkit | Python, FastAPI, ELF |
| 🎵 | **MedPlay** — web-based LAN media player | Flask, Python, JS |
| 🧩 | **[Jvincipy](https://github.com/nj2216/jvincipy)** — write HTML with Python objects | Python |
| 🪄 | **[Jyinit](https://github.com/nj2216/jyinit)** — project scaffolder | Python |
| 🩺 | **Healthcare Dashboard** *(private)* — health monitoring & analytics | TypeScript, React |
| ⚙️ | **SaiRaksha** *(in progress)* — cloud wearable health monitor | Python, Edge AI |

---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000?style=flat-square&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## Currently

- Exploring the **Linux kernel** and its subsystems — process management, signals, and syscalls, from the ground up
- Shipping **OpenRVBench v1.0** to the RISC-V community
- Building **riscv-binary-intelligence** — ELF parsing, ISA detection, binary analysis
- Building **SaiRaksha** — cloud-based wearable health monitoring

---

## Code Boole Studio

Freelance dev studio for web & app builds — Next.js sites, React Native apps, custom client work. [codebooolestudio](https://njeevan.vercel.app)

---

[LinkedIn](https://linkedin.com/in/nj2216) · [Website](https://njeevan.vercel.app) · [GitHub](https://github.com/nj2216)