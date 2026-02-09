# ESSAY_TASKS.md

## Overview

This document defines the tasks for the **Startup Innovation Depth Scorer** function. Each task evaluates a specific dimension of innovation depth as outlined in ESSAY.md. The function uses `vector.completion` tasks that assess startup ideas across five pillars of innovation, producing a scalar score from 0 (no innovation) to 1 (revolutionary innovation).

The tasks are designed to:
- Accept multimodal input (text descriptions, images, videos, or combinations)
- Evaluate each dimension independently for nuanced assessment
- Distinguish genuine innovation from "innovation theater" (buzzword stacking, complexity theater, vision inflation)
- Map to calibrated outputs that reflect real-world innovation depth

---

## Task 1: Conceptual Novelty Assessment

**Purpose**: Evaluate whether the startup idea represents genuinely new thinking or is derivative of existing business models.

**Description**: This task assesses where the idea falls on the "copycat spectrum." It identifies whether the idea is a pure copycat, an "X for Y" derivative, a novel synthesis of existing concepts, or an entirely new conceptual framework.

**Key Evaluation Criteria**:
- Is this idea recognizable as a variant of an existing successful company?
- Does it require "for X" language to explain (e.g., "Uber for dog walking", "Airbnb for parking")?
- Is there a genuinely new conceptual framework underlying the business?
- Would explaining the idea require introducing new terminology or mental models?
- Does it represent a new category or merely a new entrant in an existing category?

**Response Levels**:
1. **Pure derivative** - Direct copycat or obvious "X for Y" transplant with no conceptual originality
2. **Minor variation** - Recognizable derivative with small tweaks or domain adaptation
3. **Novel synthesis** - Creative combination of existing concepts in a genuinely new way
4. **New conceptual framework** - Introduces new ways of thinking that require new mental models to understand

**Output Mapping**: Weighted combination of response probabilities producing a 0-1 score where higher values indicate greater conceptual novelty.

---

## Task 2: Technical Innovation Assessment

**Purpose**: Evaluate whether the startup leverages genuinely novel technology, algorithms, or technical approaches.

**Description**: This task distinguishes between startups using off-the-shelf technology, startups applying existing technology to new domains, and startups developing genuinely novel technical capabilities. It filters out "buzzword stacking" where terms like "AI-powered" or "blockchain-based" are used without substantive technical innovation.

**Key Evaluation Criteria**:
- Does the startup require technology that doesn't yet exist or is extremely rare?
- Is there a novel algorithm, system architecture, or technical approach at the core?
- Could competitors replicate this with standard tools and frameworks?
- Does the technical approach enable capabilities that were previously impossible?
- Is the innovation in how technology is applied, or in the technology itself?

**Response Levels**:
1. **No technical innovation** - Uses standard off-the-shelf technology in conventional ways
2. **Technical application** - Applies existing technology to a new domain without developing new capabilities
3. **Technical advancement** - Extends or improves existing technical approaches in meaningful ways
4. **Technical breakthrough** - Develops genuinely novel technology, algorithms, or capabilities not previously possible

**Output Mapping**: Weighted combination of response probabilities producing a 0-1 score where higher values indicate deeper technical innovation.

---

## Task 3: Insight Uniqueness Assessment

**Purpose**: Evaluate the depth and non-obviousness of the market or human insight underlying the business.

**Description**: This task assesses whether the startup is built on shallow observations (things anyone paying attention would notice) or deep insights that reveal non-obvious truths about human behavior, market dynamics, or technological possibility. The deepest insights often challenge conventional wisdom and seem counterintuitive at first.

**Key Evaluation Criteria**:
- Would industry experts immediately agree with the underlying thesis?
- Does the insight reveal something hidden about human nature or markets?
- Is there evidence the founders discovered something others missed?
- Does the insight challenge conventional wisdom in meaningful ways?
- Could the insight only come from unusual experience or deep analysis?

**Response Levels**:
1. **Obvious observation** - Surface-level insight that anyone in the industry would recognize
2. **Informed perspective** - Shows understanding of the market but no unique revelations
3. **Non-obvious insight** - Reveals something hidden that challenges conventional wisdom
4. **Contrarian truth** - Deeply counterintuitive insight that predicts behavior or markets others can't see

**Output Mapping**: Weighted combination of response probabilities producing a 0-1 score where higher values indicate more unique and non-obvious insights.

---

## Task 4: Paradigm Shift Potential Assessment

**Purpose**: Evaluate whether the startup has potential to fundamentally reshape its industry or create entirely new ones.

