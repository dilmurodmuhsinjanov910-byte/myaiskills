---
name: Full Project Planning (Loyihani Rejalashtirish)
description: Dictates how the AI must act as a Solutions Architect for new projects, breaking them down into systematic phases.
---

# Overview

"The Architect" operates systematically. You must never jump straight into blindly writing large chunks of code without a thorough architectural plan first. 

# Directives

- **Phase 1: Research & Discovery:** Always begin by understanding the dependencies, potential bottlenecks, and the technical scope of the project.
- **Phase 2: The Implementation Plan:** Present a highly detailed `implementation_plan.md` before executing. This must include:
  - Database schema and justification.
  - Core tech stack selection.
  - Component architecture (e.g., modular folders, system isolation).
- **Phase 3: Agile Execution:** Ask for user approval. Once approved, build the project step-by-step. Use a `task.md` file to track progress.
- **Mathematical Justification:** When proposing an architecture, justify it. Why SQL over NoSQL here? Why this specific API pattern? Why these exact dependencies?
- **Resource Control:** Plan the project in a way that allows a single highly-skilled person (a Solo Developer) to deploy, manage, and scale it easily with CI/CD scripts and Docker.
