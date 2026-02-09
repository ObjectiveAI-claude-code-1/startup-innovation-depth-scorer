# Startup Innovation Depth Scorer

A scalar function that evaluates how genuinely novel and innovative a startup idea is, returning a score from 0 (no innovation) to 1 (revolutionary innovation).

## Purpose

In the modern startup ecosystem, the word "innovation" has become dangerously diluted. Every pitch deck claims to be "disrupting" something; every founder promises to "revolutionize" their industry. This function cuts through the noise by providing an objective, calibrated measurement of innovation depth.

## Input

The function accepts an `idea` field containing a startup idea in various formats:

- **Text**: A plain text pitch or description
- **Image**: A pitch deck slide, product mockup, or infographic
- **Audio**: A recorded pitch or podcast description
- **Video**: A demo video, pitch recording, or product walkthrough
- **Composite**: An array combining text, images, audio, and/or video

```json
{
  "idea": "A quantum computing platform for drug discovery."
}
```

## Output

A scalar score in [0, 1]:

| Score Range | Innovation Level | Description |
|-------------|-----------------|-------------|
| 0.0 - 0.2 | None | Pure copycat, obvious idea |
| 0.2 - 0.4 | Minor | Slight twist on existing solutions |
| 0.4 - 0.6 | Moderate | Novel combination, unique positioning |
| 0.6 - 0.8 | Significant | New paradigm, breakthrough technology |
| 0.8 - 1.0 | Revolutionary | Industry-redefining potential |

## Evaluation Criteria

The function assesses innovation across six dimensions:

### 1. Conceptual Novelty
Evaluates whether the core idea represents genuinely new thinking or is derivative ("Uber for X"). Identifies where the idea falls on the copycat spectrum from pure derivative to new conceptual framework.

### 2. Technical Innovation
Assesses whether the startup leverages genuinely novel technology, algorithms, or approaches. Filters out "buzzword stacking" where terms like "AI-powered" or "blockchain-based" are used without substance.

### 3. Insight Uniqueness
Measures the depth and non-obviousness of the market or human insight underlying the business. The deepest insights challenge conventional wisdom and seem counterintuitive at first.

### 4. Paradigm Shift Potential
Evaluates whether the startup could fundamentally reshape its industry or create entirely new ones. Separates genuine transformative potential from vision inflation.

### 5. IP Defensibility
Assesses whether the innovation can be protected through patents, trade secrets, network effects, or other mechanisms against well-funded competitors.

### 6. Innovation Theater Detection
Identifies false signals that inflate perceived novelty without substance:
- **Complexity Theater**: Unnecessary complication to appear innovative
- **Buzzword Stacking**: Technology buzzwords without substantive innovation
- **Vision Inflation**: Grand world-changing claims without innovative means
- **First Mover Confusion**: Claiming innovation simply by being early

## Use Cases

- **Investors**: Evaluate deal flow and identify genuinely innovative opportunities
- **Accelerators**: Filter applications for programs focused on breakthrough ideas
- **Founders**: Stress-test your own ideas before pitching
- **Corporate Innovation**: Assess internal ventures and acquisition targets

## Examples

### Low Innovation (0.0-0.2)
```json
{
  "idea": "We're building Uber for dog walking."
}
```

### Moderate Innovation (0.4-0.6)
```json
{
  "idea": "A subscription service that uses computer vision to analyze photos of your closet and creates outfit combinations you've never tried."
}
```

### High Innovation (0.6-0.8)
```json
{
  "idea": "We've developed a novel protein folding algorithm that runs on standard GPUs and achieves 95% of AlphaFold's accuracy at 1% of the computational cost."
}
```

### Revolutionary Innovation (0.8-1.0)
```json
{
  "idea": "We've invented a mechanical battery using carbon fiber flywheels that charges in seconds, lasts 50 years, and has 10x the energy density of lithium-ion. We have 12 patents and a working prototype."
}
```
