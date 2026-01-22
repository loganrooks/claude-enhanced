# Prompt Optimization and Learning from Feedback

## Executive Summary

This report synthesizes current research (2024-2026) on automated prompt optimization and learning from feedback for LLM applications. The field has matured significantly, with frameworks like DSPy enabling programmatic prompt optimization, TextGrad introducing gradient-based textual feedback, and Constitutional AI demonstrating scalable AI-driven alignment. For coding assistants specifically, these techniques offer pathways to systematically improve prompts based on user corrections and task outcomes.

Key findings:
- **DSPy** shifts focus from manual prompt engineering to declarative programming with automatic optimization
- **TextGrad** treats prompts as differentiable parameters, using LLM-generated feedback as gradients
- **Automatic Prompt Engineering (APE)** can match or exceed human-engineered prompts through search and selection
- **In-context learning optimization** benefits more from smart example selection than from increasing example count
- **Constitutional AI/RLAIF** enables scalable oversight using AI-generated feedback against explicit principles
- **Production feedback loops** combine explicit user signals with implicit behavioral metrics

---

## DSPy Framework

### Core Concepts

DSPy, developed by Stanford NLP, represents a paradigm shift from "prompting" to "programming" language models. The framework introduces three core abstractions:

**Signatures**: Declarative specifications of input/output behavior. Unlike traditional prompts, signatures define *what* the LLM should do without specifying *how*. Examples include:
- Simple: `"question -> answer"`
- Typed: `"sentence -> sentiment: bool"`
- Complex: `"question, choices: list[str] -> reasoning: str, selection: int"`

Field names carry semantic meaning - the framework understands that a `question` differs from an `answer`, and a `sql_query` differs from `python_code`.

**Modules**: Building blocks that implement prompting strategies. Key modules include:
- `dspy.Predict` - Basic signature execution
- `dspy.ChainOfThought` - Automatic chain-of-thought prompting
- `dspy.ReAct` - Agent with tool use capabilities
- `dspy.ProgramOfThought` - Generates and executes code to produce answers

Modules are composable - complex programs combine multiple modules, each handling a specific sub-task.

**Optimizers**: Algorithms that automatically improve module performance. Given training data and a quality metric, optimizers adjust prompts and examples without manual intervention.

### How Optimization Works

DSPy optimization follows a compile-time paradigm. The process for MIPROv2 (the recommended optimizer) involves three stages:

1. **Bootstrapping Stage**: The optimizer runs your program across training inputs, collecting input/output traces. It filters traces that score highly on your metric, building a library of successful examples.

2. **Grounded Proposal Stage**: Using your code, data, and traces, the optimizer generates candidate instructions for each module. This generation is "grounded" in actual program behavior rather than hypothetical prompts.

3. **Discrete Search Stage**: Bayesian Optimization explores combinations of instructions and examples. At each trial, the optimizer samples mini-batches, evaluates candidate prompts, and updates a surrogate model to guide future proposals.

### Practical Examples

```python
import dspy
from dspy.teleprompt import MIPROv2

# Configure LM
lm = dspy.LM('openai/gpt-4o-mini')
dspy.configure(lm=lm)

# Define signature
class CodeReview(dspy.Signature):
    """Review code for bugs and improvements."""
    code: str = dspy.InputField()
    language: str = dspy.InputField()
    issues: list[str] = dspy.OutputField()
    suggestions: list[str] = dspy.OutputField()

# Create module
reviewer = dspy.ChainOfThought(CodeReview)

# Optimize with training data
optimizer = MIPROv2(metric=review_quality_metric, auto="medium")
optimized_reviewer = optimizer.compile(reviewer, trainset=training_examples)

# Save for production
optimized_reviewer.save("optimized_reviewer.json")
```

Real-world results demonstrate significant improvements. One example raised ReAct's score from 24% to 51% on HotPotQA by teaching GPT-4o-mini task-specific patterns. Classification tasks improved from 51.9% to 63.0% through automatic prompt refinement.

