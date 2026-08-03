# RV32I SoC — `cpu_top.v` Design Guide & Toolchain Setup

## 1. Module Inventory

Your repo has **11 modules** organized into 4 pipeline stages. Here's what each one does and the exact ports it exposes.

---

### Stage 1 — Instruction Fetch (IF)

#### [program_counter.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/program_counter.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `clk` | in | 1 | Clock |
| `reset` | in | 1 | Synchronous reset → PC = 0 |
| `stall` | in | 1 | Holds PC at current value |
| `branch_taken` | in | 1 | From branch_logic |
| `jump` | in | 1 | From control_unit |
| `target` | in | 32 | Branch/jump target address |
| `pc` | out | 32 | Current program counter |

**What it does:** On each rising clock edge, increments PC by 4 (next word). If `branch_taken | jump`, loads `target`. If `stall`, holds.

#### [inst_mem.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/inst_mem.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `i_addr` | in | 32 | Address (byte-addressed, `>>2` internally) |
| `o_inst` | out | 32 | Fetched 32-bit instruction |

**What it does:** 1024-word ROM, initialized from [program.hex](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/program.hex) via `$readmemh`. Combinational read.

---

### Stage 2 — Instruction Decode (ID)

#### [control_unit.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/id/control_unit.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `instr` | in | 32 | Full instruction |
| `RegWrite` | out | 1 | Enable register write |
| `ALUSrc` | out | 1 | 0=rs2, 1=immediate |
| `MemRead` | out | 1 | Enable data memory read |
| `MemWrite` | out | 1 | Enable data memory write |
| `MemToReg` | out | 1 | 0=ALU result, 1=memory data |
| `branch` | out | 1 | Instruction is a branch |
| `jump` | out | 1 | Instruction is JAL |
| `ALUOp` | out | 2 | 00=ADD, 01=SUB, 10=R/I-decode, 11=JAL |

**Supported opcodes:** R-type (ADD/SUB), ADDI, LW, SW, BEQ, JAL.

#### [immediate_gen.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/id/immediate_gen.v) (module name: `imm_gen`)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `instr` | in | 32 | Full instruction |
| `imm` | out | 32 | Sign-extended immediate |

**What it does:** Extracts and sign-extends immediates for I-type, S-type, B-type, and J-type.

#### [branch.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/id/branch.v) (module name: `branch_logic`)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `branch` | in | 1 | From control_unit |
| `alu_zero` | in | 1 | From ALU zero flag |
| `pc` | in | 32 | Current PC |
| `imm` | in | 32 | Branch offset |
| `branch_taken` | out | 1 | `branch & alu_zero` |
| `target` | out | 32 | `pc + imm` (if taken) |

#### [jump.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/id/jump.v) (module name: `jump_logic`)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `jump` | in | 1 | From control_unit |
| `pc` | in | 32 | Current PC |
| `imm` | in | 32 | Jump offset |
| `target` | out | 32 | `pc + imm` (if jump) |
| `jump_ret_addr` | out | 32 | `pc + 4` (return address for rd) |

---

### Stage 3 — Execute (EX)

#### [alu_control.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/ex/alu_control.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `instr` | in | 32 | Full instruction |
| `ALUOp` | in | 2 | From control_unit |
| `rs1` | out | 5 | Source register 1 address |
| `rs2` | out | 5 | Source register 2 address |
| `rd` | out | 5 | Destination register address |
| `funct3` | out | 3 | funct3 field |
| `funct7` | out | 7 | funct7 field |
| `ALUControl` | out | 4 | 0000=ADD, 0001=SUB |

**What it does:** Two jobs — (1) extracts register addresses & function fields from the instruction, and (2) decodes `ALUOp` + `funct3`/`funct7` into a 4-bit `ALUControl` signal.

#### [reg_file.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/ex/reg_file.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `clk` | in | 1 | Clock |
| `reset` | in | 1 | Zeroes all 32 registers |
| `RegWrite` | in | 1 | Write enable |
| `ReadReg1` | in | 5 | rs1 address |
| `ReadReg2` | in | 5 | rs2 address |
| `WriteReg` | in | 5 | rd address |
| `WriteData` | in | 32 | Data to write |
| `ReadData1` | out | 32 | rs1 data |
| `ReadData2` | out | 32 | rs2 data |

**Note:** x0 is hardwired to zero (write to `WriteReg == 0` is ignored).

