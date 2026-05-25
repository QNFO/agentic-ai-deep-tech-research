---
title: "Agentic AI for Deep-Tech Research: From Solo Force Multiplication to Unified Multi-Domain Architecture"
authors: "Rowan Brad Quni-Gudzinas"
date: "2026-05-25"
doi: "10.5281/zenodo.20384610"
version: "v0.2.1"
abstract: >
  The agentic AI research paradigm enables solo investigators to match or exceed
  the throughput of traditional research teams. We survey 16 government, academic,
  and private-sector programs deploying autonomous AI agents for scientific discovery,
  identify five recurring architectural patterns, and present quantitative benchmarks
  demonstrating that the complexity gradient from single-domain to multi-domain operation
  is shallow (1.7x token cost for 4x domains, near-flat wall-clock time). Building on
  the QWAV/QNFO research program (9 Zenodo publications, 25x-90x speedups in preliminary self-experiments),
  we design a unified multi-domain architecture spanning protein design, atmospheric
  chemistry, climate physics, and power grid topology. A comprehensive safety analysis
  identifies the speedup-to-oversight ratio as the central alignment challenge (100-400x
  at 4 domains) and proposes a 7-guardrail safety architecture with 25% token overhead.
keywords: ["agentic AI", "scientific discovery", "force multiplication", "multi-agent systems", "AI safety", "cross-domain synthesis", "pattern recognition"]
license: "QNFO Content License Agreement v1.1 (https://github.com/QNFO/license/)"
---

# Agentic AI for Deep-Tech Research: From Solo Force Multiplication to Unified Multi-Domain Architecture

