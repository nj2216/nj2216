<p align="center">
  <img src="assets/header.svg" alt="Jeevan N, systems programmer: compilers, Linux kernel, RISC-V" width="100%">
</p>

<p align="center">
  <a href="https://njeevan.vercel.app"><img src="https://img.shields.io/badge/Website-c8702a?style=for-the-badge" alt="Website"></a>
  <a href="https://linkedin.com/in/nj2216"><img src="https://img.shields.io/badge/LinkedIn-18181b?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/nj2216?tab=repositories"><img src="https://img.shields.io/badge/Repositories-18181b?style=for-the-badge&logo=github" alt="Repositories"></a>
</p>

## About

I work close to the hardware: compiler passes, Linux internals and RISC-V performance. My goal is a career in firmware and kernel engineering.

| | |
|---|---|
| **Studying** | B.S. (Hons) Computer Science, final year, SSSIHL |
| **Role** | Network administrator, SSSIHL |
| **Final-year project** | Dynamic binary instrumentation with DynamoRIO |
| **Studio** | Founder, Code Boole Studio (freelance and creative coding) |

## Featured work

### Laya Neural Loop Director
An LLVM loop pass that uses a fine-tuned ModernBERT to choose how each loop is optimised. Inference runs inside Clang through ONNX Runtime.

```mermaid
flowchart LR
    A[Loop in LLVM IR] --> B{Triage gate}
    B -- trivial --> C[Skipped]
    B -- worth it --> D[ModernBERT<br/>ONNX Runtime]
    D --> E[VF · IF · UF<br/>tail folding]
    E --> F[Safety clamps]
    F --> G[Optimised loop]
```

| Benchmark | Result |
|---|---|
| PolyBench, 30 kernels | **1.257x** geomean speedup |
| `3mm` / `2mm` | **4.43x** / **4.06x** |
| TSVC, 151 loops | 1.006x to 1.015x geomean |
| Linpack | About parity |

[View repository →](https://github.com/nj2216/micro-ir-loop-director)

---

### OpenRVBench
A modular benchmark suite for RISC-V hardware, built for boards such as the Orange Pi RV2 and VisionFive 2.

`CPU` `RVV` `Memory` `Crypto` `Storage` `Network` `AI` `Thermal`

```bash
curl -fsSL https://raw.githubusercontent.com/nj2216/openrvbench/main/scripts/install.sh | bash
openrvbench run all
```

[View repository →](https://github.com/nj2216/openrvbench)

---

### c~mi
A camera application for Xubuntu/XFCE, written in C++ with Qt6 Widgets, raw V4L2 and FFmpeg, with a Dockerised static build on GitHub Actions.

[View repository →](https://github.com/nj2216/c-mi)

## Systems practice

| Repository | Focus |
|---|---|
| [linux-driver-programs](https://github.com/nj2216/linux-driver-programs) | Linux driver programming |
| [linux-programs](https://github.com/nj2216/linux-programs) | Processes, signals, raw syscall I/O |
| [riscv-binary-intelligence](https://github.com/nj2216/riscv-binary-intelligence) | ELF parsing and ISA detection |
| [dynascope](https://github.com/nj2216/dynascope) | DynamoRIO clients on x86-64 |

<details>
<summary><b>Other projects</b></summary>
<br>

| Project | Description |
|---|---|
| [Sabotage Studio](https://github.com/nj2216/sabostudio) | Peer-to-peer multiplayer party game in the browser |
| [CineCut](https://github.com/nj2216/cinecut) | Desktop scene trimmer and audio/subtitle filter |
| [Jvincipy](https://github.com/nj2216/jvincipy) | Write HTML with Python objects |
| [Jyinit](https://github.com/nj2216/jyinit) | Project scaffolder |

</details>

## Toolbox

**Languages**<br>
![C](https://img.shields.io/badge/C-18181b?style=flat-square&logo=c&logoColor=c8702a)
![C++](https://img.shields.io/badge/C++-18181b?style=flat-square&logo=cplusplus&logoColor=c8702a)
![Python](https://img.shields.io/badge/Python-18181b?style=flat-square&logo=python&logoColor=c8702a)
![TypeScript](https://img.shields.io/badge/TypeScript-18181b?style=flat-square&logo=typescript&logoColor=c8702a)

**Systems and tooling**<br>
![Linux](https://img.shields.io/badge/Linux-18181b?style=flat-square&logo=linux&logoColor=c8702a)
![LLVM](https://img.shields.io/badge/LLVM-18181b?style=flat-square&logo=llvm&logoColor=c8702a)
![RISC-V](https://img.shields.io/badge/RISC--V-18181b?style=flat-square&logo=riscv&logoColor=c8702a)
![CMake](https://img.shields.io/badge/CMake-18181b?style=flat-square&logo=cmake&logoColor=c8702a)
![Git](https://img.shields.io/badge/Git-18181b?style=flat-square&logo=git&logoColor=c8702a)

---

<p align="center"><sub>Interested in compiler, kernel or firmware work? <a href="https://linkedin.com/in/nj2216">Let's talk.</a></sub></p>
