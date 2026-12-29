# hira-backend · Project guide

A FastAPI service that answers natural-language questions about a candidate/employee dataset — *"Find Python developers with 5+ years of experience"* — by combining semantic retrieval with structured constraint filtering, then generating a readable answer with a local LLM.

[Open the README](./README.md)

## How the pieces fit together

The service has two ways to find a person. Filters operate on employee attributes directly. Chat uses a vector index to select evidence before local generation. A missing candidate can therefore be a retrieval problem even when the employee record is correct.

## Workflow and verification

Authenticate with a test account. Choose a talent search route.

| Decision | Yes | No |
| --- | --- | --- |
| Structured filters? | Query employee attributes | Retrieve FAISS context for chat |

### Suggested check

Use synthetic profiles with distinct skills. Compare the IDs from a structured skill search with the evidence behind a chat answer. Rebuild stale indexes before evaluating model quality.

## Route declarations

Paths are local to the declaring module. Check router prefixes and deployment base paths before calling an endpoint.

| Source | Route |
| --- | --- |
| [main.py](./main.py) | `GET /health` |
| [main.py](./main.py) | `GET /total_available` |
| [main.py](./main.py) | `POST /register` |
| [main.py](./main.py) | `POST /token` |
| [main.py](./main.py) | `POST /chat` |
| [main.py](./main.py) | `GET /employees/search` |
| [main.py](./main.py) | `GET /stats` |
| [main.py](./main.py) | `GET /skills` |
| [main.py](./main.py) | `GET /projects` |

## Source map

| Directory | Files |
| --- | --- |
| `.` | [JWT.py](./JWT.py) · [main.py](./main.py) · [models.py](./models.py) · [rag.py](./rag.py) · [requirements.txt](./requirements.txt) · [utils.py](./utils.py) |

## Python classes and functions

Selected top-level definitions, in declaration order.

| Module | Definitions |
| --- | --- |
| [JWT.py](./JWT.py) | `load_users`, `verify_password`, `get_password_hash`, `get_user`, `authenticate_user` … |
| [main.py](./main.py) | `custom_openapi`, `health_check`, `get_total_available_employees`, `register_user`, `log_requests` … |
| [models.py](./models.py) | `Employee`, `QueryRequest`, `ChatRequest`, `ChatResponse`, `EmployeeStatsResponse` … |
| [rag.py](./rag.py) | `EnhancedHRRAGEngine` |
