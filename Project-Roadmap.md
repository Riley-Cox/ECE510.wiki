# CNN Accelerator Hardware Project: README

## 📁 Overview

This project implements a modular streaming CNN accelerator in SystemVerilog. The goal is to replace parts of PaddleOCR's text detection pipeline with a custom ASIC hardware core.

The accelerator operates on streaming pixel data and supports multi-channel convolution, activation (ReLU), and spatial max pooling. All modules are compatible with simulators like QuestaSim/ModelSim.

---

## ✅ Phase 0: Planning & Setup

* Define dataflow architecture (streaming, pipelined)
* Choose module interfaces and parameterization
* Set up simulation environment (ModelSim/QuestaSim)

---

## ✅ Phase 1: Core Components

### 🧰 Sliding Window Generator

* Streams 3×3 windows from input pixels
* Handles stride, buffering, and image dimensions

### 🤖 Multi-Channel Convolution + ReLU

* Parameters: `NUM_INPUTS`, `NUM_OUTPUTS`
* Performs 3×3 convolution over multiple input channels
* Applies per-output-channel bias and ReLU

### 🌀 MaxPool2x2 (Streaming)

* Uses a 2-row line buffer to pool 2×2 regions
* Operates in streaming mode, no FSM
* `valid_out` correctly aligned via 1-cycle delay

---

## ✅ Phase 2: Functional Verification

* Developed self-verifying testbenches for each module
* Confirmed outputs numerically
* Fixed timing bugs with control signals (`valid_in`, `col_count`)
* Verified test output for 4×4 image:



Input: \[1 3 2 4] \[5 6 1 2] \[0 7 8 9] \[4 2 6 3]

Expected MaxPool Output: 6  4 7  9


---

## 🟡 Phase 3: Module Integration (In Progress)
- [ ] Connect pipeline: WindowGen → Conv+ReLU → MaxPool
- [ ] Create `cnn_pipeline_top.sv` wrapper
- [ ] Manage `valid_out` handshakes between modules
- [ ] Route multi-channel data through per-channel pool modules
- [ ] Build top-level testbench for streaming end-to-end

---

## 🔁 Phase 4: Optimization
- [ ] Add pipelining and ready/valid handshakes
- [ ] Parameterize image size
- [ ] Add multi-frame or tile processing

---

## 📅 Long-Term Goals
- [ ] Integrate into PaddleOCR as hardware accelerator
- [ ] Add post-processing stages (e.g. softmax, flattening)
- [ ] Prepare for synthesis (ASIC/FPGA):
    - Run through Yosys or Synopsys
    - Estimate area, power, latency

---

## ⚖️ Guidelines
- All modules are simulation-safe (no unpacked reductions, proper loop var scope)
- Loop vars declared outside procedural blocks
- All files and testbenches formatted in SystemVerilog using code blocks

---

## 🔄 Current Next Step
Connect ReLU output channels to parallel `maxpool2x2_stream` modules and build the integrated pipeline top module.

