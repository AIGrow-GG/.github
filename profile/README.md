# AIGROW

One API key for Claude, GPT, Gemini and Grok on prepaid credit. We are an independent reseller, run by PeakCore LLC, and not affiliated with the companies that make the models.

## Endpoints

| For | Base URL |
| --- | --- |
| OpenAI SDKs and tools: `/chat/completions`, `/images/generations`, `/videos` | `https://aigrow.gg/v1` |
| Anthropic SDKs and Claude Code: `/v1/messages`, Claude models | `https://aigrow.gg` |

[Setup guide](https://aigrow.gg/ai-api/guide) · [Service status](https://aigrow.gg/status)

## Prices as data

Three public lists, no key needed. They change with our prices, so read them instead of copying a table.

| Address | Format |
| --- | --- |
| [`/v1/pricing`](https://aigrow.gg/v1/pricing) | Every model in USD and in credit per million tokens, images per image, video per second |
| [`/v1/models`](https://aigrow.gg/v1/models) | The model list in OpenRouter's format, USD per token |
| [`/api/ratio_config`](https://aigrow.gg/api/ratio_config) | Ratios for New API panels |

New on the list, read on 23 December 2026, in USD through AIGROW credit:

- `gemini-helium`: 0.75 input and 3.75 output per million tokens.
- `qwen4-max`: 0.90 input and 2.70 output.
- `minimax-m4`: 0.48 input and 1.86 output.
- `grok-imagine-video-1.5`: 0.048 a second at 480p, 0.084 at 720p and 0.15 at 1080p.

## If you run a New API panel

Add AIGROW as an OpenAI channel with the base URL `https://aigrow.gg`, then pick that channel in the upstream price sync with the endpoint `ratio_config`. One import sets the price of every text and image model. Video prices are set by hand. The steps are on [aigrow.gg/resellers](https://aigrow.gg/resellers).

## Repositories

- [llm-api-cookbook](https://github.com/AIGrow-GG/llm-api-cookbook): twelve recipes for the parts of LLM APIs that break in production, in Python and TypeScript, for any compatible address.
- [model-check](https://github.com/AIGrow-GG/model-check): asks an API endpoint and the model's maker the same questions, and puts the answers side by side.
- [agent-history-check](https://github.com/AIGrow-GG/agent-history-check): which coding agents rewrite the conversation they send, and what that costs in cache.
- Plugins for [Dify](https://github.com/guglielmo-io/dify-plugin-aigrow), [Agent Zero](https://github.com/guglielmo-io/agent-zero-aigrow-provider) and [Hermes Agent](https://github.com/guglielmo-io/hermes-aigrow-provider).

Questions: hello@aigrow.gg