#### [alu_src_mux.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/ex/alu_src_mux.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `ALUSrc` | in | 1 | 0=register, 1=immediate |
| `rs2_data` | in | 32 | From register file |
| `imm` | in | 32 | From imm_gen |
| `alu_B` | out | 32 | ALU operand B |

#### [alu_module.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/ex/alu_module.v)
| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `A` | in | 32 | Operand A (rs1_data) |
| `B` | in | 32 | Operand B (from alu_src_mux) |
| `ALUControl` | in | 4 | 0000=ADD, 0001=SUB |
| `ALU_result` | out | 32 | Computation result |
| `ALU_zero` | out | 1 | `result == 0` (for BEQ) |

---

### Stage 4 — Memory & Writeback (MEM/WB)

#### [mem_stage.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/mem/mem_stage.v)
Already wires together `data_memory` + `writeback_mux` internally.

| Port | Dir | Width | Purpose |
|------|-----|-------|---------|
| `clk` | in | 1 | Clock |
| `MemRead` | in | 1 | Read enable |
| `MemWrite` | in | 1 | Write enable |
| `MemToReg` | in | 1 | Writeback source select |
| `alu_result` | in | 32 | Address for memory / ALU passthrough |
| `rs2_data` | in | 32 | Store data |
| `mem_rdata` | out | 32 | Raw memory read data |
| `wb_data` | out | 32 | Final writeback data |

#### [data_memory.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/mem/data_memory.v) (instantiated inside mem_stage)
1024-word RAM, initialized from `data.hex`. Async read, sync write.

#### [writeback_mux.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/mem/writeback_mux.v) (instantiated inside mem_stage)
Simple mux: `MemToReg ? mem_rdata : alu_result`.

---

## 2. The Datapath — How Data Flows

```mermaid
graph LR
    subgraph "IF Stage"
        PC["program_counter"] --> IMEM["inst_mem"]
    end
    
    subgraph "ID Stage"
        IMEM -->|instr| CU["control_unit"]
        IMEM -->|instr| IG["imm_gen"]
        IMEM -->|instr| AC["alu_control"]
    end
    
    subgraph "EX Stage"
        AC -->|rs1,rs2,rd| RF["reg_file"]
        RF -->|rs1_data| ALU["alu_module"]
        RF -->|rs2_data| MUX["alu_src_mux"]
        IG -->|imm| MUX
        MUX -->|alu_B| ALU
        AC -->|ALUControl| ALU
    end
    
    subgraph "MEM/WB Stage"
        ALU -->|ALU_result| MS["mem_stage"]
        MS -->|wb_data| RF
    end
    
    ALU -->|ALU_zero| BL["branch_logic"]
    CU -->|branch| BL
    CU -->|jump| JL["jump_logic"]
    BL -->|branch_taken,target| PC
    JL -->|target| PC
```

---

## 3. How to Write `cpu_top.v` — The Wiring

### The Key Design Decision: Target MUX

Your `branch_logic` and `jump_logic` both output a `target`. The `program_counter` only has one `target` input. You need a **target mux** to select between them:

```
target_to_pc = jump ? jump_target : branch_target;
```

### Writeback Data for JAL

For JAL, the value written to `rd` should be `pc + 4` (the return address), not the ALU result. You need a **second writeback mux**:

```
final_wb_data = jump ? jump_ret_addr : wb_data;
```

### Complete `cpu_top.v`

