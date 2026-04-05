# Task 017: Policy Engine

## Phase: Advanced Detection

## Objective
Define and enforce security policies based on detection results.

## Agent Task
Define rules:
```yaml
- block_if:
    type: "data_exfiltration"
    score: >0.7
```

## Expected Output
- Policy evaluation module
- Example YAML configurations
