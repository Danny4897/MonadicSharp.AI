---
layout: home

hero:
  name: "MonadicSharp.AI"
  text: "Typed error handling for LLM pipelines"
  tagline: "Exponential backoff, execution tracing, structured output validation, and streaming — all composable with Result<T>."
  actions:
    - theme: brand
      text: Get Started
      link: /getting-started
    - theme: alt
      text: API Reference
      link: /api/ai-error
    - theme: alt
      text: GitHub
      link: https://github.com/Danny4897/MonadicSharp.AI

features:
  - icon: 🔴
    title: AiError
    details: Semantic error types for every LLM failure mode — RateLimit, Timeout, TokenExhausted, ContentFiltered. Each carries retry metadata so callers know exactly what to do.
    link: /api/ai-error
    linkText: AiError docs

  - icon: 🔄
    title: RetryResult<T>
    details: Exponential backoff with jitter, built on Result<T>. Terminal errors (ContentFiltered, Unauthorized) short-circuit immediately — no wasted retries.
    link: /api/retry-result
    linkText: RetryResult docs

  - icon: ✅
    title: ValidatedResult<T>
    details: JSON parsing and domain validation in a single composable step. Parsing errors and validation failures surface as distinct, typed errors.
    link: /api/validated-result
    linkText: ValidatedResult docs

  - icon: 🕵️
    title: AgentResult<T>
    details: Multi-step pipeline tracing with per-step timing, token counts, and error context. Full execution history as a value — no external APM required for development.
    link: /api/agent-result
    linkText: AgentResult docs

  - icon: 🌊
    title: StreamResult
    details: Handle streaming completions without try/catch. Mid-stream errors are captured as Result<StreamError> — the partial response is preserved for debugging.
    link: /api/stream-result
    linkText: StreamResult docs

  - icon: 🔗
    title: Composable
    details: Every type integrates seamlessly with MonadicSharp pipelines via Bind, Map, and Match. Mix AI operations with your domain logic — no impedance mismatch.
---

<div class="vp-doc" style="max-width: 1152px; margin: 0 auto; padding: 0 clamp(24px, 5vw, 64px) 48px;">

## What's new in v1.2.0

- Adds .NET 10 and .NET 11 targets while retaining .NET 8.
- Moves to MonadicSharp 1.6.0 and uses `Microsoft.Extensions.AI.Abstractions` 11.0.1 for .NET 11; .NET 8 and 10 continue to use 9.5.0.

[GitHub release](https://github.com/Danny4897/MonadicSharp.AI/releases/tag/v1.2.0) · [NuGet](https://www.nuget.org/packages/MonadicSharp.AI/1.2.0) · [MonadicSharp Core](https://danny4897.github.io/MonadicSharp/)

</div>
