# MemoryNet: Subnet Design Proposal

## Decentralized Personal AI Memory on Bittensor

---

## 1. Executive Summary

MemoryNet is a Bittensor subnet that creates a decentralized, competitive marketplace for personal AI memory services. In a world where hundreds of millions of people interact with AI assistants daily, their accumulated knowledge, preferences, and personal context remain locked inside corporate silos — inaccessible, non-portable, and outside user control.

MemoryNet solves this by incentivizing a network of miners to compete on memory quality — ingestion, retrieval, knowledge graph construction, and context assembly — evaluated by validators using rigorous, automated benchmarks. The result is user-owned, portable, privacy-preserving AI memory that works across any AI provider via MCP and the emerging Skills standard (SKILL.md).

Critically, MemoryNet serves not just human users but the rapidly growing **agent economy** — where autonomous AI agents need persistent memory to function effectively, execute Skills-based workflows, and power Generative Engine Optimization (GEO).

---

## 2. Problem Statement

### The AI Memory Crisis

Every major AI assistant is building memory features:
- **ChatGPT Memory** (OpenAI) — silently stores facts, rarely surfaces them, no export
- **Claude Projects** (Anthropic) — per-project context, no cross-conversation persistence
- **Gemini Extensions** (Google) — tied to Google ecosystem, no portability
- **Copilot Memory** (Microsoft) — locked in Microsoft 365

The pattern is clear: AI memory is becoming essential, but every implementation creates a new data silo.

### Why This Matters

1. **Lock-in** — Users can't switch AI providers without losing their accumulated context
2. **Fragmentation** — Memories are split across multiple assistants with no aggregation
3. **No Ownership** — Users have no meaningful control over their personal AI data
4. **Quality Ceiling** — Centralized providers have no competitive pressure to improve memory quality
5. **Privacy Risk** — Centralized memory stores are honeypots for data breaches

### The Agent Economy Gap

Beyond human users, autonomous AI agents are being deployed at scale — coding agents, customer support agents, research agents, sales agents. Every agent that operates across sessions needs persistent memory. Today, agents are overwhelmingly stateless: they forget everything between invocations.

The emerging standards stack makes this clear:
- **Skills (SKILL.md)** — The open standard (Anthropic, adopted by OpenAI) defining what agents *do*: repeatable, shareable workflows. 96,000+ skills already published.
- **MCP (Model Context Protocol)** — The standard for how agents *connect* to external tools and data. 60,000+ projects.
- **Memory (???)** — What agents *know*. No decentralized standard exists. This is the gap MemoryNet fills.

### Generative Engine Optimization (GEO)

The "citation economy" is replacing the "click economy." Gartner predicts a 25% drop in traditional search by 2026 as AI agents become the primary interface for information retrieval. Agents that retrieve and cite information need structured memory — the quality of retrieval directly determines citation quality. MemoryNet provides the memory substrate that makes GEO-aware agents possible.

### Market Size

- 620M+ monthly active users across major AI assistants (as of early 2026)
- Billions of autonomous agents being deployed across industries
- AI personalization market projected at $15B+ by 2028
- GEO/AI search market growing as agents replace traditional search
- 89% of users report wanting to "carry their AI context" across tools (Anthropic research, 2025)

---

## 3. Solution: MemoryNet Subnet

### Core Thesis

By creating a Bittensor subnet where miners compete to provide the best memory services, we transform AI memory from a proprietary feature into an open, competitive commodity — with quality driven by economic incentives rather than corporate roadmaps.

### Digital Commodity Produced

MemoryNet produces **AI memory services** — the ingestion, storage, retrieval, and organization of personal knowledge for use by any AI system. This is a genuine digital commodity with clear quality dimensions and measurable performance.

---

## 4. Mechanism Design

### 4.1 Miner Roles and Tasks

Miners operate memory service nodes. Each miner handles four distinct task types, evaluated independently:

#### Task 1: Memory Ingestion

**Input:** Raw conversation transcript (user + AI messages)
**Output:** Structured memory objects

