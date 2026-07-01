# Development Setup & Workflow

## 1. Overview

This page explains how to set up the development environment and follow the workflow used in this project.

The project currently focuses on **RTL development and simulation** for a modular Single-Cycle RV32I RISC-V processor written in Verilog. At this stage, FPGA tools such as Vivado are **not required** — all verification is done through simulation using open-source tools.

All design verification is performed using Icarus Verilog and GTKWave.

---

## 2. Required Tools

- **VS Code** — Primary code editor used for writing and managing Verilog source files.
- **Git** — Version control system used to track changes and collaborate with the team.
- **GitHub Account** — Required to clone the repository, push changes, and open pull requests.
- **Icarus Verilog** — Open-source simulator used to compile and simulate Verilog designs.
- **GTKWave** — Waveform viewer used to inspect simulation output and debug signals.
- **Verilog/SystemVerilog VS Code Extension** — Adds Verilog-specific language support to VS Code.

---

## 3. Software Installation

Installation steps below are for **Windows** and with **macOS** commands included where applicable.

### Git

Git is used to clone the repository, manage versions, and collaborate through commits and pull requests.

- Official download: https://git-scm.com/downloads

**Windows**
1. Download the installer from the link above.
2. Run the installer and accept the default settings.
3. Verify installation:
```bash
git --version
```

**macOS (Homebrew)**
```bash
brew install git
```

### Icarus Verilog

Icarus Verilog is used to compile and simulate Verilog modules.

- Official download: https://bleyer.org/icarus/

**Windows**
1. Download the Windows installer from the link above.
2. Run the installer and follow the setup steps.
3. Ensure it is added to your system `PATH` during installation.

**macOS (Homebrew)**
```bash
brew install icarus-verilog
```

**Verify installation**
```bash
iverilog -V
```

> **Note:** If `iverilog` is not recognized after installation, make sure its install folder was added to your system `PATH`, then restart your terminal (or VS Code) and try again.

### GTKWave

GTKWave is used to view waveform output generated from simulations, allowing you to inspect signal behavior over time.

- Official download: https://gtkwave.sourceforge.net/

**Windows**
1. Download the installer from the link above.
2. Run the installer and complete the setup.

**macOS (Homebrew)**
```bash
brew install gtkwave
```

**Launch GTKWave**

On Windows, GTKWave is usually opened via the Start Menu, or directly by opening a `.vcd` file. It can also be launched from the terminal with a waveform file:
```bash
gtkwave wave.vcd
```

> **Note:** If the `gtkwave` command isn't recognized, check that its install directory is added to your `PATH`, then restart your terminal.

### VS Code Extension

Install a Verilog/SystemVerilog extension from the VS Code Marketplace.

Recommended: **Verilog-HDL/SystemVerilog** by Masahiro Hiramori — the most widely used extension for this purpose.


1. Go to the Extensions panel (`Ctrl+Shift+X`) in VS Code.
3. Search for **Verilog-HDL/SystemVerilog**.
4. Install the extension by **Masahiro Hiramori**.

This provides:
- Syntax highlighting
- Code completion
- A better overall editing experience for Verilog source files

### Recommended .gitignore

Simulation runs generate temporary files (compiled binaries, waveform dumps) that shouldn't be committed. Add a `.gitignore` file at the repo root with:
```
*.vcd
sim
*.out
*.vvp
```

---

## 4. Development Workflow

The typical development workflow for this project is as follows:

1. Write or modify a Verilog module.
2. Create or update the corresponding testbench.
3. Compile the design using Icarus Verilog.
4. Run the compiled simulation to generate output/waveform files.
5. Open the generated waveform in GTKWave.
6. Debug if needed.
7. Repeat until the module behaves correctly.
8. Commit and push changes using Git.

---

## 5. Running a Simulation

Below is a generic example of compiling and running a simulation.

**Step 1: Compile the design and testbench**
```bash
iverilog -o sim module.v module_tb.v
```
This compiles the design file and its testbench into a simulation executable named `sim`.

**Step 2: Run the simulation**
```bash
vvp sim
```
This executes the compiled simulation and generates a waveform dump file (e.g. `wave.vcd`).

**Step 3: View the waveform**
```bash
gtkwave wave.vcd
```
This opens the generated waveform file in GTKWave for signal inspection and debugging.

> Before working on actual project modules, it's a good idea to run a tiny known-working Verilog + testbench pair through this same flow. This confirms your entire toolchain (iverilog → vvp → gtkwave) is working correctly before you start debugging real code.

---

## 6. Current Project Scope

The current phase of the project focuses on:

- Single-Cycle RV32I CPU design
- RTL implementation in Verilog
- Module-level verification
- Testbench development
- Waveform debugging using simulation tools

---

## 7. Future Tools

The following tools may be introduced in later stages of the project:

- **Vivado** — for FPGA synthesis and implementation
- **Verilator** — for faster, cycle-accurate simulation
- **RISC-V GCC Toolchain** — for compiling test programs to run on the processor

These are not required for the current phase.

---

 