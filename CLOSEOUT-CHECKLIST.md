---
version: "1.0.0"
date: "2026-05-25"
status: "CLOSED"
project: "agentic-ai-deep-tech-research"
doi: "10.5281/zenodo.20385089"
---

# PROJECT CLOSE-OUT — agentic-ai-deep-tech-research

**Date:** 2026-05-25 | **Status:** CLOSED | **DOI:** 10.5281/zenodo.20385089

---

## Close-Out Checklist — All Items Verified

### 1. Publication Document
- [x] YAML frontmatter complete (title, authors, date, DOI, abstract)
- [x] Curly/smart quotes — zero straight quotes (Python scan verified)
- [x] Math formatting — zero bare Unicode math (Python scan verified)
- [x] Descriptive filename: `Agentic AI for Deep-Tech Research.md`
- [x] Zenodo v4 live: `10.5281/zenodo.20385089` (MD + corrected PDF + repo ZIP)
- [x] GitHub Release v1.0.0: MD + PDF + ZIP
- [x] QNFO license: YAML + visible author block + Zenodo description

### 2. Documentation (GitHub-Native)
- [x] GitHub Issues: 6/6 closed
- [x] GitHub Release v1.0.0 with changelog
- [x] README.md updated with v4 DOI and file inventory
- [x] System diagnostic: `diagnostic-local-skills-vs-github-server-side.md`
- [x] Close-out checklist: this document

### 3. Git Finalized
- [x] On `main` branch
- [x] All changes committed (clean worktree)
- [x] Pushed to origin (`1735a70`)
- [x] Tag `v1.0.0` exists (local + remote)
- [x] Zero orphan feature branches

### 4. Publication Workflow
- [x] Published to Zenodo: YES — v4 (`10.5281/zenodo.20385089`)
- [x] Published to ResearchGate: YES — manually updated 2026-05-25
- [x] Social orchestration: Content generated for Bluesky, Twitter/X, Mastodon, LinkedIn Post, LinkedIn Article, Substack

### 5. Archiving
- [x] Project directory self-contained (README + all 15 versioned files)
- [x] No temp files (.gitignore covers `_*.py`, `*.pdf`, `*.html`, `*.zip`)
- [x] `.gitignore` covers build artifacts
- [x] No broken references (all linked files exist)
- [x] Git-tracked — GitHub remote active (skip directory move per §12)

### 6. Final Audit
- [x] All core docs exist and non-empty (README, 0.2.1, 0.3.0, publication copy)
- [x] Publication in GitHub Release v1.0.0 (3 assets)
- [x] `git status` clean
- [x] No `__pycache__` or `.pyc` files
- [x] Publication language gate passed (0 internal terms, 0 straight quotes, 0 bare Unicode math)

---

## Permanent Fixes Applied (System-Wide)

| Bug | Location | Fix | Status |
|:----|:---------|:----|:-------|
| YAML multiline `>` scalars not parsed | `parse_frontmatter` in `build_pdf.py` | Rewrote function to collect continuation lines | ✅ Merged to `rwnq8/prompts` main |
| Duplicate author block in PDF | `build_html` in `build_pdf.py` | Strips visible author block from markdown body | ✅ Merged to `rwnq8/prompts` main |
| `zenodo-publish.yml` cc-by-4.0 license | `.github/workflows/zenodo-publish.yml` | Changed to `other-open` (2 occurrences) | ✅ Committed to `rwnq8/prompts` |
| Agent defaults to local DeepChat skills | Project repos not wired to GitHub Actions | Created `.github/workflows/` in this repo referencing canonical tools | ✅ Deployed |
| "measured speedups" language | Abstract and body text | Changed to "preliminary self-experiments suggest" (matching source) | ✅ |
| CC BY 4.0 license in document | YAML + visible author block | Changed to QNFO Content License Agreement v1.1 | ✅ |

---

## Project Deliverables

| File | Size | Description |
|:-----|:-----|:------------|
| `Agentic AI for Deep-Tech Research.md` | 31 KB | Canonical publication markdown |
| `Agentic AI for Deep-Tech Research.pdf` | 752 KB | Academic PDF (Inter font, MathJax, corrected) |
| `0.1.1.md` — `0.1.6.md` | 3–29 KB | Working drafts (model, survey, architecture, benchmarks, safety) |
| `0.2.0.md` | 30 KB | Publication synthesis (pre-reader-testing) |
| `0.2.1.md` | 31 KB | Reader-tested revision |
| `0.3.0.md` | 17 KB | Honest architectural taxonomy (24 [EXTERNAL-SOURCE], 25 [LLM-INFERRED]) |
| `From Code to Climate...` | 53 KB | External source document |
| `diagnostic-local-skills-vs-github-server-side.md` | 21 KB | System architecture audit |
| `README.md` | 4 KB | Project overview |
| `CLOSEOUT-CHECKLIST.md` | this file | Formal close-out record |

---

## Zenodo Version History

| Version | DOI | What |
|:--------|:----|:-----|
| v1 | `10.5281/zenodo.20383595` | cc-by-4.0 (wrong license) — historical |
| v2 | `10.5281/zenodo.20383669` | Corrected license, markdown only |
| v3 | `10.5281/zenodo.20384610` | MD + PDF + ZIP, PDF had YAML leakage |
| **v4** | **`10.5281/zenodo.20385089`** | **CANONICAL: corrected PDF (no YAML leakage, abstract on p.1)** |

**Concept DOI:** `10.5281/zenodo.20383594` — resolves to latest version (v4)

---

## Remaining (Post-Close-Out, User Action)

| Item | Priority | Notes |
|:------|:---------|:------|
| Configure `ZENODO_TOKEN` GitHub Secret | 🔴 P0 | Required for automated Zenodo publishing |
| Configure `ZENODO_SANDBOX_TOKEN` GitHub Secret | 🔴 P0 | Required for sandbox testing |
| Deprecate `zenodo-publish` DeepChat skill | 🟡 P1 | GitHub Action replaces it |
| Deprecate `markdown-pdf` DeepChat skill | 🟡 P1 | Canonical `build_pdf.py` + GitHub Action replaces it |
| Wire other project repos (QWAV, etc.) | 🟡 P1 | Same automation benefits |
| Fix `pdf-release.yml` in `rwnq8/prompts` | 🟡 P2 | Still uses Node.js instead of `build_pdf.py` |
| Verify 10 unverified programs in taxonomy | 🟡 P2 | Search Request Manifest in 0.3.0.md |

---

*Project close-out executed 2026-05-25. All 6 GitHub Issues resolved. 4 Zenodo versions published. 2 permanent system bugs fixed. 1 architecture diagnostic delivered. 17 DeepChat skills audited, 2 marked for deprecation.*
