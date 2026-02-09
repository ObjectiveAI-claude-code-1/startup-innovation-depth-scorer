# Startup Innovation Depth Scorer

A scalar function that evaluates how genuinely novel and innovative a startup idea is.

## Input Schema

The input is an object with an `idea` field containing a single startup idea. The idea can be:
- A **string** (plain text pitch or description)
- A **multimodal part** (an image, audio clip, or video)
- An **array** of strings and/or multimodal parts (a composite presentation)

```json
{
  "idea": "A quantum computing platform for drug discovery."
}
```

## Output

A scalar score in [0, 1] where:
- 0.0-0.2: No meaningful innovation (pure copycat, obvious idea)
- 0.2-0.4: Minor innovation (slight twist on existing solutions)
- 0.4-0.6: Moderate innovation (novel combination, unique positioning)
- 0.6-0.8: Significant innovation (new paradigm, breakthrough technology)
- 0.8-1.0: Revolutionary innovation (industry-redefining potential)

## Evaluation Criteria

1. **Conceptual Novelty**: Is this genuinely new or "Uber for X"?
2. **Technical Innovation**: Novel technology, algorithms, or approaches?
3. **Insight Uniqueness**: Does it reveal non-obvious truths about the market?
4. **Paradigm Shift Potential**: Could it fundamentally change an industry?
5. **IP Defensibility**: Can innovation be protected through patents, trade secrets, or network effects?