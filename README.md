<p align="center">
  <h1 align="center">AI Cost Optimization Skill</h1>
  <p align="center">Cut LLM costs 40-90% across every major provider with one Claude Code skill.</p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/providers-10-blue?style=for-the-badge" alt="10 Providers" />
  <img src="https://img.shields.io/badge/techniques-4-green?style=for-the-badge" alt="4 Techniques" />
  <img src="https://img.shields.io/badge/claude_code-skill-purple?style=for-the-badge" alt="Claude Code Skill" />
</p>

---

## What It Does

A comprehensive [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that optimizes your AI spending across **10 providers** using **4 complementary techniques**:

| Technique | Savings | How |
|-----------|---------|-----|
| **Prefix Caching** | 50-90% on input tokens | Reorder prompts so static content comes first |
| **Prompt Compression (TOON)** | 30-50% on structured data | Encode uniform arrays as compact tabular format |
| **Model Routing** | 50-95% per call | Use cheapest model that meets quality bar |
| **Batch Processing** | 50% flat discount | Process non-urgent tasks asynchronously |

### Providers Covered

| Provider | Caching | Batch API | Notes |
|----------|---------|-----------|-------|
| Anthropic Claude | Explicit + auto (90% off reads) | 50% off | Most control via `cache_control` |
| Google Gemini | Implicit + explicit (90% off) | 50% off | Auto-caching enabled by default |
| OpenAI | Automatic (50% off) | 50% off | Nothing to configure |
| Groq | Automatic (50% off) | 50% off | 2-hour cache TTL |
| DeepSeek | Disk-based (90% off) | N/A | 64-token minimum, persistent |
| Kimi/Moonshot | Automatic (75% off) | Async queue | Pull-based batch system |
| Grok/xAI | Automatic (50% off) | 50% off | Supports image/video in batches |
| Mistral | Automatic (~50% off) | 50% off | Up to 1M requests per workspace |
| Together AI | Automatic | 50% off | 50K requests per batch |
| Cohere | N/A | Embed Jobs only | Specialized for embeddings |

---

## Install

```bash
claude install-skill https://github.com/yogi100x/ai-cost-optimization
```

Or manually:

```bash
git clone https://github.com/yogi100x/ai-cost-optimization ~/.claude/skills/ai-cost-optimization
```

## Usage

The skill activates automatically when you discuss AI costs, token optimization, or model pricing. You can also invoke it directly:

```
/ai-cost-optimization
```

### Example Prompts

- "Audit my AI costs across all pipelines"
- "How do I enable caching for my Gemini calls?"
- "Which model should I use for grading MCQ answers?"
- "Set up batch processing for my question generation pipeline"
- "I'm adding a new AI provider — what should I check?"

---

## What's Inside

The skill includes:

- **Provider caching comparison** — min tokens, TTL, discount %, setup required for each provider
- **Code examples** — Anthropic explicit/auto caching, Gemini implicit/explicit, OpenAI automatic, batch APIs
- **Model cost reference** — March 2026 pricing for all major models with cache read prices
- **Universal prompt structure** — 4-zone template (static → semi-static → compressed → dynamic)
- **Batch processing comparison** — discount, max requests, format, max wait for each provider
- **New provider checklist** — Caching, batching, compression, and routing questions to answer
- **Audit protocol** — 4-step process to catalog, score, prioritize, and implement optimizations
- **Common mistakes** — 9 pitfalls with fixes

---

## The Universal Rule

```
ALWAYS: [Static content] -> [Semi-static content] -> [Dynamic data] -> [Per-request variable]
NEVER:  [Static] -> [Dynamic] -> [Static] -> [Variable]
                     ^^^^^^^^
                     Cache breaks here — everything after is a miss
```

This one rule applies to **every provider**. Get it right and caching works automatically across Anthropic, Gemini, OpenAI, Groq, DeepSeek, Kimi, Grok, and Mistral.

---

## Contributing

Found a new provider or technique? PRs welcome:

1. Add caching details to the provider comparison table
2. Add batch API details if the provider supports it
3. Update the model cost reference
4. Add code examples for the new provider

---

## Credits

Built by [The Acceleration Guy](https://accelerationguy.com).

Part of the [Acceleration Council](https://github.com/yogi100x/acceleration-council) skill ecosystem.

---

## License

MIT
