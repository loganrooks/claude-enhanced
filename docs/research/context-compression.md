# Context Compression for AI Coding Assistants

## Executive Summary

Context compression has emerged as a critical infrastructure component for production LLM applications, with 2025 research demonstrating compression ratios of 2-20x while maintaining 80-95% task accuracy. The field divides into two primary approaches: **hard prompt methods** (token removal, selective context) and **soft prompt methods** (learned embeddings). For coding assistant contexts specifically, research shows that simple observation masking often outperforms LLM-based summarization while being 52% cheaper, challenging assumptions about summarization superiority. Commercial systems like Claude and ChatGPT have implemented sophisticated context management including automatic context editing, cross-session memory, and hierarchical memory consolidation. For the claude-enhanced checkpoint/resume system, a hybrid approach combining selective context preservation, structured memory schemas, and progressive summarization offers the best balance of fidelity and efficiency.

## Why Compression Matters

### Context Window Limits

Despite significant advances in context window sizes (Claude Sonnet 4 now supports 1 million tokens, up from 200K), practical limits remain. Research consistently shows that LLM performance degrades as context grows, with models struggling to utilize all provided information effectively. The "lost in the middle" phenomenon persists even in 2025: key information positioned in the middle of long contexts is often missed or underweighted.

Context windows represent "working memory" rather than knowledge storage. Even with 1M token capacity, research from JetBrains (December 2025) notes that "most research still treats context management as more of an engineering detail than a core research problem" despite its critical impact on agent performance and cost.

### Cost Implications

Token costs scale linearly with context size, but the economic impact is multiplicative in agentic workflows where the same context is processed repeatedly. Key statistics from 2025:

- Claude Sonnet 4 charges $6/million tokens for prompts over 200K (2x standard rate)
- Light compression (2-3x) delivers 80% cost reduction with less than 5% accuracy impact
- Aggressive compression (10-20x) enables 90-95% savings
- For applications processing over 1M tokens daily, compression ROI is measured in weeks

### Latency Considerations

Beyond cost, context size directly impacts inference latency. The KV cache (key-value cache storing attention states) grows linearly with context length. Research shows:

- SqueezeAttention achieves 30-70% memory reduction and up to 2.2x throughput improvements
- NVIDIA's NVFP4 KV cache quantization cuts memory footprint by 50% with less than 1% accuracy loss
- SwiftKV demonstrated 2x better throughput translating to ~75% lower serving costs

## Prompt Compression Techniques

### LLMLingua

Developed by Microsoft Research and presented at EMNLP 2023, LLMLingua introduced a coarse-to-fine compression methodology:

1. **Budget Controller**: Maintains semantic integrity under high compression by dynamically allocating token budgets across prompt components
2. **Token-level Iterative Compression**: Models interdependence between tokens to identify truly redundant content
3. **Distribution Alignment**: Uses instruction tuning to align the compression model's token importance estimates with the target LLM

Key results:
- Up to 20x compression with minimal performance loss
- Evaluated on GSM8K (math), BBH (reasoning), ShareGPT (dialogue), and Arxiv (summarization)
- Integrated into LangChain and LlamaIndex frameworks

### LongLLMLingua

Published at ACL 2024, LongLLMLingua specifically addresses long-context scenarios with three innovations:

1. **Question-aware Coarse-to-fine Compression**: Prioritizes content relevant to the specific query
2. **Document Reordering**: Addresses position bias by placing compressed high-importance content at attention-favorable positions
3. **Dynamic Compression Ratios**: Adjusts compression based on content density

Performance:
- NaturalQuestions: 21.4% performance improvement with 4x fewer tokens
- LooGLE benchmark: 94% cost reduction
- Addresses the key insight that "LLM performance hinges on the density and position of key information"

### LLMLingua-2

Released in 2024, this version offers significant improvements:

- **Data Distillation from GPT-4**: Uses GPT-4 to generate training labels for token importance
- **BERT-level Encoder**: Small, fast model for token classification
- **Task-agnostic Design**: Generalizes across domains without task-specific fine-tuning
- **3-6x Faster**: Compared to original LLMLingua
- Better out-of-domain generalization

### Selective Context

The Selective Context approach uses a bottom language model to filter tokens without modifying them, serving as a selection mechanism. Key characteristics:

- Supports filtering at sentence, token, or phrase level
- User-configurable compression ratios
- Considered state-of-the-art for its simplicity and effectiveness
- Available for English and Chinese

