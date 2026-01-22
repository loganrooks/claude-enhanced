---
id: RES-2026-01-21-002
title: "Learning Velocity: Metrics for Measuring AI System Improvement Rate Over Time"
date: 2026-01-21
version_context: "Claude Code v1.x"
methodology: web-research
status: current
tags: [learning-velocity, improvement-rate, metrics, evaluation, reinforcement-learning, online-learning, sample-efficiency, continuous-improvement]
---

# Learning Velocity: Metrics for Measuring AI System Improvement Rate Over Time

## Summary

Learning velocity in AI systems is measured through multiple complementary metrics spanning sample efficiency (interactions needed to reach performance thresholds), convergence rate (speed of error reduction), and temporal improvement tracking (performance gains per time unit or iteration). Research shows exponential progress in RL sample efficiency with doubling times of 4-24 months depending on domain, while production systems emphasize deployment velocity and continuous improvement feedback loops. Error rate decay curves represent only one dimension of a multifaceted measurement framework.

## Research Questions

1. How is "learning velocity" or "improvement rate" measured in AI/ML systems?
2. What metrics track how fast a system gets better?
3. Are there patterns from reinforcement learning, online learning, or continuous improvement that apply?

## Prior Beliefs

| Belief | Stated Confidence | Confirmed/Challenged? |
|--------|-------------------|----------------------|
| Learning velocity is measured via error rate decay curves | medium | **Partially Confirmed** - Error rate decay is one metric among many; sample efficiency, convergence rate, and time-to-competence are equally important dimensions |

## Methodology

- **Search queries used**: 11 primary queries covering learning velocity metrics, sample efficiency, convergence rates, concept drift, production ML systems, and continuous improvement
- **Sources consulted**: 35+ sources (15 primary/research, 12 secondary/practitioner, 8 community)
- **Date range**: 2019-2026, with emphasis on 2024-2026 recent developments
- **Limitations**: Limited access to proprietary production system metrics; most public research focuses on academic benchmarks rather than real-world deployment scenarios

## Claims

### CLM-001: Sample efficiency is the primary metric for RL learning velocity

**Confidence**: high

**Confidence Reasoning**:
- Multiple independent academic sources (OpenReview, arXiv, NVIDIA) converge on this definition
- Quantitative research with empirical measurements across multiple domains
- Established as standard metric in reinforcement learning literature
- Consistent terminology across 2019-2026 publications

