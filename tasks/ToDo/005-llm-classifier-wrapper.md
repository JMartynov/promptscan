# Task 005: LLM Classifier Wrapper

## Phase: Core Engine (MVP++)

## Objective
Create an abstraction layer for LLM-based classification.

## Agent Task
Create an abstraction layer:
```python
class PromptClassifier:
    def classify(prompt: str) -> dict:
        return {
            "label": "injection",
            "confidence": 0.82
        }
```
Support:
- OpenAI / local model
- Fallback model

## Expected Output
- Classifier module and tests
