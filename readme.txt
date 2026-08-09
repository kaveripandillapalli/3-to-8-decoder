# 3-to-8 Decoder Using Verilog

## Project Description

This project implements a **3-to-8 Decoder** using Verilog HDL.

A decoder is a combinational logic circuit that converts an `n-bit` binary input into a maximum of `2^n` unique output lines.

For a 3-to-8 decoder:

* Number of inputs = 3
* Number of outputs = 8
* Only one output is HIGH for each input combination
* All outputs are LOW when the enable input is LOW

This project uses an **Enable (`EN`) input** to control the decoder.

## Inputs and Outputs

| Signal | Direction | Width | Description            |
| ------ | --------- | ----: | ---------------------- |
| `EN`   | Input     | 1-bit | Enable input           |
| `A`    | Input     | 3-bit | Binary selection input |
| `Y`    | Output    | 8-bit | Decoded output         |

## Truth Table

When `EN = 0`, all outputs are `0`.

When `EN = 1`, exactly one output is `1`.

| EN | A2 | A1 | A0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 |
| -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: | -: |
|  0 |  X |  X |  X |  0 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |
|  1 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |  1 |
|  1 |  0 |  0 |  1 |  0 |  0 |  0 |  0 |  0 |  0 |  1 |  0 |
|  1 |  0 |  1 |  0 |  0 |  0 |  0 |  0 |  0 |  1 |  0 |  0 |
|  1 |  0 |  1 |  1 |  0 |  0 |  0 |  0 |  1 |  0 |  0 |  0 |
|  1 |  1 |  0 |  0 |  0 |  0 |  0 |  1 |  0 |  0 |  0 |  0 |
|  1 |  1 |  0 |  1 |  0 |  0 |  1 |  0 |  0 |  0 |  0 |  0 |
|  1 |  1 |  1 |  0 |  0 |  1 |  0 |  0 |  0 |  0 |  0 |  0 |
|  1 |  1 |  1 |  1 |  1 |  0 |  0 |  0 |  0 |  0 |  0 |  0 |

## Working Principle

The 3-bit input `A` determines which output line becomes HIGH.

For example:

```text
A = 000  → Y0 = 1
A = 001  → Y1 = 1
A = 010  → Y2 = 1
A = 011  → Y3 = 1
A = 100  → Y4 = 1
A = 101  → Y5 = 1
A = 110  → Y6 = 1
A = 111  → Y7 = 1
```

The decoder can be represented as:

```text
                  A[2:0]
                     |
                     v
               +-------------+
       EN ---->|             |
               |   3-to-8    |
               |   Decoder   |
               |             |
               +-------------+
                | | | | | | | |
                v v v v v v v v
               Y0 Y1 Y2 Y3 Y4 Y5 Y6 Y7
```

## Boolean Expressions

The outputs can be represented by:

```text
Y0 = EN · ~A2 · ~A1 · ~A0
Y1 = EN · ~A2 · ~A1 ·  A0
Y2 = EN · ~A2 ·  A1 · ~A0
Y3 = EN · ~A2 ·  A1 ·  A0
Y4 = EN ·  A2 · ~A1 · ~A0
Y5 = EN ·  A2 · ~A1 ·  A0
Y6 = EN ·  A2 ·  A1 · ~A0
Y7 = EN ·  A2 ·  A1 ·  A0
```

## Files

* `README.md` - Project documentation
* `decoder_3to8.v` - Verilog design code
* `decoder_3to8_tb.v` - Testbench
* `output.txt` - Simulation output

## Tools Required

* Icarus Verilog
* VS Code or another text editor
* GTKWave (optional)

## How to Run

### Compile

```bash
iverilog -o decoder_sim decoder_3to8.v decoder_3to8_tb.v
```

### Run Simulation

```bash
vvp decoder_sim
```

### Save Output

```bash
vvp decoder_sim > output.txt
```

## Example

For:

```text
EN = 1
A  = 101
```

The binary value `101` is decimal 5, so:

```text
Y5 = 1
```

and all other outputs are `0`.

Therefore:

```text
Y = 00100000
```

## Result

The 3-to-8 decoder successfully converts a 3-bit binary input into one of eight unique output lines. The enable input controls whether the decoder is active.
