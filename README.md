# Key Components for SNN Design on Hardware

My B.Tech project in the Department of Electronics and Communication Engineering at Jamia Millia Islamia, supervised by Prof. Sajad Ahmad Loan. It is an implementation study towards a spiking neural network (SNN) on a Xilinx Artix-7 (XC7A35T) FPGA: it chooses each component of the network and works out how to build the costly ones cheaply in hardware.

The project ran in three stages, each with its own report:

| Stage | Title | Date | Documents |
|---|---|---|---|
| Seminar | Neuromorphic Computing | 2024 | [Synopsis](21BEC018%20Vedika%20Jain%20Seminar%20Synopsis.pdf), [report](21BEC018%20Vedika%20Jain%20Seminar%20Report.pdf), [slides](21BEC018%20Vedika%20Jain%20Seminar%20Presentation.pdf) |
| Minor project | Preliminaries of Implementing an SNN on an FPGA | December 2024 | [Report](21BEC018%20Vedika%20Jain%20Minor%20Project%20Report.pdf), [slides](21BEC018%20Vedika%20Jain%20Minor%20Project%20Presentation.pdf) |
| Major project | Key Components for SNN Design on Hardware | May 2025 | [Report](21BEC018%20Vedika%20Jain%20Major%20Project%20Report.pdf) |

## Design choices

| Component | Choice | Why |
|---|---|---|
| Benchmark | [Spiking Heidelberg Digits](https://zenkelab.org/resources/spiking-heidelberg-datasets-shd/) (SHD): spoken digits 0–9 in English and German, 8,156 training and 2,264 test samples | The audio is already converted into spike trains, so the hardware needs no spike encoder |
| Neuron | Izhikevich model, computed with CORDIC | Realistic spiking behaviour at low computational cost. CORDIC computes products with shifts and additions instead of multipliers |
| Learning rule | Spike-timing-dependent plasticity (STDP) with a base-2 approximation | Replaces STDP's exponentials with powers of 2, which hardware computes as shifts |
| Network | Feedforward and clock-driven: one time step per clock cycle | Simple to build first; recurrent connections can be added later |
| Input encoding | Pulse-width modulation (PWM), chosen in the minor project | Encodes analogue inputs as spikes. Choosing SHD in the major project removed the need for it |
| Platform | Xilinx Artix-7 XC7A35T (20,800 LUTs, 41,600 flip-flops, 90 DSP slices) | A balance of logic, memory and clocking resources at low cost, supported by Vivado for synthesis and timing analysis |

The project set out to implement a full SNN on the FPGA. That turned out to need many more iterations and training resources than one project allowed, so the major project concentrated on choosing the best available option for each component, for whoever builds the network next.

## Code

| File | What it is |
|---|---|
| [`minor_project_codes.ipynb`](minor_project_codes.ipynb) | Python simulations: an Izhikevich neuron with regular-spiking parameters (1,000 ms at 1 ms steps), a base-2 STDP weight update for one potentiating and one depressing spike pair, and PWM encoding and decoding of a sine wave |
| [`base2stdp_design.sv`](base2stdp_design.sv), [`base2stdp_testbench.sv`](base2stdp_testbench.sv) | STDP module. The weight changes by A >> (Δt >> 2), that is A × 2^−⌊Δt/4⌋, using only shifts. The testbench applies one potentiating and one depressing spike pair |
| [`cordic_iz_design.sv`](cordic_iz_design.sv), [`cordic_iz_testbench.sv`](cordic_iz_testbench.sv) | Izhikevich neuron in Q8.8 fixed point, with a testbench that drives it with a constant input current |

**Status of the SystemVerilog.** These modules are first sketches and weren't validated. The STDP module's weight updates follow the base-2 rule in simulation. The neuron module doesn't work yet:

- Its multiplier, `cordic_mult`, is a plain fixed-point multiply. The CORDIC version is still to be written.
- Q8.8 holds values between −128 and 128, which can't represent the model's constant 140 or v² near the resting potential (about 4,225). The constants a, b and 0.04 are also mis-scaled.

So its spikes don't follow the Izhikevich dynamics. A working version needs a wider fixed-point format, corrected constants and an iterative CORDIC multiplier, checked against the Python model in the notebook.
