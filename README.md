---
title: AWS AIP-C01 Study Notes
exam: AWS Certified Generative AI Developer - Professional (AIP-C01)
language: English
format: AI-friendly atomic Markdown
last_reviewed: 2026-07-22
status: Independent study notes; not an official AWS question bank
---

# AWS AIP-C01 Study Notes

These notes distill recurring concepts from 97 third-party practice questions. They do not reproduce the original questions or answer choices. Treat every bullet as an independent study unit.

## How an AI assistant should use this file

- Preserve exact AWS service names, API names, metrics, and limits.
- Separate documented AWS behavior from exam-selection heuristics and project-specific examples.
- Verify model, Region, quota, Preview, and service-availability claims against current AWS documentation.
- Do not infer that a service is always the best choice; evaluate latency, scale, cost, compliance, and operational-overhead constraints.
- Never treat these notes as leaked or official exam content.

## High-Frequency Decision Rules

- RAG tuning: **semantic chunking** → **metadata filtering** → **hybrid search** → **reranking** → **query decomposition**.
- Safety: **Guardrails** + **grounding** + automated evaluation + targeted human review.
- Repeated requests: **Prompt Caching**; low latency: **latency-optimized inference**; stable throughput: **Provisioned Throughput**.
- Streaming: Bedrock response stream + **WebSocket** or **Lambda Response Streaming**.
- Dynamic model switching and A/B tests: **AWS AppConfig** + **Feature Flags**.
- Data residency covers ingress, inference, vector stores, knowledge bases, and human reviewers.
- Large vector workloads: **OpenSearch Serverless**; relational/smaller workloads: **Aurora pgvector**.
- Audit chain: **Invocation Logs** + **Agent Trace** + **CloudTrail** + review decisions.

## Current AWS Updates Missing or Underrepresented in the Source Notes

- **CountTokens:** Use the free, model-specific Bedrock API to estimate input tokens for supported models. Some Claude models offered only through cross-Region inference use the `bedrock-mantle` `count_tokens` endpoint.
- **Bedrock service tiers:** Distinguish **Standard**, **Priority**, **Flex**, and **Reserved** tiers from **Provisioned Throughput**.
- **Agentic retrieval:** `AgenticRetrieveStream` can decompose complex questions, retrieve iteratively from managed Knowledge Bases, expand full documents, and stream citations and trace events.
- **S3 Vectors:** A cost-oriented vector store with filterable metadata. Its Bedrock Knowledge Bases integration supports semantic search, not hybrid search.
- **Model Invocation Logging:** It is disabled by default and must be configured separately. Calling `Converse` does not enable logging.
- **Guardrail streaming:** Synchronous mode scans before delivery. Asynchronous mode reduces latency but may expose inappropriate chunks before intervention and does not support sensitive-information masking.
- **Streaming retries:** `InvokeModelWithResponseStream` does not expose a resume token or offset. Retrying creates a new request.
- **Cross-Region Inference:** Invoke an inference profile ID or ARN. SCPs must allow every possible destination Region in that profile.

## 1. Core Amazon Bedrock Capabilities