```verilog
module cpu_top (
    input wire clk,
    input wire reset
);

    // =========================================================
    //  Internal wires
    // =========================================================

    // --- IF stage ---
    wire [31:0] pc;
    wire [31:0] instr;

    // --- ID stage (control) ---
    wire        RegWrite;
    wire        ALUSrc;
    wire        MemRead;
    wire        MemWrite;
    wire        MemToReg;
    wire        ctrl_branch;
    wire        ctrl_jump;
    wire [1:0]  ALUOp;

    // --- ID stage (immediate) ---
    wire [31:0] imm;

    // --- EX stage (alu_control decode) ---
    wire [4:0]  rs1_addr;
    wire [4:0]  rs2_addr;
    wire [4:0]  rd_addr;
    wire [2:0]  funct3;
    wire [6:0]  funct7;
    wire [3:0]  ALUControl;

    // --- EX stage (register file + ALU) ---
    wire [31:0] rs1_data;
    wire [31:0] rs2_data;
    wire [31:0] alu_B;
    wire [31:0] ALU_result;
    wire        ALU_zero;

    // --- Branch / Jump ---
    wire        branch_taken;
    wire [31:0] branch_target;
    wire [31:0] jump_target;
    wire [31:0] jump_ret_addr;

    // --- MEM/WB ---
    wire [31:0] mem_rdata;
    wire [31:0] wb_data;

    // --- Muxed signals ---
    wire [31:0] pc_target;        // final target for PC
    wire [31:0] final_wb_data;    // final data written to register file

    // =========================================================
    //  Target MUX — select between branch and jump targets
    // =========================================================
    //  Priority: jump takes precedence over branch
    assign pc_target = ctrl_jump ? jump_target : branch_target;

    // =========================================================
    //  Writeback MUX — JAL writes pc+4, everything else writes
    //  the normal wb_data path
    // =========================================================
    assign final_wb_data = ctrl_jump ? jump_ret_addr : wb_data;

    // =========================================================
    //  IF STAGE
    // =========================================================
    program_counter u_pc (
        .clk          (clk),
        .reset        (reset),
        .stall        (1'b0),           // no stall logic yet
        .branch_taken (branch_taken),
        .jump         (ctrl_jump),
        .target       (pc_target),
        .pc           (pc)
    );

    inst_mem u_imem (
        .i_addr (pc),
        .o_inst (instr)
    );

    // =========================================================
    //  ID STAGE
    // =========================================================
    control_unit u_ctrl (
        .instr    (instr),
        .RegWrite (RegWrite),
        .ALUSrc   (ALUSrc),
        .MemRead  (MemRead),
        .MemWrite (MemWrite),
        .MemToReg (MemToReg),
        .branch   (ctrl_branch),
        .jump     (ctrl_jump),
        .ALUOp    (ALUOp)
    );

    imm_gen u_immgen (
        .instr (instr),
        .imm   (imm)
    );

    // =========================================================
    //  EX STAGE
    // =========================================================
    alu_control u_alu_ctrl (
        .instr      (instr),
        .ALUOp      (ALUOp),
        .rs1        (rs1_addr),
        .rs2        (rs2_addr),
        .rd         (rd_addr),
        .funct3     (funct3),
        .funct7     (funct7),
        .ALUControl (ALUControl)
    );

    reg_file u_regfile (
        .clk       (clk),
        .reset     (reset),
        .RegWrite  (RegWrite),
        .ReadReg1  (rs1_addr),
        .ReadReg2  (rs2_addr),
        .WriteReg  (rd_addr),
        .WriteData (final_wb_data),
        .ReadData1 (rs1_data),
        .ReadData2 (rs2_data)
    );

    alu_src_mux u_alu_mux (
        .ALUSrc   (ALUSrc),
        .rs2_data (rs2_data),
        .imm      (imm),
        .alu_B    (alu_B)
    );

    alu_module u_alu (
        .A          (rs1_data),
        .B          (alu_B),
        .ALUControl (ALUControl),
        .ALU_result (ALU_result),
        .ALU_zero   (ALU_zero)
    );

    // =========================================================
    //  BRANCH / JUMP LOGIC
    // =========================================================
    branch_logic u_branch (
        .branch       (ctrl_branch),
        .alu_zero     (ALU_zero),
        .pc           (pc),
        .imm          (imm),
        .branch_taken (branch_taken),
        .target       (branch_target)
    );

    jump_logic u_jump (
        .jump          (ctrl_jump),
        .pc            (pc),
        .imm           (imm),
        .target        (jump_target),
        .jump_ret_addr (jump_ret_addr)
    );

    // =========================================================
    //  MEM / WB STAGE
    // =========================================================
    mem_stage u_mem (
        .clk       (clk),
        .MemRead   (MemRead),
        .MemWrite  (MemWrite),
        .MemToReg  (MemToReg),
        .alu_result(ALU_result),
        .rs2_data  (rs2_data),
        .mem_rdata (mem_rdata),
        .wb_data   (wb_data)
    );

endmodule
```

### Why each wiring decision was made

