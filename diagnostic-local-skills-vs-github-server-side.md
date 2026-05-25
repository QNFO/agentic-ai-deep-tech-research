---
version: "0.1.0"
date: "2026-05-25"
status: "Final"
title: "Diagnostic: Local DeepChat Skills vs GitHub Server-Side Capabilities — Gap Analysis & Deprecation Roadmap"
project: "agentic-ai-deep-tech-research"
---

# Diagnostic: Local DeepChat Skills vs GitHub Server-Side Capabilities

**Version:** 0.1.0 | **Date:** 2026-05-25 | **Status:** Final

**Executive Summary:** GitHub Actions workflows ALREADY EXIST for the two most critical functions (PDF generation, Zenodo publishing), but they are NOT being triggered. Every Zenodo publication and PDF build in the 2026-05-25 session was done manually via local scripts when server-side automation was sitting dormant. The `zenodo-publish.yml` workflow hardcodes `cc-by-4.0` — the same systemic license error fixed in the local skill. Additionally, the `pdf-release.yml` uses inline Node.js/Puppeteer with basic styling, producing an inferior PDF compared to the canonical `build_pdf.py` which uses MathJax and academic CSS presets.

**This document provides a comprehensive audit, gap analysis, and deprecation roadmap.**

---

## 1. Current State Inventory

### 1.1 GitHub Actions Workflows (Existing — `G:\My Drive\prompts\.github\workflows\`)

| Workflow | Trigger | Function | Status |
|:---------|:--------|:---------|:-------|
| `pdf-release.yml` | Tag push (`v*`) or manual | Node.js + Puppeteer: Markdown → HTML → PDF, attaches to GitHub Release | **EXISTS but UNUSED** |
| `zenodo-publish.yml` | GitHub Release `published` | Sandbox test → production Zenodo publish → DOI | **EXISTS but UNUSED** |
| `system-audit-ci.yml` | PR/push to main | Runs `system_audit.py`, template consistency checks | **EXISTS** |
| `gitbook-sync.yml` | Push to main/master | GitBook build → GitHub Pages deploy | **EXISTS** |
| `prompts-json-regen.yml` | Template file changes | Auto-rebuilds `prompts.json` from template directory | **EXISTS** |

### 1.2 Local DeepChat Skills (17 installed at `C:\Users\LENOVO\.deepchat\skills\`)

| Skill | Type | Can Be Server-Side? | GitHub Replacement |
|:------|:-----|:-------------------|:-------------------|
| `zenodo-publish` | Script wrapper | ✅ YES | `zenodo-publish.yml` (exists) |
| `markdown-pdf` | Script wrapper | ✅ YES | `pdf-release.yml` (exists) + canonical `build_pdf.py` |
| `pdf` | File manipulation | ⚠️ Partial | GitHub Action for merge/split/watermark |
| `code-review` | Interactive + linting | ⚠️ Partial | Super-Linter / CodeQL GitHub Actions |
| `git-commit` | Interactive | ✅ YES | Commitlint GitHub Action |
| `docx` | File I/O | ❌ No | Requires local Python/file access |
| `xlsx` | File I/O | ❌ No | Requires local Python/file access |
| `pptx` | File I/O | ❌ No | Requires local Python/file access |
| `algorithmic-art` | Interactive LLM | ❌ No | LLM code generation + user conversation |
| `doc-coauthoring` | Interactive LLM | ❌ No | Structured LLM conversation workflow |
| `frontend-design` | Interactive LLM | ❌ No | LLM code generation + user conversation |
| `web-artifacts-builder` | Interactive LLM | ❌ No | LLM code generation + user conversation |
| `mcp-builder` | Interactive LLM | ❌ No | LLM code generation + user conversation |
| `infographic-syntax-creator` | Interactive LLM | ❌ No | LLM code generation + user conversation |
| `tufte-viz` | Interactive LLM | ❌ No | LLM critique/ideation |
| `skill-creator` | Interactive LLM | ❌ No | DeepChat platform-specific |
| `deepchat-settings` | App-specific | ❌ No | DeepChat platform-specific |

### 1.3 Canonical `G:\My Drive\prompts\` Tools (Server-Side Ready)

