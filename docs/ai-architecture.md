# AI Architecture and Cost Management

## Goals

The AI system should produce high quality knowledge updates and learning resources while keeping recurring costs predictable and low. Local processing should handle routine technical work. Cloud AI should be used selectively for tasks that genuinely require language understanding, synthesis, research or generation.

The design must support user supplied API keys, multiple providers and models, automatic model selection, transparent usage tracking and configurable spending controls. Provider and model choices must remain replaceable without redesigning the rest of the application.

## Provider accounts and user supplied API keys

The application must support Bring Your Own API Key (BYOK). Users can configure their own accounts with supported AI providers and supply their API keys in Settings. The application uses those credentials to access the providers directly. Provider usage is billed by the provider to the user's account. A ChatGPT subscription must not be represented as including API credits.

The provider integration layer should be extensible. Initial provider targets are:

- OpenAI
- Anthropic
- Google Gemini
- OpenRouter, for access to models from multiple providers through one API

Additional providers and compatible self hosted endpoints may be added later. Provider support must be implemented through adapters behind a common internal interface. The rest of KnowledgeBase should not depend on provider specific request formats.

API keys and other credentials must be stored securely using the operating system's credential storage where available, such as Windows Credential Manager. Never store secrets in source code, the graph or operational databases as plain text, ordinary logs, Git repositories, exported presentations or browser code. Do not send credentials to a model. Provide actions to test, replace and revoke configured credentials, and clearly show which provider account will be charged.

## Automatic model routing

Use a central model router rather than hard coding one model for the entire application. For each AI task, the router evaluates:

1. Task type and required capabilities.
2. Estimated complexity and quality requirements.
3. Available providers, models and configured credentials.
4. Model capabilities, including context length, structured output, vision or coding support where required.
5. Estimated input and output token usage and current provider pricing.
6. User preferences, spending limits and provider availability.

The router selects the lowest cost model that is suitable for the task, not simply the cheapest model available. If no configured model meets the task requirements or spending policy, the task should pause with a clear explanation rather than silently using an unsuitable model or an unconfigured provider.

Users can override automatic selection globally or for a particular task. They should be able to set preferred providers, exclude models and choose fixed models for selected workflows. Automatic routing remains the default.

Model capabilities and prices change. Keep provider model information and pricing in a replaceable catalogue with a last checked date. Do not assume prices are permanent. If current pricing cannot be verified, label cost estimates as approximate and avoid presenting them as exact.

## Task tiers and local processing

Use local processing wherever practical:

- File hashing, duplicate detection and metadata management.
- PDF and PowerPoint extraction, OCR and document structuring.
- Audio transcription when local performance and accuracy are sufficient.
- Full text indexing and keyword search.
- Initial topic candidate matching and retrieval.
- Presentation rendering and interactive component execution.

Use cloud AI selectively for:

- Ambiguous classification or topic matching.
- Consolidating multiple sources into canonical topic explanations.
- Updating AI maintained knowledge sections.
- External research synthesis and evaluation.
- Generating exercises, solutions and mock exams.
- Designing or configuring complex interactive learning components.

The router may use different model tiers for routine classification, substantive knowledge synthesis and advanced generation. These are task capability levels, not fixed provider or model names. A stronger model should be used only when the task warrants it.

The system is not an AI tutor. Conversational tutoring, guided teaching sessions and adaptive tutoring are outside the current scope. Exercise generation and adding researched supplementary material are in scope.

## Optional paid fallback for non AI processing tasks

Some workflows primarily use local or free tools but may benefit from paid AI as a last resort when extraction fails. PDF extraction is a representative example: the normal text extraction path should be attempted first, followed by configured local or free alternatives such as OCR or page rendering and local image analysis.

Paid AI fallback must be a separate, configurable permission for each relevant task type. It must not be inferred from the fact that the user has configured an API key or permits paid AI for other workflows. A user may intentionally use paid AI for knowledge synthesis while prohibiting paid AI fallback for PDF extraction.

When paid fallback is disabled for a task, attempt the enabled free or local alternatives, but never send the content to a paid provider as a recovery step. If those methods fail, preserve all successful results and mark the remaining content as unresolved with exact locations, attempted methods and failure reasons. The user can later change the setting or explicitly request another processing attempt.

When paid fallback is enabled, invoke it only after the configured free or local alternatives have failed or produced insufficient results. Apply provider authorisation, cost estimation and monthly spending limits before sending a request. Never silently exceed a hard spending limit or switch to an unconfigured provider.

Settings should make the distinction explicit between the normal paid AI workflows, optional paid fallbacks and free or local processing methods. Turning off paid fallback must not turn off free recovery methods.

## Batching, retrieval and incremental processing

Reduce API usage by preparing structured task packages locally and combining related work where doing so does not reduce quality.

