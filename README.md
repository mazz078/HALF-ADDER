# Half Adder using Verilog

## 📌 Project Overview

This project implements a **Half Adder** using Verilog HDL.

A half adder is a combinational digital circuit that performs the addition of two single-bit binary numbers.

The circuit produces two outputs:

* Sum
* Carry

---

## 🎯 Objective

The objective of this project is to design and verify a half adder using Verilog HDL.

All possible combinations of the two input bits are tested using a Verilog testbench.

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog / ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
Half-Adder/
│
├── README.md
├── src/
│   └── half_adder.v
├── testbench/
│   └── tb_half_adder.v
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Description                     |
| ------ | ------------------------------- |
| A      | First 1-bit input               |
| B      | Second 1-bit input              |
| Sum    | Addition result                 |
| Carry  | Carry generated during addition |

---

## 📋 Truth Table

| A | B | Sum | Carry |
| - | - | --- | ----- |
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

---

## ⚙️ Boolean Expressions

### Sum

```text
Sum = A XOR B
```

### Carry

```text
Carry = A AND B
```

---

## 💻 Verilog Implementation

The Sum output is implemented using the XOR operator:

```verilog
assign sum = a ^ b;
```

The Carry output is implemented using the AND operator:

```verilog
assign carry = a & b;
```

---

## 🧪 Testbench

The testbench verifies all four possible combinations of the two input bits.

Test cases:

```text
00
01
10
11
```

This provides complete input coverage for the 1-bit Half Adder.

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o half_adder_sim src/half_adder.v testbench/tb_half_adder.v
```

### Run

```bash
vvp half_adder_sim
```

### Expected Output

```text
==========================================
             HALF ADDER TEST
==========================================
 A | B | SUM | CARRY
------------------------------------------
 0 | 0 |  0  |   0
 0 | 1 |  1  |   0
 1 | 0 |  1  |   0
 1 | 1 |  0  |   1
==========================================
```

---

## 📚 Concepts Demonstrated

* Binary addition
* Half adder
* XOR gate
* AND gate
* Combinational logic
* Boolean expressions
* Verilog operators
* Module instantiation
* Testbench development
* Functional verification

---

## 🚀 Future Improvements

This project can be extended to:

* Full Adder
* 4-bit Ripple Carry Adder
* 8-bit Adder
* Carry Look-Ahead Adder
* Parameterized Binary Adder
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog id="1h4j5q"
`timescale 1ns/1ps

module half_adder (
    input  wire a,
    input  wire b,
    output wire sum,
    output wire carry
);

    // Half Adder Logic
    assign sum   = a ^ b;
    assign carry = a & b;

endmodule
```
```verilog id="g6n1e3"
`timescale 1ns/1ps

module tb_half_adder;

    reg a;
    reg b;

    wire sum;
    wire carry;

    // Instantiate the Design Under Test
    half_adder DUT (
        .a(a),
        .b(b),
        .sum(sum),
        .carry(carry)
    );

    initial begin

        $display("==========================================");
        $display("             HALF ADDER TEST");
        $display("==========================================");
        $display(" A | B | SUM | CARRY");
        $display("------------------------------------------");

        // Test Case 1
        a = 1'b0;
        b = 1'b0;
        #10;
        $display(" %b | %b |  %b  |   %b", a, b, sum, carry);

        // Test Case 2
        a = 1'b0;
        b = 1'b1;
        #10;
        $display(" %b | %b |  %b  |   %b", a, b, sum, carry);

        // Test Case 3
        a = 1'b1;
        b = 1'b0;
        #10;
        $display(" %b | %b |  %b  |   %b", a, b, sum, carry);

        // Test Case 4
        a = 1'b1;
        b = 1'b1;
        #10;
        $display(" %b | %b |  %b  |   %b", a, b, sum, carry);

        $display("==========================================");

        $finish;

    end

endmodule
```
# HALF ADDER SIMULATION RESULTS

## A | B | SUM | CARRY

0 | 0 |  0  |   0
0 | 1 |  1  |   0
1 | 0 |  1  |   0
1 | 1 |  0  |   1

==========================================
Simulation completed successfully.
==================================
