---
title: "Why Your FPGA Leaks Secrets (And How to Stop It)"
date: 2026-04-07
description: "A $100 setup can extract an AES key from an FPGA just by measuring power consumption. Here's why it works and what you can do about it."
tags: ["side-channel", "FPGA", "AES", "power-analysis", "Verilog"]
tracks: ["Build"]
thumbnail: ""
draft: false
---

Every time your FPGA encrypts a byte, it draws a slightly different amount of power depending on the data it's processing. That power signature is enough to extract a secret key — no debug access, no firmware exploits, just a probe and some statistics.

This is called a **side-channel attack**, and it's one of the most practical threats to hardware crypto implementations that most engineers never learn about.

## The setup

The attack rig is simpler than you might expect. An iCEstick FPGA (~$50) running a straightforward AES S-box implementation, a ChipWhisperer Nano (~$50) to capture power traces, and a shunt resistor in the VCC line. That's it.

The S-box — the nonlinear substitution step in AES — is where the interesting leakage happens. When you XOR the plaintext with the secret key and pass the result through a lookup table, the number of bits that flip (the **Hamming weight**) creates a measurable power signature.

## Why correlation power analysis works

If you know the plaintext (which you do — you're the one sending it), you can *predict* what the power consumption should look like for each possible key byte value. There are only 256 possibilities per byte.

For each guess, you compute the expected Hamming weight of the S-box output, then correlate that prediction against the actual measured power traces across 1,000 encryptions. The correct key guess will show a clear correlation spike. Wrong guesses? Noise.

Repeat for all 16 key bytes and you have the full AES-128 key.

## The defense: boolean masking

The fix is conceptually elegant. Before the S-box computation, you XOR the input with a random mask. The S-box now processes `input XOR mask` instead of the raw `input XOR key`, so the power consumption no longer correlates with the actual key material.

In Verilog, this means adding a lightweight LFSR to generate fresh masks each clock cycle, and modifying the S-box lookup to account for the mask. The overhead is roughly 15-20% more LUTs — a reasonable price for first-order protection.

## What "first-order" means

Boolean masking defeats standard CPA/DPA. But a more sophisticated attacker with more traces can try **higher-order attacks** — combining power measurements from multiple points in the computation to cancel out the mask. Security is a spectrum, not a binary.

This is why the "how would you attack this?" mindset matters. Understanding the attack tells you exactly what the defense needs to achieve, and where it might still fall short.

## Build it yourself

All the code for both the vulnerable and protected S-box implementations is available on [GitHub](https://github.com/Freyja-Labs). The full walkthrough video shows the live attack and defense on real hardware.

**Equipment you'll need:**

- Lattice iCEstick FPGA (~$50)
- ChipWhisperer Nano (~$50) or Husky (~$550) for capture
- Shunt resistor and probe cables
- Open-source toolchain: Yosys, nextpnr-ice40, Icarus Verilog

The video version of this project drops on YouTube the week of April 7. Subscribe to catch it.