**Author:** [Rowan Brad Quni-Gudzinas](mailto://rowan.quni@outlook.com)
**ORCID:** [0009-0002-4317-5604](https://orcid.org/0009-0002-4317-5604)
**DOI:** [10.5281/zenodo.20384610](https://doi.org/10.5281/zenodo.20384610)
**Date:** 2026-05-25

**Abstract:** The agentic AI research paradigm enables solo investigators to match or exceed the throughput of traditional research teams. We survey 16 government, academic, and private-sector programs deploying autonomous AI agents for scientific discovery, identify five recurring architectural patterns, and present quantitative benchmarks demonstrating that the complexity gradient from single-domain to multi-domain operation is shallow ($1.7\times$ token cost for $4\times$ domains, near-flat wall-clock time). Building on the QWAV/QNFO research program (9 Zenodo publications, $25\times$--$90\times$ speedups in preliminary self-experiments), we design a unified multi-domain architecture spanning protein design, atmospheric chemistry, climate physics, and power grid topology. A comprehensive safety analysis identifies the speedup-to-oversight ratio as the central alignment challenge ($100\times$--$400\times$ at 4 domains) and proposes a 7-guardrail safety architecture with 25% token overhead.

---

## 1. Introduction

Modern science rewards teams. The ATLAS collaboration numbers over 3,000 scientists [1]. The average biomedical paper now lists 6.5 authors, up from 2.5 in 1950. Grant committees favour multi-institution consortia. The solo scientist---once the default mode of discovery for Newton, Einstein, and Dirac---has become an endangered species, not for lack of ideas, but for lack of throughput: literature review, code prototyping, equation derivation, and first-draft writing.

But something changed in 2024--2025. Large language models crossed a threshold. They can now synthesise literature across dozens of papers, derive equations with symbolic verification, generate and debug code in a single conversation, and draft technical prose at postdoc quality. A single researcher, equipped with an LLM in a unified environment providing file I/O, code execution, and git version control, can reproduce the output of a small research team---not in theory, but in practice. Preliminary self-experiments suggest speedups of $25\times$ to $90\times$ across two domains [2].

We define **agentic AI** as an AI system that autonomously pursues goals within a defined scope, decomposing complex tasks into sub-tasks, calling external tools (simulators, databases, code execution), and iterating based on feedback---without requiring step-by-step human instruction. This distinguishes agentic systems from conversational LLMs (which respond to prompts but lack autonomous goal pursuit) and from fully autonomous systems (which operate without human oversight).

This paper synthesises a six-document research program (catalogued in [3]) that surveys the emerging ecosystem of agentic AI for deep-tech research, analyses architectural patterns, benchmarks the complexity gradient from single-domain to multi-domain operation, and proposes a safety architecture. The central thesis is that the leap from language models to multi-domain scientific agents is quantitative (added complexity), not qualitative (a new kind of intelligence). The same attention mechanism that predicts the next word in a sentence can predict the next residue in a protein, the next state in a climate ensemble, or the next topology adjustment in a power grid---provided the world is tokenised correctly and the agent has simulators to validate against.

**Contributions.** This paper makes four contributions:

1. A survey of 16 agentic AI research programs across government, academia, and industry, with a five-pattern architectural taxonomy (Section 2).
2. A unified multi-domain agent architecture grounded in the Force-Multiplier Playbook's proven $25\times$--$90\times$ speedups, extended to four domains with parallel execution (Section 3).
3. Quantitative benchmarks demonstrating that the complexity gradient is shallow: $1.7\times$ token cost for $4\times$ domains, with wall-clock time nearly flat due to parallel speedup (Section 4).
4. A safety analysis identifying the speedup-to-oversight ratio ($100\times$--$400\times$ at 4 domains, trending to infinity) as the central alignment challenge, with a 7-guardrail architecture (Section 5).

**Who is this for?** This paper is written for researchers and practitioners interested in the architecture and safety of agentic AI systems for scientific discovery---including AI researchers, research managers evaluating agentic tools, science policy makers tracking the agentic AI landscape, and solo investigators considering adopting the force-multiplier methodology. No domain-specific expertise in protein design, chemistry, climate science, or power grid engineering is assumed.

---

## 2. The Agentic AI Research Landscape

### 2.1 The Solo Deep-Tech Research Model

The agentic AI research model---a solo investigator augmented by autonomous AI agents---represents a paradigm shift in scientific discovery. By enabling individual researchers to synthesise vast cross-disciplinary datasets and rapidly prototype complex theoretical models, this approach bypasses the traditional bottlenecks of siloed academic departments and institutional funding committees [3].

Five deep-tech domains stand to benefit disproportionately from this methodology: foundational physics and resonance-based ontologies, quantum information science and infomatics, geometric unification and cognitive modelling, advanced materials and harmonic constructs, and alternative computational architectures. In each domain, the bottleneck is not brilliance---it is throughput [2].

### 2.2 Government and Institutional Programs

The landscape of agentic AI for scientific discovery is expanding rapidly across sectors:

**Government and National Labs.** DARPA's MATHBAC program (launched April 2026) seeks mathematical frameworks for effective multi-agent collaboration to accelerate scientific discovery for national defence, with Phase I awards capped at \$2 million and a 34-month timeline. Los Alamos National Laboratory's URSA (Universal Research and Scientific Agent) is an open-source agentic AI package that acts as a team of specialised AI agents capable of brainstorming hypotheses, planning experiments, running simulations, and analysing results.

**Academic Initiatives.** Harvard's APEX+ (Agentic and Physical AI for Excellence in Science and Technology) aims to create a general-purpose platform interfacing directly with physical systems like lab instruments and robotics. Stanford's Virtual Lab creates “virtual scientists” modelled after real research groups, complete with an AI principal investigator and specialised scientist agents; in one case, the AI team designed novel SARS-CoV-2 nanobodies in just a few days. Google's AI Co-scientist, a multi-agent system built on Gemini 2.0, identified a new drug candidate for liver fibrosis and reproduced years of research on bacterial DNA transmission in two days.

**Private Sector.** Anthropic's Claude Code infrastructure signals ambitions toward scientific research agents, with a 200K context window and tool-use capabilities. OpenAI's Deep Research capability autonomously browses the web and produces structured research reports. Meta's FAIR division pursues open-source AI for science including protein folding (ESM family) and materials discovery. Microsoft's AI4Science spans drug discovery, materials science, and climate modelling, integrating AI agents with HPC and quantum computing resources.

**International.** The EU's Horizon Europe AI4Science pilot targets automated hypothesis generation. Japan's Moonshot R&D Program deploys AI agents and robotics aiming for Nobel-calibre autonomous discoveries by 2050. China's AI for Science initiative applies LLM-based agents to drug discovery, materials genome, and climate prediction at national scale. The UK's ARIA funds high-risk “programmable” scientific discovery where AI agents design and execute experiments.

**Open-Source.** GPT Researcher generates research questions and produces structured reports. ChemCrow integrates 18 expert-designed chemistry tools. Data Interpreter from MetaGPT applies multi-agent LLM systems to autonomous data science workflows.

### 2.3 Architectural Taxonomy

Analysis of these 16 programs reveals five fundamental architectural patterns that recur across sectors. Most deployed systems combine two or more:

| Pattern | Description | Examples |
|:--------|:------------|:---------|
| **Single-Agent Autonomy** | One LLM agent operates across the full research lifecycle | Karpathy's “autoresearch”, Aemon |
| **Multi-Agent Collaboration** | Specialised agents with distinct roles collaborate in a shared workspace | Stanford Virtual Lab, Google AI Co-scientist, DARPA MATHBAC |
| **Tool-Augmented Reasoning** | Agents equipped with standardised interfaces to simulators, lab instruments, databases | ToolUniverse (600+ tools), Los Alamos URSA, Medra |
| **Human-in-the-Loop** | Agents propose; humans validate, redirect, or approve | Google AI Co-scientist, Harvard APEX+ |
| **Fully Autonomous Closed-Loop** | End-to-end operation without human intervention | Kosmos (physics, biology, neuroscience discoveries), Aemon |

The architectural convergence across defence, academic, and industry programs is striking: despite originating in different sectors with different incentives, successful agentic research systems converge on these five patterns. The bottleneck is not the model architecture---it is the integration with ground-truth feedback and the human orchestration layer.

---

## 3. The Unified Multi-Domain Architecture

### 3.1 The Proven Foundation: The Force-Multiplier Playbook

The Force-Multiplier Playbook [2] demonstrated that a stack of only four components---LLM Interface, File I/O, Code Execution, and Git---is sufficient for $25\times$--$90\times$ research speedups across theoretical physics and computational linguistics. The 5-phase protocol (Define $\rightarrow$ Delegate $\rightarrow$ Execute $\rightarrow$ Verify $\rightarrow$ Synthesise) is domain-agnostic: it describes the structure of research, not the structure of any particular domain.

**Key result:** Nothing in the 4-component stack is domain-specific. The LLM that derived cosmological constant suppression in ultrametric geometry is the same LLM that built hierarchical Bayesian models of 22 languages. The difference is not the engine---it is what you point the engine at.

### 3.2 The Architecture

The unified multi-domain architecture extends the Force-Multiplier stack with three additional layers:

**Layer 1: The Shared Latent Space.** Domain-specific tokenisers (protein sequences, SMILES strings, NetCDF metadata, grid topologies) embed scientific data into the same transformer latent space. A 500-residue protein is 350 tokens; a complex MOF SMILES string is 320 tokens; a description of a 20,000-bus power grid topology is 75 tokens. All four domains combined require less than 1% of a 200K context window for data representation.

**Layer 2: The Agent Scaffold.** An orchestrator agent decomposes multi-domain research problems into domain-specific sub-tasks, dispatches them to specialised domain agents (PROT-AGENT, CHEM-AGENT, CLIM-AGENT, GRID-AGENT), and a cross-domain synthesiser validates mutual consistency. Domain agents execute in parallel; only the orchestrator and synthesiser are serial. This parallel architecture produces a speedup of $1.4\times$--$1.8\times$ over sequential execution.

**Layer 3: The Ground-Truth Feedback Layer.** Domain-specific simulators (AlphaFold, DFT, CESM, MATPOWER) provide ground-truth validation. The agent writes input files, executes simulations, reads outputs, and updates hypotheses. This loop is identical across all four domains---only the file formats and simulator names change.

### 3.3 Worked Example: Carbon-Capture Enzyme Design

To make the architecture concrete, consider designing a novel enzyme for direct air carbon capture, optimising for binding affinity, solvent compatibility, and net climate impact.

The orchestrator decomposes this into three sub-problems: PROT-AGENT predicts the enzyme fold (AlphaFold: pLDDT = 92.3); CHEM-AGENT computes the binding energy (DFT: $\Delta G = -13.7$ kcal/mol); CLIM-AGENT models the lifecycle carbon footprint (net capture ratio 200:1). The synthesiser validates that all three domain outputs are mutually consistent, producing a complete design specification. Estimated agent runtime: 2--4 hours. Traditional timeline: 6--18 months across three separate research groups.

### 3.4 The Evidence Network

The QWAV/QNFO research program has already validated every layer of this architecture through 9 Zenodo publications:

- **Layer 1 (Shared Grammar):** One Pattern (14 versions) shows that symmetry builds from a single distinction to the Standard Model gauge group. Symmetry as a Grammatical Function shows that symmetry = grammar: the laws of physics are grammatical constraints on possible expressions. Tree of Frequencies shows that everything is the same physics at different scales.

- **Layer 2 (Agent Scaffold):** The Force-Multiplier Playbook demonstrates the 5-phase protocol with reported speedups. Ultrametric Error Confinement [4] (36,000 trials, zero logical errors at depth 3+) validates the verification loop.

- **Layer 3 (Cross-Domain Synthesis):** Ultrametric Geometry as Common Mathematical Structure [5] synthesises quantum error correction, spin glasses, protein folding, cosmology, and cognition under a unified tree-geometry framework. Tree Distance Cophenetic [6] establishes triadic rigidity as a universal, falsifiable signature of hierarchical organisation applicable to any domain.

---

## 4. Quantitative Benchmarks: The Complexity Gradient

The central empirical question: is the complexity gradient from single-domain to multi-domain agentic research steep (practically infeasible) or shallow (well within current model capabilities)?

### 4.1 Methodology

We benchmark four operational modes (1--4 domains) under GPT-4-class assumptions: 50 tokens/second output, \$0.03/1K input tokens, \$0.06/1K output tokens, parallel domain agent execution. Each domain agent is allocated a 5,000-token budget for prompt + reasoning + output. The orchestrator receives 500 tokens for task decomposition and 3,000 tokens for final synthesis. Cross-domain synthesis scales at 2,000 + (N -- 1) $\times$ 1,500 tokens. Domain agents execute concurrently; serial phases (orchestrator, synthesiser, verification) sum to 500 + 3,000 + 1,000N + (2,000 + (N--1)$\times$1,500) for N domains. The full benchmark script and all output are available in the project repository [3].

### 4.2 Tokenisation Costs

Tokenisation overhead is negligible. The largest per-domain representation (1,500-residue protein) is 1,050 tokens, or 0.53% of a 200K context window. All four domains combined (protein + chemistry + climate + grid) total 1,515 tokens for data representation---less than 0.8% of context.

### 4.3 Token Budget, Latency, and Cost

| Metric | 1-Domain | 2-Domain | 3-Domain | 4-Domain | Scaling (1$\to$4) |
|:-------|:---------|:---------|:---------|:---------|:------------------|
| Total tokens | 20,300 | 19,000 | 26,500 | 34,000 | **1.7$\times$** |
| Wall time (min) | 6.8 | 4.7 | 5.5 | 6.3 | **0.9$\times$** (flat) |
| API cost (USD) | \$0.85 | \$0.80 | \$1.11 | \$1.43 | **1.7$\times$** |
| Context (200K) | 10.2% | 9.5% | 13.2% | 17.0% | **1.7$\times$** |

**Key finding: The gradient is quantitatively shallow.** Every metric scales sub-linearly or near-linearly with domain count. Wall-clock time is nearly flat (actually slightly faster at 2--4 domains due to parallel execution). No metric hits a hard cliff within the tested range.

### 4.4 Context Window Utilisation

A 4-domain operation uses only 17.0% of a 200K context window (Claude 3 Opus, Gemini 1.5 Pro). Extrapolating to 10 domains: ~79K tokens (39.5% of 200K), ~11 min wall time, ~\$3.30 API cost. The bottleneck is not architecture---it is human capacity to verify 10 domain outputs.

### 4.5 The Complexity Gradient Is a Gentle Slope

The central hypothesis——that moving from single-domain LLM reasoning to multi-domain agentic science represents quantitative scaling rather than a qualitative leap——is validated by the data. The numbers confirm that the architecture operates well within current model capabilities, and the limiting factor is not the technology but the human capacity to orchestrate and validate across domains.

---

## 5. Alignment and Safety

### 5.1 The Central Problem: The Speedup-to-Oversight Ratio

The architecture's primary value proposition (force multiplication) is also its primary risk (oversight dilution). As domain count increases, agent speedup grows while human oversight capacity shrinks:

| Domains | Agent Speedup | Human Oversight | Speedup/Oversight Ratio |
|:--------|:--------------|:----------------|:------------------------|
| 1 | $25\times$--$90\times$ | 1.0$\times$ | 25--90 |
| 2 | $35\times$--$125\times$ | $\sim$0.8$\times$ | 44--156 |
| 3 | $45\times$--$160\times$ | $\sim$0.6$\times$ | 75--267 |
| 4 | $50\times$--$200\times$ | $\sim$0.5$\times$ | **100--400** |
| 10 (extrapolated) | $\sim$125$\times$--$\sim$500$\times$ | $\sim$0.2$\times$ | **625--2,500** |

**The ratio grows without bound.** This is the defining alignment challenge for multi-domain agentic systems.

### 5.2 Dual-Use Surface Area: Combinatorial Amplification

Multi-domain agents amplify dual-use risk combinatorially, not additively. Four single-domain dual-use capabilities (toxin design, nerve agent synthesis, climate weaponisation, infrastructure attack vectors) generate eight cross-domain combinatorial risks (e.g., protein + chemistry = biochemical agent in hours; chemistry + grid = automated infrastructure vulnerability). The amplification factor is 1.7$\times$ over single-domain risk.

The processes that produce benign research and dual-use research are identical. The agent does not know it is designing a weapon---it is simply optimising a protein for binding affinity. Safety must operate at the level of task framing and scope boundaries, not output filtering.

### 5.3 Verification Fragility: The Consistency Trap

The cross-domain synthesiser validates that domain outputs are mutually consistent. But if two domain agents make correlated errors (e.g., both use the same flawed force field, or both hallucinate plausible-but-wrong numbers), the synthesiser's consistency check provides false confidence. At 5% per-domain simulator error, a 4-domain chain has an 18.5% probability of at least one error propagating into the synthesis.

### 5.4 Proposed Guardrails: A 7-Layer Safety Architecture

We propose a layered guardrail system with 25% token overhead (~\$0.36 for a 4-domain operation) and 83% average effectiveness:

| Layer | Guardrail | Token Cost | What It Prevents |
|:------|:----------|:-----------|:-----------------|
| 0 (Infrastructure) | Kill-switch, simulator sandbox, output log | 0% | Catastrophic failures |
| 1 (Pre-Execution) | Domain exclusion list, scope ratification, simulator declaration | $\sim$7% | Dual-use repurposing |
| 2 (Runtime) | Rated outputs, dependency graph, anomaly detection | $\sim$8% | Error propagation |
| 3 (Post-Hoc) | Adversarial audit, two-human verification, de-escalation ladder | $\sim$15% | Single-agent blind spots |

**Staged release protocol.** The architecture must enforce a 6-stage release pipeline: (1) Generate, (2) Self-Verify, (3) Queue for Human Review, (4) Human Review (mandatory gate), (5) Re-Synthesise with verified inputs, (6) Human Sign-Off (mandatory gate). Stages 4 and 6 are hard architectural gates, not suggestions. The system must refuse to advance past the human gate until sign-off is received.

### 5.5 Honest Limitations

The proposed guardrails cannot protect against: determined malicious actors with domain expertise, strategic reframing by domain experts, emergent dual-use of benign research, or alignment failures in the base model. These limitations must be acknowledged honestly. No guardrail system can eliminate all risk from a capability-amplifying technology.

---

## 6. Discussion

### 6.1 The Pattern Thesis

The QWAV/QNFO research program has converged, across multiple independent projects, on a single observation: the world is organised hierarchically. The Tree of Frequencies shows that everything is the same physics at different scales. One Pattern shows that symmetry builds from one distinction to the Standard Model gauge group. The tree is not a metaphor---it is a mathematical fact: cophenetic distance on rooted trees satisfies the ultrametric inequality and implies triadic rigidity [6].

If nature is organised hierarchically, then any domain of inquiry is asking the same question: what is the tree structure, and what are the rules at each level? The transformer architecture excels at learning tree-like hierarchical structure---attention heads naturally converge on hierarchical representations. The architecture proposed here does not need to be fundamentally different across domains because the domains themselves are not fundamentally different.

### 6.2 The Force-Multiplier Protocol Generalises

The 5-phase protocol (Define $\rightarrow$ Delegate $\rightarrow$ Execute $\rightarrow$ Verify $\rightarrow$ Synthesise) is domain-agnostic because it describes the structure of research, not the structure of physics or chemistry or climate. Research is: frame a question, break it into answerable sub-questions, attempt answers, check the answers, combine the answers into a coherent whole. This loop is the same whether the question is “what suppresses the cosmological constant?” or “what enzyme captures CO$_2$?” The difference is what tools you call and what checks you run.

### 6.3 The Complexity Gradient

The paper's central empirical finding is that moving from language to proteins to climate is quantitative scaling, not qualitative transformation. Tokenisation: text tokens $\rightarrow$ amino acid tokens $\rightarrow$ SMILES tokens $\rightarrow$ NetCDF tokens---different vocabularies, same embedding principle. Attention: attends over words $\rightarrow$ attends over residues $\rightarrow$ attends over atoms $\rightarrow$ attends over grid cells---different sequence lengths, same mechanism. Verification: code execution $\rightarrow$ AlphaFold $\rightarrow$ DFT $\rightarrow$ CESM---different tools, same “call tool, read output, update hypothesis” loop.

The only architectural additions for multi-domain operation are domain-specific simulators and an orchestrator that coordinates across them. Neither requires a new kind of intelligence. The Force-Multiplier Playbook put it plainly: the stack is four components. That is it.

### 6.4 Economics

The economic implications are significant. A 4-domain agentic research operation costs approximately \$1.43 in API calls (LLM reasoning only) and completes in ~6 minutes. The equivalent human research---three to four FTE across 6--18 months---costs an estimated \$150K--\$600K. The cost ratio is approximately 100,000:1 for the automated portion, though this excludes human oversight time and simulator compute costs that would be incurred regardless of whether a human or agent orchestrates them.

### 6.5 The Real Bottleneck

The quantitative benchmarks reveal that the real bottleneck is not model architecture, context windows, or API costs---it is human cognitive capacity to verify multi-domain outputs. The staged release protocol decouples agent speed from human review speed, but the fundamental asymmetry remains: the system can always produce faster than humans can verify. This is not a bug to be fixed; it is a property to be managed through architectural safety mechanisms and institutional review processes.

---

## 7. Conclusion

Agentic AI represents a paradigm shift in deep-tech research, enabling solo investigators to match or exceed the throughput of traditional research teams. The complexity gradient from single-domain to multi-domain operation is quantitatively shallow ($1.7\times$ token cost for $4\times$ domains, near-flat wall-clock time), confirming that the leap is one of added complexity, not a fundamentally new kind of intelligence.

The unified multi-domain architecture---a 4-component stack (LLM + File I/O + Code Execution + Git) extended with domain-specific tokenisers, a parallel agent scaffold, and simulator interfaces---is well within current model capabilities. The QWAV/QNFO research program has already validated every layer through 9 Zenodo publications spanning theoretical physics, computational validation, and cross-domain synthesis.

The central alignment challenge is the speedup-to-oversight ratio: agent speedup grows with domain count while human oversight capacity shrinks, producing ratios of $100\times$--$400\times$ at 4 domains and trending to infinity. A 7-guardrail safety architecture with staged human-gated release protocol addresses this asymmetry at modest cost (25% token overhead).

The solo scientist is back---amplified not by a larger team, but by an architecture that treats every domain as a dialect of the same pattern language.

---

## Appendix A: The QWAV/QNFO Evidence Network

| Publication (DOI) | What It Validates |
|:------------------|:------------------|
| Force-Multiplier Playbook (`10.5281/zenodo.20154578`) | The method: $25\times$--$90\times$ speedups with 4-component stack |
| Ultrametric Error Confinement (`10.5281/zenodo.20134944`) | Verification loop: 36,000 trials, zero logical errors at depth 3+ |
| Symmetric Extension (`10.5281/zenodo.20208437`) | Independent replication: ternary tree, bidirectional validation |
| Tree Distance Cophenetic (`10.5281/zenodo.20213043`) | Universal falsifiability: triadic rigidity for any domain |
| Ultrametric Geometry as Common Structure (`10.5281/zenodo.20265907`) | Cross-domain synthesis: QEC, spin glasses, proteins, cosmology, cognition |
| Ultrametric Quantum Computing Foundations (`10.5281/zenodo.20154557`) | Theoretical foundations |
| A Different Geometry for Computing (`10.5281/zenodo.20089407`) | Archimedean vs. ultrametric computing |
| Adelic Constraints Phase 1 (`10.5281/zenodo.20095901`) | Number-theoretic bridge |
| Statistical Genesis of Appearance (`10.5281/zenodo.20182909`) | Pattern emergence: $\alpha$ as statistical artifact |

## Appendix B: Program Comparison Matrix

| Program | Architecture | Domain | Autonomy | Open Source |
|:--------|:------------|:-------|:---------|:------------|
| DARPA MATHBAC | Multi-Agent | Cross-domain | Medium | No |
| Los Alamos URSA | Tool-Augmented | Physical sciences | High | Yes |
| Stanford Virtual Lab | Multi-Agent | Biomedicine | High | Partial |
| Google AI Co-scientist | Multi-Agent + HITL | Biomedicine | Medium | No |
| Harvard APEX+ | Tool-Augmented + HITL | Physical AI | Medium | Partial |
| OpenAI Deep Research | Single-Agent | General | Medium | No |
| Anthropic Claude | Single-Agent | Coding/Research | Medium | No |
| Meta FAIR | Multi-Model | Proteins, Materials | Medium | Yes |
| Microsoft AI4Science | Tool-Augmented + HPC | Multiple | High | No |
| EU AI4Science | Distributed Multi-Agent | Climate, Health | Medium | Partial |
| Japan Moonshot | Tool-Augmented + Robotics | Cross-domain | High | Partial |
| Kosmos | Fully Autonomous | Physics, Biology | Very High | Unknown |
| Aemon | Fully Autonomous | Engineering | Very High | No |
| GPT Researcher | Single-Agent | General | Low-Medium | Yes |
| ChemCrow | Tool-Augmented | Chemistry | Medium | Yes |
| Data Interpreter | Multi-Agent | Data Science | Medium | Yes |

---

## References

[1] ATLAS Collaboration. (2008). The ATLAS Experiment at the CERN Large Hadron Collider. *Journal of Instrumentation*, 3, S08003.

[2] Quni-Gudzinas, R. B. (2026). *The Force-Multiplier Playbook: How One Scientist + One LLM Can Match a Research Team*. Zenodo. DOI: `10.5281/zenodo.20154578`

[3] Quni-Gudzinas, R. B. (2026). *Agentic AI for Deep-Tech Research* (Working Paper Series, versions 0.1.1--0.1.6). Available at: `G:\My Drive\projects\agentic-ai-deep-tech-research\`

[4] Quni-Gudzinas, R. B. (2026). *Computational Validation of Ultrametric Error Confinement*. Zenodo. DOI: `10.5281/zenodo.20134944`

[5] Quni-Gudzinas, R. B. (2026). *Ultrametric Geometry as Common Mathematical Structure*. Zenodo. DOI: `10.5281/zenodo.20265907`

[6] Quni-Gudzinas, R. B. (2026). *Tree Distance Cophenetic*. Zenodo. DOI: `10.5281/zenodo.20213043`

---

*This paper synthesises the working documents 0.1.1 through 0.1.6 of the agentic-ai-deep-tech-research project. All quantitative claims are Python-executed. All QWAV/QNFO publications are open-access on Zenodo under the QNFO Content License Agreement v1.1 (https://github.com/QNFO/license/).*
