# Awesome Enterprise AI Model Gateway

> Top Enterprise AI Model Gateways (Open-Source & SaaS) — 🌟 Star if you like it! 🌟

A curated list of the top enterprise AI model gateways, LLM routers, and proxy platforms for unified multi-model access, observability, caching, rate limiting, and governance.

---

## SaaS / Hosted Platforms

*Sorted by Company Valuation / Market Cap (Descending).*

| Platform | Description | Starting Paid Price | Free Tier / Trial Limits | Company Valuation / Scale |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir AI (AIP)](https://www.palantir.com/platforms/aip/)** | Enterprise AI operating layer connecting LLMs to organizational data via Ontology with governance and model routing. | Custom enterprise contracts (consumption-based compute-seconds/replicas). | **Free AIP Developer Tier:** Capacity-capped sandbox for individual developers/learners; restricted compute and scale. | **~$485B – $490B** Market Cap (NYSE: PLTR) |
| **[Databricks Mosaic AI Gateway](https://www.databricks.com/product/mosaic-ai)** | Unified governance, rate limiting, and payload logging for external and internal LLMs within Databricks. | **$0.10/GB** for Usage Tracking & Inference Tables; compute from **$0.07/DBU**. | **14-day free trial** (~$400 in cloud/platform trial credits). | **$190B** Valuation ($7B+ revenue run-rate) |
| **[Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)** | Edge-based AI proxy offering caching, rate limiting, analytics, and unified billing across providers. | **$5/month** (Workers Paid base; 0% token markup, 5% fee on Unified Billing credits). | **Free forever:** 100,000 logs/month, up to 10 gateways, 25 MB max cacheable request. | **~$120B – $140B** Market Cap (NYSE: NET) |
| **[OpenRouter](https://openrouter.ai/)** | Unified API gateway aggregating hundreds of LLMs with automatic fallbacks and zero token markup. | **5.5% platform fee** on credit purchases ($0.80 min); 0% token markup. | **Free forever (`:free` models):** 20 req/min, 50 req/day (1,000 req/day after $10 lifetime top-up). | **$7B+** Acquisition Valuation by Stripe ($140M–$160M ARR) |
| **[Kong AI Gateway (Konnect)](https://konghq.com/products/kong-ai-gateway)** | Enterprise API & AI gateway with semantic caching, token rate limiting, and multi-LLM routing. | **$25/month** (Konnect Plus Serverless control plane) + **$100/mo** per unique LLM model proxied. | **30-day free trial** (full enterprise features); Konnect Plus includes 1M API requests/month. | **$2B** Valuation ($100M+ ARR) |
| **[Martian](https://withmartian.com/)** | Dynamic LLM router matching prompts to optimal models via OpenAI-compatible endpoints. | Credit/usage-based gateway routing (pay-per-token/request). | **Free trial credits** upon signup for developer testing. | **~$1.3B** Est. Valuation ($32M funding) |
| **[Portkey](https://portkey.ai/)** | Full-stack LLMOps & AI gateway with fallbacks, guardrails, semantic caching, and observability. | **$49/month** (Production tier, includes 100,000 recorded logs/mo; ~$9 per extra 100k). | **Free forever (Developer tier):** 10,000 recorded logs/month, 3-day log retention. | **~$140M** Acquisition Valuation by Palo Alto Networks (~$5M est. ARR) |
| **[Helicone](https://www.helicone.ai/)** | LLM observability and AI gateway platform with request logging, caching, and cost tracking. | **$79/month** (Pro plan, unlimited seats, 1-month retention) + usage. | **Free forever (Hobby tier):** 10,000 requests/month, 1 GB storage, 7-day retention, 1 seat. | **~$25M** Seed Valuation (acquired by Mintlify; ~$1M est. ARR) |
| **[Unify AI](https://unify.ai/)** | Intelligent LLM router and API proxy benchmarking and routing across 100+ model endpoints. | Usage/token-based routing markup. | **Free developer tier** for testing multi-model routing endpoints. | Early-stage private (undisclosed) |

---

## Open-Source

| Project | Language / Stack | Key Features | License |
| :--- | :--- | :--- | :--- |
| **[LiteLLM Proxy](https://github.com/BerriAI/litellm)** | Python | Unified OpenAI-compatible proxy for 100+ LLMs, spend tracking, virtual keys, load balancing, and fallbacks. | MIT |
| **[Portkey AI Gateway (OSS)](https://github.com/Portkey-AI/gateway)** | TypeScript / Node.js | Lightweight, blazing-fast AI gateway supporting 250+ LLMs, automatic retries, fallbacks, and guardrails. | MIT |
| **[Helicone (OSS)](https://github.com/Helicone/helicone)** | TypeScript / Next.js | Self-hostable LLM observability, proxy gateway, caching, and prompt management. | Apache-2.0 |
| **[Kong Gateway (OSS)](https://github.com/Kong/kong)** | Lua / Go | High-performance API gateway with open-source AI proxy, AI prompt decorator, and rate-limiting plugins. | Apache-2.0 |
| **[TensorZero](https://github.com/tensorzero/tensorzero)** | Rust | High-throughput LLM gateway, observability, optimization, and experimentation framework. | Apache-2.0 |
| **[One API / New API](https://github.com/songquanpeng/one-api)** | Go | OpenAI-compatible multi-model gateway with token management, user quotas, and channel load balancing. | MIT |
| **[Bifrost](https://github.com/maximhq/bifrost)** | Go | Ultra-low-latency open-source AI gateway with automatic failover, load balancing, and MCP support. | Apache-2.0 |
| **[RouteLLM](https://github.com/lm-sys/RouteLLM)** | Python | Framework for serving and evaluating cost-effective LLM routers (by LMSYS). | Apache-2.0 |
