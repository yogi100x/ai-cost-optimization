---
name: ai-cost-optimization
description: "Reduce AI token costs across all providers (Anthropic, Gemini, OpenAI, Groq, DeepSeek, Kimi, Grok/xAI, Mistral, Together AI) through prefix caching, prompt compression (TOON), model routing, and batching."
---

# AI Cost Optimization — Multi-Provider

Reduce LLM costs 40-90% across all major providers through four complementary techniques: prefix caching, prompt compression, model routing, and batching.

**Providers covered:** Anthropic Claude, Google Gemini, OpenAI, Groq, DeepSeek, Kimi/Moonshot, Grok/xAI, Mistral, Together AI, Cohere

## When to Use This Skill

- Auditing AI costs across pipelines
- Optimizing prompts for caching efficiency
- Choosing models per task type
- Compressing structured data in prompts (TOON)
- Designing batch workflows for non-real-time tasks
- Onboarding a new AI provider

---

## Technique 1: Prefix Caching (40-90% input savings)

Every major provider caches repeated prompt prefixes. **The universal rule: static content FIRST, dynamic content LAST.**

```
CORRECT:  [System prompt (static)] -> [Rules (static)] -> [User context (dynamic)] -> [Query (dynamic)]
WRONG:    [System prompt (static)] -> [User context (dynamic)] -> [Rules (static)] -> [Query (dynamic)]
                                       ^^^^^^^^^^^^^^^^^^^^^^^^
                                       Cache breaks here — everything after is a miss
```

### Provider Caching Comparison

| Provider | Mechanism | Min Tokens | Cache Duration | Read Discount | Write Cost | Setup Required |
|----------|-----------|-----------|---------------|---------------|------------|----------------|
| **Anthropic Claude** | Explicit (`cache_control`) or automatic | 1,024 (Sonnet/Haiku), 2,048 (Opus) | 5 min (default) or 1 hour | **90% off** | +25% (5m), +100% (1h) | Add `cache_control` field |
| **Google Gemini** | Implicit (auto) + explicit (API) | 1,024 (Flash), 4,096 (Pro) | Auto (implicit), configurable TTL (explicit) | **90% off** (2.5+), 75% (2.0) | Free (implicit), storage cost (explicit) | Nothing (implicit) |
| **OpenAI** | Automatic | 1,024 | 5-10 min inactive | **50% off** | Free | Nothing |
| **Groq** | Automatic | ~1,024 | 2 hours inactive | **50% off** | Free | Nothing |
| **DeepSeek** | Automatic (disk-based) | 64 | Persistent on disk | **90% off** ($0.014/MTok) | Free | Nothing |
| **Kimi/Moonshot** | Automatic | ~1,024 | Auto-managed | **75% off** | Free | Nothing |
| **Grok/xAI** | Automatic | ~1,024 | Similar to OpenAI | **50% off** | Free | Nothing |
| **Mistral** | Automatic | ~1,024 | ~5 min | **~50% off** | Free | Nothing |
| **Together AI** | Automatic | ~1,024 | Session-based | **Variable** | Free | Nothing |

### Anthropic Claude — Explicit Caching (Most Control)

Claude gives you the most control. Two approaches:

**Automatic caching** (simplest — recommended for multi-turn):
```typescript
const response = await anthropic.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  cache_control: { type: "ephemeral" },  // <- This is all you need
  system: "Your long system prompt...",
  messages: conversationHistory,
});
// Cache breakpoint auto-advances as conversation grows
```

**Explicit breakpoints** (precise control — up to 4 breakpoints):
```typescript
const response = await anthropic.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  system: [
    {
      type: "text",
      text: longStaticSystemPrompt,        // ~2,000 tokens
      cache_control: { type: "ephemeral" }  // <- Breakpoint 1
    }
  ],
  messages: [
    { role: "user", content: dynamicUserQuery }
  ],
});
```

**1-hour TTL** (for batch jobs or infrequent calls):
```typescript
cache_control: { type: "ephemeral", ttl: "1h" }  // 2x base cost, but lasts 1 hour
```

**Anthropic pricing math:**
| Scenario | Cost per MTok (Sonnet 4.6) |
|----------|---------------------------|
| No caching | $3.00 |
| Cache write (5m) | $3.75 (+25%) |
| Cache write (1h) | $6.00 (+100%) |
| Cache read | $0.30 (-90%) |

**Break-even:** Cache write pays for itself after just 2 cache reads (5m) or 3 reads (1h).

