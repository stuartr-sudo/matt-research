# Writing System Anthropic Caching

This document defines how the article writing system should use Anthropic prompt caching.

It is based on the existing implementation patterns in:

- [api/lib/briefDistiller.js](/Users/stuarta/stitch/api/lib/briefDistiller.js)
- [api/lib/audienceResearchEngine.js](/Users/stuarta/stitch/api/lib/audienceResearchEngine.js)
- [api/lib/llmProvider.js](/Users/stuarta/stitch/api/lib/llmProvider.js)

## 1. Required Rule

Any stage using `claude-opus-4-7` must support Anthropic prompt caching unless there is a documented reason not to.

For the first prototype, the most important cached stage is:

```text
Section Writer Loop -> Section Writer call -> claude-opus-4-7
```

## 2. Existing Repo Pattern

The existing repo caches stable Anthropic system prompts with:

```js
system: [
  {
    type: 'text',
    text: stablePromptText,
    cache_control: { type: 'ephemeral' },
  },
]
```

The current provider wrapper already has support for:

```text
config.cache_system_prompt
config.cache_control
usage.cache_read_input_tokens
usage.cache_creation_input_tokens
```

That support lives in:

[api/lib/llmProvider.js](/Users/stuarta/stitch/api/lib/llmProvider.js)

## 3. Stable Cached Prefix

For a Section Writer call, the stable cached prefix should include:

- Section Writer role and boundaries,
- strict JSON/output instruction,
- route style document,
- route section contract,
- route implementation boundary,
- Zod/output contract summary,
- prohibited language rules,
- global craft rules that do not change per section.

The stable cached prefix must avoid dynamic run data.

## 4. Dynamic Non-Cached Payload

The dynamic section-specific payload should include:

- run id,
- current section plan,
- assigned source material,
- assigned concrete images,
- running state,
- previous section summary,
- previous section text tail,
- validator feedback if retry,
- output requirements.

This payload changes every section, so it should not be part of the cached prefix.

## 5. Cache Correctness Requirements

Every Anthropic execution record must store:

- provider,
- model,
- system prompt path,
- cached stable system prompt path,
- user prompt path,
- input artifact path,
- raw response path,
- parsed output path,
- `input_tokens`,
- `output_tokens`,
- `cache_creation_input_tokens`,
- `cache_read_input_tokens`.

A run cannot be considered a valid system smoke test unless those fields are present.

## 6. Cache Hit Expectations

The first call using a stable prefix may show cache creation tokens.

Later calls with the same stable prefix should show cache read tokens when the cache is still live.

The implementation should not fake or infer cache hits. It should only report the usage fields returned by Anthropic.

## 7. Open Implementation Choice

There are two acceptable implementation paths:

```text
Option A: use direct Anthropic SDK calls with tool schemas and explicit cache_control blocks.
Option B: use the existing callLlm provider wrapper if it can preserve the required system block shape and usage logging.
```

Do not choose this implicitly during prompt work. The runner implementation should decide and document which path it uses.
