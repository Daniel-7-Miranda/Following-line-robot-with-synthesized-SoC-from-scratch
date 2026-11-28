# Following-line-robot-with-synthesized-SoC-from-scratch
For this project, were developed every layer of a robotic system. The layers included a 16 bit proprietary ISA single cycle CPU, the resulting SoC, with instruction and data memories, an assembler, a compiler; a HAL implementation and a program to make the SoC controlling a functioning following line robot.

On this project, it was developed a SoC and a consequent following line robot. 
The heart of the project, the SoC, was made with:

1. Micro SD card to serve as the flash memory; 
2. Instruction RAM memory; 
3. Bootloader circuit to operate in two distinct setup modes:

    3.1. Sequencially sending of the code to the SD card from a computer using a TTL usb serial converter.

    3.2. Sequentially sending of the instructions contained on the flash memory to the instruction RAM memory.

4. 16 bit CPU;

5. Data Ram;

6. Peripherals:
  - I2C
  - SPI
  - UART
  - I/O