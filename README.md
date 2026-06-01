# 🚀 SwipeTrack (GUEP Attendance)

> A fast, intuitive operator management and tracking application utilizing a Tinder-style card-swipe interface for real-time production logging.

<p align="center">
  <img src="assets/hero-screenshot.png" alt="Project Screenshot/GIF" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Mobile_UI-000000?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" />
  <img src="https://img.shields.io/badge/UX_Design-FF4154?style=for-the-badge&logo=figma&logoColor=white" />
</p>

---

## 📋 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Impact & Results](#impact--results)
- [Technical Decisions](#technical-decisions)

## 🔍 Overview
**The Problem:** Supervisors on active operational lines were slowed down by traditional, clumsy data entry forms, leading to delayed or inaccurate production tracking.

**The Solution:** A rapid mobile logging prototype that replaces standard forms with a highly interactive swipe-based interface, instantly syncing tracking metrics to a live Google Sheets database core.

**My Approach (Vibe Coding):** This project was built entirely through AI-assisted development (vibe coding), architecting the logic and generating the code through precise natural language prompting without writing code manually.

## ✨ Key Features
- **Tinder-Style Swipe Mechanics:** Allows supervisors to rapidly log data ("Total", "Passed", "Rejection") using an intuitive card-swipe gesture instead of typing.
- **Live Database Syncing:** Wires front-end layout state changes directly to a Google Sheets database, dynamically updating persistent fields in real-time.
- **Customized Operator Management:** Tailored specifically for line managers, focusing strictly on speed and ease-of-use during active floor operations.

## 🏗️ Architecture / Workflow

```mermaid
graph TD
    A[Supervisor Card Swipe] --> B(UI Gesture Interpreter)
    B --> C{Metric Classification}
    C -->|Swipe Right| D[Increment 'Passed']
    C -->|Swipe Left| E[Increment 'Rejected']
    D --> F[(Google Sheets Core)]
    E --> F
```

## 📸 Screenshots

| Card Swipe Interface | Live Sheets Sync |
|----------------|----------------|
| <img src="assets/screenshot1.png" width="400"> | <img src="assets/screenshot2.png" width="400"> |

## 📊 Impact & Results
- 📈 Drastically reduced the time required to log individual line actions, accelerating total workflow speed.
- ⚙️ Replaced error-prone manual form submissions with deterministic, gesture-based metric tracking.

## 🧠 Technical Decisions & Challenges
*   **Google Sheets as a Backend:** Opted for Google Sheets as the database core to ensure that management stakeholders could instantly view, export, and analyze live production data without requiring a custom admin dashboard.
*   **Gesture-Based Input:** The challenge of accidental data entries was mitigated by fine-tuning the swipe threshold, ensuring only intentional physical interactions logged the production metrics.

---

> ⚠️ **Note:** This repository is a Project Showcase. As this involves proprietary systems and active automation pipelines, the source code is kept private. This README serves as a technical case study of the architecture and implementation.
