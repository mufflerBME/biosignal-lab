# Training Repo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a GitHub-ready teaching repository for the ECG + PPG + SpO2 concentrated training project.

**Architecture:** The repository is documentation-first. Tutorials live in `docs/`, lab tasks in `labs/`, and implementation areas contain architecture guidance rather than completed student code.

**Tech Stack:** Markdown, STM32CubeMX HAL guidance, Python upper-computer guidance, EasyEDA/立创EDA hardware guidance, GitHub repository workflow.

---

### Task 1: Repository Overview

**Files:**
- Create: `README.md`
- Create: `.gitignore`

- [x] Create the top-level README with project goals, phased training model, repository map and reference links.
- [x] Create `.gitignore` for STM32 build outputs, VS Code local files, Python cache and generated experiment data.

### Task 2: Core Tutorials

**Files:**
- Create: `docs/01-system-overview.md`
- Create: `docs/02-implementation-roadmap.md`
- Create: `docs/03-cubemx-vscode-hal.md`
- Create: `docs/04-ppg-spo2-max30102-principle.md`
- Create: `docs/05-max30102-bringup.md`
- Create: `docs/06-ecg-ads1292r-principle.md`
- Create: `docs/07-ads1292r-bringup.md`
- Create: `docs/08-demo-wiring-and-integration.md`
- Create: `docs/09-data-protocol-and-pc-viewer.md`
- Create: `docs/10-pcb-design.md`
- Create: `docs/11-safety-and-ethics.md`
- Create: `docs/12-assessment.md`

- [x] Write tutorials in student implementation order.

### Task 3: Lab Tasks

**Files:**
- Create: `labs/README.md`
- Create: `labs/lab01-toolchain/README.md`
- Create: `labs/lab02-oled-i2c/README.md`
- Create: `labs/lab03-max30102-ppg/README.md`
- Create: `labs/lab04-ads1292r-ecg/README.md`
- Create: `labs/lab05-sync-protocol/README.md`
- Create: `labs/lab06-signal-processing/README.md`
- Create: `labs/lab07-pc-viewer/README.md`
- Create: `labs/lab08-pcb-design/README.md`
- Create: `labs/lab09-data-replay/README.md`
- Create: `labs/lab10-advanced-bp-estimation/README.md`

- [x] Write each lab as goals, student tasks and acceptance criteria.

### Task 4: Implementation Area Guidance

**Files:**
- Create: `firmware/README.md`
- Create: `firmware/docs/protocol-template.md`
- Create: `pc_software/README.md`
- Create: `hardware/README.md`
- Create: `hardware/bringup-checklist.md`
- Create: `hardware/bom/bom-template.csv`
- Create: `hardware/gerber/README.md`
- Create: `hardware/lceda/export-placeholder.md`

- [x] Provide architecture and interface guidance without full student solution code.