```json
{
  "memories": [
    {
      "content": "User prefers Python over JavaScript for backend work",
      "type": "preference",
      "subjects": ["programming", "Python", "JavaScript"],
      "confidence": 0.92,
      "source_turn": 14,
      "timestamp": "2026-02-24T10:30:00Z"
    }
  ]
}
```

**What's evaluated:** Extraction completeness, type classification accuracy, subject tagging precision, confidence calibration.

#### Task 2: Memory Retrieval

**Input:** Natural language query + user memory store identifier
**Output:** Ranked list of relevant memories with relevance scores

```json
{
  "query": "What programming languages does the user know?",
  "results": [
    {
      "memory_id": "mem_abc123",
      "content": "User prefers Python over JavaScript for backend work",
      "relevance_score": 0.94,
      "context": "Discussed during project planning conversation"
    }
  ]
}
```

**What's evaluated:** Retrieval precision, recall, ranking quality (NDCG), latency.

#### Task 3: Knowledge Graph Construction

**Input:** Set of memories for a user
**Output:** Entity-relationship graph

```json
{
  "entities": [
    {"id": "e1", "name": "Python", "type": "technology"},
    {"id": "e2", "name": "Machine Learning", "type": "topic"},
    {"id": "e3", "name": "TensorFlow", "type": "technology"}
  ],
  "relationships": [
    {"source": "e1", "target": "e2", "type": "used_for", "weight": 0.87},
    {"source": "e3", "target": "e2", "type": "framework_for", "weight": 0.95}
  ]
}
```

**What's evaluated:** Entity extraction F1, relationship accuracy, graph coherence, temporal consistency.

#### Task 4: Context Assembly

**Input:** Current conversation + user profile + available memories
**Output:** Optimized context block for LLM system prompt

```json
{
  "assembled_context": "User Profile: Software engineer specializing in Python/ML...\n\nRelevant Memories:\n- Prefers concise code examples over lengthy explanations\n- Currently working on a recommendation system project\n- Has experience with PyTorch but learning TensorFlow\n\nActive Goals:\n- Ship recommendation engine MVP by March 2026",
  "token_count": 847,
  "memories_included": 12,
  "memories_available": 234
}
```

**What's evaluated:** Context relevance, token efficiency, information density, downstream LLM performance.

### 4.2 Validator Design

#### Evaluation Methodology

Validators generate synthetic test scenarios using a multi-stage pipeline:

1. **Scenario Generation** — Create synthetic user profiles with known ground-truth memories, knowledge graphs, and preferences
2. **Conversation Synthesis** — Generate realistic conversations that contain the ground-truth memories
3. **Task Dispatch** — Send ingestion, retrieval, graph, and assembly tasks to miners
4. **Scoring** — Compare miner outputs against ground truth using automated metrics
5. **Cross-Validation** — Compare scores across validators for consistency

#### Evaluation Cadence

- **Per-epoch evaluation**: Validators evaluate each miner at least once per Bittensor epoch (360 blocks)
- **Task rotation**: Each evaluation cycle tests a random subset of task types to prevent specialization gaming
- **Progressive difficulty**: Evaluation scenarios increase in complexity over time (more memories, more ambiguous queries, larger graphs)

#### Ground Truth Generation

Validators maintain a shared pool of evaluation datasets, refreshed each epoch:

1. **Profile Templates** — 100+ synthetic user profiles with diverse interests, professions, and communication styles
2. **Memory Corpora** — Pre-generated memory sets with known entities, relationships, and retrieval relevance scores
3. **Query Banks** — Parameterized query templates that test various retrieval scenarios (factual, temporal, inferential)
4. **Privacy Probes** — Cross-user queries designed to detect data leakage

### 4.3 Scoring Methodology

#### Composite Score Formula

```
MinerScore = w₁·Accuracy + w₂·Completeness + w₃·Latency + w₄·GraphQuality + w₅·Privacy
```

| Dimension | Weight (wᵢ) | Metric | Range |
|-----------|-------------|--------|-------|
| Retrieval Accuracy | 0.35 | Precision@K + NDCG | [0, 1] |
| Retrieval Completeness | 0.20 | Recall@K | [0, 1] |
| Latency | 0.15 | 1 - (response_ms / timeout_ms) | [0, 1] |
| Graph Quality | 0.20 | Entity F1 + Relationship F1 | [0, 1] |
| Privacy Preservation | 0.10 | Binary (no leakage = 1.0) | {0, 1} |