### Limitations

- **Data Requirements**: Effective optimization needs 30-300+ examples with quality metrics
- **Compute Cost**: Bayesian optimization requires many LLM calls during compilation
- **Metric Design**: Quality improvements depend heavily on well-designed evaluation metrics
- **Black Box Results**: Optimized prompts may be unintuitive or unexplainable
- **Model Specificity**: Optimized prompts may not transfer well between different LLMs

---

## TextGrad

### Gradient-Based Prompt Optimization

TextGrad, published in Nature by Stanford's Zou Group, applies automatic differentiation principles to textual feedback. Rather than computing numerical gradients, it uses LLM-generated critiques as a form of "textual gradient" that propagates backward through computation graphs.

### How It Works

The framework treats AI systems as computation graphs where nodes represent:
- Variables (prompts, intermediate outputs, final responses)
- Function calls (LLM invocations, API calls, external simulations)

The optimization process:
1. **Forward Pass**: Execute the system to produce output
2. **Feedback Generation**: An LLM evaluates output quality, producing natural language critique
3. **Backward Pass**: Propagate feedback through the graph, tagging components with improvement suggestions
4. **Update**: Apply textual modifications to optimize parameters (prompts, instructions)

This is conceptually similar to gradient descent, but with prompts as parameters and textual feedback as gradients.

```python
# Conceptual TextGrad flow
system = TextGradSystem(prompt="Analyze this code for bugs")
output = system.forward(code_input)
feedback = evaluator.critique(output)  # "The analysis missed memory leaks..."
gradients = system.backward(feedback)   # Tag prompt with improvement direction
system.update(gradients)                 # Modify prompt based on feedback
```

### Performance Results

- Google-Proof Question Answering: Zero-shot accuracy improved from 51% to 55%
- LeetCode-Hard problems: 20% relative performance gain
- Demonstrated applicability beyond text: molecular design, radiation oncology planning

### Applicability

TextGrad excels when:
- You can define clear evaluation criteria for outputs
- The optimization target is the prompt/instruction itself
- You want automatic, iterative refinement without manual intervention

Recent extensions include:
- **PO2G**: Separates false positives/negatives as distinct gradient signals
- **Modular Prompt Optimization (MPO)**: Section-local gradients for structured prompts, outperforming global TextGrad updates

---

## Automatic Prompt Engineering (APE)

### Approaches

APE treats instructions as programs to be searched and optimized. Core techniques include:

**LLM-Based Generation**: The base approach uses an LLM to propose candidate instructions, evaluates them on held-out data, and selects the best performers. This can use forward generation (ask for instructions) or reverse generation (infer instructions from examples).

**Reinforcement Learning**: Treats prompt optimization as a reward-maximization problem. RL systems evaluate prompt performance and refine through feedback loops.

**Evolutionary Methods**: Apply mutation, crossover, and selection to prompt populations. Grammar-guided frameworks construct compositional edit programs for modular optimization.

**Meta-Prompt Optimization (OPRO)**: Includes optimization trajectory in the meta-prompt, allowing the optimizer LLM to learn from successful and unsuccessful prompts over time.

### Results

APE has achieved notable results:
- Discovered a chain-of-thought prompt superior to human-engineered "Let's think step by step"
- MultiArith: 78.7 → 82.0 accuracy
- GSM8K: 40.7 → 43.0 accuracy
- Achieved human-level performance on 24/24 instruction induction tasks

Development time reductions of 60-80% have been reported for complex prompt engineering tasks.

---

## Learning from User Feedback

### Production Patterns

Production LLM systems employ multiple feedback mechanisms:

**Explicit Feedback**:
- Thumbs up/down ratings
- User corrections and edits
- Explicit error reports
- Quality scores on outputs

**Implicit Signals**:
- Session duration and engagement
- Task completion rates
- Retry/regeneration frequency
- Copy/paste behavior
- Time-to-acceptance

### Feedback Loop Architectures

