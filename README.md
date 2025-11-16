## 1. High-level Architecture

- **Entry:** Upload or paste a candidate resume.
- **ResumeParserAgent (tool)** — extracts structured profile (name, email, skills, years).
- **Session creation:** InMemorySessionService creates a session for the interview (supports pause/resume).
- **Parallel stage:** TechInterviewerAgent (loop agent) and HRInterviewerAgent run concurrently (A2A available).
- **ScoringAgent (sequential)** — aggregates results, computes final weighted score, persists to Memory Bank (SQLite).
- **EvaluatorAgent** — consumes A2A messages to evaluate fairness/inconsistency.
- **Memory Bank:** long-term persistence of candidate profiles + last interview.
- **Observability:** logging, tracing, simple metrics.
- **Context Engineering:** `compact_context()` demonstrates compaction strategy for long sessions.

Why multi-agent? Role separation enables specialized behavior, parallelism for faster throughput, loop behavior for dynamic interviews, and modular testability.
## 2. Agent Roles & Behaviors

- **ResumeParserAgent (Tool)**  
  - Input: raw resume text  
  - Output: parsed profile (name, email, skills, experience)  
  - Behavior: deterministic rule-based parsing (replaceable by NLP)

- **TechInterviewerAgent (Loop agent)**  
  - Inputs: parsed profile, optional candidate answers, session_id  
  - Behavior: asks up to N technical questions (tailored to skills), evaluates answers (simulated), supports pause/resume by writing events into session

- **HRInterviewerAgent (Parallel agent)**  
  - Inputs: profile, optional answers, session_id  
  - Behavior: asks behavioral questions, evaluates communication & culture fit

- **ScoringAgent (Sequential aggregator)**  
  - Inputs: outputs of Tech & HR agents + resume meta  
  - Behavior: computes weighted final score, stores in Memory Bank, publishes summary via A2A

- **EvaluatorAgent**  
  - Inputs: A2A inbox  
  - Behavior: checks for score mismatches or potential fairness issues and flags them

- **A2A Protocol**  
  - Agents exchange JSON messages using in-memory inbox queues (sender->receiver). This supports decoupled coordination, auditing, and later distributed A2A transport.
