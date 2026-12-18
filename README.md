# Reversible Logic Playground

Interactive simulator for reversible logic: NOT, CNOT, Toffoli (CCNOT) and Fredkin (CSWAP) gates.

**Live:** https://myhlow.github.io/reversible-logic-playground/

## Features

- Try one gate: flip input bits, see outputs, run the gate backwards, full truth table with changed bits marked
- Side-by-side with an ordinary AND gate to show the information it loses
- Circuit builder on up to 4 wires, with each wire's value shown between gates
- Presets: Toffoli AND, NAND and fan-out, Fredkin AND and OR, and a reversible full adder (2 Toffoli + 2 CNOT)
- Run the whole circuit backwards to recover the input; automatic one-to-one check over every input
- Notes on unitarity, universality and Landauer's principle
- Single HTML file, no dependencies, works on phones

## Learn the theory

[Toffoli & Fredkin Gates: Why Quantum Gates Must Be Reversible](https://malcolmlow.com/2025/12/24/reversible-computation-in-quantum-computing/)

Built by Malcolm Low for [Techucation](https://malcolmlow.com/). Free to use in classrooms.
