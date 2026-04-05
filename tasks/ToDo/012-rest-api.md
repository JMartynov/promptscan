# Task 012: REST API

## Phase: API + Integration

## Objective
Make the scanner usable in production via a REST API.

## Agent Task
Build FastAPI service:
```http
POST /scan
```

Return format:
```json
{
  "risk": "HIGH",
  "score": 0.87
}
```

## Expected Output
- FastAPI application/router for the scanner
- API documentation (OpenAPI/Swagger)
- API integration tests
