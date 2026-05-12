# RV32IM single-cycle RISC-V in VHDL, with a Zbb subset

Project for the Advanced Microprocessor Systems course (MSc).
The starting point was the [single-cycle RV32I core from the lab exercises](https://github.com/DjordjeMiseljic/RISCV_VHDL/tree/9dea2a63b9), which only ran
`lw sw add sub and or beq addi`. I extended it to the rest of the RV32I base set, the RV32M
multiply/divide extension and a small Zbb bit-manipulation subset, and wrote tests for the new instructions.

## Added instructions

| group | instructions |
|---|---|
| RV32I | lui, auipc, jal, jalr, bne, blt, bge, bltu, bgeu, lb, lh, lbu, lhu, sb, sh, slti, sltiu, xori, ori, andi, slli, srli, srai, sll, slt, sltu, xor, srl, sra, fence, ecall, ebreak |
| RV32M | mul, mulh, mulhsu, mulhu, div, divu, rem, remu |
| Zbb | andn, orn, xnor, clz, ctz, cpop, rol, ror, sext.b, sext.h |

What changed in the core:

- `ctrl_decoder`: U-type, jumps and system instructions, new control signals `alu_src_a`, `rd_src`, `jump`, `jalr`
- `alu_decoder`: RV32M is selected with `funct7 = 0000001` and then `funct3`, Zbb with `funct7`/`funct12`
- `immediate`: U and J formats on top of I, S and B
- datapath: 2-bit PC select, jalr target, branch check for all conditions, load sign/zero extension, rd source mux
- `ALU_simple`: compare, shift, multiply, divide, remainder and bit-manipulation ops

## Layout

| path | contents |
|---|---|
| `rv32i/TOP_RISCV.vhd` | top level, connects control, datapath and memory interfaces |
| `rv32i/kontrola/` | opcode decoder, ALU decoder, next-PC logic |
| `rv32i/podaci/` | datapath, ALU, immediate generator, register bank |
| `rv32i/paketi/` | ALU op codes, text helpers for testbenches |
| `rv32i/testovi/` | testbenches, byte-addressable BRAM model, test programs |
| `scripts/` | GHDL test runner and Vivado project script |
| `docs/` | project report (Serbian) |

## Simulation with GHDL

Needs GHDL on PATH (VHDL-2008).

```powershell
.\scripts\run_ghdl_tests.ps1                  # everything
.\scripts\run_ghdl_tests.ps1 -Scenario zbb    # alu | zbb | extended | rv32i
```

- `alu`: unit test of the ALU Zbb operations
- `rv32i`: RV32I regression program
- `zbb`: Zbb demo program
- `extended`: extended CPU demo

`TOP_testovi` loads a program into instruction memory, runs the CPU and checks every store
against the expected address and value. The log is written to `output/ghdl_latest.log`.

## Vivado

In Vivado run `Tools -> Run Tcl Script...` and pick `scripts/RISCV.tcl`. It creates the project in
`rv32i/vivado_projekat` (part `xc7z010clg400-1`), adds the sources and testbenches and sets
`TOP_testovi` as the simulation top. Then run `Run Simulation -> Run Behavioral Simulation`.
The generated project folder is not tracked in git.