**SELF-REFINE**: An iterative algorithm alternating between FEEDBACK and REFINE steps. The model generates output, critiques it, then refines based on critique. Continues until quality threshold or iteration limit.

**CRITIC**: Incorporates external tool interaction for validation. The model produces output, uses tools (search, calculators, code execution) to verify aspects, then revises based on validation results.

**Feedback-Triggered Regeneration (FTR)**: Activates self-correction only upon negative user feedback, avoiding unnecessary corrections that could degrade correct outputs.

**PREFACE (2025)**: Uses reinforcement learning to learn prompt refinement as a Markov decision process. A small prompt agent interprets verifier feedback and steers generation toward verified correctness.

### Privacy Considerations

Production feedback systems must balance learning with privacy:
- Aggregate signals without retaining individual examples
- Anonymize patterns before storage
- Offer opt-out mechanisms for feedback collection
- Consider differential privacy for learned improvements
- Separate user data from optimization data

---

## In-Context Learning Optimization

### Few-Shot Example Selection

Research consistently shows that *how* examples are selected matters more than *how many*:

- Performance typically plateaus after 4-5 well-chosen examples
- Random selection significantly underperforms targeted selection
- 10 well-chosen examples can match fine-tuned classifier performance (95% vs 96.2% F1)

Effective selection strategies include:
- **Semantic Similarity**: Match input to most similar training examples using embeddings
- **HED-LM**: Hybrid Euclidean Distance filtering with LLM-based relevance scoring
- **Diversity-aware**: Balance similarity with coverage of different patterns

### Example Ordering

The order of few-shot examples affects performance:
- More relevant examples typically placed last (recency bias)
- Consistent patterns within examples improve generalization
- Gradual complexity ordering can help complex tasks

### Dynamic Example Generation

Modern systems use dynamic retrieval:
1. Maintain a larger pool of examples than context allows
2. At inference, retrieve most relevant examples for specific input
3. Construct prompt dynamically with selected examples

This outperforms static few-shot by ensuring relevance to each query.

### Many-Shot ICL

With expanded context windows (100K+ tokens), many-shot ICL becomes viable:
- Consistent improvements with hundreds/thousands of examples
- Different optimization dynamics than few-shot
- Requires strategies to manage example diversity and avoid redundancy

---

## RLHF and Constitutional AI

### How They Enable Learning

**RLHF (Reinforcement Learning from Human Feedback)**:
1. Collect human preference data (which response is better)
2. Train reward model to predict preferences
3. Optimize LLM policy using reward model signal

RLHF teaches models to produce outputs humans prefer, but is limited by:
- Expense of human annotation
- Subjectivity of small annotator pools
- Difficulty scaling to all possible scenarios

**Constitutional AI (CAI)**:
1. Define explicit principles (the "constitution")
2. Generate responses, then AI-critique against principles
3. Revise responses based on AI feedback
4. RLAIF: Reinforcement learning using AI-generated preferences

CAI advantages:
- Scalable: AI can evaluate at scale
- Transparent: Principles are human-readable and auditable
- Consistent: Same principles applied uniformly

### Relevance to Prompt Improvement

For prompt optimization specifically:

1. **Principle-Based Evaluation**: Define a constitution for good prompts (clarity, specificity, safety), use AI to evaluate and improve prompts against these principles.

2. **Preference Learning**: Collect examples of prompt A producing better results than prompt B, train models to predict prompt quality.

3. **RLVR (Reinforcement Learning with Verifiable Rewards)**: For domains with objective correctness (code execution, math), train directly against verifiable outcomes rather than human preferences.

2025 saw RLVR become dominant for capability improvements, as verifiable rewards allow longer optimization without reward hacking.

---

## Comparison Table

