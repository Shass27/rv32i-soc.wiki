# RV32I Verification Suite — Complete Session Documentation

> **Covers**: Everything implemented in the "Implementing RISC-V Verification Suite" session.  
> **Project**: [`rv32i-soc`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc) — a single-cycle RV32I soft-core processor

---

## Table of Contents

1. [Why We Did This](#1-why-we-did-this)
2. [Background: What is `riscv-tests`?](#2-background-what-is-riscv-tests)
3. [How the Test Framework Works (First Principles)](#3-how-the-test-framework-works-first-principles)
4. [Repository Changes Made](#4-repository-changes-made)
5. [Step-by-Step: How to Use the Verification Suite](#5-step-by-step-how-to-use-the-verification-suite)
6. [Understanding the Simulation Output](#6-understanding-the-simulation-output)
7. [Bugs Found and Fixed](#7-bugs-found-and-fixed)
8. [Final Unresolved Error — BNE Not Implemented](#8-final-unresolved-error--bne-not-implemented)
9. [What Needs to Be Done Next](#9-what-needs-to-be-done-next)

---

## 1. Why We Did This

### The Problem with the Original `program.hex`

Before this session, the project's [`program.hex`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/program.hex) was a hand-crafted 9-line file containing about 7 instructions on "happy path" values:

```
// Original hand-written program.hex:
@00000000
00000093  // addi x1, x0, 0
00108113  // addi x2, x1, 1
...
```

This only tested that the CPU *doesn't crash* — it doesn't verify correctness. It never tested:
- Negative numbers / sign extension
- Edge cases (adding 0, overflow behavior)
- Instruction interactions
- Corner cases like `add x0, x1, x2` (x0 must always be 0)

### Why `riscv-tests` Is Better

The official RISC-V community test suite ([`riscv-software-src/riscv-tests`](https://github.com/riscv-software-src/riscv-tests)) provides:
- **~40 individual test vectors per instruction** — positive, negative, zero, max/min values
- **Automated pass/fail** — the test writes `1` to a special memory location on success, or a failure code on error
- **Standard coverage** — any real RISC-V CPU must pass these

---

## 2. Background: What is `riscv-tests`?

```
riscv-tests/
├── env/
│   └── p/                  ← "physical" (bare-metal) test environment
│       ├── riscv_test.h    ← macros: TEST_CASE, RVTEST_PASS, RVTEST_FAIL
│       └── link.ld         ← linker script (we replaced with our own)
└── isa/
    ├── rv32ui/             ← RV32 user-mode integer tests
    │   ├── add.S           ← ADD instruction tests (~40 cases)
    │   ├── sub.S
    │   ├── addi.S
    │   ├── lw.S
    │   ├── sw.S
    │   ├── beq.S
    │   └── jal.S
    └── macros/
        └── scalar/
            └── test.h      ← TEST_CASE macro implementation
```

### The Seven Tests We Target

| Test | Instruction | What It Verifies |
|------|-------------|-----------------|
| `add` | `ADD rd, rs1, rs2` | R-type, ALU add, all register combos |
| `sub` | `SUB rd, rs1, rs2` | R-type, ALU subtract, borrow |
| `addi` | `ADDI rd, rs1, imm` | I-type, sign-extended immediate |
| `lw` | `LW rd, offset(rs)` | Load 32-bit word from memory |
| `sw` | `SW rs2, offset(rs1)` | Store 32-bit word to memory |
| `beq` | `BEQ rs1, rs2, offset` | Branch if equal |
| `jal` | `JAL rd, offset` | Jump and link (subroutine call) |

---

## 3. How the Test Framework Works (First Principles)

### The Big Picture Flow

```
add.S (assembly source)
    │
    ▼  riscv64-unknown-elf-gcc (with -march=rv32i)
    │
ELF binary (rv32ui-p-add)
    │  ← structured: has .text, .data, .tohost sections, debug info, etc.
    │
    ▼  riscv64-unknown-elf-objcopy -O verilog --verilog-data-width=4
    │
program.hex  (Verilog hex format, raw 32-bit words)
    │
    ▼  $readmemh() in inst_mem.v
    │
Your CPU executes it  →  result written to memory[0x1000]
    │
    ▼  tb_riscv_test.v polls memory[1024] every clock
    │
[PASS] or [FAIL] or [TIMEOUT]
```

### Inside a Test: `add.S`

Every `.S` test file follows this structure:

```assembly
# Generated startup code (from env/p/riscv_test.h):
_start:
    jal   x0, reset_vector      # Jump over .tohost section

.tohost:                         # at 0x1000 — this is the pass/fail register
    .word 0                      # initially 0

reset_vector:
    csrr  a0, mhartid            # read hardware thread ID (should be 0)
    bnez  a0, _wait              # if not hart 0, spin forever
    # ... initialize CSRs, clear registers ...
    jal   x0, _start_test        # jump to actual test

_start_test:
    # TEST_CASE 1 — add x1, x0, x0 → expected 0
    li    t1, 1                  # expected = 1... no wait, example:
    add   t0, x0, x0             # t0 = 0 + 0 = 0
    li    t1, 0                  # expected = 0
    bne   t0, t1, fail           # if t0 != t1, branch to fail

    # TEST_CASE 2 — add x1, x1, x1 → ...
    # ... (about 40 cases like this)

pass:
    li    a0, 1
    sw    a0, tohost             # write 1 → PASS

fail:
    # testnum is the failing test number
    sll   a0, testnum, 1
    ori   a0, a0, 1
    sw    a0, tohost             # write (N<<1)|1 → FAIL test N
```

### The `tohost` Protocol

This is the key pass/fail mechanism:

| Value written to `tohost` (address `0x1000`) | Meaning |
|---------------------------------------------|---------|
| `0x00000001` | **PASS** — all test cases passed |
| `0x00000003` | FAIL — test case #1 failed (`3 >> 1 = 1`) |
| `0x00000005` | FAIL — test case #2 failed (`5 >> 1 = 2`) |
| `0xNNNNNNN1` (odd, not 1) | FAIL — test case `N >> 1` |
| Never written | **TIMEOUT** — CPU is stuck or crashed |

The formula is: `tohost = (failing_test_number << 1) | 1`

### Why `tohost` is at `0x1000`

Our custom linker script [`link_rv32i.ld`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/test_bench/link_rv32i.ld) lays out memory like this:

```
0x00000000  .text.init     ← startup code + test instructions
0x00001000  .tohost        ← pass/fail register (byte addr = 0x1000)
0x00002000  .text          ← (unused for these tests)
0x00003000  .data          ← (unused)
```

In word-addressed memory: `0x1000 >> 2 = 0x400 = 1024`

So the testbench checks `data_memory.memory[1024]`.

---

## 4. Repository Changes Made

### Summary Table

| File | Type | Change | Reason |
|------|------|---------|--------|
| [`elf_to_hex.sh`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/elf_to_hex.sh) | **NEW** | Compile + convert script | Automates the `.S → .hex` pipeline |
| [`hardware/test_bench/tb_riscv_test.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/test_bench/tb_riscv_test.v) | **NEW** | riscv-tests testbench | Detects PASS/FAIL/TIMEOUT via `tohost` |
| [`hardware/test_bench/link_rv32i.ld`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/test_bench/link_rv32i.ld) | **NEW** | Custom linker script | Places `.tohost` at `0x1000` |
| [`hardware/src/core/if/data.hex`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/data.hex) | **NEW** | Zeroed data memory | Prevents `$readmemh` "not enough words" warning |
| [`hardware/src/core/if/inst_mem.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/inst_mem.v) | **MODIFIED** | `1024 → 2048` words; fixed hex path | `program.hex` needs >1024 words (tohost at word 1024) |
| [`hardware/src/core/mem/data_memory.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/mem/data_memory.v) | **MODIFIED** | `1024 → 2048` words; fixed hex path | `tohost` is at word index 1024 (needs index 0–2047) |
| [`hardware/src/core/cpu_top.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/cpu_top.v) | **MODIFIED** | Fixed multi-driver bug on `target` wire | PC was becoming `X` (unknown) on first instruction |

---

### Change 1: `elf_to_hex.sh` (NEW)

**Purpose**: One-command test loader. Takes a test name (`add`, `sub`, etc.) and:
1. Compiles the `.S` file using the RISC-V GCC cross-compiler
2. Converts the ELF output to Verilog hex format

```bash
# Usage:
./elf_to_hex.sh add    # loads add test
./elf_to_hex.sh sub    # loads sub test
```

**Key compiler flags explained:**

| Flag | Meaning |
|------|---------|
| `-march=rv32i_zicsr` | Target RV32I with CSR extension (needed for `csrr`) |
| `-mabi=ilp32` | 32-bit integer ABI |
| `-nostdlib -nostartfiles` | No C standard library — bare metal |
| `-T link_rv32i.ld` | Our custom linker script |
| `-I env/p -I macros/scalar` | Include paths for `riscv_test.h` macros |

**Conversion step:**
```bash
riscv64-unknown-elf-objcopy -O verilog --verilog-data-width=4 input.elf output.hex
```

- `-O verilog` → output in Verilog `$readmemh` format (uses `@address` notation)
- `--verilog-data-width=4` → each memory word is 4 bytes (32-bit), matching your `inst_mem.v`

---

### Change 2: `tb_riscv_test.v` (NEW)

**Purpose**: A testbench that actually tells you if the test passed or failed, instead of just dumping register values.

```verilog
localparam TOHOST_IDX  = 1024;   // 0x1000 >> 2
localparam MAX_CYCLES  = 500000;

// Poll tohost every clock cycle
if (uut.u_mem.dmem.memory[TOHOST_IDX] != 32'b0) begin
    if (uut.u_mem.dmem.memory[TOHOST_IDX] == 32'd1)
        $display("[PASS] Test completed successfully at cycle %0d", cycle);
    else
        $display("[FAIL] Test failed — test case #%0d  (tohost=0x%08h)",
                 uut.u_mem.dmem.memory[TOHOST_IDX] >> 1, ...);
end
```

The testbench accesses data memory using the hierarchical path: `uut → u_mem (mem_stage) → dmem (data_memory) → memory[1024]`.

---

### Change 3: `link_rv32i.ld` (NEW)

**Purpose**: Custom linker script that places program sections at addresses matching our CPU's memory map.

```ld
. = 0x00000000;           // program starts at address 0 (matches PC reset)
.text.init : { ... }      // startup code + test code

. = ALIGN(0x1000);
.tohost : { ... }         // pass/fail at 0x1000 = word index 1024
```

Without this, the standard `riscv-tests` linker script would place `.tohost` at a different address not accessible via our simple memory model.

---

### Change 4: `data.hex` (NEW)

**Purpose**: A file of zeroed words to pre-initialize `data_memory`. Without it, `$readmemh` throws:

```
WARNING: data.hex: Not enough words in file for array
```

The file contains 2048 zero-words in Verilog hex format, one line per 4 words.

---

### Change 5: `inst_mem.v` (MODIFIED)

**Before:**
```verilog
reg [31:0] mem [0:1023];
$readmemh("program.hex", mem);
```

**After:**
```verilog
reg [31:0] mem [0:2047];
$readmemh("hardware/src/core/if/program.hex", mem);
```

**Why the size change?** The `program.hex` for a riscv-test contains both `.text.init` (up to word 1023) **and** `.tohost` starting at word 1024. With only 1024 entries (indices 0–1023), loading word 1024 causes:
```
WARNING: inst_mem: address (0x400) is out of range [0x0:0x3ff]
```

**Why the path change?** The simulation must be run from the **project root** (`rv32i-soc/`). Using the relative path `"hardware/src/..."` ensures it resolves correctly regardless of where you `cd`.

---

### Change 6: `data_memory.v` (MODIFIED)

**Before:**
```verilog
parameter MEM_SIZE = 1024
$readmemh("data.hex", memory);
```

**After:**
```verilog
parameter MEM_SIZE = 2048
$readmemh("hardware/src/core/if/data.hex", memory);
```

**Why 2048?** The `tohost` pass/fail register lives at word index 1024 inside data memory. A 1024-word array has valid indices 0–1023; index 1024 would be out of bounds. With 2048 words (indices 0–2047), word 1024 is valid.

**Why the path change?** Same reason as `inst_mem.v` — must resolve from the project root.

---

### Change 7: `cpu_top.v` (MODIFIED — Critical Bug Fix)

This was the **root cause of all the X (unknown) values** in simulation.

**The Bug: Multi-Driver Conflict on `target` Wire**

Before the fix, both `branch_logic` and `jump_logic` were driving the **same** `target` wire simultaneously:

```verilog
// BROKEN (before fix):
branch_logic u_branch (
    ...
    .target (target)   // ← drives 'target'
);

jump_logic u_jump (
    ...
    .target (target)   // ← ALSO drives 'target'  ← CONFLICT!
);
```

In Verilog, when two modules simultaneously drive the same wire to **different values** (which happens on the very first instruction — a `JAL`), the simulator resolves the conflict to `X` (unknown). Since `target` feeds the program counter, the **PC immediately becomes X**, and every subsequent signal in the CPU becomes X. This is why the simulation showed:

```
[TIMEOUT] tohost never written after 500000 cycles.
          Last PC = 0xxxxxxxxx          ← all X
          tohost  = 0xxxxxxxxx
```

**The Fix: Separate Wires + Priority MUX**

```verilog
// FIXED (after fix):

// Separate wires for each logic block
wire [31:0] branch_target;
wire [31:0] jump_target;

// branch drives its own wire
branch_logic u_branch (
    ...
    .target (branch_target)   // ← only drives branch_target
);

// jump drives its own wire
jump_logic u_jump (
    ...
    .target (jump_target)     // ← only drives jump_target
);

// A single MUX selects the winner, with jump taking priority
wire [31:0] target;
assign target = jump ? jump_target : branch_target;
```

**Also fixed**: JAL return address (`pc+4`) now correctly written to `rd`:

```verilog
// JAL must write pc+4 back to rd (return address)
wire [31:0] final_wb_data;
assign final_wb_data = jump ? jump_ret_addr : wb_data;

// Register file uses final_wb_data instead of wb_data
reg_file u_regfile (
    ...
    .WriteData (final_wb_data),
    ...
);
```

---

## 5. Step-by-Step: How to Use the Verification Suite

### Prerequisites

You need the following installed:
- `iverilog` (Icarus Verilog simulator)
- `vvp` (Icarus Verilog runtime)
- `riscv64-unknown-elf-gcc` (RISC-V cross-compiler)
- `riscv64-unknown-elf-objcopy` (ELF manipulation tool)
- The `riscv-tests` repo cloned at `/Users/shaswaths/Documents/Electronika/riscv-tests`

### One-Time Setup

Build the riscv-tests source (only need to do this once):

```bash
cd /Users/shaswaths/Documents/Electronika/riscv-tests
autoconf                              # generates ./configure from configure.ac
./configure --prefix=$(pwd)/install   # sets up build system
make isa XLEN=32                      # builds all rv32ui tests
```

> **Why `XLEN=32`?** The repo defaults to 64-bit (`XLEN=64`). Without this flag, the Makefile skips all `rv32ui` tests — it thinks there's nothing to build.

### Running a Test

**Always run from the project root:**

```bash
cd /Users/shaswaths/Documents/Electronika/rv32i-soc
```

**Step 1 — Load the test:**
```bash
./elf_to_hex.sh add        # or: sub, addi, lw, sw, beq, jal
```

This compiles the test and writes `program.hex` to `hardware/src/core/if/program.hex`.

**Step 2 — Compile the simulation:**
```bash
iverilog -o build/sim_out \
  hardware/test_bench/tb_riscv_test.v \
  hardware/src/core/cpu_top.v \
  hardware/src/core/if/inst_mem.v \
  hardware/src/core/if/program_counter.v \
  hardware/src/core/id/control_unit.v \
  hardware/src/core/id/immediate_gen.v \
  hardware/src/core/id/branch.v \
  hardware/src/core/id/jump.v \
  hardware/src/core/ex/alu_control.v \
  hardware/src/core/ex/alu_module.v \
  hardware/src/core/ex/alu_src_mux.v \
  hardware/src/core/ex/reg_file.v \
  hardware/src/core/mem/mem_stage.v \
  hardware/src/core/mem/data_memory.v \
  hardware/src/core/mem/writeback_mux.v
```

**Step 3 — Run the simulation:**
```bash
vvp build/sim_out
```

**Repeat for each test** — only Step 1 changes (the test name). Steps 2 and 3 are always the same.

---

## 6. Understanding the Simulation Output

### Output Case 1: PASS ✅

```
VCD info: dumpfile riscv_test.vcd opened for output.
[PASS] Test completed successfully at cycle 1523
       PC at halt = 0x000004a8
```

- `cycle 1523` — the CPU executed 1523 clock cycles before writing `1` to `tohost`
- `PC at halt` — the address of the `halt` instruction (infinite loop after PASS)
- The `.vcd` file was generated — open it with GTKWave to view waveforms

### Output Case 2: FAIL ❌

```
[FAIL] Test failed — test case #3  (tohost=0x00000007, cycle=892)
       PC at halt = 0x000003f0
```

- `test case #3` — the 3rd `TEST_CASE` macro in the `.S` file failed
- `tohost=0x00000007` — raw value: `7 >> 1 = 3` (test 3), bit 0 = 1 (failure flag)
- To debug: open the test's `.S` file, find `TEST_CASE( 3, ...)`, understand what that case tests

### Output Case 3: TIMEOUT ⏰

```
[TIMEOUT] tohost never written after 500000 cycles.
          Last PC = 0x000000d0
          tohost  = 0xxxxxxxxx
```

| Symptom | Meaning |
|---------|---------|
| `Last PC = 0xxxxxxxxx` | CPU is completely broken — X propagation (wiring bug) |
| `Last PC = 0x000000d0` | CPU is running but stuck in a specific loop |
| `tohost = 0xxxxxxxxx` | Data memory isn't working (X propagation) |
| `tohost = 0x00000000` | CPU ran but never reached the PASS/FAIL write |

**When you see PC = `0x000000d0`:** The CPU executed up to that address and is looping. In our session, address `0xd0` was the `bnez a0, 0xd0` instruction — the startup code's hart-ID check. The CPU got stuck there because `BNE` wasn't implemented.

### Reading the VCD Waveform

```bash
gtkwave riscv_test.vcd
```

Key signals to inspect:
- `tb_riscv_test/uut/pc` — program counter (should increment by 4 each cycle)
- `tb_riscv_test/uut/instr` — current instruction word being executed
- `tb_riscv_test/uut/u_mem/dmem/memory[1024]` — the `tohost` register

---

## 7. Bugs Found and Fixed

### Bug 1: `zsh: event not found: /bin/bash`

**What happened:** Tried to paste `#!/bin/bash` directly into the terminal.

**Root cause:** The `!` character in zsh triggers **history expansion** — it tries to substitute the previous command. `#!/bin/bash` → zsh tries to run `!` (the previous command) and appends `/bin/bash` to it — which fails.

**Fix:** Never paste script contents directly into the terminal. The agent created the file using `cat > file.sh << 'EOF' ... EOF`. The single quotes around `'EOF'` tell zsh to treat the content literally (no history expansion).

---

### Bug 2: `make isa` produced nothing

**What happened:** Running `make isa` without flags completed with "Nothing to be done."

**Root cause:** `riscv-tests` defaults to building 64-bit tests (`XLEN=64`). Since this is an RV32I CPU, none of the `rv32ui` (32-bit user integer) tests were being built.

**Fix:** `make isa XLEN=32`

---

### Bug 3: `address (0x400) is out of range [0x0:0x3ff]`

**What happened:** iverilog/vvp warned that `program.hex` was writing to address `0x400` (word 1024) but `inst_mem` only had entries `0x0–0x3FF` (1024 entries, indices 0–1023).

**Root cause:** The `riscv-tests` binary places `.tohost` at byte address `0x1000` = word index 1024. The original `inst_mem.v` only had 1024 words (0–1023), so word 1024 is out of bounds.

**Fix:** Increased `inst_mem` memory to 2048 words: `reg [31:0] mem [0:2047]`

---

### Bug 4: `data.hex: Not enough words in file for array`

**What happened:** `data_memory.v` tried to load `data.hex` but the file was essentially empty.

**Root cause:** The original `data.hex` was a placeholder. `$readmemh` couldn't fill 2048 words from it.

**Fix:** Created a proper [`data.hex`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/data.hex) containing 2048 zero-words.

---

### Bug 5: `No such file or directory` for `tb_riscv_test.v`

**What happened:** Running `iverilog` from inside the `build/` directory with paths like `hardware/test_bench/tb_riscv_test.v`.

**Root cause:** The path `hardware/test_bench/...` is relative to the **project root** (`rv32i-soc/`). When run from inside `build/`, it expands to `build/hardware/test_bench/...` which doesn't exist.

**Fix:** Always run from the project root:
```bash
cd /Users/shaswaths/Documents/Electronika/rv32i-soc
```

---

### Bug 6: `PC = 0xxxxxxxxx` — Multi-Driver Conflict (Critical)

**What happened:** After the first fix to `program.hex` loading, the simulation ran but reported:

```
[TIMEOUT] tohost never written after 500000 cycles.
          Last PC = 0xxxxxxxxx
```

Every signal in the CPU was `X` (unknown/undefined).

**Root cause:** In the original [`cpu_top.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/cpu_top.v), both `branch_logic` and `jump_logic` had their `.target` port wired to the **same** `target` wire:

```verilog
// Both driving the SAME wire simultaneously:
branch_logic u_branch (.target(target), ...);
jump_logic   u_jump   (.target(target), ...);  // ← conflict!
```

The very first instruction in every `riscv-tests` binary is a `JAL` (Jump and Link):

```assembly
0500006F   ← JAL x0, 0x50 (jump over .tohost region)
```

When executing JAL:
- `jump_logic` drives `target = pc + 0x50` (the jump destination)
- `branch_logic` drives `target = 0` (no branch taken)
- Two drivers, different values → Verilog resolves to **`X`**
- PC ← X → all subsequent instructions are X → TIMEOUT

**Fix:** Separate the wires and add a priority MUX (see [Change 7](#change-7-cpu_topv-modified--critical-bug-fix) above).

**After the fix, simulation output improved to:**

```
[TIMEOUT] tohost never written after 500000 cycles.
          Last PC = 0x000000d0       ← now a real address! CPU is running.
          tohost  = 0xxxxxxxxx
```

This confirmed the multi-driver fix worked — the CPU is now executing real instructions.

---

## 8. Final Unresolved Error — BNE Not Implemented

### What Happened

After fixing the multi-driver bug, the CPU ran but got stuck at address `0x000000d0`. Disassembling that address revealed:

```
d0:  00051063   bnez a0, d0   ← infinite loop here
```

`bnez` is a pseudo-instruction for `BNE` (Branch if Not Equal). Looking at the startup sequence:

```assembly
reset_vector:
    csrr  a0, mhartid     # a0 = hart ID (should be 0 for single-core)
    bnez  a0, d0          # if a0 != 0, spin here (for multi-core systems)
    # ... rest of startup ...
```

### Root Cause — `branch_logic.v` Only Implements BEQ

Current [`branch.v`](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/id/branch.v):

```verilog
assign branch_taken = alu_zero & branch;
//                    ^^^^^^^^^
//                    Only branches when ALU result is 0 → BEQ behavior
```

**What should happen for `bnez a0, d0` (= `bne a0, x0, d0`):**
1. ALU computes `a0 - x0 = 0 - 0 = 0` (since `csrr` is treated as NOP → `a0` stays 0)
2. `alu_zero = 1`
3. BNE should branch when result **≠ 0** → `!alu_zero & branch`
4. Since `alu_zero = 1` → BNE should **NOT** branch → fall through

**What actually happens:**
1. `alu_zero = 1`
2. `branch_taken = alu_zero & branch = 1 & 1 = 1` ← **wrong! treating BNE as BEQ**
3. CPU branches back to `0xd0` → infinite loop

### Why All 7 Tests Are Blocked

Every riscv-test shares the same startup code (`env/p`). The `bnez` at `0xd0` is a **gate** that every test must pass through before reaching the actual test instructions:

```
Program entry (0x0)
        │
        ▼ JAL → startup code
  csrr a0, mhartid  (NOP on your CPU → a0 = 0)
        │
        ▼ bnez a0, d0  ← BLOCKED HERE
        │  (BNE not implemented → CPU loops forever)
        │
  (clear registers)
        │
        ▼ actual ADD/SUB/etc. test cases
        │
  write tohost → PASS/FAIL
```

---

## 9. What Needs to Be Done Next

### Fix: Implement Full Branch Instruction Support

The `branch_logic.v` needs to know which branch variant (BEQ, BNE, BLT, BGE, BLTU, BGEU) is being executed. This requires `funct3` from the instruction.

**Required changes:**

#### 1. Update `branch.v` to decode `funct3`

```verilog
module branch_logic(
    input wire        branch,
    input wire        alu_zero,
    input wire [31:0] alu_result,   // NEW: for signed/unsigned comparisons
    input wire [2:0]  funct3,        // NEW: tells us BEQ vs BNE vs BLT etc.
    input wire [31:0] pc,
    input wire [31:0] imm,
    output wire        branch_taken,
    output wire [31:0] target
);

    // funct3 encoding for branches:
    // 3'b000 = BEQ  (branch if equal)
    // 3'b001 = BNE  (branch if not equal)
    // 3'b100 = BLT  (branch if less than, signed)
    // 3'b101 = BGE  (branch if greater or equal, signed)
    // 3'b110 = BLTU (branch if less than, unsigned)
    // 3'b111 = BGEU (branch if greater or equal, unsigned)

    wire cond;
    assign cond = (funct3 == 3'b000) ?  alu_zero :        // BEQ
                  (funct3 == 3'b001) ? ~alu_zero :        // BNE
                  (funct3 == 3'b100) ?  alu_result[31] :  // BLT (sign bit)
                  (funct3 == 3'b101) ? ~alu_result[31] :  // BGE
                  1'b0;                                    // BLTU/BGEU (need separate logic)

    assign branch_taken = branch & cond;
    assign target       = branch_taken ? (pc + imm) : 32'b0;

endmodule
```

#### 2. Update `cpu_top.v` to pass `funct3` to `branch_logic`

```verilog
branch_logic u_branch (
    .branch       (branch),
    .alu_zero     (ALU_zero),
    .alu_result   (ALU_result),   // NEW
    .funct3       (funct3),        // NEW — already a wire in cpu_top.v
    .pc           (pc),
    .imm          (imm),
    .branch_taken (branch_taken),
    .target       (branch_target)
);
```

### After Fixing BNE

Once `BNE` works, the startup code will fall through and you can run all 7 tests. The expected progression is:

1. `bnez` passes → startup completes → registers cleared
2. Test cases execute (ADD, SUB, etc.)
3. If instruction is implemented correctly → `[PASS]`
4. If a test case fails → `[FAIL] Test failed — test case #N` → look at the `.S` file to find test N and understand what edge case was caught

---

## Quick Reference

### Test Workflow (Two Commands Per Test)

```bash
# From: /Users/shaswaths/Documents/Electronika/rv32i-soc

# Step 1: Load test
./elf_to_hex.sh add        # or: sub, addi, lw, sw, beq, jal

# Step 2: Compile (only needed if .v files changed)
iverilog -o build/sim_out \
  hardware/test_bench/tb_riscv_test.v \
  hardware/src/core/cpu_top.v \
  hardware/src/core/if/inst_mem.v \
  hardware/src/core/if/program_counter.v \
  hardware/src/core/id/control_unit.v \
  hardware/src/core/id/immediate_gen.v \
  hardware/src/core/id/branch.v \
  hardware/src/core/id/jump.v \
  hardware/src/core/ex/alu_control.v \
  hardware/src/core/ex/alu_module.v \
  hardware/src/core/ex/alu_src_mux.v \
  hardware/src/core/ex/reg_file.v \
  hardware/src/core/mem/mem_stage.v \
  hardware/src/core/mem/data_memory.v \
  hardware/src/core/mem/writeback_mux.v

# Step 3: Run
vvp build/sim_out
```

### Output Cheat Sheet

| Output | Meaning | Action |
|--------|---------|--------|
| `[PASS]` | ✅ All test cases passed | Run the next test |
| `[FAIL] test case #N` | ❌ Test case N failed | Open `.S` file, find `TEST_CASE(N, ...)` |
| `[TIMEOUT] PC = 0xxxxxxxxx` | CPU is broken (X propagation) | Check for multi-driver wires |
| `[TIMEOUT] PC = 0x000000d0` | BNE not implemented | Fix `branch_logic.v` |
| `[TIMEOUT] PC = <other>` | CPU stuck at that address | Disassemble: `riscv64-unknown-elf-objdump -d /tmp/rv32ui-p-<test>` |

### Common Mistakes to Avoid

| Mistake | Error | Fix |
|---------|-------|-----|
| Running `iverilog` from inside `build/` | `No such file or directory` | Always `cd` to project root first |
| Pasting `#` comment lines into terminal | `zsh: command not found: #` | Only paste actual commands, skip comment lines |
| Pasting `#!/bin/bash` into terminal | `zsh: event not found: /bin/bash` | Write scripts to files, don't paste into shell |
| Using old `./elf_to_hex.sh /path/to/...` | File not found | Use new form: `./elf_to_hex.sh add` |
