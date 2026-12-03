# Single-Cycle RISC-V Processor (RV32I)

A single-cycle 32-bit RISC-V processor written in Verilog HDL. It supports the RV32I base integer instructions and runs on the Digilent Basys3 FPGA (Xilinx Artix-7). A tick generator slows the processor to one instruction every 3 seconds so its internal state can be read on the board's LEDs.

Digital Electronic Circuits Term Project

**Authors:** Kushagra Vinay Singh (25EC01017), Mayuk Narendar Doshi (25EC01022)

## Features

- Single-cycle design: every instruction finishes in one clock cycle
- Supports R, I, S, B, U and J instruction formats
- 32 x 32-bit register file (x0 is always 0)
- 256-word instruction ROM, loaded from `test.mem` with `$readmemh`
- 128-word data memory with byte, half-word and word loads and stores
- ALU with 10 operations and a branch unit with all 6 branch conditions
- Switch-selectable debug display on the 16 LEDs

## Project structure

| File | Description |
|---|---|
| `top_riscv.v` | Top module: wiring, tick generator, write-back and next-PC muxes, LED mux |
| `pc.v` | Program counter (updates on tick) |
| `instruction_memory.v` | Instruction ROM |
| `control_unit.v` | Decodes the opcode into control signals |
| `imm_gen.v` | Immediate extraction and sign extension |
| `register_file.v` | 32 general-purpose registers |
| `alu_control.v` | Builds the 4-bit ALU operation code |
| `alu.v` | Arithmetic and logic unit |
| `branch_unit.v` | Evaluates branch conditions |
| `data_memory.v` | Data memory (load/store) |
| `tb_riscv.v` | Testbench |
| `test.mem` | Test program (hex machine code) |
| `constraint.xdc` | Basys3 pin and clock constraints |

## Supported instructions

| Type | Instructions |
|---|---|
| R | add, sub, sll, slt, sltu, xor, srl, sra, or, and |
| I | addi, slti, sltiu, xori, ori, andi, slli, srli, srai, lb, lh, lw, lbu, lhu, jalr |
| S | sb, sh, sw |
| B | beq, bne, blt, bge, bltu, bgeu |
| U | lui, auipc |
| J | jal |

FENCE, ECALL and EBREAK are not implemented.

## Simulation (Icarus Verilog + GTKWave)

Run these from the project folder. Use `*.v` and not `*`, so the compiler ignores `test.mem`, the compiled file and the waveform file.

```
iverilog -o risc_v *.v
vvp risc_v
gtkwave riscv.vcd
```

- `test.mem` must be in the folder you run `vvp` from, or the instruction memory loads as unknown values (`x`).
- The testbench sets `TICK_COUNT` to 10, so each instruction takes 10 clock cycles.
- The testbench prints the PC, instruction, ALU result and write-back data on each tick.
- The simulation does not stop by itself. Press Ctrl+C, or add a delay and `$finish` to the testbench (about 4000 time units covers the whole program).

## Running on the Basys3 board (Vivado)

1. Create an RTL project and add all the `.v` files, `test.mem` and `constraint.xdc`.
2. Set `top_riscv` as the top module.
3. Run Synthesis, Implementation and Generate Bitstream.
4. Program the board from the Hardware Manager.
5. Set the switches to choose what the LEDs show. The display updates every 3 seconds (one instruction per tick). The reset input is the center push button (pin U18).

| SW[2:0] | LEDs show |
|---|---|
| 000 | Program counter (bits 17:2) |
| 001 | Current instruction (lower 16 bits) |
| 010 | ALU result (lower 16 bits) |
| 011 | Write-back data (lower 16 bits) |
| 100 | Data memory word 0 |
| 101 | Register x3 |
| 110 | Register x4 |
| 111 | Register x13 |

Only the lower 16 bits of each value are shown, because the board has 16 LEDs.

## Test program

`test.mem` exercises all ten ALU operations, the immediate operations, a store and load round trip, a branch, `lui`, `auipc`, and ends with `jal x0, 0` (an infinite loop to halt).

Expected results: x1 = 5, x2 = 3, x3 = 8, x4 = 2, x7 = 40, x13 = 7, x16 = 15, memory word 0 = 8, x23 = 8, x24 = 12, x25 = 0x12345000, x26 = 0x00012064.

## Known limitations
- The LEDs show only 16 of the 32 bits.

## References

- Sarah L. Harris and David Harris, *Digital Design and Computer Architecture: RISC-V Edition*
- https://www.youtube.com/playlist?list=PL5AmAh9QoSK7Fwk9vOJu-3VqBng_HjGFc
- https://www.youtube.com/playlist?list=PLqPfWwayuBvN1JkJFR9G1nQGXsNdi5aZ-

Claude, an AI assistant developed by Anthropic, was used to help explain the design and draft the documentation.
