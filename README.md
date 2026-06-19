# NQPU — Neuromorphic-Quantized Processing Unit

### A sub-microsecond, bit-exact edge-inference pipeline on a $10 FPGA

NQPU combines two single-primitive accelerators — a quantized MAC/activation stage and a leaky-integrate-and-fire (LIF) novelty detector — into one deterministic pipeline. It's a small, low-cost demonstration of two ideas: that 8-bit fixed-point inference can be bit-exact in hardware, and that a minimal biological-style integrator can flag novelty in a stream with sub-microsecond timing jitter, all on a $10 commodity FPGA.

This is a proof-of-concept and verification project, not a competitive accelerator. Where relevant below, it's benchmarked honestly against its scale: single-primitive, FPGA-hosted, software-estimated power unless noted otherwise.

---

## Key Features

- **Quantize-then-integrate pipeline**: an 8-bit quantized MAC + ReLU stage feeds a 16-bit leaky-integrate accumulator
- **Bit-exact verification**: the quantized stage matches a software golden model with 100% accuracy across thousands of randomized 16-bit signed test vectors
- **Deterministic timing**: the integrator stage holds <0.5 µs jitter, free of OS/scheduler noise
- **LUT-only datapath**: no DSP slices required for either stage
- **Ultra-low-cost target**: built and tested on a ~$10 Gowin Tang Nano 9K

---

## Pipeline Architecture

```
8-bit UART input
      │
      ▼
┌─────────────────────────┐
│  Quantized MAC + ReLU    │  ← fixed-point, 8-bit output precision
│  (streaming, 1/clock)    │     ~63% activations suppressed (sparsity)
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│  Leaky-Integrate          │  ← 16-bit energy accumulator
│  Accumulator (LIF)        │     f(ε, x) = (ε >> 1) + x
└─────────────────────────┘
      │
      ▼
Threshold compare → novelty flag (LED / UART)
```

The quantized stage does feature extraction and sparsification; the integrator stage does temporal novelty detection on what survives. Each stage was originally built and verified as a standalone project (QPU and KPU respectively) before being combined here.

---

## System Definition

| Component | Description |
|---|---|
| Quantized MAC precision | 8-bit fixed-point output, LUT-only, no DSP slices |
| Activation sparsity | ~63% of outputs suppressed by ReLU stage |
| State Space (integrator) | 16-bit energy accumulator, ε ∈ [0, 2¹⁶−1] |
| Input Space | 8-bit UART stimulus, x ∈ [0, 2⁸−1] |
| Transition Function | f(εₙ, xₙ) = (εₙ >> 1) + xₙ |
| Temporal Resolution | Deterministic execution, jitter < 0.5 µs |

---

## Hardware-Software Co-Design

- **Digital Twin**: bit-exact Python mirror of the integrator stage for verification
- **Golden-Model Verification**: randomized 16-bit signed test vector generation, end-to-end hardware execution, bit-for-bit comparison against a software reference for the quantized stage
- **UART Echo Loop**: real-time benchmarking for end-to-end timing
- **LED Visualization**: activates when integrated energy crosses a fixed ROM threshold

---

## Performance Snapshot

| Metric | Value | Status |
|---|---|---|
| Quantized-stage accuracy vs. golden model | 100% bit-exact, thousands of random 16-bit signed vectors | Measured |
| Activation sparsity | ~63% suppressed | Measured |
| Integrator jitter | <0.5 µs | Measured |
| Integrator power draw (FPGA) | 0.450 W vs. 3.5216 W CPU baseline | Self-reported Python/CPU comparison; physical FPGA power measurement pending |
| Integrator energy density | 3.24 nJ/bit (~2,265× CPU baseline) | Estimated from above |
| Thermal advantage | 87.2% reduction vs. CPU baseline | Estimated |

Numbers labeled "estimated" come from a software-side power model comparing FPGA execution against a CPU baseline running the equivalent Python logic — not a physical power-rail measurement. This distinction matters and is called out deliberately rather than left implicit.

---

## How This Compares to Recent Literature

CORDIC-Powered, Resource-Frugal Mixed-Precision Vector Processing Engine (CORVET), Kumar, Khan, Lokhande & Vishvakarma, arXiv:2602.19268 (Feb 2026), describes a runtime-adaptive vector engine for edge AI that switches between approximate and accurate CORDIC-based MAC modes across 4/8/16-bit precision, synthesized as a 256-PE ASIC array and validated on object detection and classification workloads via a Pynq-Z2 hardware-software co-design flow.

