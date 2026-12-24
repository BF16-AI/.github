# bf16.ai

OpenAI- and Anthropic-compatible API for 1M-context uncensored open-weight LLMs with far fewer refusals, prepaid pay-as-you-go billing, and zero data retention.

## Quickstart

```bash
npx bf16ai claude
```

API base URL: `https://api.bf16.ai/v1` · Pricing & keys: [bf16.ai/docs/api-keys](https://bf16.ai/docs/api-keys)

## Supported Models

Live catalog from [`GET https://api.bf16.ai/v1/models`](https://api.bf16.ai/v1/models) (USD per 1M tokens, 1M context / 131K max output):

| Model ID | Input / Cache / Output | Capabilities |
| --- | --- | --- |
| `qwen/qwen4-35b-a3b-uncensored` | $0.058 / $0.02 / $0.34 | Vision, tools |
| `deepseek/deepseek-v4.1-flash-uncensored` | $0.14 / $0.045 / $0.55 | Vision, tools |
| `deepseek/deepseek-v4.1-flash-uncensored-fast` | $0.28 / $0.055 / $1.12 | Vision, tools |
| `zai-org/glm-5.3-flash-uncensored` | $0.30 / $0.065 / $1.12 | Vision, tools |
| `zai-org/glm-5.3-uncensored` | $1.35 / $0.25 / $4.20 | Text, tools |
| `moonshotai/kimi-k3.1-pro-uncensored` | $1.95 / $0.28 / $6.90 | Vision, tools |
| `zai-org/glm-5.4-uncensored` | $2.00 / $0.28 / $4.40 | Vision, tools (slower output than GLM-5.3) |

Smart router aliases: `bf16/auto`, `bf16/auto:fast`, `bf16/auto:coding`, `bf16/auto:reasoning`.

## Packages & Plugins

- **CLI & Dev Tools**: [`bf16ai`](https://github.com/BF16-AI/bf16) ([Homebrew](https://github.com/BF16-AI/homebrew-tap)) · [`bf16-mcp-server`](https://github.com/BF16-AI/bf16-mcp-server) · [`bf16-vscode`](https://open-vsx.org/extension/bf16-ai/bf16-ai) · [`create-bf16`](https://github.com/BF16-AI/create-bf16) · [`openai-proxy-tester`](https://github.com/BF16-AI/openai-proxy-tester)
- **SDKs**: [Python](https://pypi.org/project/bf16ai/) · [TypeScript / Vercel AI SDK](https://www.npmjs.com/package/bf16-ai-sdk-provider) · [Rust](https://crates.io/crates/bf16) · [Go](https://github.com/BF16-AI/bf16-go) · [Ruby](https://rubygems.org/gems/bf16) · [PHP](https://packagist.org/packages/bf16/sdk) · [Deno / JSR](https://jsr.io/@bf16/sdk) · [Swift](https://github.com/BF16-AI/bf16-swift) · [.NET](https://github.com/BF16-AI/bf16-dotnet)
- **Framework Integrations**: [LangChain](https://pypi.org/project/langchain-bf16/) · [LlamaIndex](https://pypi.org/project/llama-index-llms-bf16/) · [Inspect AI](https://github.com/BF16-AI/inspect-bf16) · [Datasette LLM](https://github.com/BF16-AI/llm-bf16) · [n8n](https://www.npmjs.com/package/n8n-nodes-bf16) · [SillyTavern](https://github.com/BF16-AI/bf16-sillytavern-extension)

## Projects Supporting bf16.ai

[LangChain](https://docs.langchain.com/oss/python/integrations/providers/all_providers) · [Docker Agent](https://docker.github.io/docker-agent/providers/bf16/) · [ZeroClaw](https://docs.zeroclaw.com/stable/en/providers/catalog.html) · [NodeTool](https://docs.nodetool.ai/providers#bf16ai) · [ChunkHound](https://chunkhound.ai/docs/configuration/) · [Hermes Agent](https://hermesagent.com/marketplace/bf16-provider) · [Dify Marketplace](https://marketplace.dify.ai/plugins/bf16/bf16) · [Inspect AI Extensions](https://github.com/UKGovernmentBEIS/inspect_ai/blob/main/docs/extensions/extensions.yml)

## Links

[Website](https://bf16.ai) · [Docs](https://bf16.ai/docs) · [Pricing](https://bf16.ai/pricing) · [Benchmarks](https://bf16.ai/benchmarks) · [Open Source Program](https://bf16.ai/open-source) · [hello@bf16.ai](mailto:hello@bf16.ai)
