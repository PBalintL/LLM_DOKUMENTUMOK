# Tech Writer AI Platform - Architecture Diagram

## System Overview
AI-powered technical documentation platform that integrates expert content into DITA/RST documentation with human-in-the-loop approval at every step.

---

## Inputs

### BASE Folder
- DITA/RST source files
- Existing documentation structure

### SPEC Document  
- Markdown file
- Feature descriptions / extra information to integrate

### CAG Knowledge Base
- 3-4 PDF files (~500 pages)
- Tech writing best practices & guidelines
- Loaded via Gemini Context Cache (CAG)

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Workflow | ADK | All workflow orchestration |
| Agent Communication | A2A | Cross-workflow agent messaging |
| Tool Interface | MCP | Swappable components (embedding, chunking, etc.) |
| Vector Search | VectorDB | Semantic retrieval |
| Keyword Search | BM25 Doc Store | Lexical retrieval |
| Embedding | Gemini Embedding v02 | Multi-strategy chunking |
| Context Cache | Gemini Context Cache | CAG for style guides |

---

## Workflow 1: INGEST

```
[BASE Files] ──┬──> LLM Router ──> Multi-Chunking (5 strategies)
               │         │
               │         ├─ Chapter-based
               │         ├─ Section-based  
               │         ├─ Sliding window
               │         ├─ Semantic
               │         └─ Recursive
               │
[SPEC File] ───┴──> LLM Router ──> Chunk or Pass-through
               │
               ▼
         [VectorDB + BM25]
               │
               ▼
         [Table of Contents]
```

**Output:** Generated TOC structure

---

## Workflow 2: PLAN (Main ADK Workflow)

### Step 2.1: Analysis
```
Agent: Content Analyzer
├─ Reviews TOC + all inputs
├─ Describes current state
└─ Output: Analysis Report
     │
     ▼
[HITL] User Approval + Mandatory Comment
```

### Step 2.2: Comment Processing (Sub-flow)
```
User Comment ──> Comment Evaluator Agent
                      │
            ┌─────────┴─────────┐
            ▼                   ▼
    [Modify CAG?]        [Prompt Tuning DB]
    (if significant)      (all comments stored)
```

### Step 2.3: Change Proposal
```
Agent: Change Planner
├─ Proposes new files to create
├─ Proposes modifications to BASE files
├─ Generates new DITA map structure
└─ Output: Change Proposal
     │
     ▼
[HITL] User Approval + Mandatory Comment
```

### Step 2.4: Detailed Planning (per file)
```
FOR EACH file in Change Proposal:
    │
    Agent: File Planner
    ├─ Describes exact modifications
    ├─ References specific SPEC sections
    ├─ Marks changes as [TODO]
    └─ Output: File Modification Plan
         │
         ▼
    [HITL] User Approval + Mandatory Comment
         │
         ▼
    [TODO List] (accumulated)
```

**Output:** Complete TODO List with all planned changes

---

## Workflow 3: GENERATE

### Multi-Agent Generation Team
```
[TODO List from PLAN] 
       │
       ▼
┌──────────────────────────────┐
│   Generation Agent Team      │
├──────────────────────────────┤
│ • Content Writer Agent       │
│ • Structure Agent            │
│ • Quality Check Agent        │
│ • Citation Agent             │
└──────────────────────────────┘
       │
       ▼
FOR EACH TODO:
    │
    ├─ Generate content at TODO location
    ├─ Access logged references & ideas
    └─ Output: Generated section
         │
         ▼
    [HITL] Review generated content
         │
    ┌────┴────┐
    ▼         ▼
 [Accept]  [Reject]
    │         │
    ▼         ▼
 Continue   [A2A] ──> Return to PLAN
            (only this file)
```

---

## A2A Communication Pattern

```
┌─────────────────┐     A2A      ┌─────────────────┐
│  PLAN Workflow  │◄────────────►│ GENERATE        │
│  (ADK)          │              │ Workflow (ADK)  │
└─────────────────┘              └─────────────────┘
        │                               │
        │         MCP Tools             │
        └───────────┬───────────────────┘
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
[Embedding]    [Chunking]      [VectorDB]
  (swap)         (swap)          (swap)
```

---

## Data Flow Summary

```
┌─────────┐   ┌──────┐   ┌─────┐
│  BASE   │   │ SPEC │   │ CAG │
│(DITA/RST)   │ (MD) │   │(PDF)│
└────┬────┘   └──┬───┘   └──┬──┘
     │          │          │
     ▼          ▼          │
┌────────────────────┐     │
│ INGEST Workflow    │◄────┘
│ (Multi-chunk + Index)    │
└─────────┬──────────┘
          │
          ▼ TOC
┌─────────────────────────┐
│ PLAN Workflow           │
│ ├─ Analysis             │
│ ├─ Comment Processing   │◄──► [Comment DB]
│ ├─ Change Proposal      │     [CAG Updates]
│ └─ File-by-file TODO    │
└─────────┬───────────────┘
          │
          ▼ TODO List
┌─────────────────────────┐
│ GENERATE Workflow       │
│ ├─ Multi-agent team     │
│ ├─ Content generation   │
│ └─ [A2A] Back to PLAN   │◄──┐
└─────────┬───────────────┘   │
          │                   │
          ▼                   │
    [Output Files]      [Reject file]
     (DITA/MD)
```

---

## HITL Gates (All require mandatory comment)

| Gate | Location | Purpose |
|------|----------|---------|
| G1 | After Analysis | Approve understanding |
| G2 | After Change Proposal | Approve plan |
| G3 | Per-file planning | Approve each TODO |
| G4 | Per-file generation | Accept or reject to PLAN |

---

## MCP Tool Registry (Swappable)

| Tool Category | Current | Alternatives |
|---------------|---------|--------------|
| Embedding | Gemini v02 | OpenAI, Cohere |
| Chunking | Multi-strategy | Custom, Unstructured |
| VectorDB | Qdrant | pgvector, Weaviate |
| BM25 | Meilisearch | Typesense, OpenSearch |
| Rerank | Gemini | Cross-encoder |

---

## Key Principles

1. **Every approval = mandatory comment** → stored for prompt tuning
2. **MCP abstraction** → swap any component without touching agents
3. **A2A bridges** → workflows communicate, single-file rollback possible
4. **TODO-driven generation** → clear traceability from PLAN to output
5. **CAG evolution** → significant comments can update style context
