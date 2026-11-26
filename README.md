# README
# Hi, I'm Adel ElSayed Ibrahim Fouda

ECE student in Egypt focused on digital design and verification: RTL in Verilog, testbenches and UVM environments in SystemVerilog, FPGA implementation in Vivado.

## Featured projects

**[Sync-FIFO-UVM-Verification](https://github.com/AdelFouda01/Sync-FIFO-UVM-Verification)**
Full UVM environment for a synchronous FIFO: constrained-random sequences, scoreboard with a reference model, SVAs and functional coverage. It found 2 RTL bugs (counter stuck at 8 on simultaneous read/write when full, and almostfull asserting one entry early). Simulated in QuestaSim.

**[SPI-Slave-with-Single-Port-RAM-Interface](https://github.com/AdelFouda01/SPI-Slave-with-Single-Port-RAM-Interface)**
RTL-to-FPGA flow of an SPI slave with a 256x8 RAM (team project with Omar Gamal Mohamed). 99.1% QuestaLint score. Compared one-hot, sequential and Gray FSM encodings after implementation: Gray gave the best timing margin (WNS 4.503 ns).

**[Sync-FIFO-SV-Verification](https://github.com/AdelFouda01/Sync-FIFO-SV-Verification)**
Class-based SystemVerilog testbench for a parameterized FIFO: constrained random, 74 cross-coverage bins and 19 assertions at 100%, 10,000 random transactions with 0 scoreboard mismatches.

**[SoC-ALSU-Memory-System](https://github.com/AdelFouda01/SoC-ALSU-Memory-System)**
Mini SoC in Verilog: an ALSU master and a RAM slave talking over a UART link, each driven by an FSM.

## Tools
Verilog, SystemVerilog, UVM, SVA, QuestaSim, QuestaLint, Vivado

## Contact
Email: adel.fouda719@gmail.com | Linkedin: https://www.linkedin.com/in/adel-fouda-088552192/
