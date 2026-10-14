# AI Integration Security Assessment Framework

A practitioner-oriented framework for conducting technical security assessments before any AI, ML, LLM, or Agentic AI integration is approved in an enterprise environment. Designed for security analysts and consultants who receive requests to review, approve, or deny AI tool adoptions.

## Why AI Integration Assessments Differ from Traditional Reviews

Traditional vendor and application risk reviews assume deterministic software behavior, well-defined data flows, and static permission models. AI integrations break every one of these assumptions:

- **Non-deterministic behavior.** The same input can produce different outputs across invocations. Traditional testing (fixed input, expected output) cannot fully validate AI system behavior. Model updates by the provider silently change application behavior without any code change on your side.
- **Prompt injection as a new attack class.** AI systems that process natural language accept instructions and data through the same channel. An attacker who controls any part of the input — a support ticket, an email body, a database record, a web page — can alter the system's behavior. This has no equivalent in traditional application security.
- **Tool-use and action authority.** Modern AI integrations don't just generate text — they call APIs, execute code, query databases, send emails, and modify infrastructure. The security question shifts from "what can the AI say?" to "what can the AI do?" A misconfigured tool binding is functionally equivalent to granting an unpredictable agent elevated privileges.
- **Compounding multi-server risk.** Each additional tool or MCP server connected to an AI system multiplies the attack surface. Research demonstrates that vulnerability probability compounds: three MCP servers with independent 9% vulnerability rates yield ~25% compound probability. Enterprise deployments routinely connect five or more.
- **Shadow AI.** Employees adopt AI tools faster than security teams can review them. Personal accounts, browser extensions, and local model deployments create unmonitored data flows that bypass every control in the stack. By the time a formal integration request arrives, unauthorized usage may already be in production.

## Assessment Foundation — Referenced Frameworks

This framework draws from and maps to the following standards:

### OWASP Top 10 for LLM Applications (2025)

Covers the ten most critical security risks in applications that use large language models. Risk codes LLM01 through LLM10 address prompt injection, insecure output handling, training data poisoning, model denial of service, supply chain vulnerabilities, sensitive information disclosure, insecure plugin/tool design, excessive agency, overreliance, and model theft.

Reference: https://genai.owasp.org/llm-top-10/

### OWASP Top 10 for Agentic Applications (ASI01-ASI10)

Targets the specific risks introduced when LLMs gain tool access and autonomous decision-making capability. Risk codes ASI-01 through ASI-10 address excessive agency, inadequate sandboxing, missing human-in-the-loop, insecure inter-agent communication, cross-context information leakage, unrestricted resource access, output integrity failures, missing audit trails, insufficient access controls, and inadequate error handling.

Reference: https://genai.owasp.org/agentic-ai/

### OWASP Agentic Skills Top 10 (AST10)

Focuses on skill-level vulnerabilities in agentic systems — the individual capabilities (tools, functions, plugins) that agents invoke. Covers skill injection, skill confusion, over-privileged skills, unvalidated skill outputs, skill chaining abuse, shadow skills, skill configuration drift, insecure skill storage, missing skill boundaries, and skill supply chain attacks.

### OWASP ML Top 10

Addresses machine learning-specific risks including adversarial attacks, data poisoning, model inversion, membership inference, model theft, AI supply chain attacks, transfer learning attacks, model skewing, output integrity attacks, and neural net reprogramming.

Reference: https://owasp.org/www-project-machine-learning-security-top-10/

### Google SAIF (Secure AI Framework)

Google's conceptual framework for securing AI systems, organized around six core elements: expanding strong security foundations to the AI ecosystem, extending detection and response to AI-related threats, automating defenses, harmonizing platform-level controls, adapting controls for AI-specific threats, and contextualizing AI system risks in surrounding business processes.

Reference: https://safety.google/cybersecurity-advancements/saif/

### NIST AI Risk Management Framework (AI RMF)

Provides structured guidance for managing AI risks across the lifecycle. Organized into four functions: Govern (policies, roles, culture), Map (context, risk identification), Measure (assessment, tracking), and Manage (response, monitoring). NIST AI 100-1 is the primary document; the companion Generative AI Profile (NIST AI 600-1) extends it with LLM-specific risks.

Reference: https://www.nist.gov/artificial-intelligence/executive-order-safe-secure-and-trustworthy-artificial-intelligence

### CSA MAESTRO (7-Layer Threat Model for Agentic AI)

Cloud Security Alliance's threat model that decomposes agentic AI systems into seven layers: Foundation Model, Data/Context, Agent Framework, Tool Integration, Deployment Infrastructure, Observability/Audit, and Governance. Each layer has distinct threat categories, attack surfaces, and control requirements.

