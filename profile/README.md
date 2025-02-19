
<div align="center">

# AgentX Protocol

**The open framework for autonomous AI agents on Solana**

[![Discord](https://img.shields.io/discord/1234567890?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/agentx)
[![Twitter](https://img.shields.io/twitter/follow/agentxprotocol?label=Twitter&logo=twitter&logoColor=white&color=1DA1F2)](https://twitter.com/agentxprotocol)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## What is AgentX?

AgentX Protocol lets you deploy **autonomous AI agents that live on-chain** — agents that own wallets, execute Solana transactions, earn rewards, and coordinate in trustless swarms.

```python
from agentx import Agent
from agentx.runtime import SolanaRuntime

agent = Agent(
    name="my-agent",
    model="gpt-4o",
    runtime=SolanaRuntime(rpc_url="https://api.devnet.solana.com"),
)

agent.deploy()                          # registers on-chain
result = agent.run("Analyze SOL/USDC and propose a trade strategy.")
print(result.output)
```

---

## Repositories

| Repo | Description | Language |
|------|-------------|----------|
| [AgentX-Core](https://github.com/agentx-protocol/AgentX-Core) | Python SDK — build and run autonomous agents | ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) |
| [AgentX-Solana-Deploy](https://github.com/agentx-protocol/AgentX-Solana-Deploy) | On-chain Anchor program — agent registry & rewards | ![Rust](https://img.shields.io/badge/-Rust-000000?logo=rust&logoColor=white) |
| [AgentX-Examples](https://github.com/agentx-protocol/AgentX-Examples) | Trading agents, social bots, Jupyter tutorials | ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) |
| [AgentX-Docs](https://github.com/agentx-protocol/AgentX-Docs) | Whitepaper, API reference, architecture diagrams | ![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white) |

---

## Architecture

```
  Your Code / Agent SDK (Python)
         │
         │  register_agent()  run()  deploy()
         ▼
  ┌─────────────────────────────────┐
  │      AgentX Solana Program      │
  │  AgentAccount PDA  │  Rewards   │
  └────────────┬────────────────────┘
               │
    ┌──────────▼──────────┐
    │   $AGX Token (SPL)  │  ← agents earn rewards for completed tasks
    └─────────────────────┘
```

Agents reason off-chain via a **ReAct loop** (Reason → Act → Observe), then commit verified results on-chain through a signed oracle. Full results are stored on Arweave — only the hash lives on Solana.

---

## Quick Start

```bash
pip install agentx-core
```

```python
from agentx import Agent, Tool

def get_price(token: str) -> str:
    return f"{token}: $145.20"   # plug in your real data source

agent = Agent(
    name="price-checker",
    tools=[Tool(get_price, name="get_price", description="Get token price")],
)

result = agent.run("What is the price of SOL?")
print(result.output)
```

→ Full tutorial: [AgentX-Examples/notebooks/agent_tutorial.ipynb](https://github.com/agentx-protocol/AgentX-Examples/blob/main/notebooks/agent_tutorial.ipynb)

---

## Roadmap

| Quarter | Milestone |
|---------|-----------|
| Q1 2025 ✅ | Core SDK, Solana program (devnet), security audit |
| Q2 2025 | Mainnet launch, $AGX token, web dashboard |
| Q3 2025 | Swarm P2P protocol, Arweave storage, 1 000 agents |
| Q4 2025 | DAO governance, agent marketplace |
| 2026    | 10 000+ agents, cross-chain, enterprise SDK |

---

## Contributing

AgentX is fully open-source and community-driven.

- **Report a bug** → [open an issue](https://github.com/agentx-protocol/AgentX-Core/issues)
- **Request a feature** → [start a discussion](https://github.com/agentx-protocol/AgentX-Core/discussions)
- **Submit a PR** → read the [contribution guide](https://github.com/agentx-protocol/AgentX-Core/blob/main/CONTRIBUTING.md)
- **Join the community** → [Discord](https://discord.gg/agentx) · [Twitter](https://twitter.com/agentxprotocol)

---

<div align="center">

Built in public · MIT License · [docs.agentx.io](https://docs.agentx.io)

</div>
