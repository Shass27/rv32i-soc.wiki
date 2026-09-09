# Wishbone B4 Bus Integration — Implementation Roadmap

## Context

The SoC today is a bare RV32I core with **no bus at all**. `cpu_top.v` exposes only `clk`/`reset` (`cpu_top.v:1-4`), and both memories are instantiated directly and read combinationally:

- `inst_mem.v:8` — `assign o_inst = mem[i_addr>>2];` (pure wire)
- `data_memory.v:29` — `always @(*)` async read, sync write
- `program_counter.v:12-19` — PC advances **unconditionally** every posedge; there is no enable

This means there is no way to attach a peripheral, an accelerator, or any device with non-zero latency. Everything must live inside `data_memory.v` — which is exactly what the `origin/RISC-V-Tests` branch was forced to do, bolting a `TOHOST_ADDR` special case into the store path.

This roadmap introduces a **Wishbone B4 Classic** bus on the data side, a **single-master shared interconnect** with parameterised address decode, a **dummy MAC accelerator** as the first real slave, and a documented memory map with reserved growth slots. The instruction side stays a direct ROM read for now (a later milestone can promote it).

The intended outcome: adding a new peripheral becomes "write a WB slave, add one row to the address map, bump `NUM_SLAVES`" — no core changes.

### Why the CPU must gain a stall

Wishbone ACK is a registered response, so it arrives at minimum one cycle after `STB`. During that cycle the PC must not advance and the register file must not commit, or the CPU retires an instruction with garbage.

**This does not serialise the accelerator.** Bus-transaction latency (~1 cycle per load/store) and accelerator compute latency (N cycles) are independent: the accelerator ACKs the "start" write immediately and crunches in the background while the CPU runs on. Only `LW`/`SW` stall, and only for one cycle.

---

## Architecture

```
                    ┌──────────────────────────────┐
   cpu_top          │  wb_master_d  (bus master)   │
   ├─ program_counter│  · funct3 → SEL[3:0]        │
   │    + stall  ◄───┤  · store lane alignment      │
   ├─ reg_file       │  · load sign/zero-extend     │
   │    RegWrite&~stall│ · FSM: IDLE → REQ → (ACK)  │
   └─ inst_mem       └──────────────┬───────────────┘
      (unchanged,                   │ WB B4 Classic
       direct ROM)                  ▼
                    ┌──────────────────────────────┐
                    │      wb_interconnect         │
                    │  addr decode + rdata mux     │
                    │  + err slave (unmapped addr) │
                    └──┬─────────┬─────────┬───────┘
                       ▼         ▼         ▼
                   wb_ram   wb_mac_accel  wb_sim_ctrl
                   (8 KB)   (accelerator) (tohost)
```

### Key decision: sub-word logic moves out of the memory

Today `data_memory.v` decodes `funct3` + `mem_addr[1:0]` itself (lines 32-94, 101-130). Wishbone slaves are byte-lane devices — they see `SEL_O[3:0]`, not `funct3`. So that logic relocates into `wb_master_d.v`, and `wb_ram.v` becomes a dumb `SEL`-gated word memory. Every future slave then gets correct sub-word behaviour for free.

This also fixes a latent bug: `data_memory.v:51-59` and `:80-86` have incomplete `case (byte_offset)` for LH/LHU — offsets `01`/`11` fall through and silently return the stale default.

---

## Memory Map

Built on the `origin/RISC-V-Tests` convention (`tohost` at `0x8000_1000`), generalised into regions. Decode is on `adr[31:28]` for the region, then `adr[27:16]` for the peripheral slot.

| Base | Size | Slave | Status |
|------|------|-------|--------|
| `0x0000_0000` | 8 KB | `wb_ram` — data RAM | Milestone 2 |
| `0x1000_0000` | 64 KB | `wb_mac_accel` — MAC accelerator | Milestone 3 |
| `0x1001_0000` | 64 KB | *reserved* — UART | future |
| `0x1002_0000` | 64 KB | *reserved* — timer | future |
| `0x1003_0000` | 64 KB | *reserved* — GPIO | future |
| `0x8000_0000` | 64 KB | `wb_sim_ctrl` — `tohost` at `+0x1000` | Milestone 5 |
| anything else | — | error slave: ACK+ERR, never hangs | Milestone 2 |

Keeping peripherals at `0x1000_0000` leaves `0x8000_0000` free for the riscv-tests convention, so the `RISC-V-Tests` branch merges without an address collision.

### Accelerator register map (offsets from `0x1000_0000`)