| Decision | Reason |
|----------|--------|
| **`pc_target = jump ? jump_target : branch_target`** | Both branch and jump produce a target, but PC has only one target input. Jump takes priority because if both signals are active (shouldn't happen in valid code), JAL is unconditional. |
| **`final_wb_data = jump ? jump_ret_addr : wb_data`** | JAL writes `pc+4` to `rd` for function call returns. Without this mux, JAL would write the ALU result (which would be garbage for JAL). |
| **`stall` tied to `1'b0`** | Your current design is single-cycle — no pipeline hazards yet. Leave it wired as a stub for future pipelining. |
| **`instr` feeds 3 modules** | The same 32-bit instruction is decoded in parallel by `control_unit`, `imm_gen`, and `alu_control`. This is standard — decode is purely combinational. |
| **Register file write uses `rd_addr` from `alu_control`** | `alu_control` already extracts `rd` from the instruction. Reuse it rather than slicing `instr[11:7]` again. |

---

## 4. Compiling & Simulating with Icarus Verilog

### 4.1 Install Icarus Verilog (macOS)

```bash
# Using Homebrew
brew install icarus-verilog

# Verify installation
iverilog -V
```

### 4.2 Create a Testbench

Create [tb_cpu_top.v](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/test_bench/tb_cpu_top.v):

```verilog
`timescale 1ns/1ps

module tb_cpu_top;

    reg clk;
    reg reset;

    // Instantiate the CPU
    cpu_top uut (
        .clk   (clk),
        .reset (reset)
    );

    // 10ns clock period (100 MHz)
    initial clk = 0;
    always #5 clk = ~clk;

    // Dump waveforms
    initial begin
        $dumpfile("cpu_top.vcd");
        $dumpvars(0, tb_cpu_top);
    end

    initial begin
        // Reset for 2 cycles
        reset = 1;
        #20;
        reset = 0;

        // Run for enough cycles to execute all 8 instructions in program.hex
        // (7 real instructions + 1 infinite loop JAL)
        #200;

        // Print register file contents
        $display("\n=== Register File After Execution ===");
        $display("x1 (expected  5) = %0d", uut.u_regfile.registers[1]);
        $display("x2 (expected  3) = %0d", uut.u_regfile.registers[2]);
        $display("x3 (expected  8) = %0d", uut.u_regfile.registers[3]);
        $display("x4 (expected  2) = %0d", uut.u_regfile.registers[4]);
        $display("x5 (expected  1) = %0d", uut.u_regfile.registers[5]);
        $display("x6 (expected  7) = %0d", uut.u_regfile.registers[6]);
        $display("x7 (expected  4) = %0d", uut.u_regfile.registers[7]);
        $display("====================================\n");

        $finish;
    end

endmodule
```

> [!NOTE]
> The expected values come from decoding [program.hex](file:///Users/shaswaths/Documents/Electronika/rv32i-soc/hardware/src/core/if/program.hex):
> ```
> 00500093  →  ADDI x1, x0, 5      → x1 = 5
> 00300113  →  ADDI x2, x0, 3      → x2 = 3
> 002081B3  →  ADD  x3, x1, x2     → x3 = 8
> 40208233  →  SUB  x4, x1, x2     → x4 = 2
> 0020F2B3  →  AND  x5, x1, x2     → x5 = 5 & 3 = 1
> 0020E333  →  OR   x6, x1, x2     → x6 = 5 | 3 = 7
> 0020C3B3  →  XOR? x7, x1, x2     → x7 = 5 ^ 3? (but ALU only has ADD/SUB)
> 0000006F  →  JAL  x0, 0          → infinite loop
> ```

> [!WARNING]
> Instructions 5, 6, 7 (AND, OR, SLT/XOR) use funct3 values other than `000`. Your current `alu_module` only supports ADD and SUB. These instructions will silently default to result `0`. You'll need to extend the ALU to support more operations eventually.

### 4.3 Compile Command

```bash
cd /Users/shaswaths/Documents/Electronika/rv32i-soc

iverilog -o build/cpu_top.out \
    -I hardware/src/include \
    hardware/src/core/if/program_counter.v \
    hardware/src/core/if/inst_mem.v \
    hardware/src/core/id/control_unit.v \
    hardware/src/core/id/immediate_gen.v \
    hardware/src/core/id/branch.v \
    hardware/src/core/id/jump.v \
    hardware/src/core/ex/alu_control.v \
    hardware/src/core/ex/alu_module.v \
    hardware/src/core/ex/alu_src_mux.v \
    hardware/src/core/ex/reg_file.v \
    hardware/src/core/mem/data_memory.v \
    hardware/src/core/mem/writeback_mux.v \
    hardware/src/core/mem/mem_stage.v \
    hardware/src/core/cpu_top.v \
    hardware/test_bench/tb_cpu_top.v
```

### 4.4 Run the Simulation

```bash
cd /Users/shaswaths/Documents/Electronika/rv32i-soc/build
vvp cpu_top.out
```

> [!IMPORTANT]
> You must run `vvp` from the directory where `program.hex` and `data.hex` can be found, OR provide absolute paths in the Verilog `$readmemh` calls. The simplest approach is to copy (or symlink) the hex files into `build/`:
> ```bash
> cp hardware/src/core/if/program.hex build/
> touch build/data.hex    # create empty data.hex if you don't have one
> ```

### 4.5 View Waveforms (Optional)

```bash
# Install GTKWave
brew install --cask gtkwave

# Open the VCD file
open -a gtkwave build/cpu_top.vcd
```

---

## 5. RISC-V GCC Toolchain — Install & Use

### 5.1 What Is It?

The RISC-V GCC toolchain (`riscv64-unknown-elf-gcc`) is a cross-compiler that takes C/assembly code and produces RISC-V machine code. You need this to:

1. Write programs in C (or assembly)
2. Compile them to RV32I machine code
3. Convert the ELF binary to a `.hex` file your `inst_mem` can load

### 5.2 Installation on macOS

#### Option A: Homebrew (Recommended — easiest)

```bash
# Tap the RISC-V formula repository
brew tap riscv-software-src/riscv

# Install the toolchain (this takes ~30-60 minutes to build)
brew install riscv-tools

# Verify
riscv64-unknown-elf-gcc --version
```

#### Option B: Pre-built binaries (Faster)

```bash
# Download pre-built toolchain from SiFive or xPack
# For xPack:
brew install --cask xpack-riscv-none-elf-gcc

# Or download directly from:
# https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases

# After extraction, add to PATH:
export PATH="$PATH:/path/to/riscv-none-elf-gcc/bin"

# Verify
riscv-none-elf-gcc --version
```

#### Option C: Build from source

```bash
# Clone the official repo
git clone https://github.com/riscv-collab/riscv-gnu-toolchain
cd riscv-gnu-toolchain

# Configure for bare-metal (newlib), RV32I only
./configure --prefix=/opt/riscv --with-arch=rv32i --with-abi=ilp32

# Build (takes 30-90 minutes)
make -j$(sysctl -n hw.ncpu)

# Add to PATH
export PATH="/opt/riscv/bin:$PATH"
```

### 5.3 Writing and Compiling a C Program

#### Step 1: Create a minimal C program

Create `software/test.c`:

```c
// Bare-metal — no OS, no libc
// Variables are placed in specific memory addresses

// Pointer to a "result" location in data memory
volatile int* const RESULT = (volatile int*)0x100;

void _start() {
    int a = 5;
    int b = 3;

    int sum = a + b;
    int diff = a - b;

    *RESULT = sum;        // Store result to memory
    *(RESULT + 1) = diff;

    // Infinite loop (halt)
    while(1);
}
```

#### Step 2: Create a linker script

Create `software/link.ld`:

```ld
/* Linker script for the RV32I SoC */
MEMORY {
    IMEM (rx)  : ORIGIN = 0x00000000, LENGTH = 4K   /* Instruction memory */
    DMEM (rw)  : ORIGIN = 0x00010000, LENGTH = 4K   /* Data memory */
}

SECTIONS {
    .text : {
        *(.text._start)    /* Entry point first */
        *(.text*)
    } > IMEM

    .data : {
        *(.data*)
    } > DMEM

    .bss : {
        *(.bss*)
    } > DMEM
}

ENTRY(_start)
```

#### Step 3: Compile

```bash
# Compile C → object file (RV32I only, no multiply, no compressed)
riscv64-unknown-elf-gcc \
    -march=rv32i \
    -mabi=ilp32 \
    -nostdlib \
    -nostartfiles \
    -T software/link.ld \
    -o software/test.elf \
    software/test.c

# If using riscv-none-elf- prefix instead:
# riscv-none-elf-gcc -march=rv32i -mabi=ilp32 ...
```

#### Step 4: Inspect the binary (optional but useful)

```bash
# Disassemble — see the actual RV32I instructions
riscv64-unknown-elf-objdump -d software/test.elf

# Check section sizes
riscv64-unknown-elf-size software/test.elf
```

#### Step 5: Convert ELF to hex for Verilog

```bash
# Extract raw binary
riscv64-unknown-elf-objcopy -O binary software/test.elf software/test.bin

# Convert binary to hex (one 32-bit word per line, big-endian format)
# Using a simple Python script:
python3 -c "
import struct, sys
with open('software/test.bin', 'rb') as f:
    data = f.read()
# Pad to multiple of 4 bytes
data += b'\x00' * (4 - len(data) % 4) if len(data) % 4 else b''
with open('hardware/src/core/if/program.hex', 'w') as f:
    for i in range(0, len(data), 4):
        word = struct.unpack('<I', data[i:i+4])[0]  # little-endian read
        f.write(f'{word:08X}\n')
print(f'Wrote {len(data)//4} words to program.hex')
"
```

> [!TIP]
> You can also use `srec_cat` (from `brew install srecord`) for the conversion:
> ```bash
> riscv64-unknown-elf-objcopy -O verilog software/test.elf hardware/src/core/if/program.hex
> ```
> But note that `objcopy -O verilog` produces **byte-addressed hex** (`$readmemh` per byte), not word-addressed. The Python approach above gives you the exact format your `inst_mem` expects.

### 5.4 Writing Assembly Directly

For simpler tests, write assembly:

Create `software/test.S`:

```asm
.section .text
.global _start

_start:
    addi x1, x0, 5       # x1 = 5
    addi x2, x0, 3       # x2 = 3
    add  x3, x1, x2      # x3 = 8
    sub  x4, x1, x2      # x4 = 2
    sw   x3, 0(x0)        # mem[0] = 8
    lw   x5, 0(x0)        # x5 = mem[0] = 8
    beq  x1, x2, skip     # not taken (5 != 3)
    addi x6, x0, 42       # x6 = 42
skip:
    jal  x0, skip          # infinite loop (halt)
```

Compile assembly:

```bash
riscv64-unknown-elf-as -march=rv32i -mabi=ilp32 -o software/test.o software/test.S
riscv64-unknown-elf-ld -T software/link.ld -o software/test.elf software/test.o
```

Then convert to hex using the same Step 5 above.

### 5.5 Compiler Flags Explained

| Flag | What it does |
|------|-------------|
| `-march=rv32i` | Target the RV32I base integer ISA only (no M, A, F, D, C extensions) |
| `-mabi=ilp32` | Use 32-bit int, long, pointer ABI (matches RV32) |
| `-nostdlib` | Don't link the standard C library (no `printf`, `malloc`, etc.) |
| `-nostartfiles` | Don't link the default `crt0.o` startup code (you provide `_start`) |
| `-T link.ld` | Use your custom linker script for memory layout |
| `-O2` | Optimization level 2 (optional, produces tighter code) |
| `-ffreestanding` | Tells compiler there's no OS — don't assume standard library exists |

---

## 6. End-to-End Workflow Summary

```mermaid
graph TD
    A["Write C code<br/>software/test.c"] --> B["Compile with riscv-gcc<br/>-march=rv32i -mabi=ilp32"]
    B --> C["Generate ELF binary<br/>test.elf"]
    C --> D["objdump -d<br/>Inspect disassembly"]
    C --> E["objcopy + python<br/>Convert to program.hex"]
    E --> F["program.hex loaded by<br/>inst_mem.v via $readmemh"]
    F --> G["iverilog compile<br/>all .v files + testbench"]
    G --> H["vvp simulation<br/>Run and see $display output"]
    H --> I["GTKWave<br/>View waveforms"]
```

---

## 7. Known Limitations & Next Steps

| Issue | Impact | Fix |
|-------|--------|-----|
| **ALU only supports ADD/SUB** | AND, OR, XOR, SLT, shifts won't work | Add cases to `alu_module.v` and `alu_control.v` |
| **No JALR support** | Can't do indirect jumps / function pointers | Add JALR opcode to control_unit, compute `rs1 + imm` for target |
| **No LUI / AUIPC** | Can't load large constants or do PC-relative addressing | Add U-type opcodes |
| **Single-cycle design** | Max clock frequency limited by longest path | Add pipeline registers (IF/ID, ID/EX, EX/MEM, MEM/WB) |
| **No hazard detection** | Will break when pipelined | Add forwarding unit + stall/flush logic |
| **`$readmemh` path is relative** | Hex file must be in simulation working directory | Use absolute paths or a Makefile to manage |
| **No ECALL / CSR** | Can't do system calls or interrupts | Add CSR register file and trap handling |
