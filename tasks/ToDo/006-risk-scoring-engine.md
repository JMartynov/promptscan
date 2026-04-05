# Task 006: Risk Scoring Engine

## Phase: Core Engine (MVP++)

## Objective
Combine rule-based and LLM-based scores into a unified risk scoring system.

## Agent Task
Combine:
- Rule score
- LLM score

Implement a weighted scoring system.
Example:
```python
risk = 0.6 * llm_score + 0.4 * rule_score
```

## Expected Output
- Scoring engine module and tests