### Other Hard Prompt Methods

**SCRL (Selective Context with Reinforcement Learning)**: Trains selection policy using RL to optimize downstream task performance.

**KiS (Keep it Simple)**: Focuses on extractive compression, maintaining original tokens rather than paraphrasing.

**CPC (Context-aware Prompt Compression)**: Uses a context-aware sentence encoder to measure relevance of each sentence to the query, removing irrelevant content (Liskavets et al., 2025).

### Soft Prompt Methods

Unlike hard methods that remove tokens, soft prompt methods learn continuous embeddings:

**Architecture**:
- Encoder compresses prompts into shorter sequences of special tokens
- Decoder processes compressed prompts to generate responses
- Soft prompts are trainable vectors sharing dimensions with token embeddings

**Key Methods (2025)**:

- **DAST (Dynamic Allocation of Soft Tokens)**: Allocates more soft tokens to key information, improving upon fixed allocation (ACL 2025)
- **PCC (Pretraining Context Compressor)**: Microsoft framework condensing context into embedding-based memory slots
- **SoftPromptComp**: Combines natural language summarization with dynamically generated soft prompts

**Trade-offs**:
- Higher compression potential than hard methods
- Requires training, less interpretable
- May not generalize across LLM architectures

## Summarization for Code Context

### What to Preserve

Research on context-aware code summarization identifies critical elements:

1. **Caller Context**: Methods that invoke target functions provide "why" context
2. **Purpose, not just Implementation**: Summaries should explain why code exists
3. **Structural Relationships**: Class hierarchies, module dependencies
4. **Error States and Edge Cases**: Critical for debugging contexts
5. **Recent Changes**: What was modified and why

### What Can Be Discarded

JetBrains research (December 2025) found surprising results:

- **Observation masking** (removing tool outputs) matched or beat LLM summarization in 4/5 test settings
- **LLM summaries may hide failure signals**: Summarization can smooth over indicators that agents should stop trying
- Verbose tool outputs are often redundant once decisions are made

Safe to compress:
- Successful command outputs after decisions are made
- Redundant file content once analyzed
- Intermediate reasoning steps after conclusions
- Standard boilerplate code patterns

### Code-Specific Considerations

**Context Packing Best Practices** (from industry):
- Include high-level goals and invariants upfront
- Provide examples of good solutions in the domain
- Explicitly state approaches to avoid
- Reference relevant documentation with `@docs` features

**Challenges**:
- Current summarization approaches focus on narrow code areas
- Lack description of broader program context
- Token pruning at aggressive ratios corrupts structure (text-to-SQL accuracy dropped from 0.63 to 0.37)
- Extractive methods more stable for structured content

## Memory Consolidation

### Episodic to Semantic Conversion

A February 2025 position paper titled "Episodic Memory is the Missing Piece for Long-Term LLM Agents" proposes a cognitive science-inspired framework:

**Episodic Memory**: Specific events, experiences, and their context
- Raw conversation turns
- Specific tool calls and results
- Timestamped observations

**Semantic Memory**: Generalized facts abstracted from experience
- User preferences extracted from patterns
- Project conventions discovered over time
- Reusable knowledge applicable across contexts

**Consolidation Process**:
1. Episodes are consolidated into parametric memory
2. Avoids capacity limitations
3. Enables generalization to new semantic knowledge
4. Develops procedural skills

### Progressive Summarization

**TiMem (Temporal-Hierarchical Memory)** organizes conversations through a Temporal Memory Tree:

1. Raw conversational observations at leaf level
2. Progressive abstraction up the hierarchy
3. Semantic-guided consolidation across levels
4. Time-aware durative memory for stable patterns

**Continuum Memory Architectures** describe consolidation as a background process:
- **Replay**: Traverses recent sequences to strengthen temporal chains
- **Abstraction**: Synthesizes insights from clusters (dreaming-inspired)
- **Gist Extraction**: Converts repeated episodes into semantic knowledge
- Detailed episodes fade once higher-level schemas emerge

### Importance Scoring

**SimpleMem** introduces "Semantic Lossless Compression":
1. **Semantic Structured Compression**: Filters noise at the source
2. **Recursive Consolidation**: Evolves fragmented facts into coherent knowledge
3. Memory as a "metabolic process" with active filtering

**A-MEM (Agentic Memory)** recognizes that current systems enable basic storage/retrieval but lack sophisticated organization. It dynamically organizes memories based on:
- Recency
- Relevance to current task
- User-specified utility

