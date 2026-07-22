## Overview

This project presents the design and simulation of a 5 GHz common-emitter microwave amplifier using the BFR380F transistor.

## Design Specifications

- Operating frequency: 5 GHz
- Transistor: BFR380F
- Bias point: IC = 5 mA, VCE = 6 V
- Source and load impedance: 50 Ω
- Simulation range: 1-6 GHz

## Design Process

- S-parameter extraction and stability analysis
- Maximum transducer gain calculation
- Input matching using transmission lines
- Output matching using a 2 nH inductor and a 1.9 pF capacitor
- Verification using AWR Microwave Office and Smith Chart V4.1

## Key Results

- Unconditionally stable at 5 GHz
- Gain with unmatched 50 Ω ports: 1.804 dB
- Calculated maximum transducer gain: 4.61 (approximately 6.64 dB)
- Operating bandwidth: approximately 4.85-5.13 GHz
- Maximum gain achieved at 5 GHz

## Tools

- AWR Microwave Office
- Smith Chart V4.1
