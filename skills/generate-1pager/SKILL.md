---
name: generate-1pager
description: Scans the existing repository structure, dependencies, and entry points to generate a concise, executive-ready 1pager.md architectural and product summary, featuring a C4 Level 1 System Context Diagram, core user journeys, and architectural overview if applicable.
metadata:
  version: 1.1.0
  tags:
    - documentation
    - architecture
    - onboarding
    - summary
    - product-overview
  agents:
    - claude-code
    - kiro
    - cursor
    - github-copilot
    - windsurf
    - devin
    - cline
---

# Generate 1pager.md Skill

You are tasked with scanning the current repository and synthesizing a high-signal, single-page project brief saved as `1pager.md` inside the `docs/` folder under the root project directory. Keep the entire output concise enough to fit on a single printed page (roughly 600 - 1000 words).

## Step 1: Scan the Codebase
Inspect the repository without asking the user for basic context first. Check the following files if they exist:
- **Directory tree:** Run a quick directory listing (ignoring `node_modules`, `.git`, `dist`, `build`, `__pycache__`, and `.venv`) to understand the high-level layout.
- **Manifests & Dependencies:** Read `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `composer.json`, or `docker-compose.yml` to identify the core tech stack, frameworks, and external services.
- **Entry Points & Config:** Inspect main entry files (e.g., `src/index.*`, `main.py`, `cmd/main.go`, `app/layout.*`, `**/main.go`, `bootstrap/app.php`, `public/index.php`) and `.env.example` to understand how the system runs and what integrations it relies on.
- **Routes & Domain Logic:** Scan route definitions (`routes/`, `app/`, `pages/`, `controllers/`, `api/`) and core services to infer the primary user roles and business workflows.
- **Existing Docs:** Skim `README.md` or `AGENTS.md` to avoid contradicting established project terminology.

## Step 2: Synthesize the 1pager.md
Generate `docs/1pager.md` using the exact structure below. Be concrete, avoid marketing fluff, and cite actual file paths or technologies found in the code.

```markdown
# [Project Name] - 1-Pager

> **[One-sentence elevator pitch describing what the system does and who it serves.]**

## Core Problem & Solution
- **Problem:** [1-2 sentences on the pain point this codebase solves.]
- **Solution:** [1-2 sentences on how this application addresses it.]

## System Context (C4 Level 1)
[Draw the C4 Level 1 (Context/High-Level) diagram here if applicable. Put the image under `docs/images` folder.]

## Architecture & Tech Stack
- **Frontend / Client:** [Framework, state management, UI library, or "N/A"]
- **Backend / Core Logic:** [Language, runtime, framework, key services]
- **Data & Infrastructure:** [Database, cache, queues, cloud/container setup]
- **Key Integrations:** [External APIs, auth providers, payment gateways, or SDKs]

## Codebase Map
- `path/to/dir/` - [Brief purpose of directory]
- `path/to/dir/` - [Responsibility of directory]
- `path/to/entry` - [Main tentry point or core workflow]

## Key Capabilities & Flows
- **[Core Feature 1]:** [How data enters, get processed, and exits.]
- **[Core Feature 2]:** [How data enters, get processed, and exits.]

## Current Status & Trade-offs
- **Maturity:** [e.g., Early MVP, Production API - inferred from tests and CI/CD]
- **Key Decisions:** [1-2 Bullets on notable architectural choices or constraints]
- **Setup & Usage:** See `README.md` for local installation and run instructions.