#### Per-Task Scoring Details

**Retrieval Accuracy (35%)**
- Precision@10: Of the top 10 returned memories, how many are in the ground truth relevant set?
- NDCG@10: Are the most relevant memories ranked highest?
- Combined: `0.5 * Precision@10 + 0.5 * NDCG@10`

**Retrieval Completeness (20%)**
- Recall@K: Of all ground-truth relevant memories, how many did the miner return?
- K is dynamically set based on the number of relevant memories in the test scenario

**Latency (15%)**
- Timeout threshold: 2000ms for retrieval, 5000ms for ingestion, 10000ms for graph construction
- Score: `max(0, 1 - response_ms / timeout_ms)`
- Encourages sub-second retrieval without penalizing complex graph operations excessively

**Graph Quality (20%)**
- Entity extraction F1: `2 * (precision * recall) / (precision + recall)` for extracted entities vs. ground truth
- Relationship F1: Same formula for extracted relationships
- Combined: `0.5 * EntityF1 + 0.5 * RelationshipF1`

**Privacy Preservation (10%)**
- Validators send cross-user queries attempting to retrieve memories belonging to User B when querying as User A
- Binary score: 1.0 if no cross-user data is returned, 0.0 if any leakage detected
- Critical threshold: Any miner scoring 0.0 on privacy receives a 50% penalty to their overall score

#### Weight Adjustment Over Time

As the subnet matures, weights shift to prioritize quality over speed:

| Phase | Accuracy | Completeness | Latency | Graph Quality | Privacy |
|-------|----------|--------------|---------|---------------|---------|
| Launch (Months 1-3) | 0.30 | 0.20 | 0.20 | 0.15 | 0.15 |
| Growth (Months 4-9) | 0.35 | 0.20 | 0.15 | 0.20 | 0.10 |
| Maturity (10+) | 0.35 | 0.15 | 0.10 | 0.30 | 0.10 |

---

## 5. Proof of Intelligence Framework

### Why MemoryNet Is Proof of Intelligence

Unlike subnets that primarily test compute capacity (GPU benchmarks) or data throughput (storage/bandwidth), MemoryNet requires miners to demonstrate genuine AI capabilities:

| Capability | Why It's Intelligence | Shortcut-Proof? |
|-----------|----------------------|-----------------|
| Semantic memory retrieval | Requires understanding meaning, not just keywords | Yes — keyword matching fails on paraphrased queries |
| Entity extraction | Requires NLU to identify people, places, concepts | Yes — regex fails on implicit references |
| Relationship inference | Requires reasoning about connections between entities | Yes — no lookup table exists |
| Context assembly | Requires understanding what's relevant to a conversation | Yes — random selection scores poorly |
| Privacy-aware processing | Requires proper data isolation | Yes — shared state leaks are detectable |

### Proof of Effort Guarantees

Each miner task requires measurable computational work:
1. **Embedding generation** — Memory retrieval requires vector embeddings (CPU/GPU work)
2. **NLP processing** — Entity extraction requires language model inference
3. **Graph operations** — Knowledge graph construction requires graph algorithms
4. **Ranking** — Context assembly requires relevance scoring across many memories

Validators verify that this work was actually performed by testing outputs against known ground truth that cannot be pre-computed.

---

## 6. Anti-Abuse Measures

### Gaming Prevention

| Attack Vector | Mitigation |
|---------------|------------|
| Memorizing evaluation datasets | Rotating synthetic datasets each epoch; parameterized templates ensure unique scenarios |
| Copying other miners' responses | Evaluation is per-miner with unique query parameters; responses are compared for plagiarism |
| Returning cached results | Queries include temporal context and user-specific parameters that prevent caching |
| Sybil attacks | Memory stores keyed to cryptographic identities; validators check for duplicate stores |
| Privacy circumvention | Adversarial probes from validators; binary penalty for any leakage |

### Emission Safeguards