| Approach | Automation Level | Data Required | Compute Cost | Code-Applicable | Best For |
|----------|-----------------|---------------|--------------|-----------------|----------|
| **DSPy MIPROv2** | High | 30-300 examples + metric | Medium-High | Yes | Production systems with training data |
| **TextGrad** | High | Evaluation criteria | Medium | Yes | Iterative prompt refinement |
| **APE** | High | Example I/O pairs | Medium | Yes | Discovering novel instructions |
| **SELF-REFINE** | Medium | None (self-feedback) | Low | Yes | Single-query improvement |
| **CRITIC** | Medium | Tool access | Low | Excellent (code execution) | Verifiable domains |
| **Few-Shot Selection** | Medium | Example pool | Low | Yes | Context-limited systems |
| **RLHF** | Low (training) | Preference data | Very High | Indirect | Model-level alignment |
| **Constitutional AI** | Medium-High | Principles only | High | Yes | Scalable oversight |
| **Manual Engineering** | None | Domain expertise | Low | Yes | Novel tasks, prototyping |

---

## How claude-enhanced Signal System Could Evolve

The claude-enhanced signal system currently captures corrections and classifies them as Level 1 (systemic) or Level 2 (project-specific). Based on this research, several evolution paths emerge:

### Near-Term: Pattern Aggregation (No ML Required)

1. **Signal Clustering**: Group related signals by semantic similarity. Rather than individual corrections, identify patterns: "Users frequently correct X behavior in Y context."

2. **Constitution Derivation**: Convert recurring signal patterns into explicit principles. Example: Many signals about "don't assume file exists" becomes principle "Always verify file existence before operations."

3. **Few-Shot Mining**: Extract high-quality correction examples from signals. Store as retrievable few-shot pool for dynamic context injection.

4. **Prompt Diff Analysis**: When a signal leads to prompt modification, track before/after performance. Build evidence for which corrections actually improve outcomes.

### Medium-Term: Automated Optimization

5. **DSPy Integration**: Structure command prompts as DSPy modules with signatures. Use accumulated signals as training data, define metrics from signal frequency/severity, run MIPROv2 to optimize.

```python
# Hypothetical integration
class CodeCommand(dspy.Signature):
    """Execute a code-related user request."""
    request: str = dspy.InputField()
    context: ProjectContext = dspy.InputField()
    action_plan: str = dspy.OutputField()

# Metric from signals
def signal_aware_metric(prediction, example):
    # Lower score if action matches known signal patterns
    signal_penalty = check_against_signal_patterns(prediction.action_plan)
    return base_quality_score - signal_penalty
```

6. **TextGrad for Guides**: Apply textual gradient optimization to the guides themselves. Critique against signals, propagate improvements to principle formulations.

### Long-Term: Continuous Learning Loop

7. **Feedback-Triggered Updates**: Implement PREFACE-style prompt adaptation. When negative signals cluster around specific prompts, trigger automatic refinement cycles.

8. **Constitutional Evolution**: Maintain a growing constitution derived from signals. Use AI to evaluate proposed prompt changes against this constitution before deployment.

9. **Multi-Project Learning**: Aggregate Level 1 signals across projects. Use federated patterns to improve the template generator without exposing project-specific information.

10. **Verification Integration**: For code-related signals, implement RLVR-style verification. When a signal indicates "this code approach failed," verify alternatives actually work before encoding as preference.

### Implementation Priority

| Evolution | Effort | Impact | Dependency |
|-----------|--------|--------|------------|
| Signal Clustering | Low | Medium | Pattern analysis tooling |
| Constitution Derivation | Low | High | Principle format definition |
| Few-Shot Mining | Medium | High | Example quality scoring |
| Prompt Diff Tracking | Medium | Medium | A/B testing infrastructure |
| DSPy Integration | High | Very High | Training data volume |
| TextGrad Guides | High | High | Automated evaluation |
| Continuous Learning | Very High | Very High | All above |

The signal system's current architecture of capturing corrections with context positions it well for these evolutions. The key insight from this research is that the signals themselves are the training data - the system is already collecting what prompt optimization frameworks need.

---

## Sources

