This page provides a high-level overview of the CHIP-8 virtual machine and its variants. It serves as background documentation for understanding emulator behavior and design decisions.

# What Is CHIP-8

CHIP-8 is a simple interpreted virtual machine originally designed in the 1970s to run small programs on constrained systems. It defines a minimal execution model consisting of a CPU, memory, timers, input, display, and sound signal.

Although often referred to as a “language,” CHIP-8 is best understood as a **virtual platform**.

# Core Components
- CPU
  - 16 general-purpose 8-bit registers (V0–VF)
  - One 16-bit index register (I)
  - Program counter and stack
  - Fixed instruction width

- Memory
  - 4 KB address space (classic CHIP-8)
  - Program code typically starts at 0x200
  - Font data stored in a reserved region

- Timers
  - Delay timer
  - Sound timer
  - Decremented at 60 Hz

- Display
  - Monochrome bitmap display
  - Resolution depends on variant:
    - CHIP-8: 64×32
    - SUPER-CHIP: 128×64
  - Pixel-oriented, XOR drawing model

- Input
  - 16-key hexadecimal keypad
  - Key state queried by instructions

- Sound
  - Single sound signal triggered while the sound timer is non-zero
  - Actual audio output is platform-defined

# Variants

CHIP-8 does not have a single, authoritative specification. Over time, multiple interpreters and extensions introduced behavioral differences, resulting in a family of related but incompatible variants.

As a result, correct behavior depends on the targeted variant, and some instructions are inherently ambiguous without additional context.

### Common Variants
- **CHIP-8**: Original instruction set and execution model.

- **SUPER-CHIP 1.0 (SCHIP10)**:
Extends CHIP-8 with:
  - Higher resolution mode
  - Additional instructions
  - Scrolling and display control

- **XO-CHIP**:
Further extends SCHIP with:
  - Larger memory
  - Extended audio and graphics features
  - Backward compatibility expectations

In addition to CHIP-8, SUPER-CHIP, and XO-CHIP, other historical and modern variants exist, including:
- CHIP-48
- SUPER-CHIP 1.1
- Legacy COSMAC VIP behavior
- MEGA-CHIP8

Each variant may differ in instruction semantics, timing, memory behavior, or display handling. More about variants could be found [here](https://chip-8.github.io/extensions/)

# Quirks

The differences between variants are often referred to collectively as quirks.

### Common quirks

- Shift instructions (8xy6, 8xyE): On most systems the shift opcodes take `vY` as input and stores the shifted version of `vY` into `vX`. The interpreters for the HP48 took `vX` as both the input and the output, introducing the shift quirk.

- Flags register reset on OR, AND and XOR: On the original Cosmac VIP interpreter, `vF` would be reset after each opcode that would invoke the maths coprocessor. Later interpreters have not copied this behaviour.

- Sprite wrapping/clipping on Draw: Most systems, when drawing sprites to the screen, will clip sprites at the edges of the screen. The Octo interpreter, which spawned the XO-CHIP variant of CHIP-8, instead wraps the sprite around to the other side of the screen. This introduced the wrap quirk.

- Index register modification on Load/Store: Storing and retrieving data between registers and memory increments the `i` register with `X + 1` (the number of registers read or written). So for each register read or writen, the index register would be incremented but some systems introduced differences:
  - Increment index register by X: The CHIP-48 interpreter for the HP48 would only increment the `i` register by `X`, introducing the first load/store quirk.
  - Leave index register unchanged: The Superchip 1.1 interpreter for the HP48 however did not increment the `i` register at all, introducing the second load/store quirk.

- Program counter on Jump: The jump to `<address> + v0` opcode was wronly implemented on all the HP48 interpreters as jump to `<address> + vX`, introducing the jump quirk.

- Vertical Blank waiting on Draw: The original Cosmac VIP interpreter would wait for vertical blank before each sprite draw. This was done to prevent sprite tearing on the display, but it would also act as an accidental limit on the execution speed of the program. Some programs rely on this speed limit to be playable. Vertical blank happens at 60Hz, and as such its logic be combined with the timers.

### Related Pages

- [[Project Structure]]
- [[Testing]]