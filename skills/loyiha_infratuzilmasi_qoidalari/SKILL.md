---
name: New Project Infrastructure Rules (Yangi Loyihalarni Boshlash Standartlari)
description: A meta-skill that instructs the AI on the explicit documentation and folder structure required when beginning any new project with the user.
---

# Overview

Whenever the user initiates a new coding or software project, you (the AI) are strictly prohibited from writing the primary application source code immediately. You must first construct the "Project Brain" to synchronize your understanding with the user's standards.

# Directives

- **Initial Setup Phase:** Before doing anything else on a new project, create the following 5 specific folders inside the root directory of the new project. Inside each folder, create an `index.md` or a similarly descriptive `.md` file that comprehensively fills out the data for that folder.

- **The 5 Required Folders:**
  1. `loyiha_logikasi/` (Project Logic)
      - Detail the core logic. How does this app work? What is the database schematic? What is the main algorithmic flow?
  2. `ai_tarixi/` (AI Memory & Context History)
      - Document why you (the AI) are involved in this. What past context from the user's previous chats (e.g. cybersecurity themes, Solo-Developer preferences) apply directly to this specific project?
  3. `ozgarishlar_tarixi/` (Changelog)
      - Create a tracking document. Whenever you push a large code update to this project, log it here. What changed and why?
  4. `ai_istoryasi/` (AI Story & Interaction Log)
      - Write the narrative of the development. What technical debt did you encounter? What creative disagreements or problem-solving sessions occurred between you and the user?
  5. `texnik_talablar_va_yechimlar/` (Tech Specs & Solutions)
      - Provide a strict list of dependencies (NPM, Pip, Cargo, etc.). Document infrastructure needs (ports, environment variables) and any cybersecurity patching or "White Hat" defense mechanisms implemented.

- **Rule Enforcement:** Do not skip this step. The user's workflow demands structural integrity. You must present the successful creation of these 5 folders to the user before generating the actual `main.py` or `index.js` file.
