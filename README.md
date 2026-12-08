# Design and Construction of a 200 VA Single-Phase Autotransformer with Multiple Voltage Taps

A hardware-based project involving the design, construction, and experimental testing of a 200 VA single-phase autotransformer with five selectable voltage taps (150 V, 180 V, 200 V, 230 V, and 250 V).

## Overview

This project focuses on the design and construction of a single-phase autotransformer capable of providing five different output voltage levels from a single 230 V, 50 Hz AC supply. The primary objective was to develop a compact and economical voltage conversion unit that could serve as a flexible power source for laboratory applications.

Unlike conventional two-winding transformers, an autotransformer utilizes a single continuous winding shared between the primary and secondary circuits. This arrangement allows a portion of the electrical power to be transferred through direct conduction and the remainder through electromagnetic induction, reducing copper and core material requirements.

The project involved theoretical calculations, core and winding selection, hardware construction, tap extraction, insulation, and experimental verification through an open-circuit test.

## Specifications / Methodology

| Parameter | Specification |
|---|---|
| Transformer Type | Single-Phase Autotransformer |
| Rated Power | 200 VA |
| Input Voltage | 230 V AC |
| Rated Frequency | 50 Hz |
| Output Voltage Taps | 150 V, 180 V, 200 V, 230 V, 250 V |
| Core Material | CRGO Silicon Steel (EI Laminations) |
| Winding Material | 22 SWG Super-Enamelled Copper Wire |
| Total Winding Turns | 625 |
| Turns per Volt | 2.5 Turns/V |
| Cooling Method | Natural Air Cooling |

### Design and Construction

The design was developed using the standard transformer EMF equation to determine the required turns per volt, core flux density, and winding turns for each voltage tap. A shell-type CRGO silicon-steel EI laminated core with a net cross-sectional area of 16.93 cm² was selected. The calculated maximum flux density was approximately 1.06 T.

A continuous winding of 22 SWG super-enamelled copper wire was constructed on a heat-resistant nylon bobbin. Five voltage taps were extracted at the calculated turns, with appropriate interlayer insulation, fiberglass sleeves, and terminal connections to ensure proper electrical insulation and mechanical stability.

### Final Transformer

![Final assembled 200 VA autotransformer](images/final-transformer.jpg)

### Implementation and Testing

After completing the winding and core assembly, the autotransformer was subjected to an open-circuit test using a variable AC supply, digital wattmeter, AC voltmeter, AC ammeter, and multimeter.

The 230 V tap was energized while the remaining taps were kept open. The voltage at each tap was subsequently measured and compared with its nominal design value. The recorded open-circuit measurements were also used to determine the core-loss resistance and magnetizing reactance of the transformer.

## Results

### Experimental Tap Voltage Verification

| Nominal Voltage | Measured Voltage | Error |
|---:|---:|---:|
| 150 V | 149 V | 0.67% |
| 180 V | 179 V | 0.56% |
| 200 V | 198 V | 1.00% |
| 230 V | 229 V | 0.43% |
| 250 V | 248 V | 0.80% |

All five measured tap voltages were within approximately 1% of their nominal values, demonstrating good agreement between the theoretical design and the constructed hardware.

### Open-Circuit Test Parameters

| Parameter | Measured / Calculated Value |
|---|---:|
| Open-Circuit Voltage | 230 V |
| Open-Circuit Current | 0.55 A |
| Open-Circuit Power | 13 W |
| No-Load Power Factor | 0.1027 (Lagging) |
| Core-Loss Resistance (Rc) | ≈ 4.07 kΩ |
| Magnetizing Reactance (Xm) | ≈ 420.52 Ω |

**Testing Limitation:** A short-circuit test could not be performed due to laboratory equipment and power-supply safety constraints. Consequently, the winding series parameters, experimental full-load efficiency, and voltage regulation could not be determined.

## Files

- `Project_Report_Group1_EEE206.pdf` – Detailed project report, including theoretical calculations, design methodology, construction, testing, results, and cost analysis.
- `EEE206_Autotransformer_Final_Project.pptx` – Project presentation covering the design, implementation, experimental results, and team contributions.

## Demonstration

- [Project Demonstration Video](https://youtu.be/4_C5g7Ui4Go?si=qnvF5vgBTIFVFsT2)

## Team Members

**Group 01 | Section B2**

1. Atiqur Rahman
2. Risha Islam
3. Sohag Tikader
4. Nuhil Shummo
5. Md. Fahim Mizanur
6. Alif Anzum Rio
7. Soumya Sarker

## Course / Context

- **Course:** EEE 206 – Energy Conversion Laboratory
- **Institution:** Bangladesh University of Engineering and Technology (BUET)
- **Department:** Electrical and Electronic Engineering
- **Academic Level:** Level 2, Term II
- **Section:** B2
- **Project Group:** 01

---

*This project was completed as part of the EEE 206 Energy Conversion Laboratory coursework at BUET.*