### Google Gemini — Implicit + Explicit

**Implicit** (already enabled — just optimize prompt order):
```typescript
const response = await ai.generateContent({
  model: "gemini-2.5-flash",
  systemInstruction: staticSystemPrompt,  // <- Auto-cached
  contents: [{ role: "user", parts: [{ text: dynamicQuery }] }],
});
// Check: response.usageMetadata.cachedContentTokenCount
```

**Explicit** (guaranteed cache with configurable TTL):
```typescript
const cache = await ai.caches.create({
  model: "gemini-2.5-flash",
  config: {
    systemInstruction: "Your long system prompt...",
    contents: [{ role: "user", parts: [{ text: "Large reference doc..." }] }],
    ttl: "3600s",
  },
});
const response = await ai.models.generateContent({
  model: "gemini-2.5-flash",
  cachedContent: cache.name,
  contents: [{ role: "user", parts: [{ text: "Question" }] }],
});
```

### OpenAI, Groq, Grok, DeepSeek, Kimi, Mistral — Fully Automatic

```typescript
// No configuration needed — just keep static content at the beginning.
// All these providers auto-cache prefixes > min token threshold.
const response = await client.chat.completions.create({
  model: "gpt-4o", // or groq, deepseek, kimi, grok, mistral
  messages: [
    { role: "system", content: longStaticPrompt },  // <- Auto-cached
    { role: "user", content: dynamicQuery },
  ],
});
```

**Check cache performance in responses:**
| Provider | Response Field |
|----------|---------------|
| OpenAI | `response.usage.prompt_tokens_details.cached_tokens` |
| DeepSeek | `response.usage.prompt_cache_hit_tokens` / `prompt_cache_miss_tokens` |
| Gemini | `response.usageMetadata.cachedContentTokenCount` |
| Anthropic | `response.usage.cache_read_input_tokens` / `cache_creation_input_tokens` |

---

## Technique 2: Prompt Compression — TOON Format (30-50% input savings)

**Token-Oriented Object Notation** encodes uniform arrays as CSV-like tables, eliminating repeated keys.

### When TOON Helps vs. Hurts

| Data Shape | TOON Savings | Use TOON? |
|-----------|-------------|-----------|
| Uniform arrays (same fields per item) | **40-60%** | YES |
| Semi-uniform arrays | **20-30%** | YES |
| Flat key-value objects | **10-15%** | MAYBE |
| Deeply nested configs | **0-5%** | NO — use compact JSON |

### Example

```
// JSON (97 tokens):
{"questions": [
  {"id": "q1", "concept": "closures", "level": 3, "type": "mcq"},
  {"id": "q2", "concept": "promises", "level": 4, "type": "mcq"},
  {"id": "q3", "concept": "generics", "level": 2, "type": "coding"}
]}

// TOON (~58 tokens, ~40% savings):
questions[3]{id,concept,level,type}:
  q1,closures,3,mcq
  q2,promises,4,mcq
  q3,generics,2,coding
```

### Implementation

```typescript
import { encode } from '@toon-format/toon'

// Smart encoder: falls back to JSON if TOON is larger
function encodeForPrompt(data: unknown): string {
  const toon = encode(data)
  const json = JSON.stringify(data)
  return toon.length < json.length ? toon : json
}
```

**TOON is model-agnostic** — all LLMs parse it naturally (YAML/CSV-like syntax). No provider-specific setup needed.

### TOON + Caching = Compound Savings

```
+------------------------------------------+
|  System prompt (2,000 tokens)            |  <- Cached (90% off via prefix caching)
|  Rules & rubric (1,500 tokens)           |  <- Cached
+------------------------------------------+
|  Question batch (800 -> 480 tokens)      |  <- Compressed 40% via TOON
|  Student answers (variable)              |  <- No optimization (unique per request)
+------------------------------------------+

Without optimization: 4,800 tokens @ $3/MTok = $0.0144
With caching + TOON:  3,500 cached + 980 uncached = $0.00399
Savings: 72%
```

---

## Technique 3: Model Routing (50-95% cost reduction)

### Decision Matrix