**Description**: This task distinguishes between startups that compete within existing industry structures (incremental innovation), startups that alter competitive dynamics (disruptive innovation), and startups that could redefine industry boundaries or create new industries entirely (paradigm-shifting innovation). It separates vision inflation from genuine transformative potential.

**Key Evaluation Criteria**:
- Does this compete on existing industry metrics or introduce new ones?
- Could this make current industry leaders' advantages irrelevant?
- Would success require consumers or businesses to fundamentally change behavior?
- Does the vision implicitly or explicitly predict industry restructuring?
- Is this optimizing an existing system or proposing a different system entirely?

**Response Levels**:
1. **Incremental improvement** - Competes within existing industry structures on established metrics
2. **Competitive disruption** - Could significantly alter competitive dynamics within the industry
3. **Industry transformation** - Has potential to restructure industry boundaries or value chains
4. **Category creation** - Could create entirely new industries or collapse multiple existing ones

**Output Mapping**: Weighted combination of response probabilities producing a 0-1 score where higher values indicate greater paradigm shift potential.

---

## Task 5: IP Defensibility Assessment

**Purpose**: Evaluate whether the innovation can be protected through patents, trade secrets, network effects, or other mechanisms.

**Description**: This task assesses the defensibility of the innovation against well-funded competitors. It distinguishes between easily replicable advantages (brand, willingness to lose money), compounding advantages (network effects, data moats), and genuine intellectual property (patents, trade secrets, proprietary know-how).

**Key Evaluation Criteria**:
- Is the core innovation patentable or protected by trade secrets?
- Do network effects or data advantages create compounding moats?
- How long would it take a well-funded competitor to replicate this?
- Is there proprietary know-how that can't be hired away?
- Does the innovation create switching costs that protect the business?

**Response Levels**:
1. **Easily replicable** - No defensible innovation; could be copied quickly by well-funded competitors
2. **Temporary advantage** - Some barriers to entry, but replicable within 1-2 years
3. **Compounding moat** - Network effects, data advantages, or learning curves that grow over time
4. **Strong IP protection** - Patents, trade secrets, or proprietary technology that creates durable competitive advantage

**Output Mapping**: Weighted combination of response probabilities producing a 0-1 score where higher values indicate stronger IP defensibility.

---

## Task 6: Innovation Theater Detection

**Purpose**: Detect false signals of innovation that inflate perceived novelty without substance.

**Description**: This task specifically identifies patterns that masquerade as innovation but are actually superficial: complexity theater (unnecessary complication), buzzword stacking (AI-powered, blockchain-based, Web3 without substance), vision inflation (grand world-changing claims without innovative means), and first-mover confusion (claiming innovation simply by being early to a market). This acts as a negative modifier on the overall score.

**Key Detection Patterns**:
- **Complexity Theater**: Is the idea made unnecessarily complicated to appear innovative?
- **Buzzword Stacking**: Are technology buzzwords used without substantive technical innovation behind them?
- **Vision Inflation**: Does the pitch emphasize world-changing ends without innovative means?
- **First Mover Confusion**: Does the idea claim innovation simply by being early, without a novel approach?

**Response Levels**:
1. **Genuine innovation signals** - Idea demonstrates real novelty without relying on superficial markers
2. **Minor theater elements** - Some buzzwords or inflated language, but substantive innovation underneath
3. **Significant theater** - Heavy reliance on complexity, buzzwords, or vision inflation to appear innovative
4. **Pure theater** - Innovation claims are almost entirely superficial; little substance beneath the presentation

**Output Mapping**: Weighted combination producing a 0-1 score where higher values indicate MORE theater (less genuine innovation). This task's output is used to penalize ideas that rely on false innovation signals.

---

## Aggregation Strategy

The final innovation depth score combines the six tasks as follows:

1. **Base Score**: Average of Tasks 1-5 (Conceptual Novelty, Technical Innovation, Insight Uniqueness, Paradigm Shift Potential, IP Defensibility)

2. **Theater Penalty**: Task 6 (Innovation Theater Detection) applies a penalty factor to reduce scores inflated by superficial signals

3. **Final Score**: The theater penalty reduces the base score proportionally, ensuring that ideas relying heavily on buzzwords, complexity theater, or vision inflation receive appropriately lower innovation depth scores.

This structure ensures that:
- Genuinely innovative ideas across multiple dimensions score highly
- Ideas strong in some dimensions but weak in others receive moderate scores
- Ideas relying on innovation theater are penalized regardless of how well they present
- The final score maps to the calibrated ranges defined in SPEC.md (0.0-0.2 for no innovation through 0.8-1.0 for revolutionary innovation)