**Intelligent Decay**: Active forgetting mechanisms prune or consolidate based on:
- Access frequency
- Demonstrated relevance
- User-specified importance

## Commercial System Approaches

### How Claude Handles Long Conversations

**Context Awareness (Claude 4.5)**:
- Models track remaining context window ("token budget")
- Native training to persist in tasks until completion
- Understands how much space remains for work

**Context Editing (2025)**:
- Automatically clears stale tool calls and results
- Preserves conversation flow while removing outdated content
- 29% performance improvement alone
- Combined with memory tool: 39% improvement
- 100-turn evaluation: 84% token reduction

**Memory Tool**:
- File-based storage outside context window
- Enables information persistence across context limits
- "Infinite Chats" feature eliminates context limit errors

**Extended Thinking Management**:
- Previous thinking blocks automatically stripped from context
- Not carried forward as input tokens
- Preserves capacity for actual conversation

**Cross-Session Memory (2025)**:
- Available for Team/Enterprise accounts
- Remembers preferences, projects, recurring details
- Persists between separate conversations

### ChatGPT Memory Features

**April 2025 Major Update**:
- Memory became comprehensive, referencing all past conversations
- Rollout to free users: June 2025
- Detailed summary maintained and injected into each new chat

**Two Memory Types**:
1. **Saved Memories**: Explicit user instructions, auto-updated
2. **Reference Chat History**: Implicit context from past conversations

**Limitations**:
- 1,200-1,400 word total memory capacity
- Struggles with complex conversational context spanning multiple topics
- Once full, requires deletion to add new memories

### Other Systems

**Cursor IDE**:
- Indexes entire codebase for holistic understanding
- `@docs` for external documentation ingestion
- `@files` and `@folders` for explicit referencing
- ~320ms response times via local context caching
- Proactive codebase indexing reduces hallucinations

**GitHub Copilot**:
- Analyzes lines before/after cursor plus open files
- Repository context features in business plans
- Agent Mode (2025) for project-wide context
- Copilot Spaces for team documentation and standards
- ~890ms response times in large projects

**Factory.ai**:
- Persistent conversation state with rolling summaries
- Anchored summaries of earlier turns
- Summarizes only newly dropped spans
- Merges into persisted summary

## Benchmarks and Quality Metrics

### Compression Ratios Achieved

| Compression Level | Ratio | Cost Reduction | Accuracy Impact |
|-------------------|-------|----------------|-----------------|
| Light | 2-3x | 80% | <5% |
| Moderate | 5-7x | 85-90% | 5-15% |
| Aggressive | 10-20x | 90-95% | Requires validation |

**Notable Results**:
- LLMLingua: 20x compression, minimal performance loss
- LongLLMLingua: 4x compression, 21.4% performance improvement (better than baseline!)
- EvolKV: 1.5% of original KV budget, superior performance on code completion
- Palu: 91.25% compression (11.4x reduction) with quantization

### Quality Preservation Measures

**Metrics Used**:
- BLEU, ROUGE, BERTScore for text quality
- Task-specific accuracy (EM, F1)
- Hallucination rates (MiHR, MaHR)
- Perplexity preservation

**Benchmark Suites**:
- **LLM-KICK**: Knowledge-intensive tasks (FreebaseQA, MMLU)
- **LLMCBench**: Knowledge/inference abilities, generalization, trustworthiness
- **NaturalQuestions**: RAG simulation
- **LongBench-E**: Long-text understanding
- **PCToolkit**: Unified benchmark for prompt compression

**Compression Laws**:
- Cross-entropy loss increases quadratically with compression ratio
- Task accuracy drops linearly
- Provides predictive framework for quality vs compression trade-offs

## Comparison Table

| Technique | Compression Ratio | Quality Retention | Code-Suitable | Latency | Training Required |
|-----------|-------------------|-------------------|---------------|---------|-------------------|
| LLMLingua | Up to 20x | 80-95% | Moderate | Medium | No |
| LongLLMLingua | 4-8x | 85-105%* | Good | Medium | No |
| LLMLingua-2 | 10-15x | 85-95% | Good | Fast | Yes (pretrained) |
| Selective Context | 2-5x | 90-95% | Good | Fast | No |
| DAST (soft prompt) | 5-10x | 85-90% | Limited | Medium | Yes |
| Observation Masking | 2-4x | 95-100% | Excellent | Instant | No |
| KV Cache (EvolKV) | 50-100x | 85-95% | Excellent | Fast | Yes |
| Context Editing (Claude) | 2-5x | 95%+ | Excellent | Instant | No |

