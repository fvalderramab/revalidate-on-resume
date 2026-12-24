# 0008. Use DeepSeek behind our own interface

Status: accepted, 2026-12-23. Models, prices and behavior below were read that day in DeepSeek's documentation.

## Context

The LLM only extracts facts, so a cheap model is a reasonable start. Names, prices and defaults can change.

| [US$ per million tokens](https://api-docs.deepseek.com/quick_start/pricing) | `deepseek-flash` | `deepseek-v4-pro` |
|---|---|---|
| Version served | DeepSeek-V4.1-Flash-1214 | DeepSeek-V4-Pro-0813 |
| Input, cached (off-peak / peak) | 0.003 / 0.006 | 0.022 / 0.044 |
| Input, not cached | 0.15 / 0.30 | 0.66 / 1.32 |
| Output | 0.60 / 1.20 | 1.98 / 3.96 |

## Decision

- `deepseek-flash` for extraction, if the LLM passes [Q13](../open-questions.md#q13), and for V2. `deepseek-v4-pro` only as an ablation.
- The client sits behind our own interface. No other module knows the provider.
- [Thinking mode is on by default, at high effort](https://api-docs.deepseek.com/guides/thinking_mode). Every call sets it explicitly, and every run records it.

## Consequences

- **`deepseek-flash` is an alias that moves.** In the [API reference](https://api-docs.deepseek.com/api/create-chat-completion), the example response repeats the alias, not the version. Each run records the date, the alias, the listed version and the returned `system_fingerprint`.
- **Model output cannot be seeded.** The API reference documents no `seed` parameter, and thinking mode ignores `temperature`. Seeds fix our generator, simulator and run order. Repeated runs measure the rest.
- **JSON output guarantees valid JSON, not the right fields**, and can come back as blank spaces. Phase 2 includes a contract test.
- **Peak hours cover evenings in Colombia:** 20:00–23:00 from Sunday to Thursday, and 01:00–05:00 from Monday to Friday. Large runs go outside them, at half the price.
- Whether thinking helps extraction enough to justify its cost is [open](../open-questions.md#q9).
- DeepSeek's [privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) says personal data is stored in China and may be used for training. We send synthetic data only.
