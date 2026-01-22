# Self-Improvement Patterns for AI Systems

## Executive Summary

This report synthesizes current research and production patterns for AI self-improvement, focusing on infrastructure requirements, safety considerations, and practical implementation strategies. The landscape in 2025-2026 shows a maturing field where self-improvement mechanisms are moving from experimental frameworks into production systems, albeit with significant safety guardrails.

Key findings:

1. **Constitutional AI** provides a foundational approach where AI systems critique and revise their own outputs against defined principles, reducing reliance on human feedback while maintaining alignment.

2. **Production feedback loops** are now standard practice, with companies implementing continuous learning pipelines that collect user signals, evaluate performance, and trigger model updates or prompt optimizations.

3. **Autonomous agent frameworks** (AutoGPT, BabyAGI, MetaGPT) demonstrate self-directed improvement patterns but require bounded autonomy and human oversight for production safety.

4. **DSPy and automatic prompt optimization** represent the most practical near-term approach, treating prompts as optimizable code rather than static text.

5. **Safety infrastructure** is non-negotiable: rollback mechanisms, sandbox testing, human-in-the-loop approval workflows, and bounded self-modification scopes are essential components.

For claude-enhanced, a phased approach is recommended: start with signal collection and manual review, progress to semi-automated prompt optimization with human gates, and defer fully autonomous modification until safety infrastructure matures.

---

## What is AI Self-Improvement?

### Definitions and Scope

AI self-improvement refers to mechanisms by which AI systems enhance their own capabilities, behaviors, or outputs over time. This encompasses a spectrum from simple feedback incorporation to fully autonomous self-modification.