| Task Type | Recommended Tier | Example Models | Why |
|-----------|-----------------|----------------|-----|
| Classification, extraction | **$** (cheap) | Haiku 4.5, GPT-4o-mini, Flash, DeepSeek | Pattern matching, no deep reasoning |
| MCQ grading | **$** (cheap) | Haiku 4.5, Flash, Groq Llama | Rubric comparison is mechanical |
| Text/coding grading | **$$** (mid) | Sonnet 4.6, GPT-4o, Flash | Needs judgment, not deep reasoning |
| Question generation | **$$** (mid) | Sonnet 4.6, GPT-4o, Kimi K2.5 | Creative + structured output |
| Taxonomy/architecture | **$$$** (expensive) | Opus 4.6, GPT-4o, Gemini Pro | Deep domain reasoning |
| Resume parsing | **$** (cheap) | Flash (Gemini), DeepSeek | Structured extraction |
| Validation/cross-check | **$** (cheap) | Kimi K2.5, DeepSeek, Mistral | Second opinion, verification |

### Model Cost Reference (March 2026)

| Model | Input $/MTok | Output $/MTok | Cache Read $/MTok | Batch Discount |
|-------|-------------|--------------|-------------------|----------------|
| **Anthropic** | | | | |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | 50% |
| Claude Sonnet 4.6 | $3.00 | $15.00 | $0.30 | 50% |
| Claude Opus 4.6 | $5.00 | $25.00 | $0.50 | 50% |
| **Google** | | | | |
| Gemini 2.5 Flash | $0.15 | $0.60 | $0.015 | 50% |
| Gemini 2.5 Pro | $1.25 | $10.00 | $0.125 | 50% |
| **OpenAI** | | | | |
| GPT-4o-mini | $0.15 | $0.60 | $0.075 | 50% |
| GPT-4o | $2.50 | $10.00 | $1.25 | 50% |
| **Others** | | | | |
| DeepSeek V3 | $0.28 | $1.10 | $0.014 | N/A (see below) |
| Kimi K2.5 | $0.60 | $2.40 | $0.15 | Reduced rates |
| Grok 3 | $3.00 | $15.00 | ~$1.50 | 50% |
| Grok 3 Mini | $0.30 | $0.50 | ~$0.15 | 50% |
| Mistral Large | $2.00 | $6.00 | ~$1.00 | 50% |
| Mistral Small | $0.10 | $0.30 | ~$0.05 | 50% |
| Groq (Llama 3.3 70B) | $0.59 | $0.79 | ~$0.30 | 50% |

*Prices change frequently — verify via provider docs before committing.*

### Cascade Pattern

```typescript
async function gradeAnswer(question, answer, rubric) {
  const result = await callModel("haiku-4.5", { question, answer, rubric });
  if (result.confidence > 0.85) return result;
  return callModel("sonnet-4.6", { question, answer, rubric });
}
// Average cost: ~70% of always using Sonnet
```

---

## Technique 4: Batch Processing (50% cost reduction)

### Provider Batch Comparison

| Provider | Batch Discount | Max Wait | Max Requests | Endpoint | Format |
|----------|---------------|----------|-------------|----------|--------|
| **Anthropic Claude** | **50%** | 24h (usually <1h) | 100,000 or 256MB | `/v1/messages/batches` | JSONL |
| **OpenAI** | **50%** | 24h | 50,000 | `/v1/batches` | JSONL |
| **Google Gemini** | **50%** | 24h (usually <2h) | Hundreds of thousands | `batchGenerateContent` | Inline or JSONL |
| **Groq** | **50%** | 24h-7d | Thousands per batch | `/v1/batches` | JSONL |
| **Grok/xAI** | **50%** | 24h | 25MB per request | `/v1/batches` | JSONL (via Files API) |
| **Mistral** | **50%** | 24h (max 7d) | 1,000,000 per workspace | `/v1/batch/jobs` | JSONL |
| **Together AI** | **50%** | 24h | 50,000 or 100MB | `/v1/batches` | JSONL |
| **Kimi/Moonshot** | **Reduced rates** | ~5 min (pull-based) | High volume | Async queue | API calls |
| **DeepSeek** | **N/A (native)** | Real-time | N/A | Standard API + disk cache | Standard API |
| **Cohere** | **Embed Jobs only** | Varies | 100K+ documents | `/v2/embed-jobs` | Dataset API |

### When to Batch

```
Is the task time-sensitive (needs response in < 5 seconds)?
+-- Yes -> Use real-time API (no batch)
+-- No -> Can it wait up to 24 hours?
    +-- Yes -> Use Batch API (50% off)
    +-- No, but can wait 5-30 min -> Use Kimi async queue or standard API with caching
```

**Best batch candidates in your pipelines:**
- Question generation (not time-sensitive)
- Grading completed assessments
- Resume parsing queue
- Taxonomy generation
- Analytics/reporting
- Seed question generation
- Bulk notification personalization

