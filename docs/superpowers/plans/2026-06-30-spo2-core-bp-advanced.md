# SpO2 Core and BP Advanced Documentation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Update the teaching repository so SpO2 is a core function and blood pressure estimation is an advanced research task.

**Architecture:** Documentation-only changes. Update course overview, labs, firmware architecture, PC viewer architecture, assessment, deliverables, and technical research notes.

**Tech Stack:** Markdown, STM32CubeMX HAL guidance, MAX30102 SpO2 guidance, ADS1292R ECG guidance, Python PC viewer guidance.

---

### Task 1: Course Positioning

**Files:**
- Modify: `README.md`
- Modify: `docs/03-system-overview.md`
- Modify: `docs/09-assessment.md`

- [x] Make SpO2 a core output.
- [x] Move blood pressure estimation to advanced tasks.
- [x] Update assessment weights and completion levels.

### Task 2: PPG and SpO2 Tutorial

**Files:**
- Create: `docs/02-ppg-spo2-max30102-principle.md`
- Create: `docs/08-step-by-step-implementation.md`
- Create: `docs/14-technical-research-report.md`

- [x] Explain red/IR PPG, AC/DC and ratio-of-ratios.
- [x] Add beginner-friendly implementation sequence.
- [x] Record technical research sources and tradeoffs.

### Task 3: Labs and Implementation Areas

**Files:**
- Modify: `labs/README.md`
- Modify: `labs/lab03-max30102-ppg/README.md`
- Modify: `labs/lab05-sync-protocol/README.md`
- Modify: `labs/lab06-signal-processing/README.md`
- Modify: `labs/lab07-pc-viewer/README.md`
- Create: `labs/lab10-advanced-bp-estimation/README.md`
- Modify: `firmware/README.md`
- Modify: `pc_software/README.md`

- [x] Add SpO2 tasks to MAX30102 and signal-processing labs.
- [x] Add advanced BP estimation lab.
- [x] Update firmware and PC viewer architecture.
