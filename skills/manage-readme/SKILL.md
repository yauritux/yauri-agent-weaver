---
name: manage-readme
description: Use when creating a new README.md or updating an existing one to reflect project changes. Adapts content based on project type (Webapp, Microservices, Infrastructure, IoT, etc.) and ensures documentation stays in sync with the codebase.
metadata:
  version: 1.1.0
  tags:
    - documentation
    - architecture
    - onboarding
    - readme
  agents:
    - claude-code
    - kiro
    - cursor
    - github-copilot
    - windsurf
    - devin
    - cline
---

# Managing and Upserting README

## Overview

A README is a **living document** and a **living contract** between a project and its readers. It is created once but updated many times. This skill handles both the **initial creation** of a README and the **intelligent updating** of an existing one when the project evolves.

**Core Principle:** 

1. **Evidence over invention.** Every command, port, endpoint, env, var, and dependency must be traceable to a file in the repo. If it can't be verified, mark it `TODO:` - Never Guess!.
2. **Create vs. Update are different operations.** Creating is generative. Updating is surgical. Default to the smallest diff that restores accuracy.
3. **Preserve human voice.** Rationale gotchas, war stories, and architecture are written by humans and must survive every update.
4. **Audience first.** A banking microservice README for an on-call engineer looks nothing like a frontend-engineer.
5. **Never blindly overwrite an existing README.** When updating, surgically modify only what has changed, preserve the existing tone, and ensure the documentation accurately reflects the current state of the codebase, architecture, or infrastructure.

---

## Process

### Step 1: Identify the Task

**Ask:** "Are we creating a new README or updating an existing one?"

| Task | Trigger | Action |
|------|---------|--------|
| **Creating** | New project, missing README, or migrating from another doc format | Generate full structure from scratch based on project type. |
| **Updating** | Code merged, dependencies changed, architecture shifted, or stale sections identified | Analyze changes, propose surgical edits, and sync the README. |
| **Reviewing** | Periodic maintenance of before a major release | Audit current README against actual project state and flag drift. |

### Step 2: Context Gathering & Execution

#### Scenario A: Creating a New README
1. **Identify Project Type:** (See "Project Types" below).
2. **Determine Audience:** Who is the primary reader? (e.g., new backed hires, DevOps engineers)
3. **Gather Core Facts:**
  - What problem does this solve?
  - What is the tech stack? (e.g., Go, PHP, Python, Java, AWS, GCP)
  - What is the quickest path to "it works" (Local setup / Quickstart)?
4. **Draft:** Generate the full Markdown file.

#### Scenario B: Updating an Existing README (The "Upsert" Flow)
1. **Analyze the Delta:**
  - *If agent has workspace access:* Inspect recent `git log`, `git diff`, or modified files (e.g., `package.json`, `pom.xml`, `build.gradle`, `go.mod`, `composer.json`, `pyproject.toml`, `docker-compose.yml`, `main.go`)
  - *If no workspace access:* Ask the user: "What specific changes, new features, or architectural shifts occurred since the last README update?"
2. **Read Current README:** Understand the existing structure, tone, and formatting.
3. **Propose Surgical Edits:**
  - Update specific sections (e.g., bumping go versions, adding a new API endpoint, updating user permissions)
  - **Do not** rewrite unchanged sections.
4. **Highlight Changes:** Briefly tell the user what was updated and why.

#### Scenario C: Review

Produce a report, no edits:
- ✅ Accurate / ⚠️ Stale / ❌ Wrong / ❓ Unverifiable — per section
- Missing sections that this project type needs
- Broken relative links and dead commands
- Recommended next actions, ranked

### Step 3: Verify Before Finishing

- [ ] Every command exists in the repo (checked against build files/scripts)
- [ ] Ports, paths, env var names, and endpoints match source
- [ ] All relative links resolve to real files
- [ ] No secrets, tokens, real credentials, internal hostnames, or customer data (PII)
- [ ] Human-written sections preserved verbatim
- [ ] Quickstart is achievable from a clean clone
- [ ] `last-reviewed` updated

### Step 3: Close the Loop

After drafting or updating, ask: **"Does this accurately reflect the current state of the project, or are there specific edge cases/gotchas or a constraint I should add?"**

That answer is usually the most valuable paragraph in the file.

---

## Project Types

Tailer the structure and focus based on the specific type of project you are working on:

| Type | Audience | Key Focus Areas | Essential Sections |
|------|----------|-----------------|--------------------|
| **Microservices / Backend** | Backend Devs, QA, Platform Eng | API contracts, local dev, DB setup, Docker/K8S deployment | Overview, Prerequisites, Local Setup, API Usage, Architecture (link to ADRs) |
| **Infrastructure / DevOps** | DevOps, SREs, Cloud Engineers | CI/CD pipelines, IAM roles, GCP/GAR setup, Terraform/Scripts | Architecture Diagram, Prerequisites (CLI/IAM), Deployment Steps, Rollback Plan |
| **WebApp / SPA** | Frontend Devs, Web Designer, UI/UX Designer | User Interface, User Experience, Themes, CSS | Overview, Prerequisites, Local Setup |
| **Internal / Enterprise Tool** | Internal team, new hires, stakeholders | Business context, Operational runbooks, integration points | Business context, System Integrations (e.g., Keycloak/Azure AD), Runbooks, ADR Links |

**Rule of Thumb:** If the project type is ambiguous, default to the **Internal / Enterprise Tool** structure, as it scales best for professional environments.

## Essential Sections (All Types)

Regardless of the project type, ensure these foundational elements are present:

1. **Title & Badges** - Clear name, build status, license (if applicable).
2. **Description** - 1-3 sentences explaining the *What* and *Why*.
3. **Quickstart / Prerequisites** - The abolute minimum steps to get it running.
4. **Development / Contributing** - How to run tests, lint, and build locally.

## Anti-Patterns

- ❌ Regenerating the whole README on every update (destroys tribal knowledge)
- ❌ Inventing endpoints, env vars, or badges because "it probably has one"
- ❌ OSS boilerplate (Contributing, Code of Conduct) on an internal banking service
- ❌ Duplicating what belongs in an ADR, OpenAPI spec, or runbook — **link instead**
- ❌ Pasting real credentials, keystores, internal URLs, or account numbers into examples
- ❌ "Coming soon" / placeholder sections shipped as final
- ❌ Wall-of-text architecture with no diagram or file map
- ❓ Asking the user questions the repository already answers

## Update Guidelines (For the AI Agent)

When performing an **Update**, strictly follow these rules:
- **Preserve Voice:** Match the existing writing style (formal, casual, terse).
- **Preserve Structure:** Do not reorganize headings unless the current structure is fundamentally broken.
- **Remove Dead Links:** If a referenced file or section no longer exists, remove or update the link.

## Reference Files

- `references/style-guide.md` - Common README mistakes and prose guidance