*LongLLMLingua can improve performance by removing distracting content

## Recommendations for claude-enhanced checkpoint/resume

Based on this research, the following recommendations apply to the checkpoint/resume system:

### 1. Adopt a Tiered Memory Architecture

Implement the cognitive science-inspired episodic/semantic distinction:

```
Episodic Layer (Short-term)
  - Raw conversation turns from current session
  - Specific tool outputs and file contents
  - Timestamped for recency tracking

Semantic Layer (Long-term)
  - Project understanding extracted from patterns
  - User preferences and workflow conventions
  - Reusable knowledge and decisions made
```

### 2. Use Observation Masking Over Summarization

JetBrains research strongly suggests observation masking is superior for coding contexts:
- Remove verbose tool outputs after decisions are made
- Preserve decision rationale but not supporting data
- Cheaper and often more effective than LLM summarization
- Avoids hiding failure signals that indicate when to stop

### 3. Implement Progressive Consolidation

Inspired by TiMem and Continuum Memory Architectures:
- Checkpoint raw state frequently (episodic preservation)
- Background consolidation process extracts semantic knowledge
- Detailed episodes fade as schemas emerge
- Resume can load semantic layer plus recent episodic content

### 4. Structure Memory with Serena Integration

Leverage existing Serena memory infrastructure:
```
checkpoint_<timestamp>/
  session_state.md      # Current task, blockers, decisions
  episodic_recent.md    # Last N conversation turns (compressed)
  semantic_project.md   # Accumulated project understanding
  files_modified.md     # File paths and change summaries
```

### 5. Apply Selective Compression

For the checkpoint content itself:
- **Keep verbatim**: Code snippets, error messages, user instructions
- **Summarize**: File exploration results, successful operations
- **Discard**: Redundant tool calls, superseded information

### 6. Implement Importance Scoring

Track importance signals during session:
- User corrections (high importance)
- Repeated references to same content (consolidate)
- One-off explorations (safe to compress)
- Blockers and decisions (always preserve)

### 7. Design for 3-5x Compression Target

Based on benchmarks:
- Start conservative at 2-3x for checkpoint content
- Test quality with resume operations
- Light compression minimizes resume confusion
- Aggressive compression only for very long sessions

### 8. Handle Code Context Specially

Code requires different treatment than prose:
- Preserve structural relationships (imports, class hierarchies)
- Keep error messages verbatim
- Summarize file contents but preserve critical sections
- Never compress active working file content

### 9. Enable Incremental Checkpoints

Rather than full state dumps:
- Maintain rolling semantic summary
- Append only new episodic content to checkpoints
- Resume reconstructs from semantic + recent episodic
- Reduces checkpoint size and resume latency

### 10. Add Context Budget Awareness

Following Claude's context awareness approach:
- Track token usage during session
- Trigger proactive checkpointing at thresholds (e.g., 75% context)
- Include remaining capacity in checkpoint metadata
- Resume with awareness of available space

---

## Sources

- [LLMLingua (EMNLP 2023)](https://arxiv.org/abs/2310.05736)
- [LongLLMLingua (ACL 2024)](https://arxiv.org/abs/2310.06839)
- [Microsoft LLMLingua Project](https://www.llmlingua.com/)
- [Prompt Compression Survey (NAACL 2025)](https://aclanthology.org/2025.naacl-long.368/)
- [JetBrains Context Management Research (December 2025)](https://blog.jetbrains.com/research/2025/12/efficient-context-management/)
- [Claude Context Windows Documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Claude Context Management](https://anthropic.com/news/context-management)
- [Memory in the Age of AI Agents Survey](https://arxiv.org/abs/2512.13564)
- [Episodic Memory for LLM Agents (February 2025)](https://arxiv.org/pdf/2502.06975)
- [TiMem: Temporal-Hierarchical Memory](https://arxiv.org/html/2601.02845v1)
- [SimpleMem: Efficient Lifelong Memory](https://arxiv.org/html/2601.02553v1)
- [ChatGPT Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq)
- [KV Cache Compression Review](https://arxiv.org/pdf/2508.06297)
- [Factory.ai Context Compression](https://factory.ai/news/compressing-context)
- [Cursor vs Copilot Comparison](https://zapier.com/blog/cursor-vs-copilot/)
