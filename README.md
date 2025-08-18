# ASIC Design of a Floating Point Unit (FPU)  
**Final Project – CAD of Digital Logic Circuits**

## 📘 Overview

This project was completed as part of the *Computer Aided Design (CAD) of Digital Logic Circuits* course. The goal was to implement a Verilog-based **Floating Point Unit (FPU)** design onto an **ASIC flow** using industry-standard tools from **Synopsys** and **Cadence**.

This short-term project was assigned and completed within **one week**, with the primary objective being to gain hands-on experience using professional CAD tools for digital VLSI design.

The project report is stored as a pdf in the repository.

---

## ⚙️ Tools Used

- **Synopsys Design Compiler** – RTL synthesis  
- **Synopsys IC Compiler II (ICC2)** – Place and Route  
- **Synopsys VCS** – Functional simulation and verification

---

## 🎯 Project Objectives

- Implement and simulate an existing HDL model of an FPU  
- Synthesize the design and perform place-and-route  
- Generate reports (area, timing, power)  
- Understand ASIC flow and CAD tool usage  
- Generate GDSII layout

---

## 🧠 Challenges Faced

- The Verilog HDL model of the FPU, provided by the instructor, was **incomplete and partially broken**
    - Thousands of lines of code were commented out and failed to work when uncommented
    - This led to **timing violations** and incomplete synthesis
- As a result, we were **unable to generate a valid GDSII** file
- Due to the complexity of the design, **tool runs took over 20 hours**, making iteration infeasible within the project timeline
- Fixing the HDL was **outside the scope** of this project, which focused on learning the tool flow, not debugging the design

---

## ✅ Outcomes

- Gained valuable experience working with:
    - Tool scripting and setup  
    - Timing analysis  
    - Real-world design challenges
- Documented and debugged tool errors and project bottlenecks

---

## 📝 Notes

This repository serves as a documentation and reference of my ASIC design experience. While the final layout was not achieved due to external issues with the provided HDL, the project met its learning objectives. Future iterations could focus on using a verified HDL model or working on custom RTL from scratch.
