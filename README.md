# Hardware Etch-A-Sketch (VHDL VGA)

A complete **hardware-based Etch-A-Sketch system** designed in **VHDL** and implemented on the **DE1-SoC FPGA**.
The project generates a stable **1280×1024 @ 60 Hz VGA signal**, supports real-time cursor control via onboard switches, and enables **persistent drawing** using a 1-bit-per-pixel frame buffer stored in dual-port block RAM.

A fully synchronous graphics pipeline demonstrating VGA timing, memory-mapped pixel storage, FSM-based drawing, and robust reset handling in pure hardware.

---

## Overview

This project extends a basic VGA controller into a complete interactive drawing system implemented entirely in VHDL. The design outputs a high-resolution VGA signal while allowing a pixel-level cursor to move across the screen and draw persistently into video memory, closely mimicking the behavior of a traditional Etch-A-Sketch.

A dual-port block RAM acts as a frame buffer, storing one bit per pixel. As the cursor moves, a draw control finite state machine performs a **read-modify-write** operation to set the appropriate bit in memory, leaving a continuous trail. Cursor movement is synchronized to the VGA refresh cycle, ensuring smooth and stable behavior.

Special care is taken in the reset architecture to allow VRAM clearing and cursor reinitialization **without disrupting VGA timing**, preventing display instability.

---

## Features

* **High-Resolution VGA Output**
  Generates a stable **1280×1024 @ 60 Hz** VGA signal using a PLL-derived 108 MHz pixel clock.

* **Persistent Drawing (Frame Buffer)**
  Uses a **1-bit-per-pixel dual-port BRAM** so drawings remain visible after the cursor moves.

* **Frame-Synchronized Cursor Motion**
  Cursor updates occur once per frame, producing consistent motion tied to the refresh rate.

* **Hardware-Only Drawing Logic**
  All drawing is performed using a compact FSM—no CPU, no software framebuffer.

* **User Controls via Switches**
  Supports directional movement, independent horizontal/vertical stopping, and full reset.

* **Wrap-Around Screen Boundaries**
  Cursor wraps when reaching screen edges, matching Etch-A-Sketch behavior.

* **Glitch-Free Reset Handling**
  VRAM clearing and cursor reset occur without collapsing VGA timing.

---

## How It Works

The system is organized as a hardware graphics pipeline composed of several cooperating modules.

### VGA Timing and Pixel Generation

A VGA timing generator maintains horizontal and vertical counters that define the active display region, front porch, sync pulse, and back porch intervals. HSYNC and VSYNC are asserted according to standard VGA timing, and RGB output is gated to the active region only.

### Frame Buffer (Dual-Port BRAM)

The drawing state is stored in a dual-port block RAM:

* **Port A:** Used by the draw FSM to perform read/modify/write operations
* **Port B:** Continuously read during display to determine pixel color

Each pixel is represented by a single bit (`1 = white`, `0 = black`). Pixel coordinates are mapped to a linear memory address, and the appropriate bit within a byte is selected.

### Cursor Control

Two registers track the cursor’s X and Y position. The cursor updates once per frame to ensure motion remains synchronized with the display. Boundary logic enables wrap-around behavior when reaching screen edges.

### Draw Control FSM

A three-state FSM performs drawing:

1. **IDLE:** Waits for frame start and computes pixel address
2. **READ:** Reads the byte containing the target pixel
3. **WRITE:** Sets the appropriate bit and writes the byte back to memory

One pixel is written per frame, producing a smooth, continuous drawing trail.

### Reset Strategy

Reset is handled as a controlled, frame-synchronized operation. Rather than halting VGA timing, the reset:

* Clears VRAM gradually through the FSM
* Recenters the cursor
* Keeps timing counters running continuously

This prevents display glitches and timing collapse.

---

## Technologies Used

**Language:** VHDL
**Software:** Quartus Prime 16.0 Lite, ModelSim
**Hardware:** DE1-SoC FPGA, VGA Monitor

**Core Concepts:**
VGA timing generation, PLL clocking, HSYNC/VSYNC pulses, pixel coordinate tracking, dual-port BRAM, FSM design, read-modify-write memory access, frame-synchronized control, hardware input interfacing

---

## Getting Started

### Prerequisites

* Quartus Prime (Lite Edition recommended)
* ModelSim (for simulation)
* DE1-SoC FPGA board
* VGA-compatible monitor

### Installation & Execution

1. **Clone the Repository**
   Download or clone the project files to your local machine.

2. **Open in Quartus**
   Open the Quartus project file (`.qpf`).

3. **Compile the Design**
   Run full compilation to synthesize the design and generate the `.sof` file.

4. **Program the FPGA**
   Use the Quartus Programmer to upload the `.sof` file to the DE1-SoC board.

5. **Connect a VGA Monitor**
   Attach a VGA display to the board and power it on.

6. **Test the Etch-A-Sketch**
   Use onboard switches to control cursor movement, pause axes, and reset the screen.

---

## Repository Structure

* **vgapix.qar**

---

## Languages

* **VHDL** — 100%


