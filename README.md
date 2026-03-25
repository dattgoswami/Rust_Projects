# Rust Projects
1. [ferrum relay](https://github.com/dattgoswami/ferrum-relay)
    A lightweight Rust service that lets any HTTP-capable client offload fetch or compute jobs to an async execution layer. Agents written in Python, Node, shell scripts, or LLM tool wrappers can submit work, receive a job ID, and poll for completion while the relay handles concurrency, worker dispatch, and result tracking.
2. [tokengate](https://github.com/dattgoswami/tokengate)
    The internal usage metering and billing layer that sits beside your LLM application. Your app still calls Anthropic or OpenAI directly, then reports token usage to tokengate so you can answer the operational questions that matter: who used what, how much did it cost, and what should we bill or charge back?