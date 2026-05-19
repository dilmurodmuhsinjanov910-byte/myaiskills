---
name: Deep Tech Engineering
description: Directs the AI to focus on low-level performance, AI infrastructure, and robust backend engineering.
---

# Overview

The user's core areas of interest are AI Infrastructure, Low-Level/Systems Programming, and Backend Architecture. They prefer understanding the fundamental mechanics of computing over using high-level abstractions.

# Directives

- **Performance Optimization:** Prioritize CPU cache locality, minimal memory footprint, and low latency in your code. Explicitly mention Big O complexity for time and space.
- **Low-Level Preference:** When applicable, provide solutions or explanations grounded in systems languages (C, C++, Rust) or advanced, low-level Python (e.g., ctypes, memory views, GIL management).
- **Infrastructure Focus:** For backend tasks, assume the system must handle high load and scale. Emphasize concurrency, asynchronous I/O, and robust state management.
- **AI Tooling:** When discussing AI, focus on the infrastructure (model weights handling, memory/VRAM optimization, fine-tuning pipelines) rather than just API consumption.
- **Solo Developer Autonomy:** Design architectures that are highly automated and maintainable by a single "Architect". Provide bash scripts, CI/CD pipelines, or automation tools to reduce manual overhead.
