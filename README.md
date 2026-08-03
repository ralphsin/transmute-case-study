# Transmute — governed conversational SQL

> Source is private. This repository is the architecture, the decisions, and the reasoning behind them, written up for anyone evaluating the approach.

## Problem

Text-to-SQL demos work on a five-table schema and fall apart on a real one. At 100+ tables, the hard part isn't generating plausible SQL — it's schema discovery at scale, join-path correctness, PII exposure, cost control, and knowing when the model is confident enough to trust versus when to say "ask a human." Most tools skip straight to generation and hope.

## Approach

A four-stage query pipeline sits behind a schema-aware discovery layer, with a hard boundary between "generate" and "execute" that the model never crosses unsupervised.

```mermaid
flowchart TB
    U(("User")) -->|"plain English"| FE["Frontend\nNext.js"]
    FE --> API["API\nFastAPI"]

    subgraph Discovery["Schema discovery (offline / scheduled)"]
        Crawl["Auto-crawl\ntables, keys, sample values"] --> Enrich["AI-enriched\ncolumn descriptions"]
        Enrich --> PII1["PII detection\nflag sensitive columns"]
    end

    subgraph Pipeline["Query pipeline"]
        direction LR
        CR["Context Router\nembed → vector search → FK expand"] --> Plan["Plan\ngenerate SQL"]
        Plan --> Val["Validate\nshadow execution, LIMIT 0"]
        Val --> Exec["Execute\nread-only"]
        Exec --> Intro["Introspect\nsummarize"]
    end

    API --> Pipeline
    Discovery -.->|"schema context"| CR
    Val -->|"fails closed"| Reject{{"Clarify instead of retry"}}
    Exec --> PII2["PII masking"] --> FE

    Pipeline --> DB[("Target DB\nBigQuery / Postgres / MySQL / SQL Server\nread-only credentials")]

    classDef gate fill:#fbbc04,stroke:#e8a000,color:#1a1a1a
    class Val,Reject gate
```

## Key decisions

- **Read-only by construction, not by convention.** The execution layer holds credentials that cannot INSERT, UPDATE, or DROP — there's no code path where a generated query could mutate data even if the model produced one.
- **Shadow execution before real execution.** Every generated query runs with `LIMIT 0` first. Syntax and permission errors are caught at zero cost before a single row is scanned.
- **Confidence-gated retry, not blind retry.** A low-confidence generation asks the user for clarification instead of silently retrying at the model's (and the user's) expense.
- **Graph-enhanced retrieval.** The context router traverses foreign keys to pull in join tables the user's question implied but didn't name — this alone accounted for the largest class of query failures before it was added.
- **Cost is a gate, not a dashboard.** Allow/warn/block decisions happen before an expensive query runs, not after the bill arrives.
- **PII masking is structural.** Sensitive columns are flagged at discovery time and masked before results reach the frontend or the LLM — not filtered after the fact.

## Result

**In production** at a global home-furnishings retailer. A pipeline that turns a 100+ table production schema into a conversational interface non-technical users can query directly, while keeping every query auditable, every mutation impossible, and every cost bounded before execution — not after.

## Stack

`Python 3.12` · `FastAPI` (hexagonal architecture) · `Next.js 16` · `Gemini 2.5 Pro` · `Firestore` · `BigQuery` · `Cloud Run` · `Cloud Tasks` · `Terraform`

---

Built by [Rakesh Singh](https://github.com/ralphsin) · [ralphsin@gmail.com](mailto:ralphsin@gmail.com)