For example, when a lecture introduces B trees, a tutorial later contains a B tree exercise and another lecture explains insertion, the system should register and extract each source immediately. It can then bundle the relevant new excerpts, existing B tree knowledge and precise provenance into a consolidated synthesis request before the next study session.

Do not repeatedly send entire source files or the full knowledge library. Retrieve only the relevant source segments and existing topic sections. Update only affected topics and sections. Keep immediate local intake separate from scheduled cloud synthesis.

Batching must preserve source boundaries and provenance. The model must be able to distinguish which statement came from which source and exact location. Do not combine unrelated courses or topics merely to reduce request count.

## Caching and avoiding repeated work

The processing system should:

- Hash files and extracted sections to detect unchanged content.
- Cache completed AI task results with their input fingerprints.
- Reuse prior extraction, classification and synthesis outputs when inputs and relevant instructions have not changed.
- Retrieve only relevant existing knowledge rather than resending entire pages unnecessarily.
- Reprocess only affected sections when a source changes.
- Track prompt, schema, model and processing versions so invalidated outputs can be regenerated selectively.
- Avoid automatic full library reprocessing solely because a new model becomes available.

A cached result is reusable only when its source inputs, task instructions, output schema and other material dependencies remain compatible.

## Usage and performance records

Record usage for each cloud AI task, including:

- User or profile responsible for the task.
- Course and related topic where applicable.
- Task category and processing job identifier.
- Provider and model.
- Input and output token counts, or provider reported usage units.
- Actual billed cost when the provider reports it, otherwise a clearly labelled estimate.
- Request time and processing duration.
- Whether validation succeeded and whether a retry was required.

Use this history to show spending by month, user, provider, model, course and task category. It can also help identify which models offer the best quality and cost for particular task types. Do not treat raw token counts as a direct quality measure.

## Per user spending preferences

Each user profile should have its own configurable spending preferences. A user can set a preferred monthly target, warning threshold and maximum monthly spend, and can choose how conservatively the router should trade off cost against quality.

The settings should support multiple people using the same application or installation without forcing everyone to share one spending preference. Usage must be attributed to the profile that initiated the task. Provider account billing may still be shared if profiles use the same API key, so the interface must make this distinction clear.

Provide sensible defaults, initially a monthly target of €10 and a maximum of €15, but make both configurable by the user. These are planning defaults, not guaranteed costs. A separate installation wide safety ceiling may be configured to prevent the combined spending of multiple profiles from exceeding an agreed amount.

## Hybrid spending control

The default spending policy is hybrid:

1. Warn the user when their monthly spending reaches the configured warning threshold. The initial suggested warning point is €10.
2. Pause new billable cloud AI tasks when the configured monthly maximum is reached. The initial suggested maximum is €15.
3. Allow the user to explicitly authorise additional spending or raise the limit. The application must show the additional amount or new limit before proceeding.
4. Never silently exceed a configured hard limit.
5. Continue local processing, indexing, search and other non billable work when cloud tasks are paused. Queue tasks that can safely wait and explain which operations need cloud access.

Spending checks should happen before submitting a request, using estimated cost and a safety margin. Reconcile estimates against provider reported usage after completion. Explain that provider billing, currency conversion, taxes and delayed usage reporting may cause differences between the application's estimate and the provider invoice.

The application should distinguish a user's preferred target from the hard maximum. Reaching the target should produce a warning, not stop work. Reaching the maximum should pause billable work until the user explicitly authorises more.

## Cost planning

The current planning objective is approximately €10 per month, with an initial €15 maximum. Existing monthly token and workload estimates are rough assumptions and have not yet been benchmarked against actual processing. They must not be treated as a guaranteed bill.

Before choosing a permanent provider and model mix, benchmark representative tasks using actual course material. Measure extraction and retrieval sizes, input and output tokens, retries, quality and latency. Use those results to refine the budget and routing rules.

The application should make cost visible without turning the Home screen into a usage dashboard. Detailed usage belongs in Settings and individual processing job details.

## Reliability and privacy

- Provider failures, rate limits and exhausted credits should produce clear errors and safe retry behaviour.
- A retry must not duplicate a completed knowledge update or create duplicate source records.
- Do not automatically switch to a provider that the user has not configured or authorised.
- Keep secrets out of logs and generated learning resources.
- Clearly identify which source content will be sent to a cloud provider.
- Preserve local processing and search when no provider is configured or the spending limit has been reached.
- Keep provider adapters, model routing, budgeting and task orchestration as separate modules so each can be tested independently.

## Open implementation decisions

The exact provider SDKs, model catalogue update mechanism, quality evaluation method, local model support and database schema for usage records will be selected during implementation. Provider and model availability must be checked at implementation time rather than assumed from this planning document.
