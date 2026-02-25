# MemoryNet — Decentralized Personal AI Memory Subnet

> A Bittensor subnet that creates a competitive marketplace for AI memory services — the memory layer for humans AND autonomous agents. User-owned, portable, privacy-preserving memory that works across any AI provider via MCP + Skills.

## The Problem

Today, AI memory is a walled garden:

- **ChatGPT** stores your memories on OpenAI's servers — you can't export or use them elsewhere
- **Claude** offers per-project context — nothing persistent across conversations
- **Gemini** ties memory to Google's ecosystem — locked in by design

Your personal knowledge, preferences, relationships, and history — the context that makes AI truly useful — is trapped inside corporate silos. You don't own it. You can't move it. You can't use it across providers.

## The Solution

**MemoryNet** creates a decentralized, competitive marketplace for AI memory services on Bittensor. Miners compete to provide the highest-quality memory ingestion, retrieval, knowledge graph construction, and context assembly — evaluated by validators using rigorous, automated benchmarks.

The result: **user-owned AI memory** that works across any AI assistant, any provider, any device — for humans AND the rapidly growing agent economy.

## The Agent Economy Angle

MemoryNet isn't just for human users chatting with AI. It's infrastructure for the **agent economy**:

- **Autonomous agents need memory.** An agent that books flights, manages code, or handles customer support is only as good as what it remembers about you. Today, agents are stateless — they forget everything between sessions.
- **Skills + MCP + Memory = the full agent stack.** [Skills](https://github.com/skillmatic-ai/awesome-agent-skills) (the SKILL.md open standard) define what agents can *do*. MCP defines how agents *connect* to tools. MemoryNet provides what agents *know* — the persistent memory substrate that makes Skills and MCP-connected tools actually personalized.
- **Generative Engine Optimization (GEO).** As AI agents replace search engines (Gartner: 25% drop in traditional search by 2026), the "citation economy" replaces the "click economy." Agents that retrieve and cite information need structured memory to do it well. MemoryNet is the retrieval layer for agents doing GEO — better memory = better citations = better answers.
- **The TAM is massive.** It's not just 620M human AI users — it's the billions of autonomous agents being deployed across every industry. Every agent needs memory. MemoryNet is the decentralized substrate.

```
┌─────────────────────────────────────────────────┐
│              The Agent Stack                     │
├─────────────────────────────────────────────────┤
│  Skills (SKILL.md)     → What agents DO          │
│  MCP (Tools/Resources) → What agents CONNECT to  │
│  MemoryNet (Memory)    → What agents KNOW         │
└─────────────────────────────────────────────────┘
```

## How It Works

### Miners

Miners operate memory service nodes that handle four core tasks:

1. **Memory Ingestion** — Extract structured memories (facts, preferences, relationships, events) from raw conversations
2. **Memory Retrieval** — Given a natural language query, return the most relevant memories with context and provenance
3. **Knowledge Graph Construction** — Build and maintain entity-relationship graphs from accumulated memories
4. **Context Assembly** — Given a conversation history + user profile, assemble the optimal context window for any LLM

### Validators

Validators evaluate miner quality using synthetic benchmarks and real-world test cases:

| Dimension | Weight | What's Measured |
|-----------|--------|-----------------|
| Retrieval Accuracy | 35% | Precision of returned memories against ground truth |
| Retrieval Completeness | 20% | Recall — finding all relevant memories |
| Latency | 15% | Response time for queries |
| Graph Quality | 20% | Entity extraction accuracy, relationship correctness |
| Privacy Preservation | 10% | Zero data leakage between user memory stores |

### Scoring Formula

```
MinerScore = (0.35 × Accuracy) + (0.20 × Completeness) + (0.15 × LatencyScore) + (0.20 × GraphQuality) + (0.10 × PrivacyScore)
```

Where:
- `Accuracy` = cosine similarity of returned memories vs. ground truth, normalized [0,1]
- `Completeness` = |relevant_returned| / |total_relevant|
- `LatencyScore` = max(0, 1 - (response_ms / timeout_ms))
- `GraphQuality` = F1 score of entity-relationship extraction vs. gold standard
- `PrivacyScore` = 1.0 if no cross-user leakage detected, 0.0 otherwise

## Why This Is "Proof of Intelligence"

Unlike subnets that primarily test compute capacity or data throughput, MemoryNet requires genuine AI capabilities:

- **Semantic understanding** for memory retrieval (not just keyword matching)
- **Natural language understanding** for entity/subject extraction
- **Relationship inference** for knowledge graph construction
- **Contextual reasoning** for optimal context assembly
- **Privacy-aware processing** to prevent data leakage

Every miner task requires applied intelligence — there's no shortcut to producing high-quality memory services.

## Anti-Gaming Measures

1. **Rotating Evaluation Sets** — Validators use fresh, synthetically generated test scenarios each epoch to prevent miners from memorizing answers
2. **Cross-Validator Consistency** — Miner scores must be consistent across multiple independent validators
3. **Adversarial Privacy Probes** — Validators attempt to extract memories belonging to other users; any leakage results in score penalty
4. **Temporal Decay Testing** — Validators test memory freshness handling (recent memories should rank higher when relevant)
5. **Sybil Resistance** — Memory stores are keyed to cryptographic user identities; miners cannot inflate scores by creating fake users

## Architecture

```
┌─────────────────────────────────────────────┐
│           Users, Apps & Agents              │
│  (Ditto, Claude, ChatGPT, autonomous agents)│
├─────────────────────────────────────────────┤
│  Skills Layer (SKILL.md)                    │
│  (Memory-augmented agent workflows)         │
├─────────────────────────────────────────────┤
│  MCP Protocol Layer                         │
│  (Model Context Protocol — standard API)    │
├─────────────────────────────────────────────┤
│            MemoryNet Subnet (τ)             │
│  ┌─────────────┐    ┌──────────────────┐    │
│  │   Miners    │    │   Validators     │    │
│  │             │    │                  │    │
│  │ • Ingest    │◄──►│ • Accuracy       │    │
│  │ • Retrieve  │    │ • Completeness   │    │
│  │ • Graph     │    │ • Latency        │    │
│  │ • Assemble  │    │ • Graph Quality  │    │
│  │             │    │ • Privacy        │    │
│  └─────────────┘    └──────────────────┘    │
├─────────────────────────────────────────────┤
│           Bittensor Network (TAO)           │
│       Yuma Consensus • Dynamic TAO          │
└─────────────────────────────────────────────┘
```

## Market Opportunity

### Total Addressable Market

- **620M+ users** across ChatGPT, Claude, Gemini, and other AI assistants
- **Every AI interaction generates memories** that should be stored, indexed, and retrievable
- The AI memory/personalization market is projected to exceed **$15B by 2028**

### Why Now

1. **MCP + Skills are the emerging standards** — MCP (60K+ projects) defines tool connectivity; Skills (96K+ on SkillsMP) define agent workflows. MemoryNet completes the stack with persistent memory.
2. **The agent economy is exploding** — Autonomous agents are being deployed across every industry. Every agent needs persistent memory to function effectively.
3. **GEO is replacing SEO** — AI agents now mediate information retrieval. Memory quality directly determines citation quality in the "citation economy."
4. **Users are demanding data portability** — EU AI Act and growing awareness of data ownership
5. **AI assistants are converging on memory** — ChatGPT, Claude, and Gemini are all adding memory features, proving demand
6. **Bittensor enables the right incentive structure** — competition drives quality, decentralization ensures user ownership

## Go-to-Market Strategy

### Phase 1: Reference Implementation (Months 1-3)
- **Ditto** (heyditto.ai) integrates MemoryNet as its decentralized memory backend
- 500+ existing users provide immediate demand and real-world testing
- Ditto's existing knowledge graph, vector search, and MCP infrastructure serve as the reference miner implementation

### Phase 2: MCP + Skills Ecosystem (Months 4-6)
- Publish MemoryNet MCP server so any AI tool can connect
- Publish memory-augmented Skills (SKILL.md) — reusable agent workflows powered by MemoryNet memory
- Target Claude Desktop, Cursor, Windsurf, and other MCP/Skills-compatible tools
- Zero-cost user acquisition: users bring their own AI subscriptions, MemoryNet stores memories

### Phase 3: Agent Developer SDK (Months 7-12)
- Open-source SDK for AI/agent developers to add persistent memory to any application or agent
- Managed API for enterprises building agent fleets that need shared memory
- GEO toolkit: structured memory output optimized for agent retrieval and citation

### Phase 4: Memory Wallet + Agent Memory Marketplace (Year 2+)
- Consumer-facing "memory wallet" — own, manage, and port your AI memories
- Agent memory marketplace — agents can subscribe to domain-specific memory pools
- Export/import between providers
- Selective sharing (share memories with family, team, community, or agent swarms)

## Revenue Model

| Revenue Stream | Model | Target |
|---------------|-------|--------|
| API Usage | Per-query pricing via TAO | AI developers, apps |
| Subnet Emissions | TAO staking rewards | Miners and validators |
| Enterprise Memory | SaaS tier for managed memory | Companies building AI products |
| Premium Features | Advanced analytics, team memory | Power users via Ditto |

## Team

- **Peyton Spencer** — Founder & CEO, OmniAura / Ditto
- **Omar Barazanji** — Co-founder & CTO, OmniAura / Ditto
- **Sami Barazanji** — Co-founder, OmniAura / Ditto

### Relevant Experience

The team built **Ditto** (heyditto.ai) — an AI companion with the most advanced personal memory system in production:
- Persistent knowledge graph with subject extraction and vector search
- Bidirectional MCP integration (server + client)
- Multi-provider model support (OpenAI, Anthropic, Google, Meta)
- 500+ users, production-grade Go backend, SolidJS frontend

Ditto's entire memory architecture is the foundation for MemoryNet's miner reference implementation.

## Repository Structure

```
memorynet-subnet/
├── README.md                  # This file
├── docs/
│   ├── design-proposal.md     # Full subnet design proposal
│   ├── video-script.md        # 5-10 min explanation video script
│   └── social-post.md         # Public introduction post
├── pitch-deck/
│   ├── index.html             # 10-page pitch deck (reveal.js)
│   └── assets/                # Deck images and diagrams
└── diagrams/
    └── architecture.md        # System architecture diagrams
```

## Links

- **Ditto App**: [assistant.heyditto.ai](https://assistant.heyditto.ai)
- **Ditto Landing**: [heyditto.ai](https://heyditto.ai)
- **OmniAura**: [github.com/omniaura](https://github.com/omniaura)
- **Bittensor**: [bittensor.com](https://bittensor.com)

## License

MIT
