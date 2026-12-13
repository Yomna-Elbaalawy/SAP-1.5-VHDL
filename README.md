# SAP-1.5 VHDL Processor

A modular VHDL implementation of a small SAP-1-style (Simple-As-Possible) computer. The project brings together a controller, datapath, registers, an ALU, and a 16 × 8-bit memory to demonstrate instruction fetch, decode, and execution in a compact processor design.

> **Project scope:** This repository contains the processor source modules and a sample program initialized in the RAM model. It does not currently include a testbench, waveform captures, or a project-specific build script.

## Features

- 8-bit data path with a 4-bit program counter and 4-bit memory address.
- Modular VHDL components for the program counter, instruction register, memory address register, accumulator, B register, output register, ALU, RAM, and controller.
- Multi-cycle control sequence for instruction fetch and execution.
- ALU operations implemented in the source: addition, subtraction, bitwise AND, bitwise OR, logical shift right, and logical shift left.
- A 16-word × 8-bit RAM model initialized with an example instruction/data image.

## Repository structure

| File | Description |
| --- | --- |
| `SAP1.vhd` | Top-level processor, component wiring, and shared data bus. |
| `Controller.vhd` | Multi-state control unit and instruction decode. |
| `ALU.vhd` | Arithmetic, logic, and shift operations. |
| `RAM.vhd` | 16 × 8-bit memory model and sample contents. |
| `PC.vhd` | 4-bit program counter. |
| `IR.vhd` | 8-bit instruction register with 4-bit opcode and address fields. |
| `MAR.vhd` | 4-bit memory address register. |
| `Accumulator.vhd` | 8-bit accumulator register. |
| `B.vhd` | 8-bit operand register. |
| `Output.vhd` | 8-bit output register. |

## Instruction set represented in the controller

The controller decodes the following 4-bit opcodes:

| Opcode | Operation | Behavior indicated by the RTL |
| --- | --- | --- |
| `0000` | `LDA` | Load the addressed memory value into the accumulator. |
| `0001` | `ADD` | Add the fetched operand to the accumulator. |
| `0010` | `SUB` | Subtract the fetched operand from the accumulator. |
| `0011` | `SHR` | Shift the accumulator right by one bit. |
| `0100` | `SHL` | Shift the accumulator left by one bit. |
| `0101` | `AND` | Bitwise AND of the accumulator and fetched operand. |
| `0110` | `OR` | Bitwise OR of the accumulator and fetched operand. |
| `1110` | `OUT` | Transfer the accumulator value to the output register. |
| `1111` | `HLT` | Stop the processor clock path. |

The exact behavior is determined by the RTL in `Controller.vhd`, `ALU.vhd`, and `SAP1.vhd`. The RAM initialization includes a sample instruction/data image that can be reviewed or modified in `RAM.vhd`.

## Architecture overview

The top-level `SAP1` entity connects the datapath components through an 8-bit shared bus. The controller advances through fetch and execution states, driving register load/enable signals and ALU operation selects. The instruction format is split into a 4-bit opcode and a 4-bit address field. RAM is modeled as 16 entries, each 8 bits wide.

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/SAP-1.5-VHDL.git
   cd SAP-1.5-VHDL
   ```

2. Open the VHDL source files in a VHDL simulator or synthesis tool that supports the libraries and constructs used by this project.
3. Add a testbench for the `SAP1` top-level entity, provide clock and reset stimuli, and inspect `Output_data` to verify the sample program.

No simulator-specific project files or automated test commands are included yet. The source uses `STD_LOGIC_ARITH` and `STD_LOGIC_UNSIGNED` in addition to `IEEE.STD_LOGIC_1164`; support for these packages varies by tool. For portable projects, consider migrating arithmetic to `IEEE.NUMERIC_STD` and adding a self-checking testbench.

## Reset and clock notes

The top-level entity exposes `Clk` and `Clr` inputs and an 8-bit `Output_data` output. Several sequential modules respond on different clock edges, and the controller's clear input is active low in the implementation. Check each module's process sensitivity and edge behavior when adapting or verifying the design in a target tool.

## Future improvements

- Add a self-checking testbench covering every supported instruction.
- Document expected output for the sample RAM program and capture representative waveforms.
- Standardize arithmetic on `IEEE.NUMERIC_STD` for improved portability.
- Add simulator-specific compile/run scripts and continuous integration checks.

## License

No license file is currently included. Add a license before redistributing or reusing this project if you own the rights to do so.
