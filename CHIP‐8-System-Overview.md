This page provides a high-level overview of the CHIP-8 virtual machine and its variants. It serves as background documentation for understanding emulator behavior and design decisions.

# What Is CHIP-8

CHIP-8 is a simple interpreted virtual machine originally designed in the 1970s to run small programs on constrained systems. It defines a minimal execution model consisting of a CPU, memory, timers, input, display, and sound signal.

Although often referred to as a “language,” CHIP-8 is best understood as a **virtual platform**.

# Core Components
### CPU
- 16 general-purpose 8-bit registers (V0–VF)
- One 16-bit index register (I)
- Program counter and stack
- Fixed instruction width

### Memory
- 4 KB address space (classic CHIP-8)
- Program code typically starts at 0x200
- Font data stored in a reserved region

### Timers
- Delay timer
- Sound timer
- Decremented at 60 Hz

### Display

- Monochrome bitmap display
- Resolution depends on variant:
  - CHIP-8: 64×32
  - SUPER-CHIP: 128×64
- Pixel-oriented, XOR drawing model

### Input
- 16-key hexadecimal keypad
- Key state queried by instructions

### Sound
- Single sound signal triggered while the sound timer is non-zero
- Actual audio output is platform-defined

# Variants and Quirks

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

### Instruction Quirks

**Common sources of divergence include:**
- Shift instructions (8xy6, 8xyE)
- Register load/store instructions (Fx55, Fx65)
- Sprite wrapping and clipping
- Index register modification side effects
- Program counter behavior on certain jumps

These differences are often referred to collectively as quirks.

### Related Pages

- [[Project Structure]]
- [[Testing]]