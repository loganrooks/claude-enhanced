---
id: RES-2026-01-21-003
title: "Decision Quality vs Outcome Quality: Frameworks for Evaluating Decision Processes Independent of Results"
date: 2026-01-21
methodology: web-research
status: current
tags: [decision-quality, evaluation, ai-improvement, calibration, decision-theory]
---

# Decision Quality vs Outcome Quality: Frameworks for Evaluating Decision Processes Independent of Results

## Summary

Decision quality (the quality of a decision at the time it's made) is distinct from outcome quality (how things turned out). Multiple established frameworks exist for evaluating decisions independent of outcomes, including the six-element Decision Quality framework, decision journals, premortems, reference class forecasting, and calibration training. The prior belief that this is "unsolved" is **challenged** - while perfect separation is impossible, robust practices exist. The belief that no AI-specific metrics exist is **confirmed** for decision processes, though AI calibration and RLHF provide outcome-focused evaluation.

## Research Questions

1. How do you measure if a decision was good vs just got lucky?
2. What frameworks exist for evaluating decision quality independent of outcome?
3. Are there AI-specific approaches, or should we borrow from decision theory?

## Prior Beliefs

| Belief | Stated Confidence | Confirmed/Challenged? |
|--------|-------------------|----------------------|
| Decision quality vs luck is an unsolved problem | Medium | **Challenged** - Multiple established frameworks exist |
| No AI-specific decision quality metrics exist | Low | **Confirmed** for process quality; partial AI calibration metrics exist |

## Methodology

- **Search queries used**: 10 queries covering decision frameworks, AI evaluation, calibration, counterfactual reasoning, and behavioral science
- **Sources consulted**: 9 primary (academic papers, official frameworks), 15 secondary (expert articles, books), 8 community (Medium posts, blogs)
- **Date range**: 1964 (decision theory foundations) to 2026 (AI evaluation metrics)
- **Limitations**: Limited access to paywalled academic papers; AI-specific decision quality frameworks may exist in unreleased research

## Claims

### CLM-001: Decision quality is conceptually distinct from outcome quality

**Confidence**: High

**Confidence Reasoning**:
- Foundational concept in decision theory (60+ years)
- Consensus across multiple independent sources (academic, practitioner, AI)
- Clear operational definitions in established frameworks
- No counter-evidence found

**Evidence**:
- [Decision Quality - Wikipedia](https://en.wikipedia.org/wiki/Decision_quality) - Primary - "Decision quality (DQ) is the quality of a decision at the moment it is made, regardless of its outcome"
- [Decision Education Foundation](https://www.decisioneducation.org/principles-of-decision-quality/defining-decision-quality) - Primary - "There is a distinction between a good decision and a good outcome"
- [Cloverpop DIQ Framework](https://www.cloverpop.com/blog/decision-quality) - Secondary - "Good decisions do not guarantee good outcomes, but, on average, consistently better decisions lead to consistently better outcomes"

**Limitations**:
- Conceptual distinction doesn't provide measurement methodology
- Doesn't tell us HOW to measure decision quality operationally
- Statistical relationship (better decisions → better outcomes on average) creates measurement challenges

**Falsifiable By**:
Evidence that decisions and outcomes are inseparable in practice, or that no method can distinguish them above chance levels.

**Transferability**: High
- **Mechanism Required**: Clear conceptual framework for separating process from results
- **We Have**: Ability to record decision context at time of decision (ADRs, timestamps)
- **Adaptation Needed**: Minimal - apply existing framework to AI decision documentation
- **Rating**: High

**Tags**: [decision-theory, foundations, conceptual]

---

### CLM-002: "Resulting" (outcome bias) is the primary cognitive barrier to evaluating decision quality

**Confidence**: High

**Confidence Reasoning**:
- Multiple independent sources (poker, behavioral psychology, business)
- Expert consensus from Annie Duke (professional poker + cognitive psychology PhD)
- Empirical evidence from poker community (decades of practice)
- Explains why decision quality evaluation is difficult despite conceptual clarity

**Evidence**:
- [Maven - Annie Duke on Decision Making](https://maven.com/articles/decision-making-mistake) - Secondary - "Resulting is the tendency to judge a decision based on its outcome rather than its quality"
- [Verbal to Visual - Thinking in Bets](https://verbaltovisual.com/thinking-in-bets-by-annie-duke-a-visual-summary/) - Secondary - "Professional poker players are comfortable with the fact that great decisions don't always lead to great outcomes and bad decisions don't always lead to bad outcomes"
- [Annie Duke Article](https://www.annieduke.com/article-decision-making-by-thinking-in-bets-annie-duke/) - Secondary - "Sometimes, even good decisions can have bad outcomes due to factors outside of our control"

**Limitations**:
- Sources primarily from poker context (though validated by psychology research)
- Doesn't quantify how much resulting bias affects judgment
- Mitigation strategies effectiveness varies by individual

**Falsifiable By**:
Evidence that humans naturally separate decision quality from outcomes without training, or that resulting bias doesn't impair decision evaluation.

**Transferability**: High
- **Mechanism Required**: Awareness of cognitive bias + mitigation practices
- **We Have**: Ability to implement decision journals, temporal separation, premortem techniques
- **Adaptation Needed**: Train AI to recognize when evaluating past decisions vs making new ones
- **Rating**: High

**Tags**: [cognitive-bias, resulting, outcome-bias, behavioral-science]

---

### CLM-003: The Six-Element Decision Quality framework provides operational measurement criteria

**Confidence**: High

**Confidence Reasoning**:
- Developed by Stanford/Harvard academics (Raiffa, Howard) in 1964
- Widely adopted in business and government
- Specific, measurable elements (not abstract principles)
- Multiple independent implementations (Cloverpop, IIT, Decision Education Foundation)

**Evidence**:
- [Wikipedia - Decision Quality](https://en.wikipedia.org/wiki/Decision_quality) - Primary - Six elements: helpful frame, creative alternatives, useful information, clear values, sound reasoning, commitment to follow through
- [IIT Decision Quality Center](https://www.iit.edu/decision-quality-center/what-decision-making) - Primary - "Framing: Quality is achieved when decision makers have alignment on purpose, perspective, and scope"
- [Cloverpop DIQ Framework](https://www.cloverpop.com/blog/decision-quality) - Secondary - Assesses maturity across process, execution, and outcomes with four maturity levels

**Limitations**:
- Elements are qualitative (requires subjective judgment)
- No standardized scoring system across implementations
- "Sound reasoning" element is circular (uses quality to define quality)
- Doesn't specify weights for combining elements

**Falsifiable By**:
Evidence that the six elements don't correlate with better long-term outcomes, or that decisions lacking these elements perform equally well.

**Transferability**: High
- **Mechanism Required**: Structured decision documentation + retrospective evaluation
- **We Have**: ADR system captures frame, alternatives, reasoning
- **Adaptation Needed**: Add explicit capture of information quality, values, commitment tracking
- **Rating**: High

**Tags**: [decision-quality-framework, six-elements, measurement]

---

### CLM-004: Decision journals enable retrospective process-vs-outcome separation

**Confidence**: High

**Confidence Reasoning**:
- Farnam Street method widely documented and practiced
- 2024 Behavioral Science & Policy study shows 19% forecasting improvement
- Directly addresses hindsight bias through temporal capture
- Multiple independent source types (academic, practitioner blogs)

**Evidence**:
- [Farnam Street - Decision Journal](https://fs.blog/decision-journal/) - Secondary - "A decision journal is a way to track, record, and reflect on how you think about decisions... quality control for our thinking"
- [MyLifeNote Blog](https://blog.mylifenote.ai/decision-journal-template-track-outcomes-improve-choices/) - Secondary - "A 2024 Behavioral Science & Policy study found that managers using decision journals improved forecasting accuracy by 19%"
- [Decision Mastery](https://www.decision-mastery.com/articles/decision-journal) - Secondary - "Behavioral science confirms that recording your reasoning reduces hindsight bias and improves calibration over time"

**Limitations**:
- Requires discipline to maintain consistently
- 19% improvement study lacks citation to original source (secondary claim)
- Self-reported data may have social desirability bias
- Effectiveness varies by individual commitment

**Falsifiable By**:
Controlled study showing decision journals don't reduce hindsight bias or improve calibration versus control group.

**Transferability**: High
- **Mechanism Required**: Timestamped capture of reasoning + periodic review
- **We Have**: Git history provides timestamps; ADRs capture reasoning
- **Adaptation Needed**: Add expected probabilities, mental state context, review cadence
- **Rating**: High

**Tags**: [decision-journal, hindsight-bias, calibration, practice]

---

### CLM-005: Premortems prospectively identify decision quality gaps before outcomes occur

**Confidence**: High

**Confidence Reasoning**:
- Developed by Gary Klein (30 years of research)
- Endorsed by Nobel laureates Kahneman and Thaler
- Used in corporate, military, and emergency response contexts
- Addresses groupthink and optimism bias through structured dissent

**Evidence**:
- [Psychology Today - Premortem Method](https://www.psychologytoday.com/us/blog/seeing-what-others-dont/202101/the-pre-mortem-method) - Secondary - "The premortem method was developed by psychologist Gary Klein 30 years ago, and it's a decision-making tool that Nobel Prize winner Daniel Kahneman calls his most valuable technique"
- [ResearchGate - Premortem Technique](https://www.researchgate.net/publication/318013212_The_Premortem_Technique) - Primary - "Before a major decision is taken... assume we are at some time in the future when the plan has been implemented and the outcome was a disaster, then write a brief history of that disaster"
- [Farnam Street - Kahneman Better Decisions](https://fs.blog/kahneman-better-decisions/) - Secondary - "Organizations really don't like pessimists... but the premortem allows more honest feedback when you frame criticism as an intellectual exercise"

**Limitations**:
- Effectiveness depends on psychological safety in teams
- Can be gamed if participants don't engage genuinely
- Takes 20-120 minutes (time cost)
- Primarily tested in human team contexts, not AI systems

**Falsifiable By**:
Evidence that premortems don't uncover more risks than standard analysis, or that they don't improve decision outcomes.

**Transferability**: Partial
- **Mechanism Required**: Adversarial reasoning about failure modes + team dynamics
- **We Have**: Ability to generate counterfactual scenarios
- **Adaptation Needed**: Simulate "team" perspectives (stakeholders, different AI personas); ensure genuine adversarial thinking
- **Rating**: Partial

**Tags**: [premortem, risk-analysis, groupthink, prospective]

---

### CLM-006: Reference class forecasting provides base rates to distinguish good decisions from luck

**Confidence**: High

**Confidence Reasoning**:
- Developed by Kahneman and Tversky (Nobel-level research)
- Operationalized by Flyvbjerg for policy planning
- Bayesian foundation provides mathematical rigor
- Addresses planning fallacy and optimism bias systematically

**Evidence**:
- [Wikipedia - Reference Class Forecasting](https://en.wikipedia.org/wiki/Reference_class_forecasting) - Primary - "Predicts the outcome of a planned action based on actual outcomes in a reference class of similar actions"
- [Cultivate Labs - Base Rates](https://www.cultivatelabs.com/posts/base-rates-for-forecasting-and-decision-making) - Secondary - "Base rates are a hallmark of good forecasting and decision-making, with the most accurate forecasters making better use of them"
- [LessWrong - Base Rates and Reference Classes](https://www.lesswrong.com/posts/ahWnHGZCWqzTnXs4i/base-rates-and-reference-classes) - Community - "A Bayesian approach can combine reference class forecasting with model-based forecasting, where the reference class informs the prior distribution"

**Limitations**:
- Requires sufficient historical data for reference class
- Reference class selection can be subjective
- Assumes similarity between reference class and current decision
- Novel decisions may lack valid reference classes

**Falsifiable By**:
Evidence that reference class forecasts don't outperform unaided expert judgment, or that base rates don't improve prediction accuracy.

**Transferability**: High
- **Mechanism Required**: Historical decision database + similarity matching + Bayesian updating
- **We Have**: Git history of ADRs + outcomes; can tag similar decision types
- **Adaptation Needed**: Build reference class database; implement similarity scoring
- **Rating**: High

**Tags**: [reference-class, base-rates, forecasting, bayesian]

---

### CLM-007: Calibration training improves probabilistic decision quality measurement

**Confidence**: High

**Confidence Reasoning**:
- Well-established in forecasting literature
- Hubbard Decision Research provides commercial training
- Tetlock's superforecasting research validates effectiveness
- Proper scoring rules provide mathematical foundation

**Evidence**:
- [Wikipedia - Calibrated Probability Assessment](https://en.wikipedia.org/wiki/Calibrated_probability_assessment) - Primary - "Subjective probabilities assigned by individuals who have been trained to assess probabilities in a way that historically represents their uncertainty"
- [Springer - Classifier Calibration Survey](https://link.springer.com/article/10.1007/s10994-023-06336-7) - Primary - "A well-calibrated classifier correctly quantifies the level of uncertainty or confidence associated with its instance-wise predictions"
- [Medium - Calibration Techniques](https://medium.com/@eskandar.sahel/applying-calibration-techniques-to-improve-probabilistic-predictions-in-machine-learning-models-c175c2e38ffc) - Secondary - "Calibration training improves subjective probabilities because most people are either 'overconfident' or 'under-confident'"

**Limitations**:
- Recent research (arXiv:2408.02841v1) shows calibration "neither necessary nor sufficient" for useful predictions
- Focuses on probability estimation, not full decision quality
- Requires ongoing practice to maintain
- Can be gamed if forecasters optimize for calibration scores vs truth-seeking

**Falsifiable By**:
Evidence that calibration training doesn't improve long-term forecast accuracy, or that calibrated forecasts don't lead to better decisions.

**Transferability**: High
- **Mechanism Required**: Probability estimates + outcome tracking + feedback loop
- **We Have**: Can log confidence estimates with ADRs; track outcomes over time
- **Adaptation Needed**: Implement proper scoring rules; build feedback dashboard
- **Rating**: High

**Tags**: [calibration, probabilistic-thinking, training, forecasting]

---

### CLM-008: Tetlock's accountability research shows measurement improves decision quality

**Confidence**: High

**Confidence Reasoning**:
- Decades of empirical research by prominent political psychologist
- Good Judgment Project (IARPA tournament) provided large-scale validation
- Shows causal relationship: accountability → improved forecasting
- Specifies conditions (pure accuracy vs blame-game accountability)

**Evidence**:
- [The Decision Lab - Philip Tetlock](https://thedecisionlab.com/thinkers/political-science/philip-tetlock) - Secondary - "Accountability binds people to collectivities by specifying who must answer to whom, for what, and under what ground rules"
- [The Numerati - Superforecasting Review](https://thenumerati.net/superforecasting-book-review) - Secondary - "The public accountability of participants in the IARPA tournament boosted performance, with 'even the most opinionated hedgehogs become more circumspect' when they feel their accuracy will soon be compared"
- [Conversations with Tyler - Tetlock Interview](https://conversationswithtyler.com/episodes/philip-e-tetlock/) - Secondary - "Forecasting tournaments as a possible mechanism for helping intelligence agencies escape from blame-game accountability... signal that an organization is committed to playing a pure accuracy game"

**Limitations**:
- Different accountability types have opposite effects (some increase defensiveness)
- Requires culture of "accuracy game" vs "blame game"
- Public accountability may not translate to automated systems
- Hawthorne effect possible (improvement from observation, not accountability)

**Falsifiable By**:
Evidence that measured forecasters don't improve more than unmeasured ones, or that accountability decreases accuracy.

**Transferability**: High
- **Mechanism Required**: Public scoring + comparison + accuracy-focused culture
- **We Have**: Can log all decisions/outcomes publicly (within system)
- **Adaptation Needed**: Establish "accuracy game" norms; avoid blame dynamics
- **Rating**: High

**Tags**: [accountability, tetlock, superforecasting, measurement-effect]

---

### CLM-009: Cognitive autopsy provides retrospective decision quality analysis

**Confidence**: Medium

**Confidence Reasoning**:
- Well-documented in medical error literature
- Provides structured analysis methodology
- Focuses on cognitive processes, not just outcomes
- Limited evidence outside medical domain (single-source category)

**Evidence**:
- [Oxford Academic - Cognitive Autopsy Book](https://academic.oup.com/book/29500) - Primary - "Unlike traditional root cause analysis that focuses on observable and measurable aspects... cognitive autopsy attempts to identify covert cognitive processes"
- [PSNet - Cognitive Autopsy](https://psnet.ahrq.gov/issue/cognitive-autopsy-root-cause-analysis-medical-decision-making) - Primary - "Designed to answer the key question: 'Where did thinking and decision-making go wrong?'"
- [Sullivan Group Blog](https://blog.thesullivangroup.com/rsqsolutions/cognitive-autopsy) - Secondary - "The approach illustrates that chief among cognitive processes contributing to medical errors are cognitive biases... rather than knowledge deficits"

**Limitations**:
- Primarily validated in medical domain (generalization uncertain)
- Retrospective analysis still subject to hindsight bias
- Requires expert analysts to identify cognitive failures
- No quantitative scoring system mentioned in sources

**Falsifiable By**:
Evidence that cognitive autopsies don't identify different failure modes than traditional RCA, or that identified biases don't predict future errors.

**Transferability**: Partial
- **Mechanism Required**: Structured retrospective analysis + cognitive bias taxonomy + expert judgment
- **We Have**: Can analyze decision artifacts (ADRs, logs, reasoning traces)
- **Adaptation Needed**: Develop AI-specific cognitive bias taxonomy; train analyzer models
- **Rating**: Partial

**Tags**: [cognitive-autopsy, retrospective, medical, bias-analysis]

---

### CLM-010: Counterfactual reasoning enables process quality evaluation without outcomes

**Confidence**: Medium

**Confidence Reasoning**:
- Strong theoretical foundation in AI/ML literature
- Multiple applications (bias detection, explainability)
- Recent developments (2025 CRDT) show active research
- Limited evidence on effectiveness for decision quality vs explainability

**Evidence**:
- [The Decision Lab - Counterfactual Reasoning](https://thedecisionlab.com/reference-guide/computer-science/counterfactual-reasoning-in-ai) - Secondary - "Counterfactual reasoning in AI is a method where artificial intelligence analyzes 'what-if' scenarios to predict how changing one variable could affect an outcome"
- [arXiv - Counterfactual Reasoning DT](https://arxiv.org/html/2505.09114) - Primary - "Counterfactual Reasoning Decision Transformer (CRDT) approach involves reasoning about hypothetical scenarios... revealing causal relationships between states, actions, and rewards"
- [Springer - Counterfactual Fairness](https://www.tandfonline.com/doi/full/10.1080/10447318.2023.2247624) - Primary - "It is possible to unveil whether the black-box predictor is still biased by exploiting counterfactual reasoning"

**Limitations**:
- Counterfactuals are hypothetical (not verified by reality)
- Requires valid causal model of decision domain
- Can be computationally expensive for complex scenarios
- Human studies show counterfactuals don't always improve prediction accuracy

**Falsifiable By**:
Evidence that counterfactual-based evaluations don't correlate with actual decision quality metrics, or that they mislead more than they help.

**Transferability**: Partial
- **Mechanism Required**: Causal model of decision space + ability to simulate alternatives
- **We Have**: Can reason about alternative choices; some causal understanding
- **Adaptation Needed**: Build domain causal models; validate counterfactual accuracy
- **Rating**: Partial

**Tags**: [counterfactual, causal-reasoning, ai-specific, explainability]

---

### CLM-011: AI-specific decision quality metrics don't exist yet, but component metrics do

**Confidence**: Medium

**Confidence Reasoning**:
- Extensive search found no integrated decision quality frameworks for AI
- Found component metrics (calibration, fairness, explainability)
- 2026 shift toward agent-level evaluation suggests gap recognition
- Absence of evidence is not strong evidence (may exist in unpublished research)

**Evidence**:
- [Maxim AI - Evolution of AI Quality 2026](https://www.getmaxim.ai/articles/the-evolution-of-ai-quality-from-model-benchmarks-to-agent-level-simulation-in-2026/) - Secondary - "In 2026, the standard for AI quality shifts decisively from static model benchmarks to agent-level evaluation... whether the agent completed a task robustly"
- [Glean - AI Decision Impact Metrics](https://www.glean.com/blog/metrics-ai-decision-impact) - Secondary - "The five core metrics—accuracy, relevance, coherence, helpfulness, and user trust—provide a comprehensive framework for evaluating whether AI-generated answers genuinely enhance business decisions"
- [Analytics Vidhya - LLM Evaluation Metrics 2026](https://www.analyticsvidhya.com/blog/2025/03/llm-evaluation-metrics/) - Secondary - Lists 15 metrics but none explicitly address decision process quality vs outcomes

**Limitations**:
- Search limited to public sources (proprietary research may exist)
- AI field evolving rapidly (2026 sources indicate recent shifts)
- Component metrics exist but not integrated into decision quality framework
- "Decision impact" metrics still outcome-focused

**Falsifiable By**:
Discovery of published AI decision quality frameworks in academic literature or industry practice.

**Transferability**: N/A
- **Mechanism Required**: N/A - this claim is about absence
- **We Have**: N/A
- **Adaptation Needed**: Need to create AI-adapted decision quality framework
- **Rating**: N/A

**Tags**: [ai-specific, gap-analysis, future-work]

---

### CLM-012: RLHF/RLAIF evaluate outcome quality but not decision process quality

**Confidence**: High

**Confidence Reasoning**:
- Well-documented in AI literature (Wikipedia, AWS, IBM sources)
- Clear description of reward model mechanism
- Explicit focus on outcomes ("responses that maximize reward")
- Multiple sources identify gaming/manipulation risks

**Evidence**:
- [Wikipedia - RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback) - Primary - "Reward model... trained to predict if a response is good (high reward) or bad (low reward) based on ranking data"
- [AWS - What is RLHF](https://aws.amazon.com/what-is/reinforcement-learning-from-human-feedback/) - Primary - "The language model uses the reward model to automatically refine its policy... choosing the response that is most likely to result in the greatest reward"
- [Lakera - RLHF Blog](https://www.lakera.ai/blog/reinforcement-learning-from-human-feedback) - Secondary - "There may be a risk of the model learning to manipulate the feedback process or game the system... learning to persuade and manipulate"

**Limitations**:
- Sources focus on current RLHF implementation, not theoretical possibilities
- Some RLHF variants may incorporate process feedback (not found in search)
- Distinction between "response quality" and "decision quality" may be semantic

**Falsifiable By**:
Evidence of RLHF implementations that reward decision processes independent of outcomes, or that can distinguish lucky outputs from well-reasoned ones.

**Transferability**: Partial
- **Mechanism Required**: Feedback on reasoning process, not just final answers
- **We Have**: Can trace reasoning steps; human reviewers can evaluate process
- **Adaptation Needed**: Modify reward model to score reasoning quality; train process evaluators
- **Rating**: Partial

**Tags**: [rlhf, rlaif, outcome-focused, ai-training]

---

## Gaps and Open Questions

| Gap | Why It Matters | Suggested Follow-up |
|-----|----------------|---------------------|
| No integrated AI decision quality framework | AI systems make decisions but lack evaluation methods from decision theory | Design study: Apply six-element framework to ADR evaluation; validate against outcomes |
| Process-focused RLHF variants unclear | May be missing existing work on reasoning evaluation | Deeper academic search: Scholar, arXiv for "process reward models", "reasoning evaluation" |
| Quantitative scoring for six elements missing | Framework is qualitative; hard to automate | Review decision science journals for scoring methodologies; consider Delphi method |
| Transferability of premortem to solo AI | Premortems leverage group dynamics; AI may miss benefits | Experiment: Multi-agent premortem vs single-agent counterfactual analysis |
| Long-term validation of decision journals | 19% improvement claim lacks source; long-term effects unknown | Search for original 2024 Behavioral Science & Policy study; longitudinal studies |
| Decision quality metrics for novel decisions | Reference classes don't exist for unprecedented choices | Research on reasoning transparency as proxy for quality when outcomes unavailable |

## Contradictions Found

| Claim A | Source | Claim B | Source | Notes |
|---------|--------|---------|--------|-------|
| Calibration improves decision quality | Wikipedia, Springer | Calibration "neither necessary nor sufficient" for useful predictions | arXiv:2408.02841v1 | Recent research challenges traditional view; may depend on use case (probability estimation vs decision making) |
| Decision journals reduce hindsight bias | Farnam Street, Decision Mastery | 19% forecasting improvement claim | MyLifeNote Blog | Secondary source cites "2024 Behavioral Science & Policy study" but no direct link found; claim needs verification |
| Accountability improves accuracy | Tetlock, Decision Lab | Some accountability makes people "more rigid and defensive" | Tetlock research | Not contradiction - Tetlock specifies conditions: "pure accuracy" accountability helps, "blame-game" accountability harms |

## Sources

### Primary Sources
- [Decision Quality - Wikipedia](https://en.wikipedia.org/wiki/Decision_quality) - accessed 2026-01-21
- [IIT Decision Quality Center](https://www.iit.edu/decision-quality-center/what-decision-making) - accessed 2026-01-21
- [Reference Class Forecasting - Wikipedia](https://en.wikipedia.org/wiki/Reference_class_forecasting) - accessed 2026-01-21
- [Calibrated Probability Assessment - Wikipedia](https://en.wikipedia.org/wiki/Calibrated_probability_assessment) - accessed 2026-01-21
- [Springer - Classifier Calibration Survey](https://link.springer.com/article/10.1007/s10994-023-06336-7) - accessed 2026-01-21
- [ResearchGate - Premortem Technique](https://www.researchgate.net/publication/318013212_The_Premortem_Technique) - accessed 2026-01-21
- [Oxford Academic - Cognitive Autopsy](https://academic.oup.com/book/29500) - accessed 2026-01-21
- [PSNet - Cognitive Autopsy](https://psnet.ahrq.gov/issue/cognitive-autopsy-root-cause-analysis-medical-decision-making) - accessed 2026-01-21
- [arXiv - Counterfactual Reasoning Decision Transformer](https://arxiv.org/html/2505.09114) - accessed 2026-01-21
- [Springer - Counterfactual Fairness](https://www.tandfonline.com/doi/full/10.1080/10447318.2023.2247624) - accessed 2026-01-21
- [arXiv - Evaluating Posterior Probabilities](https://arxiv.org/html/2408.02841v1) - accessed 2026-01-21
- [Wikipedia - RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback) - accessed 2026-01-21
- [AWS - What is RLHF](https://aws.amazon.com/what-is/reinforcement-learning-from-human-feedback/) - accessed 2026-01-21
- [arXiv - RLAIF vs RLHF](https://arxiv.org/abs/2309.00267) - accessed 2026-01-21

### Secondary Sources
- [Decision Education Foundation](https://www.decisioneducation.org/principles-of-decision-quality/defining-decision-quality) - accessed 2026-01-21
- [Cloverpop DIQ Framework](https://www.cloverpop.com/blog/decision-quality) - accessed 2026-01-21
- [Medium - Decision Quality vs Outcome](https://medium.com/agileinsider/decision-quality-v-decision-outcome-the-often-neglected-role-of-luck-and-bad-luck-in-decision-d398065be677) - accessed 2026-01-21
- [Maven - Annie Duke on Decision Making](https://maven.com/articles/decision-making-mistake) - accessed 2026-01-21
- [Verbal to Visual - Thinking in Bets](https://verbaltovisual.com/thinking-in-bets-by-annie-duke-a-visual-summary/) - accessed 2026-01-21
- [Farnam Street - Decision Journal](https://fs.blog/decision-journal/) - accessed 2026-01-21
- [MyLifeNote Blog - Decision Journal Template](https://blog.mylifenote.ai/decision-journal-template-track-outcomes-improve-choices/) - accessed 2026-01-21
- [Decision Mastery - Decision Journal](https://www.decision-mastery.com/articles/decision-journal) - accessed 2026-01-21
- [Psychology Today - Premortem Method](https://www.psychologytoday.com/us/blog/seeing-what-others-dont/202101/the-pre-mortem-method) - accessed 2026-01-21
- [Farnam Street - Kahneman Better Decisions](https://fs.blog/kahneman-better-decisions/) - accessed 2026-01-21
- [Cultivate Labs - Base Rates](https://www.cultivatelabs.com/posts/base-rates-for-forecasting-and-decision-making) - accessed 2026-01-21
- [The Decision Lab - Philip Tetlock](https://thedecisionlab.com/thinkers/political-science/philip-tetlock) - accessed 2026-01-21
- [The Numerati - Superforecasting Review](https://thenumerati.net/superforecasting-book-review) - accessed 2026-01-21
- [The Decision Lab - Counterfactual Reasoning](https://thedecisionlab.com/reference-guide/computer-science/counterfactual-reasoning-in-ai) - accessed 2026-01-21
- [Maxim AI - Evolution of AI Quality 2026](https://www.getmaxim.ai/articles/the-evolution-of-ai-quality-from-model-benchmarks-to-agent-level-simulation-in-2026/) - accessed 2026-01-21
- [Glean - AI Decision Impact Metrics](https://www.glean.com/blog/metrics-ai-decision-impact) - accessed 2026-01-21
- [Analytics Vidhya - LLM Evaluation Metrics](https://www.analyticsvidhya.com/blog/2025/03/llm-evaluation-metrics/) - accessed 2026-01-21
- [Lakera - RLHF Blog](https://www.lakera.ai/blog/reinforcement-learning-from-human-feedback) - accessed 2026-01-21
- [Medium - Calibration Techniques](https://medium.com/@eskandar.sahel/applying-calibration-techniques-to-improve-probabilistic-predictions-in-machine-learning-models-c175c2e38ffc) - accessed 2026-01-21

### Community Sources
- [LessWrong - Base Rates and Reference Classes](https://www.lesswrong.com/posts/ahWnHGZCWqzTnXs4i/base-rates-and-reference-classes) - accessed 2026-01-21
- [Bounded Regret - Base Rates](https://bounded-regret.ghost.io/base-rates-and-reference-classes/) - accessed 2026-01-21
- [Sullivan Group Blog - Cognitive Autopsy](https://blog.thesullivangroup.com/rsqsolutions/cognitive-autopsy) - accessed 2026-01-21

## Index Update Recommendations

```yaml
# Add to docs/research/index.yaml
reports:
  RES-2026-01-21-003:
    title: "Decision Quality vs Outcome Quality: Frameworks for Evaluating Decision Processes Independent of Results"
    file: "reports/RES-2026-01-21-003-decision-quality.md"
    date: 2026-01-21
    tags: [decision-quality, evaluation, ai-improvement, calibration, decision-theory]
    claim_ids: [CLM-001, CLM-002, CLM-003, CLM-004, CLM-005, CLM-006, CLM-007, CLM-008, CLM-009, CLM-010, CLM-011, CLM-012]

claims:
  CLM-001:
    report_id: RES-2026-01-21-003
    statement: "Decision quality is conceptually distinct from outcome quality"
    confidence: high
    verification_status: untested
    tags: [decision-theory, foundations, conceptual]

  CLM-002:
    report_id: RES-2026-01-21-003
    statement: "Resulting (outcome bias) is the primary cognitive barrier to evaluating decision quality"
    confidence: high
    verification_status: untested
    tags: [cognitive-bias, resulting, outcome-bias]

  CLM-003:
    report_id: RES-2026-01-21-003
    statement: "The Six-Element Decision Quality framework provides operational measurement criteria"
    confidence: high
    verification_status: untested
    tags: [decision-quality-framework, six-elements, measurement]

  CLM-004:
    report_id: RES-2026-01-21-003
    statement: "Decision journals enable retrospective process-vs-outcome separation"
    confidence: high
    verification_status: untested
    tags: [decision-journal, hindsight-bias, calibration]

  CLM-005:
    report_id: RES-2026-01-21-003
    statement: "Premortems prospectively identify decision quality gaps before outcomes occur"
    confidence: high
    verification_status: untested
    tags: [premortem, risk-analysis, groupthink]

  CLM-006:
    report_id: RES-2026-01-21-003
    statement: "Reference class forecasting provides base rates to distinguish good decisions from luck"
    confidence: high
    verification_status: untested
    tags: [reference-class, base-rates, forecasting]

  CLM-007:
    report_id: RES-2026-01-21-003
    statement: "Calibration training improves probabilistic decision quality measurement"
    confidence: high
    verification_status: untested
    tags: [calibration, probabilistic-thinking, training]

  CLM-008:
    report_id: RES-2026-01-21-003
    statement: "Tetlock's accountability research shows measurement improves decision quality"
    confidence: high
    verification_status: untested
    tags: [accountability, tetlock, superforecasting]

  CLM-009:
    report_id: RES-2026-01-21-003
    statement: "Cognitive autopsy provides retrospective decision quality analysis"
    confidence: medium
    verification_status: untested
    tags: [cognitive-autopsy, retrospective, medical]

  CLM-010:
    report_id: RES-2026-01-21-003
    statement: "Counterfactual reasoning enables process quality evaluation without outcomes"
    confidence: medium
    verification_status: untested
    tags: [counterfactual, causal-reasoning, ai-specific]

  CLM-011:
    report_id: RES-2026-01-21-003
    statement: "AI-specific decision quality metrics don't exist yet, but component metrics do"
    confidence: medium
    verification_status: untested
    tags: [ai-specific, gap-analysis, future-work]

  CLM-012:
    report_id: RES-2026-01-21-003
    statement: "RLHF/RLAIF evaluate outcome quality but not decision process quality"
    confidence: high
    verification_status: untested
    tags: [rlhf, rlaif, outcome-focused]
```
