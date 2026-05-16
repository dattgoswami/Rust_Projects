# Rust Projects
1. [ferrum-core](https://github.com/dattgoswami/ferrum-core) 
    Shared Layer 0 for the ferrum ecosystem — unified FaError/FaResult, fixed-schema JSON logging (ts, level, svc, msg), and OTLP span export via #[instrument_fa]. No HTTP framework dep. default-features = false for pure library crates.
2. [axon](https://github.com/dattgoswami/axon)
    axon is a production-grade async AI inference server written in Rust. It runs real LLM inference via HuggingFace Candle (Llama, Mistral,
  SmolLM2) with dynamic request batching, SSE token streaming, and a three-tier fallback engine that always starts — even with no GPU or
 network. The latest addition, TurboQuant KV cache compression, implements Google Research's ICLR 2026 algorithm to compress the key-value
 cache 7× losslessly at 4-bit, extending the usable context window from ~2,000 to ~14,000 tokens in the same memory budget.
3. [ferrum relay](https://github.com/dattgoswami/ferrum-relay)
    A lightweight Rust service that lets any HTTP-capable client offload fetch or compute jobs to an async execution layer. Agents written in Python, Node, shell scripts, or LLM tool wrappers can submit work, receive a job ID, and poll for completion while the relay handles concurrency, worker dispatch, and result tracking.
4. [tokengate](https://github.com/dattgoswami/tokengate)
    The internal usage metering and billing layer that sits beside your LLM application. Your app still calls Anthropic or OpenAI directly, then reports token usage to tokengate so you can answer the operational questions that matter: who used what, how much did it cost, and what should we bill or charge back?
   
---
5. [ferrum-mcp](https://github.com/dattgoswami/ferrum-mcp) 
    Production-grade Rust MCP server that gives AI agents (Claude, LangGraph) real-time access to crypto prices, DeFi yield/risk analytics, Solana wallet positions, and semantic memory — over stdio or HTTP.
6. [svm-l2](https://github.com/dattgoswami/svm-l2) SVM-based Layer 2 optimistic rollup using Agave 2.3.x (TransactionBatchProcessor) as the off-chain execution engine, Solana L1 for settlement commitments, and Celestia (mocked) for data availability. POC.
---
7. [ferrum-gateway](https://github.com/dattgoswami/ferrum-gateway) A standalone service gateway for HTTP, LLM, MCP, and agent traffic, with routing, auth, limits, streaming, observability, token budgets, and tool policy built in.
8. [secure-agent-runner](https://github.com/dattgoswami/secure-agent-runner) Standalone execution plane for coding agents: policy-checked commands, workspace snapshots, capped output/artifacts, replayable results, local backend today, Firecracker-ready design.
9. [ap2-rust](https://github.com/dattgoswami/ap2-rust) Production-shape Rust implementation of Agent Payments Protocol (AP2): canonical mandates, SD-JWT/dSD-JWT chains, JOSE crypto, A2A helpers, constraint verification, reference actors, and CLI demos.
