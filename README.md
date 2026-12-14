# Evaluating Side-Channel Leakage and Countermeasures in ML-KEM Decapsulation on ARM Cortex-M4

**Team Member:** Dhrisha Bhosale

---

## Project Overview

This project evaluates power side-channel leakage in **ML-KEM (CRYSTALS-Kyber)**—the NIST-standardized post-quantum key encapsulation mechanism—running on an **ARM Cortex-M4** microcontroller.

The investigation focuses on the **decapsulation** phase, specifically targeting leakage-sensitive arithmetic and decoding routines:
- **Number Theoretic Transform (NTT)** operations
- **Message-decoding** operations (e.g., `poly_frommsg`)

Using a custom dataset of labelled power traces collected across varying ciphertexts and secret keys, deep learning side-channel attacks (**Multilayer Perceptron** and **1D-CNN**) are trained to recover secret coefficients and benchmarked against a classical **Template Attack** baseline. The full attack pipeline is then repeated against hardened implementations incorporating **shuffling** and **masking** countermeasures to quantify their effectiveness.

---

## Methodology & Pipeline

1. **Target Implementations (ARM Cortex-M4)**
   - **Unprotected Baseline:** Reference ML-KEM decapsulation firmware targeting ARM Cortex-M4.
   - **Countermeasure Variants:** Hardened implementations integrating **shuffling** (execution-order randomization) and **masking** (secret share splitting).

2. **Trace Acquisition & Simulation**
   - Designed for ChipWhisperer power trace capture during decapsulation (triggered around NTT and message-decoding routines).
   - Uses [ChipWhisperer Studio](https://github.com/keyuraghao/chipwhisperer-studio) (`--simulate` with ARM Cortex-M4 Unicorn emulation and Hamming-weight / Hamming-distance synthetic power modeling) to build labelled trace datasets without requiring physical ChipWhisperer hardware, while remaining compatible with hardware capture workflows.

3. **Profiling Attacks**
   - **Classical Baseline:** Gaussian Template Attack
   - **Deep Learning Models:** Multilayer Perceptron (MLP) and 1D Convolutional Neural Network (1D-CNN)

4. **Evaluation Metrics**
   - Secret / coefficient recovery accuracy
   - Overall attack success rate
   - Minimum number of traces required for key/message recovery (unprotected vs. shuffled vs. masked)

---

## Repository Status

Initial project setup (firmware targets, trace simulation/capture scripts, and attack evaluation pipelines in progress).