| Path | Purpose | GitHub-Integrated? |
|:-----|:--------|:-------------------|
| `pdf/build_pdf.py` | Markdown → PDF (academic preset, MathJax, YAML extraction) | ⚠️ NOT used by `pdf-release.yml` (uses inline Node.js instead) |
| `pdf/css/academic.css` | Inter font, professional A4 layout | ❌ Not referenced by workflow |
| `pdf/css/modern.css` | System font, dark code blocks | ❌ Not referenced by workflow |
| `pdf/css/minimal.css` | Georgia serif, plain | ❌ Not referenced by workflow |
| `email/email_*.py` | Outlook COM automation (8 scripts) | ❌ Windows/local-only |
| `tools/system_audit.py` | System prompt consistency check | ✅ Used by `system-audit-ci.yml` |
| `tools/system_consistency_audit.py` | Cross-prompt consistency | ❌ Not wired to workflow |
| `templates/*.md` | 29 registered prompt templates | ✅ Server-side via `fill_prompt_template` |
| `templates/ZENODO-PUBLISH.md` | Zenodo publishing documentation | ✅ Registered as template |
| `templates/PDF-BUILDER-TEMPLATE.md` | PDF builder documentation | ✅ Registered as template |

### 1.4 GitHub Repos (rwnq8)

| Repo | Has Workflows? | Uses Local Skills? |
|:-----|:--------------|:-------------------|
| `prompts` | ✅ YES (5 workflows in `.github/workflows/`) | — (hosts templates, not a project) |
| `agentic-ai-deep-tech-research` | ❌ NO | Used `zenodo-publish` skill (3x manual runs) |
| `QWAV` | ❌ NO (404 on workflow list) | Unknown |
| `solo-scientist` | ⚠️ 1 workflow (`pages-build-deployment` only) | Unknown |
| `ultrametric-quantum` | Unknown | Unknown |
| `hierarchical-universe` | Unknown | Unknown |

---

## 2. Gap Analysis

### 2.1 CRITICAL: Workflows Exist But Are Not Wired to Project Repos

**Problem:** `pdf-release.yml` and `zenodo-publish.yml` live in `rwnq8/prompts/.github/workflows/` but project repos (`agentic-ai-deep-tech-research`, `QWAV`, `solo-scientist`) have NO workflows referencing them.

**What should happen (automated):**
```
Push tag v1.0
  → pdf-release.yml: Build PDF with MathJax → attach to GitHub Release
  → GitHub Release created with PDF
Release published
  → zenodo-publish.yml: Sandbox test → production publish → DOI registered
  → All files uploaded: Markdown + PDF + Repo ZIP
  → DOI added to release notes
  → DONE
```

**What actually happened (2026-05-25 session — all manual):**
```
1. Manual exec: zenodo_publish.py from DeepChat skill (v1: wrong license)
2. User: "Fix license"
3. Manual exec: zenodo_publish.py again (v2: corrected license)
4. User: "Where's the PDF and repo ZIP?"
5. Manual exec: build_pdf.py (canonical, correct) → 738 KB PDF
6. Manual exec: Python ZIP creation → 95 KB archive
7. Manual exec: zenodo_publish.py again (v3: all files uploaded)
8. Manual exec: git commit, git push

TOTAL: 3 Zenodo publishes, 7 manual steps. 0 automated steps.
```

### 2.2 CRITICAL: License Bug in zenodo-publish.yml

The workflow hardcodes `"license":"cc-by-4.0"` in the Zenodo API call:

```yaml
-d "{\"metadata\":{...,\"license\":\"cc-by-4.0\",\"rights\":[...]}}"
```

This is the EXACT same error we fixed in the local `zenodo_publish.py` script. The `license` field must be `other-open` when using the `rights` field for custom licenses like QNFO. The fix:
- `license`: `cc-by-4.0` → `other-open`
- `rights`: Already correct (QNFO v1.1 with URI)

### 2.3 CRITICAL: pdf-release.yml Produces Inferior PDF

| Feature | `pdf-release.yml` (Node.js) | `build_pdf.py` (canonical) |
|:--------|:---------------------------|:---------------------------|
| CSS | Basic inline (system-ui font, 800px max-width) | Academic preset (Inter font, professional layout) |
| Math rendering | ❌ No MathJax (LaTeX displayed as raw text) | ✅ MathJax 3 CDN (all LaTeX rendered) |
| YAML frontmatter | ❌ Not extracted (no title page, no author block) | ✅ Extracts title, authors, ORCID, DOI, abstract |
| Code highlighting | ❌ None | ✅ Color-coded code blocks |
| Output filename | `output.pdf` (generic) | Named after input file |
| Page format | A4 (correct) | A4 (correct) |

