 Half Adder in Verilog

This project implements a **Half Adder** using **Verilog HDL**.

Description

A Half Adder adds two 1-bit binary inputs and produces:

- **Sum**
- **Carry**

 Verilog Code

```verilog
module half_adder(
    input a,
    input b,
    output sum,
    output carry
);

    assign sum = a ^ b;
    assign carry = a & b;

endmodule
```

Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
## Author
Uzma 