| Offset | Name | Access | Description |
|--------|------|--------|-------------|
| `0x00` | `CTRL` | W | bit0 `start`, bit1 `acc_clear` |
| `0x04` | `STATUS` | R | bit0 `busy`, bit1 `done` (cleared on read) |
| `0x08` | `OPA` | RW | operand A |
| `0x0C` | `OPB` | RW | operand B |
| `0x10` | `RESULT_LO` | R | product bits [31:0] |
| `0x14` | `RESULT_HI` | R | product bits [63:32] |
| `0x18` | `ACC` | RW | running accumulator |
| `0x1C` | `ID` | R | `0xACCE_0001` — version/probe |

Multiply is a **shift-add loop over 32 cycles**, deliberately not a `*` operator, so the busy/done handshake is real and the CPU-parallel behaviour is observable in the waveform.

---

## Milestones

### M1 — CPU stall plumbing *(no bus yet; must stay green on its own)*

| File | Change |
|------|--------|
| `hardware/src/core/if/program_counter.v` | Add `input wire stall`; guard `always` block: `else if (!stall)` around the `pc_sel`/`pc+4` branches |
| `hardware/src/core/ex/reg_file.v` | No port change — gating happens at the instantiation |
| `hardware/src/core/cpu_top.v` | Add `wire stall;` and `assign RegWrite_gated = RegWrite & ~stall;`, feed `.RegWrite(RegWrite_gated)` and `.stall(stall)` |

Tie `stall = 1'b0` for this milestone. `make run` must still pass all 31 register checks unchanged — this proves the plumbing is inert before anything is connected.

Also update `hardware/test_bench/stage/if/tb_program_counter.v`, already listed as stale in `CLAUDE.md`.

### M2 — Wishbone master, interconnect, RAM slave

New directory: **`hardware/src/core/bus/`** — flat, no nesting. The Makefile glob is `$(SRC_DIR)/**/*.v` (`Makefile:15`), and GNU make's `**` is *not* recursive; it matches exactly one level. Files in `core/bus/wb/` would silently not compile.

| New file | Role |
|----------|------|
| `hardware/src/include/wb_defs.vh` | Address-map `` `define ``s, accelerator register offsets, `WB_SEL_W` etc. Picked up by the existing `-I hardware/src/include` flag (`Makefile:32`) |
| `hardware/src/core/bus/wb_master_d.v` | CPU-side adapter. CPU ports mirror the current `data_memory` interface (`MemRead`, `MemWrite`, `funct3`, `mem_addr`, `rs2_data`, `mem_rdata`) plus `stall` out. WB ports: `cyc_o, stb_o, we_o, sel_o[3:0], adr_o[31:0], dat_o[31:0], dat_i[31:0], ack_i, err_i` |
| `hardware/src/core/bus/wb_interconnect.v` | `NUM_SLAVES`-parameterised shared bus. Combinational decode → per-slave `stb`, plus `dat_i`/`ack` mux. Unmapped address → error slave asserting `ack`+`err` after one cycle |
| `hardware/src/core/bus/wb_ram.v` | Word memory with `SEL`-based byte enables; `ack` registered one cycle after `stb & cyc`. Keeps `$readmemh("hardware/src/core/mem/data.hex", memory)` (repo-root-relative — sim must run from repo root) |

`cpu_top.v:180-188` — replace the `data_memory u_mem` instantiation with `wb_master_d` + `wb_interconnect` + `wb_ram`. `data_memory.v` is retained but no longer instantiated, so `tb_data_memory.v` keeps working during the transition; it is deleted at M6.

**Timing contract:** cycle N — CPU asserts `MemRead`, master raises `CYC`/`STB`, `stall=1`. Cycle N+1 — slave returns `ACK` + `DAT_I`, master drives `mem_rdata` combinationally and drops `stall` to 0, so the posedge at the end of N+1 commits the register write and advances the PC. A load costs 2 cycles.

Because the core is single-cycle and combinational, the instruction is held stable while stalled, so the WB request signals are naturally stable across the transaction — no request latching needed.

### M3 — MAC accelerator slave

`hardware/src/core/bus/wb_mac_accel.v`, register map above. Two clock domains of concern: none — single clock. The compute FSM is independent of the WB FSM; a WB access during `busy` is ACKed normally (reads of `STATUS` are the intended poll path).

Add to the interconnect's slave list and to `wb_defs.vh`.

### M4 — `tb_cpu_top.v` restructure *(required, not optional)*

`hardware/test_bench/tb_cpu_top.v` hardcodes a cycle-by-cycle expectation table (`case (cycle)` arms 0..49, lines 215-518) and takes its final 31-register snapshot at **cycle 49** (lines 480-512), with a `repeat (70)` budget (line 523). Introducing stalls shifts every one of those cycle numbers, so `make run` will fail regardless of whether the RTL is correct.

Fix: retarget the checker from *cycle count* to *architectural state*.

- Delete the per-cycle `case` arms, or gate each on `!u_dut.stall` and re-derive the numbers.
- Trigger the final 31-register check on the program's known end PC rather than `cycle == 49` — keep the existing `check_eq32("xN", u_dut.u_regfile.registers[N], ...)` calls verbatim; only the trigger changes.
- Raise the `repeat` budget to cover the added stall cycles.
- The two comment tables at lines 20-105 and 163-214 document the expected program; update the cycle column.

### M5 — `wb_sim_ctrl` and `RISC-V-Tests` reconciliation

`hardware/src/core/bus/wb_sim_ctrl.v` — a slave at `0x8000_0000` that intercepts a write to `+0x1000` and reproduces the `origin/RISC-V-Tests` behaviour verbatim (`$display("TOHOST: PASS ...")` / `FAIL`, then `$finish`). This lifts the special case out of `data_memory.v`'s store path, where it currently sits inside `always @(posedge clk)`.

Coordinate with whoever owns `RISC-V-Tests` before merging — that branch also rewrites `program.hex`.

### M6 — Cleanup and documentation

- Delete `hardware/src/core/mem/data_memory.v` and `hardware/test_bench/stage/mem/tb_data_memory.v` once `wb_ram` is proven.
- **`documentation/Wishbone_Bus_Architecture.md`** — the team-facing doc. Match the house style of `documentation/RV32I_Processor_Control_Signals.md`: H1, one-line purpose, then wide markdown tables, then `>` blockquote caveats. Contents: the block diagram above, the full memory map table, the accelerator register table, the WB signal table (`| Signal | Width | Direction | Description |`), the "how to add a new slave" checklist, and the stall timing contract.
- **`README.md`** — add `Wishbone Bus` to the Table of Contents and the `Repository Structure` ASCII tree (the new `bus/` directory); follow the existing "Refer to ..." link pattern at `README.md:89`.
- **`CLAUDE.md`** — update the `## Architecture` data-path arrow diagram, add a `### Memory map` section, and remove the now-fixed rows from `## Known Interface Mismatches`.