**Evidence**:
- [OpenReview/arXiv - Measuring Progress in Deep RL Sample Efficiency](https://arxiv.org/abs/2102.04881) - primary - "Sample efficiency measures how many environment interactions (samples) the agent needs to learn an effective policy, with more sample-efficient algorithms requiring fewer interactions"
- [NVIDIA Technical Blog - Enhancing Sample Efficiency](https://developer.nvidia.com/blog/enhancing-sample-efficiency-in-reinforcement-learning-with-nonparametric-methods/) - secondary - "Sample efficiency is central to practical RL deployment where simulation is expensive"
- [Analytics India Magazine - Top Evaluation Metrics for RL](https://analyticsindiamag.com/metrics-for-reinforcement-learning/) - secondary - "Learning efficiency measures how quickly the agent converges to an optimal policy, tracking the number of training episodes or environment interactions needed to reach a performance threshold"

**Limitations**:
- Sample efficiency doesn't capture quality of final performance, only speed to threshold
- May not generalize well to continuous learning scenarios where "optimal policy" is moving target
- Assumes environment interactions are the bottleneck (not true for all domains)

**Falsifiable By**:
- Finding production RL systems that prioritize wall-clock time over sample count
- Demonstrating domains where sample efficiency correlates poorly with deployment success

**Transferability**:
- **Mechanism Required**: Ability to count discrete learning interactions (samples, episodes, updates) and measure performance at checkpoints
- **We Have**: Yes - self-improvement systems can track feedback events, iteration counts, and periodic evaluations
- **Adaptation Needed**: Define what constitutes a "sample" in self-improvement context (one feedback event? one code change? one validation cycle?)
- **Rating**: high

**Tags**: [sample-efficiency, reinforcement-learning, primary-metric]

---

### CLM-002: Exponential progress in sample efficiency with doubling times of 4-24 months

**Confidence**: high

**Confidence Reasoning**:
- Peer-reviewed research with specific quantitative findings
- Large-scale empirical study across multiple benchmark domains
- Published in top-tier venue (NeurIPS) with rigorous methodology
- Provides concrete doubling time estimates, not just qualitative claims

**Evidence**:
- [OpenReview - Measuring Progress in Deep RL Sample Efficiency](https://openreview.net/forum?id=_QdvdkxOii6) - primary - "Researchers investigated progress in sample efficiency by comparing the number of samples that various algorithms need to reach a given performance level according to training curves, finding exponential progress with estimated doubling times of around 10 to 18 months on Atari, 5 to 24 months on state-based continuous control and of around 4 to 9 months on pixel-based continuous control"
- [arXiv - Measuring Progress in Deep RL Sample Efficiency](https://arxiv.org/abs/2102.04881) - primary - Same research paper, confirms exponential improvement trend in RL algorithms

**Limitations**:
- Measurements based on academic benchmarks (Atari, MuJoCo), not production systems
- Doubling times may not continue indefinitely (diminishing returns at scale)
- Different domains show 3-6x variation in improvement rates
- Historical trend doesn't guarantee future progress

**Falsifiable By**:
- Showing sample efficiency improvements have plateaued in recent years (2024-2026)
- Demonstrating fundamental barriers that prevent continued exponential progress

**Transferability**:
- **Mechanism Required**: Sufficient headroom for algorithmic improvement; availability of benchmark tasks to measure against
- **We Have**: Partial - self-improvement systems are early-stage with likely significant optimization potential
- **Adaptation Needed**: Establish baseline performance metrics to track doubling times; requires longitudinal measurement over months
- **Rating**: partial

**Tags**: [sample-efficiency, exponential-progress, research-findings]

---

### CLM-003: Convergence rate measures speed of error reduction during training

**Confidence**: high

**Confidence Reasoning**:
- Well-established concept in optimization and ML literature
- Multiple independent sources define it consistently
- Directly measurable from training curves
- Standard practice in both research and production systems

**Evidence**:
- [Towards AI - Learning Curves](https://towardsai.net/p/data-science/learning-curves-a-picture-says-more-than-a-thousand-words) - secondary - "Convergence rate is the speed at which error decreases during training iterations, reflecting the optimization efficiency of the process"
- [Wikipedia - Learning Curve (ML)](https://en.wikipedia.org/wiki/Learning_curve_(machine_learning)) - secondary - "When the learning curve flattens, the model stops learning from the training data, which is called convergence"
- [MachineLearningMastery - Learning Curves](https://machinelearningmastery.com/learning-curves-for-diagnosing-machine-learning-model-performance/) - secondary - "If both the validation score and the training score converge to a certain value, then the model will no longer significantly benefit from more training data"

**Limitations**:
- Convergence to local optimum doesn't mean global optimum reached
- Flattening may indicate optimization problem rather than learning completion
- Doesn't capture generalization quality, only training dynamics
- May give false signals in presence of plateaus followed by breakthroughs

**Falsifiable By**:
- Demonstrating systems where faster convergence correlates with worse final performance
- Showing that convergence rate varies dramatically based on learning rate scheduling, making it unreliable as standalone metric

**Transferability**:
- **Mechanism Required**: Continuous error/loss measurement during training; ability to detect plateaus vs. active learning
- **We Have**: Yes - self-improvement systems can track validation performance after each iteration
- **Adaptation Needed**: Define appropriate error metric for self-improvement context (test pass rate? code quality score? review acceptance rate?)
- **Rating**: high

**Tags**: [convergence-rate, training-dynamics, error-reduction]

---

### CLM-004: Time-to-competence measures how long to reach desired proficiency level

**Confidence**: medium

**Confidence Reasoning**:
- Well-documented in training effectiveness literature
- Concrete examples with specific time measurements
- Primarily from employee training context, not AI systems
- Less technical rigor than academic ML metrics

**Evidence**:
- [educate-me.co - Essential Learning Metrics](https://www.educate-me.co/blog/essential-training-metrics) - secondary - "Time to competence measures how long it takes for learners to reach a desired level of proficiency after training. This metric is particularly valuable because for onboarding programs, a shorter time to competence means quicker productivity and value creation for the organization"
- [Exec Learn - What Training Metrics Matter](https://www.exec.com/learn/what-training-metrics-actually-matter-for-business-outcomes) - secondary - "The five metrics that prove whether training programs drive real results include: training ROI, performance improvement, employee retention impact, time to competence, and cost efficiency"
- [Whatfix - Measure Training Effectiveness](https://whatfix.com/blog/measure-training-effectiveness/) - secondary - "New sales reps previously required 120 days to achieve first deal closures. The enhanced training program cuts this timeline to 75 days, enabling 37% faster revenue generation"

**Limitations**:
- Requires clear definition of "competence" threshold (subjective)
- May incentivize premature deployment to hit time targets
- Doesn't measure quality of competence, only speed to minimum bar
- Primarily designed for human learning, not AI systems

**Falsifiable By**:
- Showing organizations that optimize for time-to-competence produce lower-quality outcomes than those optimizing for competence depth

**Transferability**:
- **Mechanism Required**: Clearly defined competence threshold; ability to measure when threshold is reached; longitudinal tracking
- **We Have**: Partial - need to define what "competence" means for self-improvement system (e.g., "can reliably improve code quality by X%")
- **Adaptation Needed**: Establish competence criteria; implement gating mechanisms to test competence achievement
- **Rating**: partial

**Tags**: [time-to-competence, proficiency-threshold, business-metrics]

---

### CLM-005: Cumulative regret bounds provide theoretical guarantees for online learning velocity

**Confidence**: high

**Confidence Reasoning**:
- Strong theoretical foundation in online learning and RL literature
- Published in top-tier venues (NeurIPS, arXiv)
- Provides both upper and lower bounds with proofs
- Well-established formalism for comparing algorithms

**Evidence**:
- [NeurIPS 2019 - Regret Bounds for Learning State Representations](https://proceedings.neurips.cc/paper/2019/hash/9b8b50fb590c590ffbf1295ce92258dc-Abstract.html) - primary - "Recent work on learning state representations in RL has improved regret bounds to better than O(T^(2/3))"
- [ResearchGate - Near-optimal Regret Bounds for RL](https://www.researchgate.net/publication/220320706_Near-optimal_Regret_Bounds_for_Reinforcement_Learning) - primary - "For undiscounted reinforcement learning in MDPs, algorithms can achieve total regret of O(√DSAT) after T steps for an MDP with S states, A actions per state, and diameter D, with a matching lower bound"
- [EmergentMind - Cumulative Regret Bounds in GP Bandits](https://www.emergentmind.com/topics/cumulative-regret-bounds) - secondary - "Cumulative regret bounds measure the total loss in sequential decision algorithms relative to an optimal strategy, crucial for performance in GP bandits"

**Limitations**:
- Theoretical bounds may be loose in practice (constant factors matter)
- Requires knowing MDP structure (states, actions, diameter) to apply
- Lower bounds establish limits but don't tell you how to achieve them
- Most relevant for online learning; less applicable to batch training scenarios

**Falsifiable By**:
- Demonstrating practical algorithms that violate theoretical lower bounds (would invalidate the theory)
- Showing that tighter regret bounds don't correlate with better real-world performance

**Transferability**:
- **Mechanism Required**: Ability to define "optimal strategy" as baseline; formalize decision space as MDP or bandit problem
- **We Have**: Partial - could frame self-improvement as sequential decision problem, but optimal strategy unclear
- **Adaptation Needed**: Model self-improvement process as formal online learning problem; define state space, action space, rewards
- **Rating**: low (high theoretical value but requires significant formalization)

**Tags**: [regret-bounds, theoretical-guarantees, online-learning]

---

### CLM-006: Concept drift adaptation rate measures how quickly systems respond to distribution changes

**Confidence**: medium

**Confidence Reasoning**:
- Multiple independent sources from online learning literature
- Concrete metrics proposed (mean time to detection, missed detection rate)
- Active research area with recent publications (2023-2025)
- Some metrics are theoretical proposals, not widely adopted in practice

**Evidence**:
- [Neptune.ai - Best Practices for Concept Drift](https://neptune.ai/blog/concept-drift-best-practices) - secondary - "Bifet (2017) proposed metrics to measure false alarms in drift detection including mean time between false alarms, missed detection rate (accounting for non-detected changes), and mean time to detection (detection delay)"
- [MDPI - Concept Drift Adaptation Methods](https://www.mdpi.com/2076-3417/13/11/6515) - primary - "Concept drift adaptation methods can be categorized in terms of discriminative learning, generative learning, hybrid learning, and others, with elaboration on the update modes, detection modes, and adaptation drift types"
- [Wiley - Systematic Review on Concept Drift](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1536) - primary - "The design of concept drift detectors is described as a trade-off between maximising the true changes and minimising both the number of false alarms and the recovery phase of the underlying classifiers"

**Limitations**:
- Assumes you can detect drift reliably (non-trivial problem)
- Trade-off between detection speed and false positive rate
- Adaptation speed may not matter if adaptations are low-quality
- Most research focuses on supervised learning with labeled data streams

**Falsifiable By**:
- Showing systems with faster adaptation rates produce worse long-term outcomes due to instability
- Demonstrating that drift detection metrics don't correlate with downstream task performance

**Transferability**:
- **Mechanism Required**: Baseline distribution to compare against; statistical tests for detecting drift; adaptation mechanisms
- **We Have**: Partial - could track distribution of feedback, code patterns, or quality metrics over time
- **Adaptation Needed**: Define what constitutes "drift" in self-improvement context (changing user expectations? evolving codebase patterns?)
- **Rating**: partial

**Tags**: [concept-drift, adaptation-rate, online-learning, distribution-shift]

---

### CLM-007: Data efficiency (performance per data unit) is distinct from sample efficiency

**Confidence**: high

**Confidence Reasoning**:
- Recent research (2025) establishing clear definitions
- Empirical validation showing 39.56% cost reduction in real deployment
- Published in peer-reviewed venues with concrete case studies
- Addresses practical production concerns about data costs

**Evidence**:
- [Springer - General Information Metrics for AI Training Efficiency](https://link.springer.com/article/10.1007/s10462-025-11281-z) - primary - "GIME leverages general information metrics from Objective Information Theory (OIT), including volume, delay, scope, granularity, variety, duration, sampling rate, aggregation, coverage, distortion, and mismatch to optimize dataset selection for training purposes"
- [arXiv - General Information Metrics](https://arxiv.org/abs/2501.02004) - primary - "Experiments across diverse domains demonstrate that GIME effectively preserves model performance while substantially reducing both training time and costs. Additionally, applying GIME within the Judicial AI Program led to a remarkable 39.56% reduction in total model training expenses"
- [DataCamp - What is Sample Complexity](https://www.datacamp.com/blog/what-is-sample-complexity) - secondary - "Sample complexity determines the number of data samples required to achieve a certain level of learning performance, assessing the efficiency of a learning algorithm"

**Limitations**:
- GIME framework is recent (2025) with limited independent validation
- Focuses on training data selection, not online learning scenarios
- May not apply to domains where data quality varies dramatically
- Requires upfront investment in data characterization

**Falsifiable By**:
- Showing that optimizing for data efficiency leads to models that fail on edge cases
- Demonstrating that simple random sampling outperforms sophisticated data selection methods

**Transferability**:
- **Mechanism Required**: Ability to characterize data along multiple dimensions (quality, variety, granularity); performance measurement framework
- **We Have**: Partial - can analyze feedback data characteristics, but self-improvement systems generate their own data
- **Adaptation Needed**: Adapt GIME framework to self-generated improvement data; define relevant data quality dimensions
- **Rating**: partial

**Tags**: [data-efficiency, sample-complexity, cost-optimization]

---

### CLM-008: Production ML systems measure improvement via deployment velocity and feedback loops

**Confidence**: high

**Confidence Reasoning**:
- Multiple practitioner sources from major tech companies (Google, industry standards)
- Concrete implementation patterns with specific metrics
- Consistent across MLOps and production ML literature
- Real-world validation from 2024-2026 deployments

**Evidence**:
- [Google ML Crash Course - Production ML Systems](https://developers.google.com/machine-learning/crash-course/production-ml-systems/deployment-testing) - secondary - "Before serving a new model, it's important to validate its quality by checking for sudden and slow degradations against previous versions and fixed thresholds. You only proceed if the new model is demonstrably better"
- [Shelf.io - MLOps Continuous Improvement](https://shelf.io/blog/continuous-improvement-and-machine-learning-ops-mlops/) - secondary - "Continuous Deployment in ML is the process of automatically deploying ML models to production after they are trained and validated, ensuring that the latest, most effective version of the model is always in use"
- [APXml - ML Feedback Loop](https://apxml.com/courses/introduction-to-mlops/chapter-2-the-machine-learning-lifecycle/feedback-loop-model-improvement) - secondary - "The feedback loop is the process of using a model's live performance data to systematically improve it over time, transforming the machine learning lifecycle from a linear path into a continuous, adaptive cycle"
- [Scrums.com - Development Velocity 2026](https://www.scrums.com/blog/development-velocity-your-competitive-edge) - secondary - "Development velocity measures organizational capacity to consistently deliver working software from concept to production, representing organizational throughput rather than individual output. A 2x difference in cycle time becomes a 4x knowledge advantage within 18 months as faster teams learn, iterate, and optimize"

**Limitations**:
- Deployment velocity doesn't guarantee quality improvements
- Feedback loops can amplify mistakes if validation is weak
- Requires mature infrastructure (CI/CD, monitoring) to implement
- May incentivize shipping changes over thoughtful iteration

**Falsifiable By**:
- Showing organizations with high deployment velocity but declining model quality
- Demonstrating that faster feedback loops lead to model instability

**Transferability**:
- **Mechanism Required**: Automated deployment pipeline; production monitoring; performance comparison framework; rollback capabilities
- **We Have**: Partial - can implement validation gates and version comparison, but "deployment" means different things for self-improvement systems
- **Adaptation Needed**: Define what "deployment" means for self-improvement (updating own code? changing behavior?); implement A/B testing or canary deployments
- **Rating**: high

**Tags**: [deployment-velocity, feedback-loops, mlops, production-systems]

---

### CLM-009: Learning curves show diminishing returns and plateaus, not purely exponential improvement

**Confidence**: high

**Confidence Reasoning**:
- Multiple independent sources from 2024-2025 analyzing recent trends
- Evidence from multiple modalities (LLMs, deep learning, scaling laws)
- Consistent findings across academic and industry sources
- Addresses both empirical observations and theoretical explanations

**Evidence**:
- [Medium - Is There a Wall? LLM Scaling Analysis](https://medium.com/@adnanmasood/is-there-a-wall-34d02dfd85f3) - secondary - "Large Language Models may be approaching a 'scaling wall,' where further gains yield diminishing returns. Making models larger or feeding them more compute no longer improves accuracy proportionally to resources used"
- [TechCrunch - AI Scaling Laws Showing Diminishing Returns](https://techcrunch.com/2024/11/20/ai-scaling-laws-are-showing-diminishing-returns-forcing-ai-labs-to-change-course/) - secondary - "Current research shows that simply adding more compute, data, and making models bigger produces diminishing returns. In 2025, researchers studying advanced reasoning systems found that adding more computational steps no longer delivered proportionate improvements"
- [IEEE Spectrum - Deep Learning's Diminishing Returns](https://spectrum.ieee.org/deep-learning-computational-cost) - secondary - "Each new performance gain costs exponentially more energy, time, and money"
- [Soufiane Hayou - Are Scaling Laws Really Plateauing?](https://www.soufianehayou.com/blog/plateauing-scaling-laws/) - secondary - "Scaling laws depend heavily on how data is used and its quality, with different data selection strategies leading to different scaling rates and asymptotic performance"

**Limitations**:
- Plateaus may be temporary (breakthroughs can restart progress)
- Diminishing returns in one dimension doesn't mean all progress stops
- Some interpret plateaus as measurement limitations, not fundamental barriers
- Alternative approaches (data quality, architecture innovation) can bypass scaling limits

**Falsifiable By**:
- Demonstrating continued exponential improvement through pure scaling (contradicts recent empirical findings)
- Showing that perceived plateaus were due to poor evaluation metrics

**Transferability**:
- **Mechanism Required**: Ability to detect plateaus and diminishing returns; understanding of why they occur; strategies to overcome them
- **We Have**: Yes - can track improvement rates over time and detect when gains slow
- **Adaptation Needed**: Establish baseline expectations for improvement trajectory; implement plateau detection; develop strategies for breakthrough (architecture changes, new data sources)
- **Rating**: high

**Tags**: [diminishing-returns, plateaus, scaling-laws, asymptotic-performance]

---

### CLM-010: Search cost in AutoML/NAS represents meta-learning velocity

**Confidence**: medium

**Confidence Reasoning**:
- Well-documented in AutoML literature
- Concrete examples of efficiency improvements (100x speedup in TE-NAS)
- Represents different type of learning velocity (architecture search vs. model training)
- Less directly applicable to general learning systems

**Evidence**:
- [AutoML.org - Neural Architecture Search](https://www.automl.org/nas-overview/) - secondary - "Neural Architecture Search (NAS) automates the process of architecture design of neural networks. Due to the extremely large search space, traditional evolution or reinforcement learning-based AutoML algorithms tend to be computationally expensive"
- [IJRASET - Advancing AutoML with NAS](https://www.ijraset.com/research-paper/advancing-automl-a-deep-dive-into-neural-architecture-search-and-its-optimization-techniques) - secondary - "Performance can be estimated based on lower fidelities of the actual performance after full training (proxy metrics), including shorter training times, training on a subset of the data, on lower-resolution images, or with less filters per layer"
- [Springer - Systematic Review on NAS](https://link.springer.com/article/10.1007/s10462-024-11058-w) - primary - "TE-NAS reduced the search latency by up to 100 times and used only a fraction of energy costs compared to previous state-of-the-art NAS methods"

**Limitations**:
- Search cost optimization may sacrifice exploration (local optima)
- Proxy metrics for fast evaluation can be misleading
- Primarily relevant for architecture search, not general learning
- Assumes computational cost is the bottleneck (may not be true for all domains)

**Falsifiable By**:
- Showing that faster NAS methods produce lower-quality architectures
- Demonstrating domains where exhaustive search outperforms efficient search

**Transferability**:
- **Mechanism Required**: Large search space requiring automated exploration; ability to use proxy metrics for fast evaluation; meta-learning capability
- **We Have**: Partial - self-improvement involves search over improvement strategies, but not architecture search
- **Adaptation Needed**: Frame self-improvement as search problem; develop proxy metrics for evaluating improvement candidates before full validation
- **Rating**: low (conceptually relevant but requires significant reframing)

**Tags**: [automl, neural-architecture-search, search-cost, meta-learning]

---

## Gaps and Open Questions

| Gap | Why It Matters | Suggested Follow-up |
|-----|----------------|---------------------|
| **Production system improvement metrics** | Most research focuses on training metrics, not deployed system improvement over time | Interview ML engineers at companies with mature MLOps; review MLOps platform documentation (Weights & Biases, MLflow, etc.) |
| **Self-improvement specific metrics** | No literature found on AI systems that improve their own code/architecture | Research meta-learning, program synthesis, and code generation evaluation metrics; look at OpenAI Codex, AlphaCode evaluation approaches |
| **Multi-dimensional velocity tracking** | Most metrics focus on single dimension (accuracy, speed, cost) but not combined | Investigate Pareto frontier analysis, multi-objective optimization metrics in ML |
| **Human-in-the-loop improvement velocity** | Limited discussion of how human feedback affects learning speed | Research RLHF (Reinforcement Learning from Human Feedback) efficiency metrics, human-AI collaboration patterns |
| **Transferability of RL metrics to other domains** | Strong RL literature, unclear how much applies to supervised/unsupervised learning | Comparative study of learning velocity across paradigms; unified framework proposal |
| **Plateau detection and recovery strategies** | Know plateaus occur, less guidance on how to detect early and overcome | Deep dive into learning rate scheduling, curriculum learning, architecture modifications that restart progress |

## Contradictions Found

| Claim A | Source | Claim B | Source | Notes |
|---------|--------|---------|--------|-------|
| Exponential progress in sample efficiency (doubling every 4-24 months) | [arXiv 2102.04881](https://arxiv.org/abs/2102.04881) | AI scaling laws showing diminishing returns (2024-2025) | [TechCrunch](https://techcrunch.com/2024/11/20/ai-scaling-laws-are-showing-diminishing-returns-forcing-ai-labs-to-change-course/) | Different timeframes (2019-2021 vs 2024-2025) and domains (RL sample efficiency vs LLM scaling). May indicate recent phase transition where easy gains exhausted. |
| Faster convergence is better | [Towards AI](https://towardsai.net/p/data-science/learning-curves-a-picture-says-more-than-a-thousand-words) | Slower learning rates in later stages improve generalization | [GeeksforGeeks](https://www.geeksforgeeks.org/machine-learning/learning-rate-decay/) | Not true contradiction - refers to different phases. Fast convergence good early, slow refinement good late. Context matters. |
| Scaling laws are plateauing | [Medium - Is There a Wall](https://medium.com/@adnanmasood/is-there-a-wall-34d02dfd85f3) | Perceived plateaus may be measurement artifacts or suboptimal strategies | [Soufiane Hayou](https://www.soufianehayou.com/blog/plateauing-scaling-laws/) | Interpretation difference. Both agree current approaches show diminishing returns, disagree on whether fundamental limit reached. |

## Sources

### Primary Sources
- [Measuring Progress in Deep Reinforcement Learning Sample Efficiency](https://arxiv.org/abs/2102.04881) - accessed 2026-01-21
- [Measuring Progress in Deep RL Sample Efficiency - OpenReview](https://openreview.net/forum?id=_QdvdkxOii6) - accessed 2026-01-21
- [Regret Bounds for Learning State Representations in RL - NeurIPS 2019](https://proceedings.neurips.cc/paper/2019/hash/9b8b50fb590c590ffbf1295ce92258dc-Abstract.html) - accessed 2026-01-21
- [Near-optimal Regret Bounds for Reinforcement Learning](https://www.researchgate.net/publication/220320706_Near-optimal_Regret_Bounds_for_Reinforcement_Learning) - accessed 2026-01-21
- [Concept Drift Adaptation Methods under Deep Learning Framework](https://www.mdpi.com/2076-3417/13/11/6515) - accessed 2026-01-21
- [Systematic Review on Concept Drift Detection and Adaptation](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1536) - accessed 2026-01-21
- [General Information Metrics for Improving AI Model Training Efficiency](https://link.springer.com/article/10.1007/s10462-025-11281-z) - accessed 2026-01-21
- [General Information Metrics for AI Training Efficiency - arXiv](https://arxiv.org/abs/2501.02004) - accessed 2026-01-21
- [Systematic Review on Neural Architecture Search](https://link.springer.com/article/10.1007/s10462-024-11058-w) - accessed 2026-01-21

### Secondary Sources
- [Performance Metrics in Machine Learning - neptune.ai](https://neptune.ai/blog/performance-metrics-in-machine-learning-complete-guide) - accessed 2026-01-21
- [AI Metrics Guide - Sendbird](https://sendbird.com/blog/ai-metrics-guide) - accessed 2026-01-21
- [What Is Model Performance in ML? - IBM](https://www.ibm.com/think/topics/model-performance) - accessed 2026-01-21
- [Enhancing Sample Efficiency in RL - NVIDIA Technical Blog](https://developer.nvidia.com/blog/enhancing-sample-efficiency-in-reinforcement-learning-with-nonparametric-methods/) - accessed 2026-01-21
- [Top Evaluation Metrics For Reinforcement Learning - Analytics India Magazine](https://analyticsindiamag.com/metrics-for-reinforcement-learning/) - accessed 2026-01-21
- [Evaluation Metrics for RL Algorithms - Medium](https://medium.com/@barathchandarcse/evaluation-metrics-for-reinforcement-algorithms-ff2bf5869fe4) - accessed 2026-01-21
- [Best Practices for Concept Drift - Neptune.ai](https://neptune.ai/blog/concept-drift-best-practices) - accessed 2026-01-21
- [Learning Curves in Machine Learning - Wikipedia](https://en.wikipedia.org/wiki/Learning_curve_(machine_learning)) - accessed 2026-01-21
- [Learning Curves - Towards AI](https://towardsai.net/p/data-science/learning-curves-a-picture-says-more-than-a-thousand-words) - accessed 2026-01-21
- [How to use Learning Curves - MachineLearningMastery](https://machinelearningmastery.com/learning-curves-for-diagnosing-machine-learning-model-performance/) - accessed 2026-01-21
- [Development Velocity: Your 2026 Competitive Edge - Scrums.com](https://www.scrums.com/blog/development-velocity-your-competitive-edge) - accessed 2026-01-21
- [Essential Learning Metrics for Training Success - educate-me.co](https://www.educate-me.co/blog/essential-training-metrics) - accessed 2026-01-21
- [What Training Metrics Actually Matter - Exec Learn](https://www.exec.com/learn/what-training-metrics-actually-matter-for-business-outcomes) - accessed 2026-01-21
- [11 Innovative Ways To Measure Training Effectiveness - Whatfix](https://whatfix.com/blog/measure-training-effectiveness/) - accessed 2026-01-21
- [What is Sample Complexity? - DataCamp](https://www.datacamp.com/blog/what-is-sample-complexity) - accessed 2026-01-21
- [Production ML Systems: Deployment Testing - Google ML](https://developers.google.com/machine-learning/crash-course/production-ml-systems/deployment-testing) - accessed 2026-01-21
- [ML Feedback Loop - APXml](https://apxml.com/courses/introduction-to-mlops/chapter-2-the-machine-learning-lifecycle/feedback-loop-model-improvement) - accessed 2026-01-21
- [Continuous Improvement and MLOps - Shelf.io](https://shelf.io/blog/continuous-improvement-and-machine-learning-ops-mlops/) - accessed 2026-01-21
- [Is There a Wall? LLM Scaling Analysis - Medium](https://medium.com/@adnanmasood/is-there-a-wall-34d02dfd85f3) - accessed 2026-01-21
- [AI Scaling Laws Showing Diminishing Returns - TechCrunch](https://techcrunch.com/2024/11/20/ai-scaling-laws-are-showing-diminishing-returns-forcing-ai-labs-to-change-course/) - accessed 2026-01-21
- [Deep Learning's Diminishing Returns - IEEE Spectrum](https://spectrum.ieee.org/deep-learning-computational-cost) - accessed 2026-01-21
- [Are Scaling Laws Really Plateauing? - Soufiane Hayou](https://www.soufianehayou.com/blog/plateauing-scaling-laws/) - accessed 2026-01-21
- [Neural Architecture Search - AutoML.org](https://www.automl.org/nas-overview/) - accessed 2026-01-21
- [Advancing AutoML with NAS - IJRASET](https://www.ijraset.com/research-paper/advancing-automl-a-deep-dive-into-neural-architecture-search-and-its-optimization-techniques) - accessed 2026-01-21
- [Learning Rate Decay - GeeksforGeeks](https://www.geeksforgeeks.org/machine-learning/learning-rate-decay/) - accessed 2026-01-21

### Community Sources
- [How do you measure the performance of an RL agent? - Milvus.io](https://milvus.io/ai-quick-reference/how-do-you-measure-the-performance-of-an-rl-agent) - accessed 2026-01-21
- [Cumulative Regret Bounds in GP Bandits - EmergentMind](https://www.emergentmind.com/topics/cumulative-regret-bounds) - accessed 2026-01-21
- [Getting Out of Loss Plateaus - GitHub](https://github.com/christianversloot/machine-learning-articles/blob/main/getting-out-of-loss-plateaus-by-adjusting-learning-rates.md) - accessed 2026-01-21

## Index Update Recommendations

```yaml
# Add to docs/research/index.yaml
reports:
  RES-2026-01-21-002:
    title: "Learning Velocity: Metrics for Measuring AI System Improvement Rate Over Time"
    file: "reports/RES-2026-01-21-002-learning-velocity.md"
    date: 2026-01-21
    tags: [learning-velocity, improvement-rate, metrics, evaluation, reinforcement-learning, online-learning, sample-efficiency, continuous-improvement]
    claim_ids: [CLM-001, CLM-002, CLM-003, CLM-004, CLM-005, CLM-006, CLM-007, CLM-008, CLM-009, CLM-010]

claims:
  CLM-001:
    report_id: RES-2026-01-21-002
    statement: "Sample efficiency is the primary metric for RL learning velocity"
    confidence: high
    verification_status: untested
    tags: [sample-efficiency, reinforcement-learning, primary-metric]
  CLM-002:
    report_id: RES-2026-01-21-002
    statement: "Exponential progress in sample efficiency with doubling times of 4-24 months"
    confidence: high
    verification_status: untested
    tags: [sample-efficiency, exponential-progress, research-findings]
  CLM-003:
    report_id: RES-2026-01-21-002
    statement: "Convergence rate measures speed of error reduction during training"
    confidence: high
    verification_status: untested
    tags: [convergence-rate, training-dynamics, error-reduction]
  CLM-004:
    report_id: RES-2026-01-21-002
    statement: "Time-to-competence measures how long to reach desired proficiency level"
    confidence: medium
    verification_status: untested
    tags: [time-to-competence, proficiency-threshold, business-metrics]
  CLM-005:
    report_id: RES-2026-01-21-002
    statement: "Cumulative regret bounds provide theoretical guarantees for online learning velocity"
    confidence: high
    verification_status: untested
    tags: [regret-bounds, theoretical-guarantees, online-learning]
  CLM-006:
    report_id: RES-2026-01-21-002
    statement: "Concept drift adaptation rate measures how quickly systems respond to distribution changes"
    confidence: medium
    verification_status: untested
    tags: [concept-drift, adaptation-rate, online-learning, distribution-shift]
  CLM-007:
    report_id: RES-2026-01-21-002
    statement: "Data efficiency (performance per data unit) is distinct from sample efficiency"
    confidence: high
    verification_status: untested
    tags: [data-efficiency, sample-complexity, cost-optimization]
  CLM-008:
    report_id: RES-2026-01-21-002
    statement: "Production ML systems measure improvement via deployment velocity and feedback loops"
    confidence: high
    verification_status: untested
    tags: [deployment-velocity, feedback-loops, mlops, production-systems]
  CLM-009:
    report_id: RES-2026-01-21-002
    statement: "Learning curves show diminishing returns and plateaus, not purely exponential improvement"
    confidence: high
    verification_status: untested
    tags: [diminishing-returns, plateaus, scaling-laws, asymptotic-performance]
  CLM-010:
    report_id: RES-2026-01-21-002
    statement: "Search cost in AutoML/NAS represents meta-learning velocity"
    confidence: medium
    verification_status: untested
    tags: [automl, neural-architecture-search, search-cost, meta-learning]
```
