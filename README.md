# Designing an MCP Tool Server for a Non-Technical Team

How I built and run a Model Context Protocol server with **99 tools** over AWS Athena and S3, so an
advertising team with no SQL could read and change live campaigns in plain English — at **1,500+ tool
calls a day** across ~61 accounts.

> This is a design write-up. The implementation belongs to my employer and is not published here.
>
> ---
>
> ## The problem
>
> An operations team of ~15 people needed answers from a data lake they couldn't query, and needed to act on
> those answers in a system with destructive write APIs. The options were both bad:
>
> - **Dashboards** — fast, but every new question needs an engineer.
> - - **Direct SQL access** — flexible, but nobody on the team writes SQL, and the ad APIs can spend real money.
>  
>   - An LLM with tools sits between the two. The hard parts aren't the model; they're **cost, latency, blast
>  
>   - radius and trust.**
>  
> - ## Architecture
>
> ```
  Chat client (MCP)
          │
                  ▼
                    ┌─────────────────────┐
                      │  MCP server         │  Python / FastMCP
                        │  99 tools           │
                          │  ├─ auth (OAuth2.1) │  PKCE · DCR (RFC 7591) · RS256 JWT + JWKS
                            │  ├─ RBAC            │  scoped per client × marketplace × tool
                              │  ├─ read tools      │──► Athena ──► S3 (partitioned Parquet)
                                │  └─ write tools     │──► staged → preview → confirm → audit log
                                  └─────────────────────┘
                                  ```

                                  ## Four decisions that mattered

                                  ### 1. Payload profiling, not bigger context

                                  The naive version returned whole result sets. Measured over a week of real calls:

                                  | | Before | After |
                                  |---|---|---|
                                  | Response payload | 264 MB | **1.1 MB** (−99.6%) |
                                  | LLM tokens | 66 M | **270 K** |

                                  What did it: capping rows by default, summarising server-side instead of shipping raw rows, returning
                                  column subsets per tool rather than `SELECT *`, and making "give me everything" an explicit, named choice.

                                  **Lesson:** the token bill is an API design problem, not a model problem.

                                  ### 2. Every write is staged

                                  No tool mutates live state on first call. A write produces a **changeset**: the server computes the diff,
                                  returns it for display, and only a second call with the same arguments plus an explicit confirmation flag
                                  applies it. Everything lands in an audit log keyed to the user.

                                  This is what made it safe enough to hand to non-engineers. The LLM can be confidently wrong; the system
                                  still asks a human first.

                                  ### 3. Its own authorisation server

                                  Rather than bolt on API keys, the server runs OAuth 2.1 properly: PKCE, dynamic client registration
                                  (RFC 7591), RS256 JWTs with a JWKS endpoint, rotating refresh tokens and revocation — plus TOTP login and
                                  role-based access scoped per client, per marketplace and per tool.

                                  A user who can read one account's reports cannot write to another's campaigns, and the token proves it.

                                  ### 4. Tool granularity is a UX decision

                                  99 tools is a lot. The alternative — a handful of general tools with big parameter objects — tested worse:
                                  the model picked wrong arguments and failures were hard to diagnose. Narrow, well-named tools with small
                                  signatures make the model's job closer to lookup than reasoning.

                                  A routing table in the server instructions ("for spend by day use X; for account totals use Y") removed
                                  most remaining mis-selection.

                                  ## Testing

                                  **136 regression tests.** Tool-contract tests (shape and types of every response), golden-file tests for
                                  summarisation, and permission tests asserting that each role can reach exactly the tools it should.

                                  LLM behaviour is non-deterministic; the surface it talks to must not be.

                                  ## What I would do differently

                                  - **Measure token cost per tool from day one.** I found the 264 MB problem by profiling after launch; the
                                    instrumentation should have been there from the first call.
                                    - **Version the tool schema explicitly.** Renaming a tool breaks saved client configurations in ways that
                                      look like model errors.
                                      - **Budget per conversation, not per call.** A cap on total tokens in one session would have caught two
                                        runaway loops earlier than an alert did.

                                        ## Stack

                                        Python · FastMCP · AWS Athena · S3 + Parquet (PyArrow) · OAuth 2.1 (PKCE, DCR, JWT/JWKS) · TOTP · FastAPI
                                        admin console · SQLite · pytest
                                        