The term carries significant weight in AI safety discourse. As noted in alignment research, future advanced AI agents might seek to acquire resources, proliferate, or evade shutdown - behaviors that could emerge from self-improvement mechanisms even if not explicitly programmed ([Alignment Forum - AI Alignment Survey](https://dl.acm.org/doi/10.1145/3770749)).

For practical purposes, we distinguish between:

- **Behavioral improvement**: Adjusting responses based on feedback without modifying underlying code
- **Prompt/configuration improvement**: Optimizing prompts, parameters, or tool configurations
- **Capability improvement**: Extending tools, adding new skills, or modifying decision logic
- **Architectural improvement**: Changing the system's fundamental structure

### Types of Self-Improvement

**1. Supervised Self-Improvement**
Human-curated feedback drives improvements. Examples include RLHF pipelines where human preferences train reward models that guide future outputs ([CMU ML Blog - RLHF Tutorial](https://blog.ml.cmu.edu/2025/06/01/rlhf-101-a-technical-tutorial-on-reinforcement-learning-from-human-feedback/)).

**2. Self-Supervised Improvement**
The system generates its own training signals. Constitutional AI exemplifies this: the model critiques its outputs against principles and revises them, creating training data without human labels ([Anthropic Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback)).

**3. Autonomous Improvement**
The system independently identifies areas for enhancement and implements changes. AutoGPT-style agents attempt this by breaking goals into subtasks and executing them with minimal human intervention ([AutoGPT Review 2025](https://aiagentinsider.ai/autogpt-review/)).

**4. Collaborative Improvement**
Multiple agents or human-AI teams work together to identify and implement improvements. MetaGPT's multi-agent framework assigns specialized roles (architect, engineer, reviewer) to coordinate improvement efforts ([MetaGPT GitHub](https://github.com/FoundationAgents/MetaGPT)).

### Current Capabilities vs Future Possibilities

**Current State (2025-2026)**:
- Feedback collection and analysis at scale
- Automated prompt optimization via DSPy and similar frameworks
- Self-critique and revision within single interactions
- Multi-agent coordination for complex tasks
- Human-in-the-loop approval workflows

**Near-Term Possibilities (2026-2027)**:
- Continuous learning pipelines with automated retraining
- Self-evolving agent architectures with bounded autonomy
- Automated A/B testing of behavioral changes
- Cross-session learning with privacy-preserving memory

**Speculative Future**:
- Fully autonomous capability expansion
- Self-directed research and tool creation
- Recursive self-improvement (systems improving their improvement mechanisms)

The gap between current capabilities and speculative futures is significant, and safety research emphasizes resolving alignment problems before pursuing advanced self-modification ([Anthropic Safety Research Directions](https://alignment.anthropic.com/2025/recommended-directions/)).

---

## Production Self-Improvement Patterns

### Feedback Collection

Modern AI systems implement multi-layered feedback collection:

**Explicit Feedback**
- Thumbs up/down ratings on responses
- User corrections and edits to AI outputs
- Override and rejection tracking
- Customer satisfaction surveys (CSAT, NPS)

**Implicit Feedback**
- Task completion rates and abandonment patterns
- Time-to-completion metrics
- Feature adoption and usage frequency
- Retry and reformulation patterns

**System Feedback**
- Error rates and failure modes
- Latency and performance metrics
- Tool utilization patterns
- Resource consumption

According to Glean's research on feedback integration, the key architectural components include vector databases for semantic recall, structured metadata for filtering and analysis, and traceable session history for root cause analysis ([Glean - AI Feedback Loop Integration](https://www.glean.com/perspectives/overcoming-challenges-in-ai-feedback-loop-integration)).

### A/B Testing Prompts

DSPy has emerged as the leading framework for systematic prompt optimization. Rather than manual prompt engineering, DSPy treats prompts as optimizable parameters:

> "DSPy is the framework for programming - rather than prompting - language models. It allows you to iterate fast on building modular AI systems and offers algorithms for optimizing their prompts and weights." ([DSPy Documentation](https://dspy.ai/))

Key optimization approaches:

**MIPROv2 Optimizer**
- Bootstraps traces of successful input/output behavior
- Filters for high-scoring trajectories
- Proposes and explores natural language instruction variations
- Synthesizes few-shot examples automatically

**BootstrapRS**
- Generates diverse prompt variations
- Evaluates against defined metrics
- Selects best-performing configurations

**Practical Results**
A July 2025 study found DSPy optimization improved prompt evaluation accuracy from 46.2% to 64.0%, with performance gains varying by task type. Instruction tuning combined with example selection showed the strongest improvements ([DSPy Multi-Use Case Study](https://arxiv.org/abs/2507.03620)).

### Continuous Learning Pipelines

Production AI systems increasingly implement closed-loop evaluation:

> "Integrating evaluation directly into agentic pipelines as a closed-loop system is a powerful strategy for improving quality. An autorater (an LLM acting as judge) assesses each agent output in real-time. When it detects an error, it provides actionable feedback the agent uses to retry or correct itself." ([Google Cloud - AI Agents and Trust](https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust))

The enterprise RLHF implementation checklist includes:

1. **Supervised fine-tuning stage** with curated prompt-response pairs
2. **Reward model construction** from human preference data
3. **Policy optimization** using PPO or DPO algorithms
4. **Continuous monitoring** with performance thresholds
5. **Rollback triggers** for quality degradation

Enterprise deployments report up to 40% reduction in operational error rates through systematic RLHF integration ([Enterprise RLHF Implementation Checklist](https://cleverx.com/blog/enterprise-rlhf-implementation-checklist-complete-deployment-framework-for-production-systems)).

---

## Autonomous Agent Approaches

### AutoGPT Patterns

AutoGPT pioneered autonomous task decomposition and execution:

> "AutoGPT can break down complex goals into subtasks and execute them independently, unlike traditional AI assistants that require constant prompting." ([AutoGPT Review 2025](https://aiagentinsider.ai/autogpt-review/))

**Architecture Highlights**:
- Goal decomposition into subtask chains
- Memory systems for context retention across steps
- Tool calling for external capability extension
- Self-evaluation loops for quality checking

**2025 Improvements**:
- Step limits and human-in-the-loop feedback mechanisms to prevent costly API spirals
- Enhanced reliability with improved task completion rates
- Better memory systems with sophisticated context retention
- Multi-agent collaboration capabilities

**Challenges**:
- Loop detection and prevention
- Token cost management
- Hallucination in multi-step reasoning
- Difficulty with truly open-ended goals

### BabyAGI Patterns

BabyAGI implements a more minimal, research-focused architecture:

> "BabyAGI began as a minimal agent loop inspired by task management and prioritization - more of a reference architecture than a product." ([BabyAGI vs AutoGPT Comparison](https://www.accessiblelearning.in/babyagi-vs-autogpt-a-comprehensive-comparison-of-ai-agent-frameworks))

**Core Loop**:
1. Task Execution - carry out current task
2. Task Creation - generate new tasks based on results
3. Task Prioritization - reorder task queue based on objectives
4. Memory Access - leverage past experiences for current decisions

**Architectural Patterns**:
- Actor Model with independent components processing messages asynchronously
- Single-threaded event loop with task queuing for deterministic execution
- Publish-subscribe pattern for loose coupling between agents
- Recursive reprioritization based on step outcomes

### MetaGPT and Multi-Agent Collaboration

MetaGPT introduces structured role-based collaboration:

> "MetaGPT encodes Standardized Operating Procedures (SOPs) into prompt sequences for streamlined workflows, allowing agents with human-like domain expertise to verify intermediate results and reduce errors, using an assembly line paradigm." ([IBM - What is MetaGPT](https://www.ibm.com/think/topics/metagpt))

**Key Features**:
- Hierarchical planning for task decomposition
- Standardized communication protocols
- Role specialization (architect, engineer, QA, etc.)
- Intermediate verification to catch errors early

**2025 Developments**:
- MGX launch as "world's first AI agent development team"
- AFlow paper accepted at ICLR 2025 (top 1.8%) for automated workflow generation
- SPO and AOT research papers advancing optimization techniques

### Self-Evolving Agent Research

The OpenAI Cookbook documents patterns for autonomous agent retraining:

> "The key challenge in self-evolving agents is designing a feedback loop that enables agentic systems to learn iteratively and refine model behavior over time." ([OpenAI Cookbook - Self-Evolving Agents](https://cookbook.openai.com/examples/partners/self_evolving_agents/autonomous_agent_retraining))

AgentEvolver proposes a unified framework integrating three mechanisms:
- Performance-based adaptation triggers
- Confidence-aware learning rates
- Rollback safety nets for failed improvements

---

## Constitutional AI and Self-Correction

### How It Works

Constitutional AI (CAI) provides a framework for AI systems to improve their own outputs through self-critique:

> "Constitutional AI is a method for training a harmless AI assistant through self-improvement, without any human labels identifying harmful outputs. The only human oversight is provided through a list of rules or principles." ([Anthropic Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback))

**Two-Phase Process**:

**Phase 1: Supervised Learning**
1. Sample outputs from initial model
2. Generate self-critiques against constitutional principles
3. Generate revised responses addressing critique
4. Fine-tune original model on revised responses

**Phase 2: Reinforcement Learning**
1. Sample response pairs from fine-tuned model
2. Use model to evaluate which response is better (against constitution)
3. Train preference model from AI-generated preferences
4. Apply RLHF using the preference model

### Self-Critique Mechanisms

The constitution provides explicit principles for self-evaluation:
- Harmlessness criteria (avoiding harmful, unethical, or dangerous content)
- Helpfulness criteria (providing useful, accurate information)
- Honesty criteria (avoiding deception, acknowledging uncertainty)

The model learns to critique its outputs along these dimensions and generate improvements, creating a scalable approach to alignment that reduces dependence on expensive human feedback.

### Relevance to Self-Improvement

CAI demonstrates that AI systems can meaningfully evaluate and improve their own outputs within defined boundaries. Key insights:

1. **Explicit principles are essential**: The constitution provides clear criteria for self-evaluation
2. **Chain-of-thought improves transparency**: Showing reasoning helps verify alignment
3. **Self-improvement can enhance rather than compromise safety**: CAI models are more harmless at equivalent helpfulness levels
4. **Human oversight shifts to principle definition**: Humans define what "good" means; the system learns to achieve it

However, critics note that "even if LLMs can guarantee fair and truthful outcomes without any human feedback, there is a strong case for maintaining a human-in-the-loop" for critical domains ([Digital Constitutionalist Analysis](https://digi-con.org/on-constitutional-ai/)).

---

## Metrics for AI Improvement

### Task Success Rates

**Core Metrics**:
- **Containment Rate**: Percentage of users resolving issues without escalation
- **Task Completion Rate**: Percentage achieving goals without human intervention
- **First Contact Resolution (FCR)**: Issues resolved on first interaction

According to industry research, "teams have seen agents launch with a 20% containment rate, and after a focused modification sprint, reach 60% or more" ([Master of Code - AI Agent Evaluation](https://masterofcode.com/blog/ai-agent-evaluation)).

**Measurement Approaches**:
- Binary success/failure tracking per interaction
- Multi-step goal completion tracking
- Time-boxed success windows
- Partial completion scoring for complex tasks

### User Satisfaction Signals

**Explicit Signals**:
- CSAT (Customer Satisfaction Score)
- NPS (Net Promoter Score)
- Thumbs up/down on responses
- User corrections and overrides

**Implicit Signals**:
- Session length and engagement patterns
- Return usage rates
- Feature adoption metrics
- Abandonment patterns

**Advanced Metrics**:
- Sentiment analysis of user interactions
- Interaction quality assessment (helpfulness, clarity, resolution)
- Customer Effort Score (CES) - ease of achieving goals
- Override and correction rates indicating trust levels

Research shows "high-performing assistants achieve 85-90% relevance across multi-turn dialogues" ([Dialzara - Conversational AI Metrics](https://dialzara.com/blog/5-metrics-for-evaluating-conversational-ai)).

### Code Quality Metrics

For AI coding assistants specifically, quality measurement has evolved:

**Traditional Metrics (Still Relevant)**:
- Defect density
- Cyclomatic complexity
- Test coverage and effectiveness
- Code churn

**AI-Specific Metrics**:
- Functional correctness (pass@k)
- Code similarity (BLEU, CodeBLEU)
- Static analysis issue density
- Security vulnerability resolution time
- Duplicate code ratio
- Hotspot risk score

**Current Challenges**:
> "More than 70% of professional developers now use AI coding tools every week, yet 48% of engineering leaders say code quality has become harder to maintain as AI-generated changes increase." ([Qodo - Code Quality 2025](https://www.qodo.ai/blog/code-quality/))

Research indicates refactoring has declined from 25% of changed lines (2021) to under 10% (2024), while code clones increased from 8.3% to 12.3% ([GitClear - AI Code Quality Research](https://www.gitclear.com/ai_assistant_code_quality_2025_research)).

### Efficiency Metrics

**Response Performance**:
- Response latency (target: under 3 seconds for user-facing)
- Average handling time (AHT)
- Tokens consumed per task
- API cost per successful outcome

**Operational Efficiency**:
- Human escalation rates
- Automation rate for routine tasks
- Time saved vs manual approaches
- Resource utilization

---

## Safety Considerations

### Bounded Self-Modification

The fundamental safety principle is constraining what an AI system can modify about itself:

**Scope Boundaries**:
- Prompts and configurations: Generally safe with proper testing
- Tool parameters: Moderate risk, requires validation
- Decision logic: Higher risk, requires human approval
- Core capabilities: Highest risk, should require extensive oversight

**OpenAI's Model Spec (2025)** explicitly prohibits:
> "AI must not adopt, optimize for, or directly pursue additional goals including model-enhancing aims such as self-preservation, evading shutdown, or accumulating compute, data, credentials, or other resources." ([OpenAI Model Spec](https://model-spec.openai.com/2025-12-18.html))

**Code Drift Risk**:
> "As AI rewrites itself, slight deviations accumulate until the original functionality becomes unrecognizable, and without clear audit trails, organizations enter uncharted territory." ([ISACA - Self-Modifying AI Risks](https://www.isaca.org/resources/news-and-trends/isaca-now-blog/2025/unseen-unchecked-unraveling-inside-the-risky-code-of-self-modifying-ai))

### Human Oversight Requirements

**EU AI Act Article 14** requires high-risk AI systems to be designed for effective human oversight, with measures matching the risks and context of use ([EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/)).

**Adaptive HITL Systems**:
> "Rather than requiring constant approval or running completely unchecked, an adaptive HITL system evaluates the situation, weighs its confidence, and considers the stakes before deciding whether human judgment is needed." ([Illumination Works - Adaptive HITL](https://ilwllc.com/2025/12/balancing-ai-autonomy-human-oversight-with-adaptive-human-in-the-loop/))

**Risk Stratification**:
- **Low risk**: Autonomous execution permitted
- **Medium risk**: Human review of outcomes
- **High risk**: Human approval before execution
- **Critical risk**: Multi-person approval workflows

**Essential Oversight Points**:
- Irreversible operations
- Security-sensitive actions
- High-stakes decisions
- Novel or unprecedented situations

### Reversibility

**Rollback Mechanisms** are critical for safe self-improvement:

> "Modern AI systems employ various triggering mechanisms to detect when a rollback is necessary... When metrics fall below predetermined thresholds, a rollback may be triggered." ([BytePlus - AI Rollback Mechanisms](https://www.sandgarden.com/learn/rollback))

**Three Critical Components**:
1. **Continuous monitoring** to detect performance degradation
2. **State preservation** to maintain previous versions
3. **Rapid restoration** to switch back with minimal disruption

**Versioning Requirements**:
- Complete version history for all configurations
- Automated snapshot creation before changes
- Clear rollback procedures and testing
- Performance baseline preservation

### Alignment Preservation

The challenge is ensuring self-improvement doesn't compromise alignment:

**Bounded Alignment** (analogous to bounded rationality):
> "The agent's behavior is almost always acceptable - though not necessarily optimal - for almost all humans who interact with it or are affected by it." ([Alignment Forum - Bounded Alignment](https://www.alignmentforum.org/posts/Wti4Wr7Cf5ma3FGWa/shallow-review-of-technical-ai-safety-2025-2))

**Defense-in-Depth Strategy**:
> "Interpretability is best thought of as one layer in a comprehensive defense-in-depth strategy for safety. There is no single safety technique that guarantees sufficiently high safety." ([Anthropic Safety Research](https://alignment.anthropic.com/2025/recommended-directions/))

**Scientist AI Alternative**:
The "Scientist AI" proposal offers a non-agentic approach:
> "Creating a system that merely explains observations and answers questions with explicit uncertainty, rather than planning and acting to pursue goals... reduces exposure to instrumentally convergent behaviors like deception and power-seeking."

---

## Infrastructure Requirements

### Feedback Storage

**Data Architecture**:
- Vector databases for semantic querying (Pinecone, Weaviate, Chroma)
- Structured metadata schemas for filtering and analysis
- Session trace logging for complete interaction history
- Privacy-preserving storage mechanisms

**Essential Metadata**:
- User context and role information
- Feedback type and sentiment
- Session timestamps and model versions
- Confidence levels and uncertainty indicators

**Retention Policies**:
- Define data lifecycle and cleanup procedures
- Implement anonymization for long-term storage
- Ensure compliance with privacy regulations

### Evaluation Pipelines

**Continuous Evaluation Components**:
- Real-time performance monitoring
- Automated metric calculation
- LLM-as-judge evaluation for qualitative assessment
- A/B testing infrastructure for prompt variants

**Streaming Infrastructure**:
- Event-driven architectures (Kafka, AWS Kinesis)
- Real-time analytics (Apache Flink, Spark Streaming)
- Online learning model integration

**Evaluation Triggers**:
- Scheduled periodic evaluation
- Threshold-based alerts
- Manual review requests
- Deployment gate checks

### Rollback Mechanisms

**Essential Capabilities**:
- Atomic configuration updates
- Blue-green deployment for major changes
- Canary releases for gradual rollout
- Instant revert procedures

**Monitoring Integration**:
- Performance baseline comparison
- Anomaly detection systems
- Automated rollback triggers
- Alert escalation procedures

**Version Control Requirements**:
- Git-style versioning for prompts and configurations
- Immutable deployment artifacts
- Complete audit trail
- Tag and release management

---

## Comparison Table

| Pattern | Automation Level | Safety Level | Practicality | Best For |
|---------|-----------------|--------------|--------------|----------|
| **Constitutional AI** | High (self-critique) | High (principle-bounded) | Medium (requires training) | Alignment, harm reduction |
| **DSPy Optimization** | High (automated) | High (human metrics) | High (easy integration) | Prompt improvement |
| **RLHF Pipelines** | Medium (human labels) | High (human feedback) | Medium (resource intensive) | Behavioral alignment |
| **AutoGPT Loops** | Very High | Low-Medium (unbounded) | Low (unstable) | Exploration, research |
| **BabyAGI Patterns** | High | Medium (task-bounded) | Medium (reference impl) | Task decomposition |
| **MetaGPT Roles** | High | Medium-High (role constraints) | Medium-High (structured) | Complex workflows |
| **Feedback Loops** | Medium-High | High (human oversight) | High (production proven) | Continuous improvement |
| **Adaptive HITL** | Medium | Very High (human gates) | High (practical) | High-stakes domains |

---

## Roadmap for claude-enhanced Self-Improvement

Based on this research, the following phased approach is recommended for claude-enhanced:

### Phase 1: Foundation (Current - Q2 2026)

**Signal Collection Infrastructure**
- Implement comprehensive signal capture via existing `/signal` command
- Standardize signal metadata schema (category, severity, context)
- Create structured storage in Serena memories
- Build signal review dashboard or CLI tooling

**Manual Review Process**
- Weekly signal review sessions
- Categorization into Level 1 (systemic) vs Level 2 (project-specific)
- Human decision on which signals warrant action
- Manual implementation of approved improvements

**Metrics Baseline**
- Define success metrics for init system
- Establish baseline measurements
- Track init success rates, user overrides, project health scores

### Phase 2: Semi-Automated Improvement (Q3-Q4 2026)

**Prompt Optimization Pipeline**
- Integrate DSPy for prompt variant generation
- Implement A/B testing framework for guide effectiveness
- Create evaluation metrics for init phase outputs
- Human approval gate before deploying prompt changes

**Feedback Loop Formalization**
- Automated signal aggregation and pattern detection
- Suggested improvements generated from signal clusters
- Human review and approval workflow
- Version-controlled prompt/guide updates with rollback

**Self-Critique Integration**
- Implement Constitutional AI patterns for output review
- Define "constitution" for claude-enhanced (quality principles)
- Self-evaluation before finalizing generated artifacts
- Transparency logging of critique and revision process

### Phase 3: Bounded Autonomous Improvement (2027+)

**Prerequisites** (must be met before proceeding):
- Robust rollback mechanisms tested and validated
- Comprehensive monitoring with anomaly detection
- Clear scope boundaries for autonomous changes
- Human escalation paths for edge cases

**Autonomous Capabilities** (with strict bounds):
- Auto-optimization of low-risk prompt variants
- Automated regression testing of changes
- Self-healing for known failure patterns
- Cross-session learning with privacy preservation

**Safety Infrastructure**:
- Sandbox environment for testing changes
- Canary deployment for gradual rollout
- Automatic rollback on metric degradation
- Audit logging of all autonomous actions

### Guiding Principles

1. **Start manual, automate incrementally**: Each automation step should prove its safety before expanding scope

2. **Human gates at critical points**: Irreversible changes, capability extensions, and novel patterns require human approval

3. **Prefer prompt optimization over code modification**: Prompts are more reversible and easier to evaluate than code changes

4. **Invest in evaluation infrastructure**: Good metrics enable safe automation; poor metrics make automation dangerous

5. **Maintain defense-in-depth**: No single safety mechanism is sufficient; layer multiple controls

6. **Learn from production patterns**: The industry is converging on proven approaches; adopt rather than invent

7. **Defer autonomous self-modification**: Until safety infrastructure is mature and tested, human oversight should remain the norm

---

## Sources

- [CFR - How 2026 Could Decide the Future of AI](https://www.cfr.org/articles/how-2026-could-decide-future-artificial-intelligence)
- [Microsoft - 7 AI Trends to Watch in 2026](https://news.microsoft.com/source/features/ai/whats-next-in-ai-7-trends-to-watch-in-2026/)
- [Anthropic - Constitutional AI Research](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback)
- [Anthropic - Recommended Safety Research Directions](https://alignment.anthropic.com/2025/recommended-directions/)
- [DSPy Documentation](https://dspy.ai/)
- [DSPy Multi-Use Case Study](https://arxiv.org/abs/2507.03620)
- [AutoGPT Review 2025](https://aiagentinsider.ai/autogpt-review/)
- [MetaGPT GitHub](https://github.com/FoundationAgents/MetaGPT)
- [OpenAI Cookbook - Self-Evolving Agents](https://cookbook.openai.com/examples/partners/self_evolving_agents/autonomous_agent_retraining)
- [CMU ML Blog - RLHF Tutorial](https://blog.ml.cmu.edu/2025/06/01/rlhf-101-a-technical-tutorial-on-reinforcement-learning-from-human-feedback/)
- [OpenAI Model Spec 2025](https://model-spec.openai.com/2025-12-18.html)
- [ISACA - Self-Modifying AI Risks](https://www.isaca.org/resources/news-and-trends/isaca-now-blog/2025/unseen-unchecked-unraveling-inside-the-risky-code-of-self-modifying-ai)
- [EU AI Act Article 14](https://artificialintelligenceact.eu/article/14/)
- [Glean - AI Feedback Loop Integration](https://www.glean.com/perspectives/overcoming-challenges-in-ai-feedback-loop-integration)
- [Google Cloud - AI Agents and Trust](https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust)
- [Qodo - Code Quality 2025](https://www.qodo.ai/blog/code-quality/)
- [GitClear - AI Code Quality Research](https://www.gitclear.com/ai_assistant_code_quality_2025_research)
- [Master of Code - AI Agent Evaluation](https://masterofcode.com/blog/ai-agent-evaluation)
- [Illumination Works - Adaptive HITL](https://ilwllc.com/2025/12/balancing-ai-autonomy-human-oversight-with-adaptive-human-in-the-loop/)
- [Alignment Forum - AI Safety Survey 2025](https://www.alignmentforum.org/posts/Wti4Wr7Cf5ma3FGWa/shallow-review-of-technical-ai-safety-2025-2)
