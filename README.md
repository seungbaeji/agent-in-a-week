# On-Prem AI Agent 7-Day Crash Plan

7일 안에 온프렘 AI Agent 플랫폼 핵심을 이론과 실습으로 구현하는 프로젝트입니다.

## Goal
- LLM 내부 구조 이해
- LLM inference runtime 구축
- RAG 시스템 구현
- Agent runtime 구현
- MCP integration
- Kubernetes 기반 온프렘 배포
- ArgoCD 기반 GitOps 운영

## Reference Pipeline
```text
User / API
-> Agent Runtime
-> MCP Client
-> MCP Tool/Resource Discovery
-> MCP Servers (RAG, DB, Internal API, File, Browser, Compute)
-> LLM Inference Engine
-> Foundation Model
-> Infrastructure (GPU / Orchestration / Security)
```

## 7-Day Roadmap
| Day | Focus | Output |
| --- | --- | --- |
| 1 | LLM Fundamentals | tokenizer + embedding 실험 |
| 2 | LLM Inference | vLLM 로컬 inference server |
| 3 | RAG Systems | pgvector 기반 검색 서비스 |
| 4 | Agent Runtime | tool-calling agent loop |
| 5 | MCP Architecture | FastMCP tool server |
| 6 | On-Prem Infra | Kubernetes GPU 배포 |
| 7 | GitOps + Observability | ArgoCD + OTel/Prometheus/Grafana |

## Final Target Architecture
```text
User
-> FastAPI
-> Agent Runtime
-> MCP Server
-> RAG
-> vLLM
-> Mistral 7B
-> Kubernetes
-> ArgoCD
```
