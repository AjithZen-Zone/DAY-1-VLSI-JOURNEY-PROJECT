# Day 1: Number System Converter — VLSI Learning Path

Welcome to **Day 1** of the VLSI (Very Large Scale Integration) learning path! 

Every transistor in a digital chip communicates using just two states: **`0`** (OFF / Low Voltage) and **`1`** (ON / High Voltage). To design, verify, and understand complex digital circuits, you must first master how numbers are represented and manipulated at the hardware level.

This project is an interactive, web-based tool designed to build fluency in converting and visualizing **Decimal**, **Binary**, and **Hexadecimal** number systems, complete with step-by-step mathematical derivations and real-world hardware design contexts.

---

## ⚡ Interactive Web Tool Features

1. **Multi-Format Converter**:
   * **Decimal ↔ Binary** (and vice-versa)
   * **Decimal ↔ Hexadecimal** (and vice-versa)
   * Fully interactive with real-time conversion as you type.
2. **Step-by-Step Derivations**:
   * Displays the mathematical process behind each conversion (e.g., repeated division by 2 or 16, or positional sum of powers).
3. **8-Bit Binary Visualizer**:
   * Input a decimal number (0–255) and watch the 8 corresponding bits (transistor states) light up.
   * Visualizes high and low nibbles (4-bit groupings) and positional powers of 2 (from $2^0 = 1$ to $2^7 = 128$).
4. **Verilog Code Examples**:
   * Interactive snippets showcasing how binary and hex literals are declared in Hardware Description Languages (HDL).

---

## 🔢 The Core Number Systems

### 1. Decimal (Base-10)
* **Base**: 10 distinct digit symbols (`0`–`9`)
* **VLSI Context**: Primarily used for user interface I/O, configuration settings, or high-level testbench inputs. Humans naturally think in decimal, but circuits do not.

### 2. Binary (Base-2)
* **Base**: 2 distinct digit symbols (`0`, `1`)
* **VLSI Context**: The native language of digital gates. Each bit maps directly to the physical state of a transistor switch. All computations (via ALUs) and storage (via registers/SRAM) are processed in binary.

### 3. Hexadecimal (Base-16)
* **Base**: 16 distinct digit symbols (`0`–`9`, `A`–`F`)
* **VLSI Context**: Used as a compact shorthand by engineers. Since exactly 4 binary bits (one **nibble**) map to a single hexadecimal digit (e.g., `1111` = `F`), Hex represents memory addresses, instruction opcodes, and bus contents cleanly without massive strings of 1s and 0s.

---

## ⚙️ Number Systems in Hardware (Verilog Examples)

In hardware description languages like Verilog, we explicitly specify the bit-width and base of number literals to define signal sizes accurately.

### Binary Literal Declaration
Binary literals use the `'b` prefix. Commas or underscores are often used to group bits for readability.
```verilog
// 8-bit register storing binary data
module register (
  input        clk, rst,
  input  [7:0] d,     // 8-bit binary input
  output reg [7:0] q   // 8-bit binary output
);
  always @(posedge clk)
    if (rst) q <= 8'b0000_0000; // Reset to all 0s
    else     q <= d;
endmodule
```

### Hexadecimal Literal Declaration
Hexadecimal literals use the `'h` prefix, making large constants clean and manageable.
```verilog
// Memory block utilizing hex addressing
module mem_block (
  input  [7:0] addr,  // Address range 0x00 – 0xFF
  output [7:0] data
);
  reg [7:0] mem [0:255];
  
  initial begin
    mem[8'hFF] = 8'hAB; // 0xFF and 0xAB are clear hex values
    mem[8'h00] = 8'h00; // Base address
  end
  assign data = mem[addr];
endmodule
```

---

## 🎓 Key Learning Outcomes

* **Number System Fluency**: Perform mental and paper conversions between Decimal, Binary, and Hexadecimal effortlessly.
* **Transistor-to-Bit Connection**: Understand the physical constraints of CMOS technology and why binary is chosen over multi-level decimal logic.
* **Bit-Weight Arithmetic**: Master positional notation ($2^n$) to instantly read or debug binary words (e.g., recognizing that bit 7 holds a weight of 128).
* **HDL Literals**: Write syntax-compliant, synthesizable number literals in Verilog.
* **VLSI Systems Context**: Connect abstract numbers to practical components like ALUs, RAM address decoders, register files, and data buses.

---

## 🚀 How to Run the Tool

No compilation or external servers are required. The entire utility is self-contained in a single, fully-styled HTML file featuring a futuristic dark UI theme:

1. Double-click or open **`DAY 1.number_system_converter.html`** in any web browser.
2. Select your desired conversion tab (e.g., **DEC → BIN**).
3. Type in a number and expand **Show step-by-step** to review the calculations.
4. Try out the **Binary Bit Visualizer** below the converters to toggle transistor bits.