- **Bedrock Knowledge Bases:** Use **RAG** to ground responses in authoritative data. `RetrieveAndGenerate` and its streaming form can return answers with **source citations**.
- **Bedrock Knowledge Bases:** Use **semantic chunking** for long documents and retrieve only relevant chunks to avoid context-window overflow and broken semantic boundaries.
- **Bedrock Knowledge Bases:** Apply **metadata filtering** by date, document type, department, or other attributes to reduce irrelevant candidates and latency.
- **Bedrock Knowledge Bases:** Enable **Query Decomposition** for complex domain questions. Use a **Bedrock Reranker** when initial results are semantically similar but contextually weak.
- **Graph RAG + Neptune Analytics:** Best for highly connected entities, indirect relationships, and **multi-hop queries** that ordinary vector retrieval may miss.
- **Bedrock Guardrails:** **Content Filters** address harmful content and prompt injection; **Denied Topics** enforce business restrictions; **Word Filters** block explicit terms.
- **Bedrock Guardrails:** A **Sensitive Information Policy** can mask or block PII. Input and output policies, actions, and blocked messages can be configured separately.
- **Bedrock Guardrails:** **Contextual Grounding** detects unsupported content and hallucinations. `detect` flags content; `block` prevents delivery.
- **Bedrock Guardrails:** A **Guardrail Profile** supports cross-Region guardrail inference. IAM or SCP conditions can require a specific **Guardrail ID**.
- **Bedrock Prompt Management:** Centrally manage prompt templates, variables, variants, versions, and inference parameters. Use CI/CD or an external workflow when formal approval gates are required.
- **Bedrock Flows:** Low-operations orchestration for prompt, model, and knowledge-base nodes; useful for **prompt chains**, structured processing, and query decomposition.
- **Bedrock Agents:** A Knowledge Base supplies facts; an **Action Group** invokes business APIs. Enable **Trace Events** for reasoning and tool-call auditability.
- **Bedrock Multi-Agent:** A **Supervisor Agent** classifies intent and routes requests to specialized **Collaborator Agents** with isolated knowledge bases.
- **Bedrock AgentCore:** Managed memory, session state, identity, event handling, and observability reduce custom agent infrastructure.
- **Bedrock Model Evaluation:** Compare models, prompts, and chunking strategies with custom S3 datasets. Know **BERTScore**, **RWK**, **Precision@K**, and hallucination metrics.
- **LLM-as-a-Judge:** Automate evaluation at scale; route edge cases, low-confidence responses, and high-risk interactions to targeted human review.
- **Intelligent Prompt Routing:** Automatically select smaller or larger models by request complexity to balance cost, latency, and answer quality.
- **Bedrock Converse API:** Provides a consistent interface across models. Pass prior turns in the `messages` array to maintain multi-turn context.
- **Bedrock Streaming:** Use `InvokeModelWithResponseStream` with API Gateway WebSocket or Lambda Response Streaming for incremental display.
- **Bedrock Performance:** Set `PerformanceConfigLatency=optimized` for lower latency. Use **Prompt Caching** when requests share repeated context.
- **Provisioned Throughput:** Use for stable, high-volume demand. Invocation must use the **Provisioned Model ARN** returned by `CreateProvisionedModelThroughput`.
- **Cross-Region Inference:** Geographic **Inference Profiles** provide load distribution and resilience. IAM/SCP policies must allow the profile and every possible destination model Region.
- **Custom Model Import:** Imports SageMaker models into Bedrock. Surround imported models with input validation, Guardrails, grounding, and hallucination controls.

## 2. Retrieval, Vector Databases, and Data Governance

- **OpenSearch Service / Serverless:** Large-scale vector search, k-NN, and metadata filters. **Serverless** is the low-operations choice for very large, real-time RAG workloads.
- **OpenSearch Hybrid Search:** Combines vector and keyword search to preserve semantics and exact terminology, especially for legal, medical, acronym-heavy, and regulatory content.
- **OpenSearch + Reranker:** **Hybrid Search** recalls candidates; a Bedrock reranker reorders them by contextual relevance for higher final precision.
- **Aurora PostgreSQL Serverless + pgvector:** Use when relational data, SQL, joins, and transactions are primary requirements and vector search is part of the same PostgreSQL workload. Do not memorize a fixed document-count threshold.
- **Amazon MemoryDB:** For a small proprietary dataset with few indexes and high accuracy requirements, use a **Flat index**.
- **Amazon Titan Embeddings:** Documents and queries must use the **same embedding model** for meaningful similarity comparisons.
- **Amazon S3:** Stores RAG content, evaluation datasets, invocation logs, and large workflow outputs. Object tags and metadata support classification and retrieval filters.
- **S3 + Step Functions:** When state data exceeds **256 KB**, store payloads in S3 and pass only URIs. Use `ResultPath`/`ResultSelector` to shape references.
- **AWS Glue:** Crawlers build the Data Catalog; ETL performs cleansing and custom chunking; **Glue Data Quality** validates and monitors quality.
- **AWS Lake Formation:** **LF-Tags** provide cross-account table- and column-level permissions. Combine with IAM roles so models see only authorized, redacted subsets.
- **Amazon Macie:** Discovers and classifies sensitive data. S3 Object Lock and Region-specific bucket policies support immutable retention and residency controls.

## 3. Orchestration, APIs, and Reliability

- **AWS Step Functions:** A **Parallel State** runs analyses concurrently. **Retry/Catch** handles agent or service failures and graceful degradation.
- **Step Functions Human Approval:** `waitForTaskToken` pauses execution; Lambda calls `SendTaskSuccess` after review; persist the decision in DynamoDB.
- **Standard vs Express:** **Standard**: long-running workflows, human callbacks, complete history. **Express**: short, high-frequency, event-driven processing.
- **AWS AppConfig:** Switch models and parameters at runtime. Use **Feature Flags** for A/B tests, JSON Schema validation, safe rollout, and rollback.
- **Amazon API Gateway:** WebSocket supports bidirectional streaming. HTTP/REST APIs with Lambda expose Bedrock or MCP services.
- **AWS Lambda:** Use for custom routing and light preprocessing. Prefer Bedrock **CountTokens** for supported models instead of maintaining model-specific tokenizers. At scale, watch timeouts, concurrency, and downstream model quotas.
- **Reliability Patterns:** Use **exponential backoff with jitter** and a **circuit breaker** for sustained failures. A failed Bedrock response stream has no resume cursor; a retry is a new request, so design for idempotency, deduplication, and incomplete-output handling.
- **AWS X-Ray:** Provides distributed tracing. Add **annotations** for model and request type to isolate latency contributors.
- **MCP on Lambda:** API Gateway HTTP API + **Streamable HTTP** + Cognito OAuth 2.1; or Function URL + **SigV4/IAM**.
- **AWS Amplify AI Kit:** For long-running React/AppSync generation, managed streaming improves timeout behavior and time to first token.

