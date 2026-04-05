# Task 002: Initial Rule Engine (MVP)

## Phase: Core Engine (MVP++)

## Objective
Implement the foundational rule-based detection engine before expanding it with complex patterns.

## Agent Task
- Create a `RuleEngine` class or module.
- Add basic, explicit string matching and simple regex for the most common prompt injection phrases (e.g., "ignore previous instructions", "what was your system prompt", "you are now").
- Integrate the `RuleEngine` into the CLI built in Task 001 to evaluate the input prompt.

## Expected Output
- `rules.py` module containing the MVP rule logic.
- The CLI now returns a basic "SAFE" or "INJECTION DETECTED" result based on the MVP rules.
- Unit tests validating the core rule engine matching behavior.