### Anthropic Batch Example

```typescript
const batch = await anthropic.messages.batches.create({
  requests: assessments.map((a, i) => ({
    custom_id: `grade-${a.attemptId}`,
    params: {
      model: "claude-sonnet-4-6",
      max_tokens: 2048,
      system: [{
        type: "text",
        text: gradingPrompt,
        cache_control: { type: "ephemeral", ttl: "1h" }
      }],
      messages: [{ role: "user", content: `Grade this:\n${encodeForPrompt(a)}` }],
    },
  })),
});
// 50% batch + 90% cache on system prompt = ~95% total savings
```

### OpenAI Batch Example

```typescript
// 1. Create JSONL file
const requests = tasks.map((task, i) => JSON.stringify({
  custom_id: `task-${i}`,
  method: "POST",
  url: "/v1/chat/completions",
  body: {
    model: "gpt-4o",
    messages: [
      { role: "system", content: staticPrompt },
      { role: "user", content: task.input },
    ],
  },
})).join('\n');

// 2. Upload file
const file = await openai.files.create({
  file: new Blob([requests], { type: "application/jsonl" }),
  purpose: "batch",
});

// 3. Create batch
const batch = await openai.batches.create({
  input_file_id: file.id,
  endpoint: "/v1/chat/completions",
  completion_window: "24h",
});
```

### Gemini Batch Example

```typescript
const batchResult = await ai.models.batchGenerateContent({
  model: "gemini-2.5-flash",
  requests: items.map(item => ({
    contents: [{ role: "user", parts: [{ text: item.prompt }] }],
    systemInstruction: staticSystemPrompt,
  })),
});
```

### Key Batch Insight (from real-world testing)

**Bigger batches = dramatically faster per-request processing:**

| Batch Size | Time per Request |
|-----------|-----------------|
| 3 requests | ~21 min/request |
| 10 requests | ~10 min/request |
| 294 requests | **~0.45 min/request** |

Providers prioritize large batches. **Always batch 100+ requests together when possible.**

---

## Universal Prompt Structure Template

Use this for maximum cacheability across ALL providers:

```
+---------------------------------------------+
| ZONE 1: Static System Prompt                |  <- CACHED (all providers)
| - Identity, role, personality               |
| - Output format instructions                |
| - Rules, guardrails, boundaries             |
| - Shared evaluation framework               |
| - Tool definitions (if applicable)          |
+---------------------------------------------+
| ZONE 2: Semi-Static Context                 |  <- CACHED (if unchanged)
| - Rubric/scoring criteria                   |
| - Reference documents                       |
| - Few-shot examples                         |
+---------------------------------------------+
| ZONE 3: Dynamic Data (TOON-compressed)      |  <- COMPRESSED via TOON
| - Question/answer batch                     |
| - Candidate profile data                    |
| - Structured input arrays                   |
+---------------------------------------------+
| ZONE 4: Per-Request Variable                |  <- UNIQUE (no optimization)
| - User query / current question             |
| - Timestamps, IDs                           |
+---------------------------------------------+
```

**Rule: Zones must be in this order (1->2->3->4). Never put dynamic content before static content.**

---

## Adding a New AI Provider — Checklist

When onboarding a new model/provider, answer these questions to integrate it into your cost optimization strategy:

### Caching
- [ ] Does it support prefix caching? (automatic or explicit?)
- [ ] What is the minimum token threshold for caching?
- [ ] What is the cache TTL / expiration policy?
- [ ] What discount does cache read provide? (50%, 75%, 90%?)
- [ ] How do you monitor cache hit rates? (what response fields?)

### Batching
- [ ] Does it offer a batch API?
- [ ] What discount does batch provide? (typically 50%)
- [ ] What is the max batch size (requests and/or MB)?
- [ ] What is the max processing window? (24h, 7d?)
- [ ] What format does it accept? (JSONL, inline?)
- [ ] Does batching stack with caching? (compound savings?)

### Compression
- [ ] Does the model parse TOON format correctly? (test with a sample prompt)
- [ ] Does the model handle YAML/CSV-like structured input?

### Routing
- [ ] What is the input/output price per MTok?
- [ ] What task types does this model excel at?
- [ ] Where does it fit in the cheap/mid/expensive tier?
- [ ] Can it replace any current model at lower cost?

### Integration Template