---

## Files at a glance

**New:**
```
hardware/src/include/wb_defs.vh
hardware/src/core/bus/wb_master_d.v
hardware/src/core/bus/wb_interconnect.v
hardware/src/core/bus/wb_ram.v
hardware/src/core/bus/wb_mac_accel.v
hardware/src/core/bus/wb_sim_ctrl.v
documentation/Wishbone_Bus_Architecture.md
```

**Modified:** `cpu_top.v`, `if/program_counter.v`, `test_bench/tb_cpu_top.v`, `test_bench/stage/if/tb_program_counter.v`, `README.md`, `CLAUDE.md`

**Deleted (M6):** `mem/data_memory.v`, `test_bench/stage/mem/tb_data_memory.v`

No `Makefile` change is needed **provided** all bus files sit flat in `hardware/src/core/bus/`.

---

## Verification

Run from the **repo root** — both `$readmemh` paths are repo-root-relative (`inst_mem.v:6`, `data_memory.v:25`).

**Per milestone:**

```bash
# M1 — stall plumbing inert; must still print "PASS: all checks passed"
make clean && make run

# M2 — WB RAM slave in isolation (manual compile, per CLAUDE.md convention)
iverilog -I hardware/src/include -o /tmp/wb_ram_tb.out \
  hardware/src/core/bus/wb_ram.v \
  hardware/test_bench/stage/bus/tb_wb_ram.v && vvp /tmp/wb_ram_tb.out

# M3 — accelerator slave standalone
iverilog -I hardware/src/include -o /tmp/wb_accel_tb.out \
  hardware/src/core/bus/wb_mac_accel.v \
  hardware/test_bench/stage/bus/tb_wb_mac_accel.v && vvp /tmp/wb_accel_tb.out

# M4-M6 — full integration
make clean && make run
```

**Acceptance criteria:**

1. `make run` reports `PASS: all checks passed` — all 31 register checks, unchanged expected values, at every milestone.
2. Waveform (`cpu_top.vcd`, dumped to CWD per `tb_cpu_top.v:111-114`) shows: `stall` high for exactly one cycle per `LW`/`SW`, and zero cycles for R-type/branch/jump.
3. Waveform shows the accelerator's `busy` high for 32 cycles while `stall` stays low and the PC keeps advancing — the visual proof that compute runs parallel to the CPU.
4. A load/store to an unmapped address (e.g. `0x4000_0000`) returns `ACK`+`ERR` and the CPU continues; the simulation does **not** hang.
5. Reading `0x1000_001C` returns `0xACCE_0001`.

> **Note on scope:** you selected docs + memory map as the deliverables beyond RTL. This plan therefore includes only the minimum verification needed to keep `make run` green — the M4 testbench work is unavoidable, since stalls invalidate the existing hardcoded cycle table. A firmware `program.hex` that actually drives the accelerator over MMIO, and a reusable WB protocol-monitor module, are **not** included; they are the natural next milestones and acceptance criteria 3 and 5 above will need a small hand-written test sequence in the meantime.