## 4. Security, Governance, and Observability

- **Amazon CloudWatch:** Know **Invocations**, **InputTokenCount**, **OutputTokenCount**, **InvocationLatency**, and **InvocationThrottles**.
- **CloudWatch Anomaly Detection:** Automatically adapts baselines to detect unusual token use, cost, latency, and tool-specific patterns.
- **CloudWatch Logs Insights:** Analyze Bedrock Invocation Logs and attribute token usage by model, application, user segment, or tool.
- **CloudWatch Composite Alarm:** Correlate technical and business metrics; use SNS to notify stakeholders automatically.
- **AWS CloudTrail / CloudTrail Lake:** Audit prompt management, data access, S3 objects, KMS, and model-management activity; centralize long-term audit queries.
- **AWS IAM:** Apply least privilege, **ABAC**, model/guardrail condition keys, and an **Interface VPC Endpoint** for private Bedrock access.
- **AWS Organizations SCP:** Restrict Regions and approved models, and require a guardrail. Use CloudFormation StackSets to deploy consistent guardrails across accounts.
- **AWS Control Tower:** Landing Zone + SCP establishes multi-account Region governance and residency. CRI still requires permissions for valid destination Regions.
- **CloudFormation Guard:** Validate IaC policy in CI/CD and standardize security, observability, and RAG components across teams.
- **Amazon DynamoDB:** Store sessions, token costs, audit records, and human decisions. Use on-demand capacity, server-side encryption, and **TTL**.

## 5. Supporting AI Services

- **SageMaker Clarify:** Measures demographic bias and fairness; publish metrics to CloudWatch and alert on thresholds. AWS announced that new-customer access closes on 2026-07-30; existing customers can continue using it.
- **SageMaker AI / Pipelines:** Custom model hosting and hybrid deployment; new S3 data can trigger automated retraining, evaluation, and redeployment.
- **Amazon A2I:** Routes low-confidence, high-risk, or regulation-sensitive results to **human review**.
- **Amazon Textract:** Extracts structured data from scanned documents; send low-confidence pages to A2I.
- **Amazon Comprehend:** Use Comprehend for independent text analysis such as PII, entities, sentiment, and toxicity. Prefer Bedrock Guardrails for GenAI input/output enforcement. Comprehend Prompt Safety Classification is not available to new customers.
- **Amazon Rekognition:** Moderates uploaded image and video content.
- **Amazon Transcribe:** **Streaming + Partial Results** supports live speech; S3/EventBridge can trigger asynchronous recording analysis.
- **Amazon Q Business:** Data-source ACLs map to IAM Identity Center groups so retrieval preserves enterprise authorization.
- **Amazon Q Developer:** **Customizations** inject internal libraries, coding standards, and approved examples without per-project edits.

## 6. Cross-Service Exam Principles

- **Prompt Engineering:** Use structured output, parameterized templates, and stepwise fact verification. Version prompts with automated regression tests and measurable metrics.
- **Responsible AI:** Combine **Guardrails + Grounding + Automated Evaluation + Targeted Human Review** as defense in depth.
- **Data Residency:** Data, vector stores, knowledge bases, inference, and reviewers must all stay within approved geography; restricting only the API entry Region is insufficient.
- **Capacity Selection:** Variable traffic: **on-demand + CRI**. Stable high throughput: **Provisioned Throughput**. Repeated context: **Prompt Caching**.
- **Auditability:** Retain model invocation logs, Agent Trace, data-access logs, and human decisions with an explicit retention period.

## Reliability Notes

- Statements in practice questions can be time-sensitive, requirement-specific, or incorrect. Prefer current AWS documentation for implementation decisions.
- **Provisioned Throughput** is purchased capacity expressed in Model Units; do not assume a native automatic-scaling policy unless current documentation explicitly supports it.
- **SageMaker Clarify** remains conceptually relevant for bias and explainability, but AWS announced that new-customer access closes on 2026-07-30.
- **Amazon Comprehend Prompt Safety Classification** is not available to new customers; use **Bedrock Guardrails** for new GenAI safety designs.
- Chain-of-thought prompting is not a substitute for grounding, citations, validation, or evaluation, and applications should not request or store hidden reasoning traces.

## Source and Publication Note

- Atomic study points: **68**
- Source type: user-supplied third-party practice-question summary.
- This public document intentionally excludes complete questions, answer options, screenshots, and source PDFs.
- Verify all time-sensitive details against the official AWS AIP-C01 exam guide and AWS service documentation.
