# Thesis Project Context

## Thesis Metadata

- **Title**: Making Denicek Local-First
- **Author**: Bc. Ondřej Krsička
- **Program**: Computer Science - Software and Data Engineering
- **Supervisor**: Mgr. Tomáš Petříček, Ph.D.
- **Timeline**: September 2025 - March 2026

## Key Distinction

**Denicek is already collaborative** - it supports real-time multi-user editing via Operational Transformation (OT). However, OT requires a central server and constant network connectivity.

**MyDenicek makes it local-first** - using CRDTs instead of OT enables:
- Offline editing (work without network)
- User data ownership (data lives on user's device first)
- Peer-to-peer synchronization (no central server required)
- Network as optimization, not requirement

---

# Build Instructions

**Always rebuild and validate after making changes.**

## Build the thesis
```bash
latexmk -pdf thesis.tex
```

## Validate BibTeX entries
```bash
biber --validate-datamodel thesis
```
This checks for incorrect entry types (e.g., `@article` with `publisher` field, missing `journal` for articles). Fix any warnings before committing.

## BibTeX entry type rules
- `@article` - journal papers (requires `journal`, no `publisher`)
- `@inproceedings` - conference papers (requires `booktitle`, use `organization` not `publisher`)
- `@book` - books (requires `publisher`)
- Do NOT mix fields between types (e.g., don't use `booktitle` with `@article`)

---

# Writing Instructions

## Language & Terminology

- **Write in English** - Clear, academic English
- Use **"peer"** (not "replica", "client", or "user")
- Use **"operation"** (not "edit", "change", or "mutation")
- Use **"document"** for the shared state
- Use **"sync"** or **"synchronization"** (not "merge")

## Style Rules

- **Avoid overusing em dashes (---)** - This is a telltale sign of LLM-generated text. Use alternatives:
  - Parentheses for insertions: "the mechanisms (CRDTs and OT) that form..."
  - Commas for light pauses: "the document structure, so users can..."
  - Colons for explanations: "one key property: immediate feedback"
  - Periods for separate sentences: "The document is the program. There is no separate code view."
  - "including" or "such as" for lists: "all aspects, including JavaScript code"

## Focus Areas

- **Distributed systems theory** - Causality, CRDTs, consistency models, CAP theorem, CALM theorem
- **Formal semantics** - Operation semantics, conflict resolution rules, invariants
- **End-user programming** - Programming by demonstration, liveness, direct manipulation, malleable software
- **Semantic differences** - How MyDenicek differs from Denicek and why
- **Formative examples** - How each is solved differently now

## Non-Goals

| Non-Goal | Reason |
|----------|--------|
| Performance benchmarks | Focus is on semantics, not speed |
| Rich text editing (character CRDT) |  |
| Security / access control | Out of scope |
| Mobile / native applications | Web-only demonstration |
| Complete Denicek feature parity | Some features intentionally different (e.g., wrap) |
| Formal user studies | Evaluation through formative examples |

## Evaluation Criteria

| Criterion | Method |
|-----------|--------|
| Formative examples work | Demonstrate Counter, Todo, Conference List, Price Calculator |
| Concurrent operations converge | Unit tests simulating multiple peers |
| Semantic differences documented | Each operation compared: OT vs CRDT behavior |
| Specification compliance | FR-01 to FR-24 verified |
| Conflict resolution predictable | Lamport diagrams show expected outcomes |
| Comparison with original Denicek | Same scenarios, different results explained |

## Diagram Generation

**Primary tool: TikZ** (already used in thesis template)

### Lamport/Space-Time Diagrams
```latex
\begin{tikzpicture}
  \draw[thick] (0,0) -- (0,4) node[above] {$P_1$};
  \draw[thick] (3,0) -- (3,4) node[above] {$P_2$};
  \node[circle,fill,inner sep=2pt,label=left:$e_1$] (e1) at (0,1) {};
  \node[circle,fill,inner sep=2pt,label=right:$e_2$] (e2) at (3,2) {};
  \draw[->,dashed] (e1) -- (e2) node[midway,above,sloped] {msg};
\end{tikzpicture}
```

### Sequence Diagrams
Use **pgf-umlsd** package - supports slanted arrows for network messages.
See: [pgf-umlsd on CTAN](https://ctan.org/pkg/pgf-umlsd)

### Workflow
1. Describe the diagram concept in plain text
2. I generate TikZ code
3. You paste into `.tex` file
4. Compile and iterate

---

# Thesis Content Plan

## Thesis Outline

### Introduction (3-4 pages)
- Problem: Collaborative editing with OT requires central server and constant connectivity
- Existing approach: Denicek is already collaborative but server-dependent (OT-based)
- This thesis: Replace OT with CRDTs to make Denicek local-first (MyDenicek)
- Contribution: Local-first architecture, ID-based addressing, decomposed operations, different semantics
- **Key question**: How do semantic differences between OT and CRDT affect end-user experience?

### Chapter 1: Background (15-20 pages)
- **1.1 End-User Programming**
  - Programming by demonstration (PBD)
  - Liveness levels (Tanimoto)
  - Direct manipulation, malleable software
  - Computational substrates (Webstrates, Denicek)
- **1.2 Local-First Software**
  - The seven ideals of local-first software (Kleppmann et al.)
  - Data ownership and privacy
  - Offline-first vs cloud-first architecture
  - Network as optimization, not requirement
  - Comparison with traditional cloud-based collaboration
- **1.3 Distributed Systems Fundamentals**
  - Happens-before relation, causal ordering, vector clocks
  - Consistency models (eventual, strong eventual)
  - CAP theorem, CALM theorem
- **1.4 Conflict-free Replicated Data Types**
  - State-based vs operation-based CRDTs
  - Prerequisites (reliable causal broadcast for op-based)
  - Common CRDT types (counters, registers, sets, trees)
- **1.5 Operational Transformation** (for comparison)
  - How OT works, transformation functions
  - Central server requirement, complexity
- **1.6 Original Denicek System**
  - Document model, formative examples
  - OT-based synchronization, path-based addressing
  - Why Denicek is collaborative but not local-first

### Chapter 2: Semantic Differences (10-15 pages)
- **2.1 OT vs CRDT Semantics**
  - Intent preservation (OT) vs convergence guarantee (CRDT)
  - Path-based (Denicek) vs ID-based (MyDenicek) addressing
- **2.2 Operation-by-Operation Comparison**
  - Move: OT transform vs LWW
  - Wrap: Atomic (Denicek) vs decomposed (MyDenicek) - CAP theorem
  - Delete: Cascading effects, "delete wins" rule
  - Text edit: Character-by-character OT vs LWW on value
- **2.3 End-User Experience Implications**
  - When user intent is preserved vs lost
  - Predictability of conflict resolution
  - Orphaned elements from concurrent wrap

### Chapter 3: Design & Implementation (10-15 pages)
- **3.1 Document Model** - Node types, ID-based addressing, dictionary storage
- **3.2 Loro Integration** - LoroTree, sync protocol, why not Automerge
- **3.3 Architecture** - Monorepo, package structure
- **3.4 Recording/Replay** - Generalized patches for PBD

### Chapter 4: Formative Examples (10-15 pages)
Each example with Lamport diagrams showing Denicek vs MyDenicek behavior:
- **4.1 Counter** - Formula wrapping, concurrent increment
- **4.2 Todo List** - Concurrent item add, checkbox toggle
- **4.3 Conference List** - Schema refactoring conflict (key example)
- **4.4 Hello World** - Bulk transformation, concurrent edit
- **4.5 Price Calculator** - Formula reference, concurrent value edit

### Conclusion (2-3 pages)
- Summary: What semantics changed, what stayed the same
- Trade-offs: When OT is better, when CRDTs are better
- Future work

## Semantic Differences to Highlight

| Scenario | Denicek (OT) | MyDenicek (CRDT) | User Impact |
|----------|--------------|------------------|-------------|
| Concurrent move | Server decides order | LWW by timestamp | Less predictable |
| Concurrent wrap | Both wraps preserved? | One wins + orphan | Cleanup needed |
| Text edit conflict | Character merge | LWW loses one edit | Data loss possible |
| Delete vs edit | Edit preserved? | Delete wins | User work lost |
| **Offline editing** | **Not supported** | **Unlimited duration** | **Work anywhere** |
| **Data ownership** | **Server owns data** | **User owns data** | **Privacy, control** |
| **Network dependency** | **Required always** | **Optional (optimization)** | **Resilience** |
| Server requirement | Central server needed | Peer-to-peer possible | Simpler deploy |

## Loro vs Automerge (Migration Context)

### Automerge: "Magic JSON Sync"
- Proxy-based API: `doc.items.push({name: "foo"})` - looks like plain JS
- Implicit CRDT wrapping, hidden complexity
- **Con**: No native tree, unclear conflict semantics

### Loro: "Explicit CRDT Objects"
- Explicit containers: `LoroMap`, `LoroList`, `LoroTree`, `LoroText`
- Explicit operations: `map.set("key", value)`, `tree.move(nodeId, parentId)`
- **Pro**: Clear semantics, native tree CRDT, predictable behavior

### Why Loro Won
1. Native LoroTree with built-in move and reparenting
2. Explicit move semantics (clear LWW behavior)
3. Better documented conflict resolution
4. Performance (Rust-based)

## End-User Programming Concepts

| Concept | Description | Relevance to MyDenicek |
|---------|-------------|------------------------|
| **Programming by Demonstration** | Users demonstrate actions, system generalizes | Recording/replay with generalized patches |
| **Liveness** (Tanimoto) | Immediacy of feedback (levels 1-4) | Live sync, formula evaluation |
| **Direct Manipulation** | Objects visible, actions reversible | Node selection, undo/redo |
| **Spreadsheet Paradigm** | Formulas reference cells, auto-recompute | Formula nodes, ref nodes |
| **Malleable Software** | Users modify running programs | Action nodes, schema refactoring |
| **Substrate** | Programmable medium for building apps | Denicek as computational substrate |

---

# Key Citations

| Key | Reference | Topic |
|-----|-----------|-------|
| denicek2024 | Petříček et al. *Denicek: Computational Substrate for Document-Oriented End-User Programming.* UIST 2025 | Original system (collaborative but server-dependent) |
| klep2019 | Kleppmann et al. *Local-first software: you own your data, in spite of the cloud.* 2019 | **Local-first principles (7 ideals)** |
| klokmose2024 | Klokmose et al. *MyWebstrates: Webstrates as Local-first Software.* UIST 2024 | Related work (Webstrates → local-first) |
| loro | Loro: Reimagine state management with CRDTs. https://loro.dev/ | CRDT library |
| crdtoverview | Preguiça. *Conflict-free Replicated Data Types: An Overview.* 2018 | CRDT theory |
| cypher1993 | Cypher. *Watch What I Do: Programming by Demonstration.* 1993 | PBD foundations |
| tanimoto1990 | Tanimoto. *VIVA: A visual language for image processing.* 1990 | Liveness levels |
| webstrates2015 | Klokmose et al. *Webstrates: Shareable Dynamic Media.* UIST 2015 | Computational medium (collaborative but server-dependent) |

---

# Project Context

## Subject: MyDenicek

This thesis is about the **MyDenicek** software project, a local-first collaborative document editor.

- **Repository**: `c:\Users\ondre\source\repos\MyDenicek` (or `../MyDenicek` relative)
- **GitHub**: https://github.com/krsion/MyDenicek
- **Live Demo**: https://krsion.github.io/MyDenicek/
- **Specification PDF**: `../MyDenicek/specification/specification.pdf`

### Project Overview

MyDenicek reimplements the original Denicek system using **Loro CRDTs** instead of Operational Transformation, transforming it from a server-dependent collaborative editor into a **local-first** application. Users own their data, can work offline indefinitely, and synchronize via WebSocket when connectivity is available. The network becomes an optimization for faster collaboration rather than a requirement for basic functionality.

### Key Technologies

- **Loro CRDTs**: Core synchronization engine for conflict-free concurrent edits
- **React 19**: Frontend framework with Fluent UI components
- **TypeScript**: Primary language across all packages
- **WebSocket**: Real-time communication protocol
- **Azure App Service**: Production sync server hosting

### Architecture (Monorepo)

```
apps/
  mywebnicek/                    # React web application
  mydenicek-sync-server/         # WebSocket sync server
packages/
  mydenicek-core/                # Core CRDT logic (Loro wrapper)
  mydenicek-react/               # React hooks/context
  mydenicek-mcp/                 # MCP integration
  mydenicek-integration-tests/   # Cross-package tests
```

### Key Design Decisions

1. **ID-based node addressing** - Avoids "shifting index" problem from path-based approaches
2. **No atomic "wrap" operation** - Compound operations decomposed due to CAP theorem constraints
3. **Dictionary storage for nodes** - O(1) lookup by ID, order stored separately in parent's children array
4. **Read-only public API** - DenicekDocument hides CRDT internals, exposes plain TypeScript objects
5. **Local ordering** - Sibling order stored per-parent, not globally
6. **Loro over Automerge** - Native tree support, better conflict resolution, performance

### Concurrent Edit Resolution

| Conflict | Resolution |
|----------|------------|
| Move vs Move | Last-Writer-Wins (LWW) |
| Add vs Add | Both added (unique IDs) |
| Rename vs Rename | LWW on tag property |
| Edit vs Edit | LWW on value |
| Delete vs Delete | Idempotent |
| Move vs Delete | Delete wins |

### Cross-Repo Access

When writing thesis content about MyDenicek, I can read files from:
- `c:\Users\ondre\source\repos\MyDenicek\README.md` - Overview and design decisions
- `c:\Users\ondre\source\repos\MyDenicek\docs\` - Design documents
- `c:\Users\ondre\source\repos\MyDenicek\specification\` - Formal specification
- `c:\Users\ondre\source\repos\MyDenicek\packages\mydenicek-core\src\` - Core implementation

---

# Thesis Writing Guidelines

This file contains thesis writing tips extracted from the MFF CUNI thesis template. Follow these guidelines when helping with thesis content.

## Thesis Structure

### Introduction (1-4 pages)
The introduction should answer these questions in order:
1. What is the nature of the problem the thesis is addressing?
2. What is the common approach for solving that problem now?
3. How does this thesis approach the problem?
4. What are the results? Did something improve?
5. What can the reader expect in the individual chapters?

Use `\section*` for subsections like "Motivation" and "Related work" to avoid numbering. Avoid lengthy discussion of specifics - definitions, theorems, methods, and data should go into other chapters.

### First Chapter (Theoretical Background)
- Summarize and reference existing literature and research
- Use citations properly (see citation guidelines below)
- Use `\emph` to highlight first occurrences of important terms
- Read, understand, and briefly review at least 4 scientific papers
- A thesis with fewer than 3 sound citations will raise doubts

### Results Chapter
- State hypotheses and prove them statistically
- Show plots with measurements (use ggplot in R or matplotlib in Python, save as PDF)
- Compare with other similar software/theses/authors/results
- Show example source code demonstrating ease of use
- Include a "toy problem" for demonstrating basic functionality
- Include clear pictures of inputs and outputs of algorithms
- Name result subsections to state what was achieved (e.g., "SuperProgram is faster than OldAlgorithm")

### Discussion Section
Answer these questions:
- What is the potential application of the result?
- Does the result solve a problem that others encountered?
- Did the results point to any surprising facts?
- How is the approach different from what others have done?
- Why is the result important for future work?
- Can the results replace and improve anything currently used?

### Conclusion
- Summarize what was achieved
- State whether the problem from the introduction was solved
- Discuss the quality and completeness of the result
- Mention practical applications
- Include a "Future work" subsection with development directions

## Recognizing a Good Thesis Topic

Before registering a thesis, answer these questions:
- **Relevance**: Can you find recent (15-20 years) academic work on the topic?
- **Difficulty**: Is the problem non-trivial but solvable with existing methods?
- **Well-defined**: Is there a single, clear problem to solve?
- **Explainable**: Can you write the problem as a hypothesis with a testable experiment?
- **Scope**: Are you solving one problem, not multiple at once?
- **Evaluation**: How will you prove your solution works? (performance, comparison, user studies)
- **Interpretation**: How do results compare to similar work?
- **Content**: Can you write 20-60 pages about this work?

## Citation Guidelines

### How to cite
- Use BibTeX entries from Google Scholar
- Save entries to `refs.bib`
- Use non-breakable space before citations: `Trees use gravity~\cite{newton1666apple}`
- Use `\citet` for author names in text: "Knuth described..."
- Use `\cite` for parenthetical citations: "...based on TeX~\cite{knuth1979tex}"

### Why cite
- To avoid explaining everything - send readers to detailed sources
- To avoid appearing to claim invention of existing ideas (plagiarism)

### How many
- Cite any non-trivial building block or assumption from literature
- No need to cite basic definitions from introductory courses
- Minimum 3 sound citations expected

## English Writing Rules

### Word Order
- Strictly follow subject-verb-object order
- Separate exceptions with commas

### Sentence Structure
- Write short sentences with exactly one fact each
- Group sentences in paragraphs to communicate one coherent idea
- Use adverbs and connecting phrases to clarify relationships
- Paragraphs group in sections for navigation only - text should make sense without headings

### Comma Rules
- Do NOT use comma before subordinate clauses starting with "that"
- Reduce subordinate clauses when possible ("The sentence I wrote" not "The sentence, which I wrote,")
- Use Oxford comma in lists: "red, red and green, and green versions"
- Place commas around sentence parts that break normal word order

### Nouns
- Every noun needs a determiner (a, the, my, some)
- Name all things with appropriate nouns
- Invent good labels for things referenced more than once
- Example: "the potato bucketer" instead of "the algorithm that organizes potatoes into buckets"

### Verbs
- Present simple for facts: "Theorem 1 proves that..."
- Past simple for previous work: "We constructed Gadget B..."
- Present perfect for achieved results: "We have constructed Technology T."
- Avoid future tense except in "Future work" sections
- Prefer active voice over passive voice
- Avoid overusing gerunds (-ing words)

## Typesetting Guidelines

### Text Formatting
- Do NOT overuse formatting - if meaning requires formatting, rewrite the sentence
- Use **bold** only for navigation elements (headings, list item leads, figure numbers)
- Use *emphasis* only for first occurrences of important terms
- Never underline unless absolutely necessary
- Never draw vertical lines, not even in tables

### Tables
- See `booktabs` package documentation
- Never draw vertical lines
- Use visual guides (boldface, color coding) to highlight important results
- Caption should explain how to interpret the data

### Figures
- All figures must be referenced by number from text
- All figures must be properly captioned
- Use floating environments (don't insert "in text")
- Save plots as PDF to avoid printing pixels
- If copying figures, always cite the original author

### Required Figure Set (minimum 3)
1. Context of the problem (with question marks highlighting research questions)
2. Overall architecture of solution (diagram with arrows, toy examples of inputs/outputs)
3. Advancement or distinctive property (benchmark plot or comparison)

### Figure Design Standards
- Caption everything correctly at expected position
- Label plots with titles (boldface, above), axes, units, ticks, legends
- Lay out diagrams systematically (bottom-up tree, left-to-right pipeline, top-down layers, or center-to-borders mindmap)
- Use correct colors (vary lightness, not just hue; consider color blindness)
- Avoid dark backgrounds and large dark areas
- Increase photo brightness to match surrounding text
- Test figures on others to verify comprehension

### Color Guidelines
- Separate data by lightness (dark vs. light), not just hue
- ~10% of population has color vision deficiency (deuteranomaly)
- Printed colors differ from screen colors
- Use standardized palettes: ColorBrewer, ViridisLite
- Check figures in greyscale
- Use color deficiency simulator

## Time Management

- Allocate at least one full month for incorporating supervisor comments
- Reserve at least one week for each revision round
- Check thesis submission requirements in advance
- Order printing services with time reserve

## General Principles

- **Take initiative**: It is YOUR thesis - don't wait for supervisor to give tasks
- Be proactive, work independently, solve issues early
- Come to meetings with prepared questions and progress summaries
- The main point of a thesis is to show initiative
