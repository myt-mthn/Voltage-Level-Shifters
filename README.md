# Voltage Level Shifters

A simple guide and reference to various voltage-level shifting techniques for interfacing digital logic of different voltage domains.

## Table of Contents

- [Introduction](#introduction)  
- [Why Level Shifting Matters](#why-level-shifting-matters)  
- [Techniques Covered](#techniques-covered)  
- [How to Use This Project](#how-to-use-this-project)  
- [Schematics & Reference File](#schematics--reference-file)  
- [Contributing](#contributing)  
- [License](#license)  
- [Acknowledgements](#acknowledgements)

## Introduction

In mixed-voltage embedded systems it’s common to have components operating at different logic levels (e.g. 3.3 V, 5 V, 1.8 V).  
This project collects and describes methods to safely shift digital signals up or down between different voltage domains — important for reliability, signal integrity, and protection of devices.

## Why Level Shifting Matters

- Prevents damage: Driving a lower-voltage input from a higher-voltage output can damage the input.  
- Ensures logic compatibility: Some microcontrollers or sensors require particular logic levels to recognise “HIGH” or “LOW”.  
- Maintains signal integrity: Especially at higher speeds or with long traces, proper shifting ensures clean transitions and avoids undefined states.  
- Protects against back-feeding and bus contention.

## Techniques Covered

The repository includes exploration of these common approaches:

- Resistor divider method (for low-speed, simple down-shift)  
- MOSFET-based bi-directional level shifter (for e.g. I²C, bidirectional signals)  
- Dedicated level-shifter ICs (e.g., TXB0108/TXS0108 family)  
- Diode and series-resistor clamping (very simple up-shifts)  
- Open-collector/ open-drain buffers with pull-ups  
- Passive RC filtering combined with logic-level shifting (for noisy environments)  
- Notes on high-speed CMOS/TTL shifting considerations (signal rise/fall times, parasitic capacitance, impedance matching)

## How to Use This Project

1. Browse the repository to review the PDF documentation file (`Voltage Level Shifters.pdf`).  
2. Locate the technique most suited to your application (voltage domains, speed, directionality).  
3. Study the schematic, component selection guidelines, and performance trade-offs.  
4. Adapt the circuit to your embedded system (e.g., when using an STM32 or AVR microcontroller or ESP32 with peripherals).  
5. Validate with a scope or logic analyser to ensure the shifted signal meets your logic thresholds and timing requirements.

## Schematics & Reference File

The main documentation file included in this repo:  
- `Voltage Level Shifters.pdf` — contains diagrams, component tables, example layouts and notes.

Feel free to extract parts of it for your project’s documentation or modify for your board design.

## Contributing

Contributions are very welcome! If you would like to:  
- Add a new technique (e.g., USB-level shifting, LVDS, MIPI)  
- Improve an existing schematic with PCB footprint recommendations  
- Add a section on high-speed signal integrity concerns or EMI mitigation  

Please create a fork, then submit a pull request.  
Be sure to update the PDF or provide separate markdown files and ensure diagrams are clear.

## License

This repository is licensed under the **MIT License** — see the LICENSE file for details.

## Acknowledgements

- Thanks to the many open-source electronics communities for the wealth of application notes and schematic examples.  
- Special mention to the users and developers of logic-level shifter IC families and MOSFET-based bidirectional solutions.

---

*Last updated: [14-11-2025]*  