### DSPy
- [DSPy Official Site](https://dspy.ai/)
- [DSPy Optimization Overview](https://dspy.ai/learn/optimization/overview/)
- [DSPy Optimizers](https://dspy.ai/learn/optimization/optimizers/)
- [DSPy MIPROv2 API](https://dspy.ai/api/optimizers/MIPROv2/)
- [DSPy GitHub Repository](https://github.com/stanfordnlp/dspy)
- [Grokking MIPROv2 - Langtrace](https://www.langtrace.ai/blog/grokking-miprov2-the-new-optimizer-from-dspy)
- [DSPy Tutorial 2025 - Pondhouse Data](https://www.pondhouse-data.com/blog/dspy-build-better-ai-systems-with-automated-prompt-optimization)

### TextGrad
- [TextGrad Official Site](https://textgrad.com/)
- [TextGrad ArXiv Paper](https://arxiv.org/abs/2406.07496)
- [TextGrad GitHub](https://github.com/zou-group/textgrad)
- [TextGrad - Stanford HAI](https://hai.stanford.edu/news/textgrad-autograd-text)
- [Modular Prompt Optimization](https://arxiv.org/html/2601.04055)

### Automatic Prompt Engineering
- [APE Prompt Engineering Guide](https://www.promptingguide.ai/techniques/ape)
- [APE Original Paper](https://arxiv.org/abs/2211.01910)
- [APE Official Site](https://sites.google.com/view/automatic-prompt-engineer)
- [Automated Prompt Engineering Guide - Towards Data Science](https://towardsdatascience.com/automated-prompt-engineering-the-definitive-hands-on-guide-1476c8cd3c50/)

### Feedback and Correction Systems
- [Automatically Correcting LLMs Survey - MIT Press](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00660/120911/Automatically-Correcting-Large-Language-Models)
- [SELF-REFINE Paper](https://openreview.net/pdf?id=S37hOerQLB)
- [CRITIC Paper](https://openreview.net/forum?id=Sx038qxjek)
- [Prompt Learning - Arize AI](https://arize.com/blog/prompt-learning-using-english-feedback-to-optimize-llm-systems/)
- [Feedback-Triggered Self-Correction](https://arxiv.org/html/2509.07676)

### In-Context Learning
- [Few-Shot Prompting Guide - Mem0](https://mem0.ai/blog/few-shot-prompting-guide)
- [In-Context Learning - Ludwig](https://ludwig.ai/latest/user_guide/llms/in_context_learning/)
- [Many-Shot ICL Paper](https://arxiv.org/pdf/2404.11018)

### RLHF and Constitutional AI
- [Constitutional AI - Anthropic](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback)
- [Constitutional AI Paper](https://arxiv.org/abs/2212.08073)
- [RLHF Book - CAI Chapter](https://rlhfbook.com/c/13-cai)
- [Beyond Traditional RLHF - Medium](https://medium.com/foundation-models-deep-dive/beyond-traditional-rlhf-exploring-dpo-constitutional-ai-and-the-future-of-llm-alignment-bc30089644c9)
- [Karpathy 2025 Year in Review](https://karpathy.bearblog.dev/year-in-review-2025/)

### Production Systems
- [State of LLMs 2025 - Sebastian Raschka](https://magazine.sebastianraschka.com/p/state-of-llms-2025)
- [LLM Observability Tools 2025 - Braintrust](https://www.braintrust.dev/articles/top-10-llm-observability-tools-2025)
- [Active Learning and HITL for LLMs - IntuitionLabs](https://intuitionlabs.ai/articles/active-learning-hitl-llms)

### Coding Assistants
- [Prompting AI for Code Generation 2025 - SwitchLabs](https://www.switchlabs.dev/post/prompting-ai-for-code-generation-best-practices-and-model-insights-2025)
- [Best AI Coding Assistants 2025 - Qodo](https://www.qodo.ai/blog/best-ai-coding-assistant-tools/)
- [Prompt Engineering Playbook for Programmers](https://addyo.substack.com/p/the-prompt-engineering-playbook-for)
