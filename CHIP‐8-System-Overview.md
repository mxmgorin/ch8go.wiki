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

# Variants

### CHIP-8
Original instruction set and execution model.

## SUPER-CHIP (SCHIP)
- Extends CHIP-8 with:
- Higher resolution mode
- Additional instructions
- Scrolling and display control

### XO-CHIP
Further extends SCHIP with:
- Larger memory
- Extended audio and graphics features
- Backward compatibility expectations

### Related Pages

- [[Project Structure]]
- [[Testing]]