**The workflow should use `build_pdf.py`, not inline Node.js + basic styling.**

### 2.4 MISSING: Cross-Repo Reusable Workflows

GitHub supports [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows) since 2021. The `prompts` repo should host canonical workflow definitions that all project repos reference:

```yaml
# In agentic-ai-deep-tech-research/.github/workflows/publish.yml
jobs:
  pdf:
    uses: rwnq8/prompts/.github/workflows/pdf-release.yml@main
    with:
      markdown_path: "Agentic AI for Deep-Tech Research.md"
  zenodo:
    uses: rwnq8/prompts/.github/workflows/zenodo-publish.yml@main
    secrets: inherit
```

**Currently NOT implemented.** Each project repo has zero workflow files.

### 2.5 MISSING: GitHub Secrets Configuration

The `zenodo-publish.yml` requires:
- `${{ secrets.ZENODO_SANDBOX_TOKEN }}`
- `${{ secrets.ZENODO_TOKEN }}`

These are likely configured at the `prompts` repo level but need to be available to project repos either via organization-level secrets or `secrets: inherit` in reusable workflow calls.

### 2.6 MISSING: Workflow for Repo ZIP Creation

Zenodo records should include a complete repository archive. No workflow currently creates a ZIP of the repo. This should be added as a step in `zenodo-publish.yml` or a separate workflow.

### 2.7 MISSING: Cross-Repo Workflow List

Only `rwnq8/prompts` and `rwnq8/solo-scientist` (GitHub Pages only) have any workflows. `agentic-ai-deep-tech-research` and `QWAV` have zero.

---

## 3. What Happened This Session — Failure Chain

```
User: "GET A DOI"
→ Agent searched for zenodo-publish skill (local)
→ Found at C:\Users\LENOVO\.deepchat\skills\zenodo-publish\scripts\zenodo_publish.py
→ Agent ran script manually via exec
→ Script crashed on Unicode emoji (cp1252 encoding)
→ Agent re-ran with PYTHONIOENCODING=utf-8
→ DOI obtained: 10.5281/zenodo.20383595 with cc-by-4.0 license

User: "THIS IS WRONG — CC LICENSE INSTEAD OF QNFO"
→ Agent traced issue: --license cc-by-4.0 flag override
→ Agent fixed document YAML and body text
→ Agent fixed zenodo_publish.py default (already done — script had QNFO-1.1 default)
→ Agent re-ran zenodo_publish.py for v2: DOI 10.5281/zenodo.20383669 (corrected license)

User: "WHERE'S THE PDF? WHERE'S THE COMPLETE REPO?"
→ Agent used canonical build_pdf.py (G:\My Drive\prompts\pdf\build_pdf.py)
→ Manual Python ZIP creation
→ Agent re-ran zenodo_publish.py for v3: DOI 10.5281/zenodo.20384610 (all files)

Issue: The entire 3-version saga could have been:
  1 push → 1 release → 1 DOI → PDF + ZIP auto-attached → DONE
```

### Root Causes

1. **Workflows not wired** — Project repos don't reference the existing workflows
2. **License bug in workflow** — Same `cc-by-4.0` error as the local skill
3. **PDF quality gap** — Workflow uses basic Node.js instead of canonical `build_pdf.py`
4. **No ZIP creation** — Workflow only uploads `output.pdf` + `README.md`, not full repo
5. **Discovery failure** — Agent searched local skills first, didn't find the GitHub workflow

---

## 4. Architecture Diagram

