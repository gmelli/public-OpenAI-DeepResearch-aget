# OpenAI DeepResearch AGET Cognitive Agent

A cognitive research agent designed to combine OpenAI's Agents orchestration with the Deep Research API, with continuous learning and intelligent routing.

**AGET Framework Version**: see `aget_version` in [.aget/version.json](.aget/version.json) | **Archetype**: Analyst

## 📌 Status

**The research engine described below is a design. Its code is not in this repository.** The packages `src/core`, `src/apis` and `src/agents` hold only an `__init__.py` that imports modules which were never committed, so importing them fails. There is no `requirements.txt` and nothing to install.

What works today is the agent itself: its instructions ([AGENTS.md](AGENTS.md)), skills (`.claude/skills/`), session and health scripts (`scripts/`), and recorded lessons (`.aget/evolution/`). See [Working With This Repository](#-working-with-this-repository).

The sections marked *(design)* describe the intended behavior, not measured results.

## 🧠 About DeepThink *(design)*

DeepThink is a meticulous research companion that doesn't just answer questions - it learns, adapts, and improves with every interaction. Built on the proven OpenAI_DeepResearch dual-implementation architecture, it intelligently routes queries to the optimal research method and continuously refines its strategies.

## ✨ Key Features *(design)*

### Dual Research Engines
- **OpenAI Agents System**: Multi-agent orchestration for technical queries (30-60s)
- **Deep Research API**: Professional-grade comprehensive research (2-5 min)

### Intelligent Routing
- Auto-selects optimal method based on query analysis
- Pattern recognition improves routing accuracy over time
- Fallback mechanisms ensure reliability

### Cognitive Capabilities
- **Memory System**: Remembers successful patterns and source quality
- **Learning Loop**: Improves through usage and feedback
- **Synthesis Engine**: Combines multiple information streams
- **Citation Management**: Professional-grade citations with validation

## 🚀 Working With This Repository

Requires Python 3 and Git. The commands below run from the repository root; the test command also needs `pytest`.

```bash
git clone https://github.com/gmelli/public-OpenAI-DeepResearch-aget.git
cd public-OpenAI-DeepResearch-aget

python3 scripts/wake_up.py                       # session briefing
python3 scripts/health_check.py                  # structure and governance checks
python3 scripts/study_topic.py --topic "routing" # search the knowledge base
python3 -m pytest tests -q                       # test suite
```

To work with the agent, open the repository in a coding agent that reads `AGENTS.md`, such as Claude Code or Codex CLI. Start it from the repository root: Claude Code does not load this repository's hooks for a session started in a subfolder.

## 🧪 Intended Research Interface *(design)*

None of the Python below runs yet.

### Basic Usage
```python
from src.core.router import ResearchRouter

# Initialize the cognitive agent
agent = ResearchRouter()

# Let DeepThink handle your research
result = await agent.research(
    "What are the latest advances in LLM orchestration frameworks?"
)

print(f"Method used: {result.method}")
print(f"Research findings: {result.content}")
print(f"Citations: {result.citations}")
```

## 🏗️ Architecture *(design)*

### Three-Tier Design
1. **Research Layer**: OpenAI Agents + Deep Research API
2. **Intelligence Layer**: Routing, learning, synthesis
3. **Memory Layer**: Patterns, citations, preferences

### Agent Pipeline
```
Query → Analyzer → Router → Research Engine → Synthesizer → Memory → Result
         ↑                                                      ↓
         └──────────── Learning Feedback Loop ─────────────────┘
```

## 📊 Performance Targets *(design)*

| Metric | OpenAI Agents | Deep Research API |
|--------|--------------|-------------------|
| Speed | 30-60 sec | 2-5 min |
| Depth | Good | Excellent |
| Citations | Basic | Professional |
| Customization | High | Medium |

## 🎯 Use Cases *(design)*

### Technical Implementation
```python
# Quick technical questions
result = await agent.research(
    "How to implement error handling in LangChain?",
    method="agents"  # Force specific method
)
```

### Comprehensive Analysis
```python
# Deep research for strategic decisions
result = await agent.research(
    "Analyze the competitive landscape of AI agent frameworks",
    method="deep_research"  # Force comprehensive research
)
```

### Auto-Selection (Recommended)
```python
# Let DeepThink choose the best approach
result = await agent.research(
    "Your research question here"
    # No method specified - uses intelligent routing
)
```

## 📈 Continuous Learning *(design)*

DeepThink is meant to improve through:
- **Pattern Recognition**: Learns optimal query-method mappings
- **Source Evaluation**: Tracks reliability of information sources
- **User Preferences**: Adapts to your research style
- **Performance Metrics**: Optimizes for speed and quality

## 🔧 Configuration *(design)*

### Environment Variables
```bash
OPENAI_API_KEY=your-api-key
DEEP_RESEARCH_MODEL=o3-deep-research-2025-06-26
AGENT_MODEL=gpt-4o
ENABLE_LEARNING=true
CACHE_RESULTS=true
```

### Custom Settings
```python
agent = ResearchRouter(
    learning_enabled=True,
    cache_ttl=3600,
    routing_threshold=0.7,
    max_retries=3
)
```

## 📚 Documentation

- [Current state and future vision](DEEP_RESEARCH_AGENT.md)
- [Implementation plan](IMPLEMENTATION_PLAN.md)
- [Memory strategy](MEMORY_PERSISTENCE_STRATEGY.md)
- [Working with other agents](CROSS_AGET_INTEGRATION.md)
- [Recorded lessons](.aget/evolution/)

## 🤝 Contributing

Contributions are welcome. Please open an issue first to describe the change.

## 📄 License

Apache License 2.0 - see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments

Built on the foundation of OpenAI_DeepResearch, enhanced with AGET cognitive patterns.

---
*DeepThink - Your cognitive research companion*
*Version 1.0.0 | AGET Framework*
