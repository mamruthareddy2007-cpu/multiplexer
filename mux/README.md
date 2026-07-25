# 2:1 Multiplexer using Verilog

## Project Description

This project implements a **2:1 Multiplexer (MUX)** using Verilog HDL.

A Multiplexer is a combinational circuit that selects one of the two input signals depending on the select line.

---

## Truth Table

| Select (S) | Output (Y) |
|------------|------------|
| 0 | A |
| 1 | B |

---

## Logic Equation

Y = S'·A + S·B

---

## Files

| File | Description |
|------|-------------|
| mux2x1.v | Verilog Design |
| mux2x1_tb.v | Testbench |
| output.png | Simulation Output |

---

## Software Used

- VS Code
- Icarus Verilog
- GTKWave

---

## How to Run

Compile

```bash
iverilog -o mux mux2x1.v mux2x1_tb.v
```

Run

```bash
vvp mux
```

Generate Waveform

```bash
gtkwave mux.vcd
```

---

## Expected Output

```
A B S | Y
0 0 0 | 0
0 1 0 | 0
1 0 0 | 1
1 1 0 | 1
0 0 1 | 0
0 1 1 | 1
1 0 1 | 0
1 1 1 | 1
```

---

## Author

Madhukiran Reddy