### EU AI Act Risk Classification

The EU AI Act classifies AI systems into four risk tiers — Unacceptable (prohibited), High-Risk (regulated with conformity assessments), Limited Risk (transparency obligations), and Minimal Risk (voluntary codes). Integration assessments must determine which tier applies, as High-Risk deployments require technical documentation, risk management systems, data governance, human oversight, and conformity assessment before deployment.

## Integration Category to Framework Mapping

| Category | Primary Frameworks | Key Risk Codes |
|----------|-------------------|----------------|
| [01 - LLM API Integrations](01-llm-api-integrations/) | OWASP LLM Top 10, NIST AI RMF, Google SAIF | LLM01, LLM02, LLM06, LLM07 |
| [02 - MCP Server Integrations](02-mcp-server-integrations/) | OWASP Agentic Top 10, OWASP AST10, CSA MAESTRO | ASI-01, ASI-06, ASI-09, AST-01 |
| [03 - Agentic AI Deployments](03-agentic-ai-deployments/) | OWASP Agentic Top 10, OWASP LLM Top 10, CSA MAESTRO | ASI-01, ASI-02, ASI-03, ASI-08 |
| [04 - Browser AI Agents](04-browser-ai-agents/) | OWASP Agentic Top 10, OWASP LLM Top 10, EU AI Act | ASI-01, ASI-02, ASI-05, LLM01 |
| [05 - RAG and Knowledge Base](05-rag-and-knowledge-base/) | OWASP LLM Top 10, OWASP ML Top 10, NIST AI RMF | LLM01, LLM02, LLM06, LLM08 |
| [06 - AI in CI/CD Pipelines](06-ai-in-cicd-pipelines/) | OWASP LLM Top 10, OWASP Agentic Top 10, NIST AI RMF | LLM05, LLM07, ASI-01, ASI-09 |
| [07 - Multi-Agent Systems](07-multi-agent-systems/) | OWASP Agentic Top 10, CSA MAESTRO, OWASP AST10 | ASI-04, ASI-05, ASI-08, ASI-10 |
| [08 - Shadow AI Discovery](08-shadow-ai-discovery/) | NIST AI RMF, EU AI Act, Google SAIF | LLM06, LLM05, NIST Map/Govern |
| [09 - AI with Privileged Access](09-ai-with-privileged-access/) | OWASP Agentic Top 10, CSA MAESTRO, EU AI Act | ASI-01, ASI-06, ASI-03, ASI-09 |

## Assessment Categories

| # | Category | Description |
|---|----------|-------------|
| 01 | [LLM API Integrations](01-llm-api-integrations/) | Internal applications calling LLM APIs for text processing |
| 02 | [MCP Server Integrations](02-mcp-server-integrations/) | MCP server deployments exposing tools and data to AI |
| 03 | [Agentic AI Deployments](03-agentic-ai-deployments/) | Autonomous agents with tool access and decision authority |
| 04 | [Browser AI Agents](04-browser-ai-agents/) | Browser automation, computer use, and UI-driven AI agents |
| 05 | [RAG and Knowledge Base](05-rag-and-knowledge-base/) | RAG pipelines, vector databases, and KB-connected AI |
| 06 | [AI in CI/CD Pipelines](06-ai-in-cicd-pipelines/) | Code review agents and AI in build/deploy pipelines |
| 07 | [Multi-Agent Systems](07-multi-agent-systems/) | Orchestrated multi-agent workflows with inter-agent communication |
| 08 | [Shadow AI Discovery](08-shadow-ai-discovery/) | Detecting and assessing unauthorized AI tool usage |
| 09 | [AI with Privileged Access](09-ai-with-privileged-access/) | AI connected to email, IAM, firewall, EDR, and other privileged systems |

## How to Use This Framework

1. **Identify the integration category.** Match the incoming request to one or more categories above. Most real-world requests span multiple categories (e.g., an agentic deployment with MCP servers and privileged access hits 02, 03, and 09).
2. **Work through the threat model.** Understand the specific attack surfaces before reaching for the checklist.
3. **Execute the technical checklist.** Each check requires specific evidence — not a verbal assurance from the requester.
4. **Review the hypothetical scenario.** Compare the integration request against the example to calibrate your review depth.
5. **Apply red team considerations.** If the integration is approved, these inform the ongoing security testing program.
6. **Enforce controls.** MUST controls are blocking. SHOULD controls require documented risk acceptance from an appropriate authority if skipped.
7. **Document the regulatory position.** Determine EU AI Act tier, GDPR/DSGVO obligations, and NIS2 applicability before sign-off.
