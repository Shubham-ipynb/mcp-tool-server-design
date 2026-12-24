# Designing an MCP Tool Server for a Non-Technical Team

![tools](https://img.shields.io/badge/tools-99-0A66C2)
![calls per day](https://img.shields.io/badge/tool%20calls%2Fday-1%2C500%2B-0A66C2)
![payload](https://img.shields.io/badge/payload-264%20MB%20%E2%86%92%201.1%20MB-2EA44F)
![tokens](https://img.shields.io/badge/tokens-66M%20%E2%86%92%20270K-2EA44F)
![tests](https://img.shields.io/badge/regression%20tests-136-555)
![python](https://img.shields.io/badge/Python-FastMCP-3776AB?logo=python&logoColor=white)
![aws](https://img.shields.io/badge/AWS-Athena%20%7C%20S3-FF9900?logo=amazonaws&logoColor=white)

How I built and run a Model Context Protocol server with **99 tools** over AWS Athena and S3, so an
advertising team with no SQL could read and change live campaigns in plain English — at **1,500+ tool
calls a day** across ~61 accounts.

> Design write-up. The implementation belongs to my employer and is not published here.

---

## Results

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Response payload (per week of real calls) | 264 MB | **1.1 MB** | **−99.6%** |
| LLM tokens consumed | 66,000,000 | **270,000** | **−99.6%** |
| Tools exposed | — | 99 | — |
| Tool calls served per day | — | 1,500+ | — |
| Client accounts reachable | — | ~61 | — |
| Regression tests | 0 | 136 | — |

---

## The problem

An operations team of ~15 people needed answers from a data lake they could not query, and needed to act on
those answers in a system with destructive write APIs. Both obvious options were bad:

- **Dashboards** are fast, but every new question needs an engineer.
- **Direct SQL access** is flexible, but nobody on the team writes SQL, and the ad APIs spend real money.

An LLM with tools sits between the two. The hard parts are not the model. They are **cost, latency, blast
radius and trust.**

## Architecture

```mermaid
flowchart TD
    U["Ads team<br/>(natural language)"] --> MCP

    subgraph MCP["MCP server - Python / FastMCP"]
        AUTH["OAuth 2.1 authorisation server<br/>PKCE - RFC 7591 DCR - RS256 JWT + JWKS<br/>TOTP - rotating refresh tokens"]
        RBAC["RBAC<br/>scoped per client x marketplace x tool"]
        READ["Read tools<br/>profiled + row-capped responses"]
        WRITE["Write tools<br/>stage, never apply directly"]
    end

    AUTH --> RBAC --> READ & WRITE
    READ --> ATH[("AWS Athena")]
    ATH --> S3[("S3<br/>partitioned Parquet")]
    WRITE --> CS["Changeset<br/>diff computed"]
    CS --> PRE["Preview shown to human"]
    PRE --> CONF{"Explicit<br/>confirm?"}
    CONF -- "no" --> DROP["Discarded"]
    CONF -- "yes" --> APPLY["Applied to live API"]
    APPLY --> LOG[("Audit log<br/>keyed to user")]
```

---

## Four decisions that mattered

### 1. Payload profiling, not a bigger context window

The naive version returned whole result sets. Measured over a week of real traffic, the fix was not a
better model — it was API design:

- cap rows by default
- summarise server-side instead of shipping raw rows
- return column subsets per tool rather than `SELECT *`
- make "give me everything" an explicit, named choice

> **Lesson:** the token bill is an API design problem, not a model problem.

### 2. Every write is staged

No tool mutates live state on first call. A write produces a **changeset**: the server computes the diff,
returns it for display, and only a second call with the same arguments plus an explicit confirmation flag
applies it. Everything lands in an audit log keyed to the user.

This is what made it safe enough to hand to non-engineers. The LLM can be confidently wrong; the system
still asks a human first.

### 3. Its own authorisation server

Rather than bolt on API keys, the server runs OAuth 2.1 properly: PKCE, dynamic client registration
(RFC 7591), RS256 JWTs with a JWKS endpoint, rotating refresh tokens and revocation, plus TOTP login and
role-based access scoped per client, per marketplace and per tool.

A user who can read one account's reports cannot write to another's campaigns, and the token proves it.

### 4. Tool granularity is a UX decision

99 tools is a lot. The alternative — a handful of general tools with large parameter objects — tested
worse: the model picked wrong arguments and failures were hard to diagnose. Narrow, well-named tools with
small signatures make the model's job closer to lookup than reasoning.

A routing table in the server instructions ("for spend by day use X, for account totals use Y") removed
most of the remaining mis-selection.

---

## Testing

**136 regression tests**: tool-contract tests (shape and types of every response), golden-file tests for
summarisation, and permission tests asserting that each role reaches exactly the tools it should.

LLM behaviour is non-deterministic. The surface it talks to must not be.

## What I would do differently

- **Measure token cost per tool from day one.** I found the 264 MB problem by profiling after launch. That
  instrumentation should have existed from the first call.
- **Version the tool schema explicitly.** Renaming a tool breaks saved client configurations in ways that
  look like model errors.
- **Budget per conversation, not per call.** A cap on total tokens in one session would have caught two
  runaway loops earlier than an alert did.

## Stack

`Python` `FastMCP` `AWS Athena` `S3 + Parquet (PyArrow)` `OAuth 2.1 (PKCE, DCR, JWT/JWKS)` `TOTP`
`FastAPI` `SQLite` `pytest`