| Aspect | CORVET | NQPU (this project) |
|---|---|---|
| Compute fabric | CORDIC iterative MAC array, 256 PEs, ASIC | Single quantized MAC + single LIF integrator, FPGA |
| Precision | Runtime-switchable 4/8/16-bit, approx./accurate modes | Fixed 8-bit (MAC stage) + fixed 16-bit accumulator |
| Validation workload | Object detection & classification, Pynq-Z2 | Synthetic stimulus + golden-model matching |
| Reported efficiency | 4.83 TOPS/mm², 11.67 TOPS/W; 33% time / 21% power savings per MAC stage vs. SOTA | No TOPS/mm² or TOPS/W reported yet |
| Measurement basis | ASIC implementation results | Mostly software-projected; FPGA power measurement pending |
| Target cost | Not specified (ASIC) | ~$10 commodity FPGA |
| Scale demonstrated | 256-element array | Single-element primitive |

The honest read: CORVET is a scaled, silicon-validated accelerator with standardized efficiency metrics. NQPU is a much smaller, FPGA-hosted proof of two primitives — correctness (bit-exact quantized inference) and determinism (sub-µs integrator jitter) — that hasn't yet been scaled to an array or benchmarked with comparable throughput/area/power figures. The roadmap below is aimed directly at closing that gap rather than claiming parity with it prematurely.

---

## Limitations

- Power and energy-density figures for the integrator stage are software-projected, not physically measured
- No array-scale implementation yet — single quantized MAC and single LIF neuron only
- No standardized throughput-per-area or throughput-per-watt figures (TOPS/mm², TOPS/W) to compare against accelerator literature
- No end-to-end application workload (e.g. classification) demonstrated yet — verification is at the primitive level
- The integrator demonstrates a dynamical-systems mechanism, not learned or adaptive behavior

---

## Roadmap

- [ ] Physically measure FPGA power draw on real hardware rather than projecting from a software model
- [ ] Scale the quantized MAC stage to a small array and report TOPS/mm² and TOPS/W for direct comparison against published accelerators
- [ ] Add runtime-switchable precision (4/8/16-bit) to the quantized stage
- [ ] Validate the full pipeline on a real classification or anomaly-detection dataset, not just synthetic stimulus
- [ ] Explore STDP-based adaptive thresholding for the integrator stage
- [ ] Port to a functional HDL (Clash or Bluespec) for the next revision

---

## File Structure

| File | Description |
|---|---|
| `Verilog_Power_Metrics.v` | FPGA RTL: LIF integrator, UART RX/TX, weight ROM |
| `Verilog_QPU.v` | FPGA RTL: quantized MAC + activation datapath |
| `Power_Metrics_Test.py` | Multi-threaded Python rig for anomaly injection and energy metrics |
| `FPGA_test.py` | Randomized golden-model verification harness for the quantized stage |
| `NoveltyGatePID.py` | Novelty-gating logic for the integrator threshold |
| `Benchmark.py` | CPU vs. FPGA benchmarking harness |

---

## References

- S. Kumar, M. F. Khan, M. Lokhande, S. K. Vishvakarma, "CORVET: A CORDIC-Powered, Resource-Frugal Mixed-Precision Vector Processing Engine for High-Throughput AIoT Applications," arXiv:2602.19268 [cs.AR], Feb. 2026.
- R. Krishnamoorthi, "Quantizing Deep Convolutional Networks for Efficient Inference: A Whitepaper."
- B. Jacob et al., "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference," IEEE.
- M. Tasci et al., "FPGA-QNN: Quantized Neural Network Hardware Acceleration on FPGAs."
- M. Pistellato et al., "Quantization-Aware Neural Network Layers with High-Throughput FPGA Implementation for Edge AI."
- Y. Umuroglu et al., "LogicNets: Co-Designed Neural Networks and Circuits for Extreme-Throughput Applications."
- E. Wang et al., "LUTNet: Learning FPGA Configurations for Highly Efficient Neural Network Inference."

---

## About

A two-stage, deterministic FPGA pipeline combining a bit-exact quantized MAC primitive and a sub-microsecond leaky-integrate novelty detector, built on a ~$10 Gowin Tang Nano 9K.

Predecessor project demos:
- Kinetic Processing Unit (integrator stage): https://www.youtube.com/watch?v=ViPNHMSUcog&t=560s
- Quantized Processing Unit (MAC stage): https://www.youtube.com/watch?v=rXZrRF-wMIU