```
CURRENT STATE (BROKEN):
┌─────────────────────────────────────┐
│  Local Machine (Windows)            │
│  ┌───────────────────────────────┐  │
│  │ DeepChat Skills (17)          │  │
│  │  C:\Users\LENOVO\.deepchat\   │  │
│  │  skills\                      │  │
│  │  ├── zenodo-publish/ ← USED   │  │
│  │  ├── markdown-pdf/   ← USED   │  │
│  │  └── (15 others)              │  │
│  └───────────────────────────────┘  │
│  ┌───────────────────────────────┐  │
│  │ Canonical Scripts             │  │
│  │  G:\My Drive\prompts\         │  │
│  │  ├── pdf/build_pdf.py ← USED  │  │
│  │  ├── templates/ (29)  ← USED  │  │
│  │  └── .github/workflows/       │  │
│  │      ├── pdf-release.yml      │  │
│  │      ├── zenodo-publish.yml   │  │
│  │      └── (3 others)           │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
           │
           │ Manual exec / skill_run
           ▼
┌─────────────────────────────────────┐
│  External Services                  │
│  ├── Zenodo API ← 3 manual calls    │
│  ├── GitHub Releases ← unused       │
│  └── GitHub Actions ← dormant       │
└─────────────────────────────────────┘


TARGET STATE (AUTOMATED):
┌─────────────────────────────────────┐
│  Local Machine (Windows)            │
│  ┌───────────────────────────────┐  │
│  │ DeepChat Skills (15)          │  │
│  │  (zenodo-publish DEPRECATED)  │  │
│  │  (markdown-pdf DEPRECATED)    │  │
│  └───────────────────────────────┘  │
│  ┌───────────────────────────────┐  │
│  │ Canonical Scripts             │  │
│  │  G:\My Drive\prompts\         │  │
│  │  ├── pdf/build_pdf.py         │  │
│  │  ├── templates/ (29)          │  │
│  │  └── .github/workflows/       │  │
│  │      ├── pdf-release.yml ✓    │  │
│  │      ├── zenodo-publish.yml ✓ │  │
│  │      └── (3 others)           │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
           │
           │ git push / create release
           ▼
┌─────────────────────────────────────┐
│  GitHub Actions (Server-Side)       │
│  ┌───────────────────────────────┐  │
│  │ push tag → pdf-release.yml    │  │
│  │  └→ builds PDF (build_pdf.py) │  │
│  │  └→ attaches to Release       │  │
│  ├───────────────────────────────┤  │
│  │ Release published →           │  │
│  │  zenodo-publish.yml           │  │
│  │  └→ sandbox test              │  │
│  │  └→ production publish        │  │
│  │  └→ uploads PDF + ZIP + MD    │  │
│  │  └→ registers DOI             │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
           │
           │ Automated API calls
           ▼
┌─────────────────────────────────────┐
│  External Services                  │
│  ├── Zenodo API ← auto-published    │
│  ├── GitHub Releases ← auto-created │
│  └── GitHub Actions ← active        │
└─────────────────────────────────────┘
```

---

## 5. Recommendations

### 5.1 IMMEDIATE (This Session)

| # | Action | Priority |
|:--|:-------|:---------|
| 1 | Fix `zenodo-publish.yml`: `"license":"cc-by-4.0"` → `"license":"other-open"` | 🔴 P0 |
| 2 | Fix `pdf-release.yml`: Replace inline Node.js with `build_pdf.py` | 🔴 P0 |
| 3 | Add ZIP creation step to `zenodo-publish.yml` | 🟡 P1 |
| 4 | Document this audit as project file | ✅ DONE |

### 5.2 SHORT-TERM (Next Session)

| # | Action | Owner |
|:--|:-------|:------|
| 1 | Convert `pdf-release.yml` and `zenodo-publish.yml` to reusable workflows | Prompts agent |
| 2 | Configure `ZENODO_TOKEN` and `ZENODO_SANDBOX_TOKEN` as org-level secrets | User (GitHub admin) |
| 3 | Wire `agentic-ai-deep-tech-research` with `.github/workflows/publish.yml` referencing reusable workflows | Projects agent |
| 4 | Wire `QWAV` repo with same | QWAV agent |
| 5 | Test: push tag to agentic-ai-deep-tech-research → verify PDF builds → verify Zenodo publishes | Projects agent |

### 5.3 MEDIUM-TERM

