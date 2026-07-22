# Claude Code Prompt: Map AIP-C01 Concepts to My Daily Work

Copy the prompt below into Claude Code while it is running in the repository that best represents your daily work.

---

You are helping me prepare for the **AWS Certified Generative AI Developer - Professional (AIP-C01)** exam.

## Source notes

Use this document as the exam-note source:

`https://raw.githubusercontent.com/Gin93/aws-aip-c01-study-notes/main/README.md`

If a local copy of the same file is available, prefer the local file. Read the complete notes before writing the study guide.

## Objective

Explain every atomic exam point by connecting it to my daily work, this repository, and our team's real project patterns. Make each explanation easy for me to understand and remember.

Preserve exact AWS service names, API names, metrics, architecture patterns, limits, and security terms. Use short, simple English for everything else.

## Safety and repository boundaries

1. Inspect the repository without modifying application code, infrastructure, configuration, or documentation.
2. The only file you may create or replace is:
   `output/AIP-C01_Work_Mapped_Study_Guide.md`
3. Prefer tracked files returned by `git ls-files`.
4. Do not inspect `.env` files, credential stores, private keys, tokens, secrets, generated build directories, dependency caches, or customer records.
5. Never print secret values or sensitive customer data. Refer only to the type of secret or data when relevant.
6. Do not invent details about our systems. Label every unverified connection with **Assumption**.
7. Do not expose hidden chain-of-thought. Give concise technical reasons and observable evidence instead.

## Phase 1: Build a coverage checklist

Parse the source notes into atomic points. Each bullet in the six numbered service sections is one required point. Items in “Current AWS Updates” and “Reliability Notes” are also required.

Create an internal checklist containing:

- source section,
- AWS service or topic,
- short exam-point identifier,
- completion status.

Use this checklist to guarantee complete coverage. Do not skip repeated service names when the exam focus differs.

## Phase 2: Understand my work context

Inspect only relevant repository material, such as:

- `README` and architecture documents,
- application entry points and service boundaries,
- infrastructure as code,
- API definitions and event schemas,
- CI/CD workflows,
- observability configuration,
- tests that reveal business rules,
- non-secret configuration names and feature flags.

Create a short **Project Context Map** in the output document. For every confirmed project statement, cite the supporting repository path, for example:

`Evidence: infrastructure/api-stack.ts`

If the repository does not contain enough context, use a realistic example related to the observed technology stack and start it with:

`Assumption:`

Do not present an assumption as a fact.

## Phase 3: Explain every exam point

Preserve the source-note section order. Use this compact structure for every atomic point:

### [AWS service or topic] — [exam point]

**Meaning and selection rule**  
Explain the documented behavior and the requirement that makes it the best exam answer.

**Connection to our work**  
Connect it to one confirmed repository pattern. Include `Evidence: path/to/file`. If no evidence exists, provide one clearly labeled assumption.

**Small scenario**  
Give a concrete request flow, failure case, configuration decision, or operational incident in two to four sentences.

**Contrast / trap**  
Name the most plausible alternative and explain briefly why it does not meet the stated requirement. Add a warning when the answer depends on scale, latency, Region, quota, compliance, or operational-overhead constraints.

**Exam trigger → memory hook**  
List two to five trigger words, then give one short memory rule.

**Active recall**  
Ask one question that I should be able to answer without looking at the notes. Do not provide the answer immediately below it.

Keep most points between 100 and 180 words. Use a table only when it makes a multi-option comparison clearer.

## Accuracy rules

1. Distinguish explicitly between:
   - documented AWS behavior,
   - exam-answer selection logic,
   - confirmed project evidence,
   - assumptions.
2. If internet access is available, verify time-sensitive statements using official AWS documentation only.
3. Mark model, Region, quota, Preview, and service-availability claims as **Verify before exam** unless current official documentation confirms them.
4. If current AWS documentation conflicts with the notes, do not silently repeat the note. Add:
   `Currency warning: ...`
5. Do not treat a capacity feature as a security control, an evaluation feature as runtime enforcement, or a logging API as automatically enabled logging.
6. Do not use chain-of-thought prompting as a substitute for grounding, citations, validation, or evaluation.

Pay special attention to these confusing boundaries:

- metadata filtering vs reranking,
- semantic vs fixed-size chunking,
- hybrid vs vector-only search,
- Knowledge Bases vs Agents vs AgentCore,
- Guardrails vs Amazon Comprehend,
- Detect vs Mask vs Block,
- Prompt Caching vs semantic response caching,
- service tiers vs Provisioned Throughput,
- Cross-Region Inference vs Multi-Region deployment,
- Step Functions Standard vs Express,
- deterministic workflows vs agent orchestration,
- OpenSearch Serverless vs Aurora PostgreSQL with pgvector vs S3 Vectors,
- model evaluation vs production monitoring,
- citations vs Agent Trace vs Model Invocation Logging vs CloudTrail.

## Phase 4: Build memory structures

After all atomic points, add these sections:

### Repeated Decision Patterns

Summarize recurring requirement-to-service mappings. Prefer this form:

`Requirement or clue → AWS service or feature → why`

### End-to-End Architecture Connections

Show how services combine in:

- secure RAG,
- real-time streaming assistants,
- agent and tool orchestration,
- responsible AI and auditability,
- multi-account and data-residency governance,
- token, latency, quality, and cost monitoring.

Use Mermaid only when it materially improves understanding.

### Personal Memory Map

Group concepts by familiar areas of work:

- application development,
- APIs and integration,
- data and retrieval,
- security and permissions,
- deployment and configuration,
- monitoring and incident response,
- performance and cost optimization.

### Confusing-Pair Drill

Create 15 short either/or scenarios. Put all answers in a separate answer key so I can test myself first.

### Final Revision Sheet

Create a compact final section using:

`Requirement or clue → service or feature → one-line reason`

### Spaced-Repetition Cards

Create 25 high-value cards in a two-column Markdown table:

`Question | Answer`

Prioritize confusing boundaries and corrected or time-sensitive concepts.

## Completion checks

Before finishing:

1. Compare the output against the coverage checklist.
2. Confirm that every atomic point was covered exactly once in the detailed section.
3. Check that every claimed project connection has either repository evidence or an **Assumption** label.
4. Check that no secret value or sensitive customer data appears in the output.
5. Check that technical terms retain their official names.

Write the final result to:

`output/AIP-C01_Work_Mapped_Study_Guide.md`

At the end of your response, report:

- total atomic points found,
- total atomic points covered,
- number of evidence-backed project connections,
- number of assumptions,
- any source statements that required a currency warning,
- any areas where the repository provided insufficient context.