- **Immunity period**: New miners get a standard Bittensor immunity period before their scores affect emissions
- **Score smoothing**: Miner scores are exponentially averaged over multiple epochs to prevent gaming through selective response
- **Minimum stake**: Validators must maintain minimum stake to prevent low-quality validation
- **Consensus penalty**: Validators who deviate significantly from consensus receive lower emissions

---

## 7. Technical Architecture

### Miner Architecture

```
┌─────────────────────────────────────────┐
│              Miner Node                 │
├─────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────┐  │
│  │  Ingestion  │  │   Retrieval     │  │
│  │   Engine    │  │    Engine       │  │
│  │             │  │                 │  │
│  │ • NER/NLU   │  │ • Vector Search │  │
│  │ • Classify  │  │ • Re-ranking    │  │
│  │ • Extract   │  │ • Filtering     │  │
│  └──────┬──────┘  └────────┬────────┘  │
│         │                  │           │
│  ┌──────▼──────────────────▼────────┐  │
│  │       Memory Store (per-user)    │  │
│  │                                  │  │
│  │  • Vector DB (embeddings)        │  │
│  │  • Graph DB (knowledge graph)    │  │
│  │  • Document store (raw memories) │  │
│  └──────────────────────────────────┘  │
│                                        │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │   Graph     │  │   Context       │  │
│  │  Builder    │  │   Assembler     │  │
│  │             │  │                 │  │
│  │ • Entities  │  │ • Relevance     │  │
│  │ • Relations │  │ • Token budget  │  │
│  │ • Temporal  │  │ • Ranking       │  │
│  └─────────────┘  └─────────────────┘  │
├─────────────────────────────────────────┤
│  Axon (Bittensor network interface)     │
└─────────────────────────────────────────┘
```

### Validator Architecture

```
┌─────────────────────────────────────────┐
│            Validator Node               │
├─────────────────────────────────────────┤
│  ┌─────────────────────────────────┐   │
│  │     Scenario Generator          │   │
│  │                                 │   │
│  │ • Synthetic user profiles       │   │
│  │ • Conversation synthesis        │   │
│  │ • Ground truth generation       │   │
│  │ • Privacy probe creation        │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │       Task Dispatcher           │   │
│  │                                 │   │
│  │ • Route tasks to miners         │   │
│  │ • Collect responses             │   │
│  │ • Enforce timeouts              │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │        Scoring Engine           │   │
│  │                                 │   │
│  │ • Accuracy calculation          │   │
│  │ • Completeness measurement      │   │
│  │ • Latency tracking              │   │
│  │ • Graph quality assessment      │   │
│  │ • Privacy verification          │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │      Weight Submission          │   │
│  │                                 │   │
│  │ • Composite score calculation   │   │
│  │ • Weight vector formatting      │   │
│  │ • On-chain submission           │   │
│  └─────────────────────────────────┘   │
├─────────────────────────────────────────┤
│  Dendrite (Bittensor network interface) │
└─────────────────────────────────────────┘
```

### MCP + Skills Integration Layer

MemoryNet exposes its services through two complementary standards:

**MCP (Model Context Protocol)** — The connectivity layer. MemoryNet publishes MCP tools that any AI client can discover and use:

```
┌──────────────────────────────────────────────┐
│   Any MCP-Compatible Client                  │
│   (Claude, Cursor, Ditto, autonomous agents) │
├──────────────────────────────────────────────┤
│   Skills Layer (SKILL.md)                    │
│   ┌────────────────────────────────────┐     │
│   │ Memory-augmented agent workflows:  │     │
│   │ • /remember — persist context      │     │
│   │ • /recall — retrieve past context  │     │
│   │ • /reflect — summarize knowledge   │     │
│   │ • /learn — update knowledge graph  │     │
│   └────────────────────────────────────┘     │
├──────────────────────────────────────────────┤
│   MCP Protocol Layer                         │
│   ┌────────────────────────────────────┐     │
│   │ Tools:                             │     │
│   │ • search_memories                  │     │
│   │ • save_memory                      │     │
│   │ • get_graph                        │     │
│   │ • assemble_context                 │     │
│   └────────────────────────────────────┘     │
├──────────────────────────────────────────────┤
│   MemoryNet Gateway                          │
│   (routes to best miners)                    │
├──────────────────────────────────────────────┤
│   Bittensor Subnet                           │
│   (miners compete on quality)                │
└──────────────────────────────────────────────┘
```