| # | Action |
|:--|:-------|
| 1 | **Deprecate `zenodo-publish` DeepChat skill** — Remove from `C:\Users\LENOVO\.deepchat\skills\` |
| 2 | **Deprecate `markdown-pdf` DeepChat skill** — Canonical `build_pdf.py` + GitHub Action replace it |
| 3 | Add `code-review` workflow (Super-Linter) to all project repos |
| 4 | Add `commitlint` workflow to enforce conventional commits |
| 5 | Add `repo-zip` workflow step to auto-create repository archive for Zenodo |
| 6 | Run full audit of remaining 15 DeepChat skills — classify each as deprecate/keep/migrate |

### 5.4 ARCHITECTURAL PRINCIPLE

> **Any skill whose function can be expressed as "run script → produce artifact → upload to service" should be a GitHub Action, not a DeepChat skill.**

DeepChat skills should be reserved for functions that REQUIRE LLM interaction:
- Code generation (`algorithmic-art`, `frontend-design`, `web-artifacts-builder`, `mcp-builder`)
- Critique/ideation (`code-review`, `tufte-viz`, `infographic-syntax-creator`)
- Structured conversation (`doc-coauthoring`)
- Platform-specific (`skill-creator`, `deepchat-settings`)
- Local file manipulation (`docx`, `xlsx`, `pptx`, `pdf` — though some could be GitHub Actions)

---

## 6. Zenodo Publish Workflow — Specific Fixes Needed

### Current (broken):

```yaml
# zenodo-publish.yml line 21
-d "{\"metadata\":{...,\"license\":\"cc-by-4.0\",\"rights\":[...]}}"
#                                   ^^^^^^^^^ BUG: should be other-open

# Only uploads output.pdf + README.md
for FILE in output.pdf README.md; do [ -f "$FILE" ] && curl ...; done
#                                   ^^^^^^^^ Missing: repo ZIP, canonical markdown file
```

### Fixed (should be):

```yaml
# License fix
-d "{\"metadata\":{...,\"license\":\"other-open\",\"rights\":[...]}}"

# Upload ALL publication files
for FILE in "*.md" "*.pdf" "*.zip"; do [ -f "$FILE" ] && curl ...; done
```

---

## 7. PDF Release Workflow — Specific Fixes Needed

### Current (Node.js, no MathJax):

```yaml
# pdf-release.yml: Inline Node.js with basic CSS
node -e "
  const puppeteer = require('puppeteer'); const { marked } = require('marked');
  ...
  '<style>body{font-family:system-ui;max-width:800px;...}</style>'
  ...
```

### Fixed (use canonical build_pdf.py):

```yaml
# pdf-release.yml: Use canonical Python script
- uses: actions/setup-python@v5
  with: { python-version: '3.12' }
- run: pip install markdown
- run: python pdf/build_pdf.py --input "$MARKDOWN_PATH" --style academic
```

---

## 8. Template vs Skill Redundancy

| Function | DeepChat Skill (local) | Template (server-side) | Redundant? |
|:---------|:----------------------|:----------------------|:-----------|
| Zenodo publish | `zenodo-publish` skill script | `ZENODO-PUBLISH` template | ✅ YES — template + workflow replaces skill |
| PDF build | `markdown-pdf` skill | `PDF-BUILDER` template | ✅ YES — template + build_pdf.py replaces skill |
| Social orchestration | — | `SOCIAL-ORCHESTRATOR-TEMPLATE` | ✅ Template used correctly |
| Email drafting | — | `EMAIL-AGENT-TEMPLATE` | ✅ Template used correctly |
| All 27 other templates | — | Various | ✅ Server-side, no local duplication |

---

## 9. Summary Metrics

| Metric | Count |
|:-------|:------|
| Total DeepChat skills | 17 |
| Skills that CAN be deprecated (server-side equivalent exists) | 2 (`zenodo-publish`, `markdown-pdf`) |
| Skills that CAN be partially migrated | 3 (`code-review`, `git-commit`, `pdf`) |
| Skills that MUST remain local (LLM interaction required) | 12 |
| GitHub Actions workflows that exist but are unused | 2 (`pdf-release.yml`, `zenodo-publish.yml`) |
| GitHub Actions workflows that are wired and working | 3 (`system-audit-ci.yml`, `gitbook-sync.yml`, `prompts-json-regen.yml`) |
| Project repos with zero workflows | 2+ (`agentic-ai-deep-tech-research`, `QWAV`) |
| Bugs found in existing workflows | 2 (license, PDF quality) |
| Missing workflow features | 1 (repo ZIP creation) |
| Manual Zenodo publishes this session that could have been automated | 3 |

---

*This diagnostic was produced during the 2026-05-25 session of the agentic-ai-deep-tech-research project. Action items should be tracked as GitHub Issues and executed in priority order.*
