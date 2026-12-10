# Transmute: plain-English answers for a driving-school group

> Source is private. This repository is the architecture, the decisions, and the reasoning behind them, written up for anyone evaluating the approach.

## Problem

A UAE driving-school group ran on spreadsheets and a reporting queue. Ops managers had questions like "How many customers registered via Instagram in Dubai versus Abu Dhabi?" and had to file a request with whoever owned the reporting pipeline to get an answer. Dashboards only answer the questions someone thought of in advance.

Getting a model to write SQL is the easy part. The real work is keeping it read-only, keeping customer PII away from the model, and having it ask when a question is vague instead of returning a confident wrong number.

## Approach

Transmute, a governed conversational-SQL engine, was tailored to the driving-school domain. The pipeline, safety layers, PII masking and auth stayed domain-agnostic. What changed was the data layer (customers, registrations, instructors, tests and payments) and a domain-knowledge block that defines derived metrics such as "at-risk student" and "yield rate", so the model doesn't need the SQL logic spelled out each time.

```mermaid
flowchart TB
    U(("Ops manager")) -->|"plain English"| FE["Frontend\nNext.js"]
    FE --> API["API\nFastAPI"]

    subgraph Discovery["Schema discovery"]
        Crawl["Auto-crawl\ntables, keys, sample values"] --> PII1["PII detection\nflag sensitive columns"]
    end

    subgraph Pipeline["Query pipeline"]
        direction LR
        Amb["Ambiguity check\nheuristic, then time-boxed LLM"] --> CR["Context router\nembed, search, FK expand"]
        CR --> Plan["Plan\ngenerate SQL, block write intent"]
        Plan --> Val["Validate\nkeyword guard, LIMIT 0 shadow run"]
        Val --> Exec["Execute\nread-only connection"]
        Exec --> Intro["Introspect\nsummarise"]
    end

    subgraph Agents["Enrollment intelligence"]
        direction LR
        Risk["Risk"] --- Eng["Engagement"] --- Ins["Insights"] --- NBA["Next best action"] --- Out["Outreach"]
    end

    API --> Pipeline
    API --> Agents
    Discovery -.->|"schema context"| CR
    Amb -->|"vague, or check fails"| Ask{{"Ask the user"}}
    Exec --> Mask["PII masking\nby type"] --> Intro
    Intro --> FE
    Pipeline --> DB[("BigQuery\nread-only")]

    classDef gate fill:#fbbc04,stroke:#e8a000,color:#1a1a1a
    class Val,Ask,Mask gate
```

## Key decisions

- **Three locks on writes.** Write or DDL intent is refused at planning, so a request like "delete every customer with an unpaid balance" never even produces SQL. A keyword guard checks again at validation. A read-only connection is the control that actually holds; the other two are defence in depth, not a substitute for it.
- **PII never reaches the model.** Results are masked after execution, by type (emails keep the first letter and domain, card numbers keep the last four digits), before the browser or the summarising step sees a single row. Sensitive columns are flagged at discovery from both their names and their sample values.
- **Ask, don't guess.** A free heuristic catches bare questions like "revenue". A time-boxed LLM check handles the rest and fails closed: if it times out, the question is treated as ambiguous.
- **Shadow execution first.** Every query runs with `LIMIT 0` before it runs for real, catching syntax and permission errors at zero cost.
- **Show the work.** Every answer comes with the SQL and a breakdown of its filters, joins and aggregation, plus a confidence score, so a human can check that the query matches the question.
- **Risk is a triage signal, not a trigger.** Five agents run in parallel (risk, engagement, insights, next best action and outreach), each behind its own circuit breaker. A deterministic scorer supplies hard signals such as missed sessions and outstanding balance. The risk score routes to a person; it never acts on its own.

## Result

Delivered as a **client demo** on Google Cloud. Ops managers asked questions in plain English and got answers with the query shown beside them, alongside two purpose-built dashboards: Operations Intelligence, and Customer Risk & Pass Prediction. The environment was fully torn down after the client call, with every billable API disabled and the project left as an empty shell.

## What I'd do next

Correctness on complex multi-table questions is probabilistic. Before production, I'd build a fixed bank of question-to-expected-SQL pairs, run it in CI, and grow it from answers an analyst has verified.

## Stack

`Python 3.12` · `FastAPI` (hexagonal architecture) · `Next.js 16` · `Gemini 2.5 Pro` · `Vertex AI embeddings` · `Firestore` · `BigQuery` · `Cloud Run` · `Cloud Tasks` · `Cloud KMS` · `Terraform`

## Demo

[Watch the end-to-end demo](https://www.youtube.com/watch?v=hxmI0X7lmkU)

---

Built by [Rakesh Singh](https://github.com/ralphsin) · [ralphsin@gmail.com](mailto:ralphsin@gmail.com)