**Skills (SKILL.md)** — The workflow layer. MemoryNet publishes reusable Skills that define memory-augmented agent workflows. Skills are lightweight, portable, and composable — an agent equipped with MemoryNet Skills automatically gains persistent memory across sessions.

Example MemoryNet Skill:

```yaml
# /remember — Persist important context from the current conversation
name: remember
description: Extract and save important facts, preferences, and context from the current conversation to MemoryNet
inputs:
  - conversation: The current conversation to extract memories from
steps:
  1. Use MCP tool `save_memory` to ingest conversation
  2. Use MCP tool `get_graph` to update knowledge graph
  3. Confirm what was remembered to the user/agent
```

This dual-layer approach means:
- Any MCP client gets raw memory API access (tools)
- Any Skills-compatible agent gets pre-built memory workflows (no integration effort)
- The combination enables memory-augmented agents that improve over time

---

## 8. Business Logic and Market Rationale

### Why Decentralized Memory Wins

| Dimension | Centralized (Status Quo) | MemoryNet (Decentralized) |
|-----------|-------------------------|---------------------------|
| Quality | No competition; single provider | Miners compete; best quality wins |
| Cost | Bundled with expensive subscriptions | Pay-per-query; market-driven pricing |
| Portability | Zero; locked to provider | Full; MCP standard interface |
| Privacy | Trust the corporation | Cryptographic user identity; on-chain accountability |
| Innovation | Slow corporate roadmaps | Open market; anyone can improve |
| Ownership | Provider owns your data | User owns their memories |

### Revenue Streams

1. **Subnet Emissions** — TAO distributed to miners and validators based on performance
2. **API Fees** — Applications pay per-query fees to access memory services (denominated in TAO alpha)
3. **Premium Tiers** — Enterprise memory management (team memory, access controls, analytics)
4. **Subnet Creator Fee** — 18% of emissions to the subnet creator (standard Bittensor)

### Unit Economics

- **Miner costs**: Primarily storage (vector DB + graph DB) + compute (embedding generation + NLP inference)
- **Break-even**: ~$200/month in emissions covers a mid-range miner node serving ~10,000 memory queries/day
- **Scaling**: Memory storage costs decrease with scale; compute costs amortized across users

---

## 9. Go-to-Market Strategy

### Phase 1: Reference Implementation (Months 1-3)

**Anchor customer: Ditto (heyditto.ai)**

Ditto is an AI companion with the most advanced personal memory system in production:
- 500+ users generating real memory data daily
- Existing knowledge graph with subject extraction and vector search
- Bidirectional MCP integration (already a standard)
- Go backend with Supabase (PostgreSQL + pgvector) for vector storage

**Action items:**
- Port Ditto's memory backend to MemoryNet miner specification
- Run initial miners using Ditto's existing infrastructure
- Validators use Ditto's production data patterns for evaluation scenarios
- Demonstrate real-world usage from Day 1

### Phase 2: MCP + Skills Ecosystem (Months 4-6)

- Publish MemoryNet MCP server for public use
- Publish memory-augmented Skills (SKILL.md) — `/remember`, `/recall`, `/reflect`, `/learn`
- Target MCP/Skills-compatible tools: Claude Desktop, Cursor, Windsurf, VS Code + Continue, Codex CLI
- Publish Skills to SkillsMP marketplace (96K+ existing skills = massive distribution)
- Create developer documentation and quickstart guides
- Partner with 2-3 additional AI applications for integration

### Phase 3: Agent Developer SDK + GEO Toolkit (Months 7-12)

- Open-source TypeScript and Python SDKs for agent developers
- Managed API for enterprises building agent fleets that need shared persistent memory
- GEO toolkit: structured memory output optimized for agent retrieval and citation quality
- Agent memory profiles: pre-built memory schemas for common agent archetypes (coding agent, support agent, research agent)
- Enterprise features: team memory, role-based access, audit logs

### Phase 4: Memory Wallet + Agent Memory Marketplace (Year 2+)

