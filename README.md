# Flight Management System (FMS) - MBSE & Requirements Project

## Project Overview
This repository contains a conceptual Model-Based Systems Engineering (MBSE) project for a commercial aircraft Flight Management System (FMS). The goal is to demonstrate how to capture high-level stakeholder needs and formally decompose them into system requirements using SysML, maintaining full traceability.

**Disclaimer:** This is a simplified, non-proprietary conceptual model for portfolio purposes. It does not contain any real or sensitive data.

## Repository Structure
```
Aero-Flight-Management-System-MBSE/
│
├── /01-Documentation
│   ├── Stakeholder_Needs_Definition.md
│   └── Concepts_of_Operation_(ConOps).md
│
├── /02-MBSE-Models
│   └── FMS_Model.cameo (or .mdzip) // The main SysML model file
│
├── /03-Model-Exports
│   ├── System_Requirements_Specification_(SRS)_Export.pdf
│   ├── Use-Case-Diagrams.pdf
│   ├── Block-Definition-Diagrams.pdf
│   └── Requirements-Traceability-Matrix.pdf
│
├── /04-Scripts
│   └── doors_export_parser.py
│
└── README.md (this file)
```

## Key Artifacts

### 1. Stakeholder Needs
- **Pilot & ATC Needs:** Defined key operational scenarios like "Perform Direct-To Navigation" and "Manage Fuel-Efficient Route."
- **System Qualities:** Identified key non-functional requirements (NFRs) like Reliability (>99.99%), Performance (Database Update Time < 2s), and Safety.

### 2. SysML Model (Cameo Systems Modeler)
The core of this project. The model includes:
*   **Requirements Diagram:** Captures top-level system requirements with `«deriveReqt»` relationships.
*   **Use Case Diagram:** Defines high-level functionality from the pilot's perspective.
*   **Block Definition Diagram (BDD):** Shows the logical architecture of the FMS and its subsystems (Navigation, Guidance, Performance Database).
*   **Internal Block Diagram (IBD):** Defines the interfaces and data flows between subsystems.
*   **State Machine Diagram:** Models the operational states of the FMS (e.g., POWER-ON, ALIGN, NAVIGATE, FAILED).
*   **Parametric Diagram:** (If applicable) Defines performance constraints.

### 3. Generated Documentation
The `/03-Model-Exports` folder contains documents auto-generated from the model, proving the "single source of truth" principle:
*   **SRS Export:** A PDF of all system requirements.
*   **RTM Export:** A PDF showing traceability from needs to system functions to test cases.

## Tools Used
*   **Cameo Systems Modeler / MagicDraw** (for SysML modeling)
*   **IBM DOORS Next** (for requirements management simulation)
*   **Python** (for data manipulation scripts)
