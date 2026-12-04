# Welcome to the FPGA_test wiki!

Ill be utilizing the DE10-Nano Development and Education Board ( link: https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=1046 ) to learn FPGA development. 

FPGA Learning Roadmap

### Phase 1: Digital Logic Foundations (The "Hello World" Phase)
1. Goal: Understand the FPGA toolchain and basic hardware interaction.
1. Environment Setup: Install the vendor software (e.g., Intel Quartus Prime or Xilinx Vivado).
1. The Basic Loop: Create a project, write a simple Verilog/VHDL module to blink an LED, assign the pins using the board's pin-out map, and flash the hardware.
1. Combinational Logic: Implement basic gates (AND, OR, XOR) and a 7-segment display decoder using switches as inputs.
1. Sequential Logic: Build a counter using a clock signal and a reset button. Learn about Debouncing (crucial for physical buttons).

### Phase 2: Intermediate Architecture (The "Building Blocks" Phase)
1. Goal: Move from simple gates to structured modules.
1. Finite State Machines (FSM): Design a Moore or Mealy machine to control a sequence of LEDs or a simple traffic light controller.
1. Memory Interfaces: Implement a Block RAM (BRAM) to store and retrieve data.
1. Communication Protocols:
* UART: Build a transmitter/receiver to send text from the FPGA to your PC.
* SPI/I2C: Interface with an on-board sensor or external EEPROM.
1. Clock Management: Learn to use PLLs (Phase-Locked Loops) to create different clock frequencies from the board's crystal oscillator.

### Phase 3: Advanced Integration (The "System" Phase)
1. Goal: High-speed data handling and complex peripherals.
1. Video Processing: Utilize the board's VGA or HDMI port to generate a color pattern or a moving square.
1. Audio Processing: Interface with the onboard CODEC to generate a sine wave or play a sampled sound.
1. DMA & High-Speed Bus: (If the board has a Hard Processor System/ARM core) Learn how to move data between the FPGA fabric and the CPU using AXI buses.
1. Project Capstone: Build a complete system, such as a basic 8-bit CPU, a digital oscilloscope, or a hardware-accelerated encryption engine.