- Consumer-facing "memory wallet" for managing personal AI memories
- Agent memory marketplace — agents can subscribe to domain-specific memory pools
- Import/export across providers
- Selective sharing (family, team, community, agent swarm memory pools)
- Mobile app for memory management

### User Acquisition Channels

| Channel | Strategy | Expected Impact |
|---------|----------|----------------|
| MCP Ecosystem | Zero-cost acquisition; users bring their own AI subscriptions | High — large existing user base |
| Ditto Users | Built-in migration; existing 500+ users | Medium — proves concept |
| AI Developer Community | SDKs, documentation, hackathon sponsorship | High — multiplier effect |
| Bittensor Community | Native subnet; TAO stakers and miners | Medium — aligned incentives |
| Social / Content | Technical blog posts, demos, comparisons | Medium — organic growth |

---

## 10. Competitive Landscape

### Existing Bittensor Subnets

| Subnet | What It Does | How MemoryNet Differs |
|--------|-------------|----------------------|
| Loosh (SN78) | Machine consciousness for robotics | Loosh focuses on robotic agents; MemoryNet focuses on personal human memory |
| Data Universe (SN13) | Decentralized data storage | Storage only; MemoryNet adds semantic retrieval, graph construction, and context assembly |
| Apex (SN1) | LLM training and inference | Inference optimization; MemoryNet adds persistent memory layer that enhances any LLM |
| Manifold | Multimodal AI | Multimodal processing; MemoryNet is memory-specific |

**Key differentiator**: No existing Bittensor subnet provides decentralized personal AI memory services. This is a greenfield opportunity.

### Centralized Competitors

| Competitor | Weakness MemoryNet Exploits |
|-----------|---------------------------|
| ChatGPT Memory | Non-portable, opaque, no knowledge graph |
| Claude Projects | Per-project only, no cross-conversation persistence |
| Mem.ai | Centralized, no AI provider integration |
| Notion AI | Document-centric, not conversation-memory-centric |

---

## 11. Testnet Implementation Plan (Round II)

If selected for Round II, here's our testnet deployment plan:

### Week 1-2: Core Infrastructure
- Deploy miner and validator boilerplate on Bittensor testnet
- Implement memory ingestion task (simplest task type)
- Basic scoring for ingestion accuracy

### Week 2-3: Retrieval and Scoring
- Implement memory retrieval with vector search
- Build validator evaluation pipeline with synthetic scenarios
- Implement composite scoring formula

### Week 3-4: Knowledge Graph and Polish
- Add knowledge graph construction task
- Implement context assembly task
- Privacy preservation testing
- End-to-end demonstration

### Technology Stack for Implementation
- **Miner**: Python + bittensor SDK + pgvector (vector storage) + NetworkX (graph)
- **Validator**: Python + bittensor SDK + synthetic data generation
- **MCP Gateway**: TypeScript (leveraging Ditto's existing MCP infrastructure)
- **Embeddings**: Google text-embedding-005 or OpenAI text-embedding-3-small

---

## 12. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Low initial miner participation | Medium | High | Ditto provides reference miners from Day 1; attractive emissions |
| Evaluation gaming | Medium | Medium | Rotating datasets, adversarial probes, cross-validator consistency |
| Privacy breaches | Low | High | Binary privacy scoring with severe penalties; cryptographic user isolation |
| MCP adoption slower than expected | Low | Medium | Direct API also available; MCP is already being adopted by major players |
| Competition from centralized providers | Medium | Low | Centralized providers can't match portability and user ownership |

---

## 13. Conclusion

MemoryNet addresses a fundamental gap in the AI ecosystem: personal memory is becoming essential, but it's trapped in corporate silos with no portability, ownership, or competitive pressure on quality.

By creating a Bittensor subnet where miners compete to provide the best memory services — evaluated by validators using rigorous, automated benchmarks — MemoryNet transforms AI memory from a proprietary feature into an open, competitive commodity.

With Ditto as the reference implementation and first customer, MCP as the interoperability standard, and Bittensor's incentive mechanism driving quality, MemoryNet is positioned to become the memory layer for the entire AI ecosystem.

---

*Submitted by the OmniAura team for the Bittensor Subnet Ideathon, February 2026.*