```typescript
// Add to your provider registry:
const NEW_PROVIDER = {
  name: "provider-name",
  caching: {
    type: "automatic" | "explicit" | "none",
    minTokens: 1024,
    readDiscount: 0.50, // 50% off
    ttl: "5m",
    responseField: "usage.cached_tokens",
  },
  batching: {
    available: true,
    discount: 0.50,
    maxRequests: 50000,
    maxSizeMb: 100,
    maxWindow: "24h",
    format: "jsonl",
  },
  pricing: {
    input: 1.00,  // $/MTok
    output: 5.00,
    cacheRead: 0.50,
  },
};
```

---

## Monitoring & Observability

After implementing optimizations, verify they work:

```typescript
// Universal cache monitoring pattern
function logAICost(provider: string, usage: Record<string, number>, context: string) {
  const cached = usage.cachedTokens ?? usage.cache_read_input_tokens ?? usage.prompt_cache_hit_tokens ?? 0;
  const total = usage.inputTokens ?? usage.prompt_tokens ?? usage.input_tokens ?? 0;
  const hitRate = total > 0 ? (cached / total * 100).toFixed(1) : '0';

  console.warn(`[AI-Cost] ${provider}/${context}: ${hitRate}% cache hit (${cached}/${total} tokens)`);

  // Log to PostHog/Sentry for dashboards
  trackServerEvent('ai_cost_usage', {
    provider, context,
    cached_tokens: cached,
    total_input_tokens: total,
    cache_hit_rate: parseFloat(hitRate),
  });
}
```

**Alert if cache hit rate drops below 40%** — something changed in prompt structure.

---

## Audit Protocol

### Step 1: Catalog All AI Calls

```
For each AI call, document:
- File path
- Provider + model used
- Input structure (what data is in the prompt)
- Call frequency (per-user, per-assessment, daily, etc.)
- Latency requirement (real-time vs async)
- Current monthly cost estimate
```

### Step 2: Score Each Call

| Dimension | 5 pts | 3 pts | 1 pt |
|-----------|-------|-------|------|
| **Prefix caching** | >1K static prefix, reorderable | Some static content | Fully dynamic prompt |
| **TOON compression** | Uniform arrays >5 items | Semi-uniform data | Deeply nested/unique |
| **Model routing** | Using expensive model for simple task | Right model most of the time | Already optimal |
| **Batching** | Async-eligible, >10 calls/batch | Some batchable | Real-time required |

### Step 3: Prioritize by Impact

```
Priority = (monthly_cost x savings_percentage) / implementation_effort

P0: High cost x high savings x low effort  -> Do immediately
P1: High cost x medium savings             -> Do this sprint
P2: Low cost x high savings                -> Do when convenient
Skip: Low cost x low savings               -> Not worth changing
```

### Step 4: Implement in Order

```
1. Prefix caching (free/cheap, biggest bang)
   -> Reorder prompts: static before dynamic
   -> Add cache_control for Anthropic
   -> Verify cache hits in responses

2. Model routing (medium effort, big savings)
   -> Audit which model each pipeline uses
   -> Downgrade where quality allows
   -> Add cascade fallback for uncertain cases

3. TOON compression (medium effort, good savings)
   -> Install @toon-format/toon
   -> Wrap prompt data in encode()
   -> Verify model output quality unchanged

4. Batching (high effort, 50% savings)
   -> Identify async-eligible pipelines
   -> Implement batch API integration
   -> Add result polling/webhook handling
```

---

## Common Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Dynamic content before static in prompt | Cache never forms | Reorder: static -> dynamic |
| Changing system prompt text between calls | Invalidates entire cache | Keep system prompt identical |
| Cache TTL too short for batch jobs | Batch exceeds 5min, cache expires | Use 1h TTL for Anthropic batches |
| Using expensive model for classification | 10-20x overspend | Route to Haiku/Flash |
| `JSON.stringify(data, null, 2)` in prompts | 40-60% wasted tokens on whitespace | Use TOON or compact JSON |
| Not checking cache hit metrics | Unknown if caching works | Log cache hit response fields |
| Caching prompts < min token threshold | Never cached, write cost wasted | Pad with static content or skip |
| Small batches (< 10 requests) | Per-request overhead dominates | Batch 100+ requests together |
| Not stacking techniques | Missing compound savings | Cache + TOON + Batch = up to 95% savings |

---

*Last updated: 2026-03-24 | Covers: Anthropic Claude, Google Gemini, OpenAI, Groq, DeepSeek, Kimi/Moonshot, Grok/xAI, Mistral, Together AI, Cohere*
