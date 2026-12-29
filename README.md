# 이동철 · Dongchul Lee

**Software Engineer** — AI Agent · AI/Data Platform · Backend · AX/SA

낯선 시스템도 구조와 실행 흐름부터 파악해 권한·실패 경계를 세우고, 동료가 이어서 운영할 수 있는 상태까지 만듭니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-felix0708.github.io-111111?style=flat-square&logo=githubpages&logoColor=white)](https://felix0708.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dongchul%20Lee-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/%EB%8F%99%EC%B2%A0-%EC%9D%B4-457891232/)
[![Email](https://img.shields.io/badge/Email-donguri9378%40gmail.com-444444?style=flat-square&logo=gmail&logoColor=white)](mailto:donguri9378@gmail.com)

---

## Career (`4년 7개월`)

| 기간 | 회사 / 조직 | 역할 및 주요 업무 |
|---|---|---|
| **2026.10 — 현재** | **SK텔레콤** · AI CIC AI Data플랫폼개발 | Data Platform Engineer — 데이터 플랫폼 고객 환경 맞춤 구성·테스트, 구축·배포 지원(K8s · Helm · ArgoCD · Rancher), OpenSearch 버전업·검증, 온보딩 문서 신규 작성 |
| **2025.09 — 2026.09** | **SoftBank Corp.** · AI플랫폼개발과 | System Engineer — Dify 기반 사내 AI 플랫폼 운영 출시, 4개 시스템 연계·10+ 부서 이용 지원(2026.08), DSDL 단독 도입 제안·Milvus RAG 구축, 공통 RAG·사내 API 플러그인, Jenkins·Ansible 배포 전환(릴리즈 3~5h → 2~3h), Langfuse 도입 참여 |
| **2022.04 — 2025.07** | **Hitachi Channel Solutions** · 솔루션소프트개발부 | System Engineer / PO — ATM 멀티모달 음성 AI 챗봇 PoC(5인 팀 PO 겸 개발 · STT/HTTP API/Unity AR 구현 · LangChain/LlamaIndex 기반 RAG·Local SLM·VITS TTS 공동 검증), ATM 하드웨어 통신 미들웨어(C#·Java Android), AWS Lambda 음향 분석 Python 이식 |

---

## Featured Public Projects (회사 경력과 별도 · 정예 5종)

| 프로젝트 | 핵심 구조 및 검증 | 링크 |
|---|---|---|
| **KR/JP Payroll Guard** | 한·일 노동법·급여(월 상/하한·추정 실수령액)·종합 합법 절세 시뮬레이터(KR 카드/교통·ISA·주택청약 등, JP 신NISA·지진/생명보험·주택론 0.7% 등) & 편법/해외 부양가족(연 38만엔) 가드레일 멀티턴 에이전트 · LangGraph HITL(`interrupt()`·2턴 인자 자동 상속) · MCP 2.x Read/Write 분리 · 120s HMAC·SQLite 409 · 메모리 PDF 계약서 PII 마스킹(커스텀 입력 UI)·XSS-safe Markdown · 한/일(`한국어/日本語`) UI · Render 공개 데모 · 16케이스 Eval(Ollama 12케이스 `75%→91.7%`, `agy-fast` P95 `-48.7%`) · `pytest 32 passed` | [Live](https://krjp-payroll-guard.onrender.com) · [Repo](https://github.com/Felix0708/krjp-payroll-guard) |
| **KotoHub (言事 Hub)** | 문서(Obsidian)와 실행(Linear)을 잇는 Local-First 온톨로지 워크스페이스 · SQLite 3.55 WASM Property Graph(`WITH RECURSIVE` CTE + FTS5) · Force-Directed 네트워크 그래프(`#tag` 허브·타입 필터)·홈 1줄 Quick Capture(`@멘션` 자동 연결/생성·`#tag`·`!우선순위`)·Kanban DnD·Markdown 미리보기·`[[` 위키링크 자동완성 · 로컬 디스크 SQLite 실시간 동기화 · 18케이스 멀티홉 GraphRAG Recall **100%** (`P95 4.46ms`) · MCP Stdio 서버 · Local AI Bridge(`Ollama/agy/codex/claude`) · `vitest 9 passed` | [Live](https://felix0708.github.io/kotohub/) · [Repo](https://github.com/Felix0708/kotohub) |
| **Stock Trading** | TypeScript 상태머신 · 리스크 게이트 · AI 분석(읽기 전용)과 계좌 실행기(기본 잠금·`manual-exits`) 분리 · 다중 LLM 순차 폴백(시간 예산 공유·인증 오류 전환 금지) · GitHub Actions CI(`macos-latest`) · 합성 데이터 회귀 테스트 58개 파일 | [Repo](https://github.com/Felix0708/stock-trading) |
| **Stock Briefing** | 한·미·일(DART·SEC EDGAR·EDINET) 공시 정규화 및 3개국 온디맨드 수집(`시장:코드:종목명`) · 역할별 Gemini 모델 분리(429 fail-fast)·3개국 통합 RAG 프롬프트 · Next.js 16.5.3 · Supabase pgvector 원문 근거 링크 RAG · GitHub Actions + Vercel 무료 티어 자동 운영(월 유지비 0원) · 테스트 24개 파일 | [Live](https://web-mu-inky-93.vercel.app) · [Repo](https://github.com/Felix0708/stock-briefing) |
| **Record-Brief** | Apple Silicon macOS 메뉴바 회의 녹음 · 한·일·영 7언어 Cohere Transcribe 2 · Sortformer 화자분리 · Whisper Turbo 폴백 · 전사 이상 검출(`전사_확인.md`·타 언어 문자군 포함) · 설정 원자적 영속화 · 화자추정 입력 격리 · 선택 CLI(AGY/Codex/Claude) 프라이버시 경계 | [Repo](https://github.com/Felix0708/Record-Brief) |

> 전체 아키텍처 다이어그램, 실화면 캡처, 의사결정 배경과 문제 해결 기록은 **[웹 포트폴리오](https://felix0708.github.io/)**에서 확인할 수 있습니다.

---

## Tech Stack

- **실무 경험 (SKT · SoftBank · Hitachi):** Python, C#, Java(Android), C++, SQL · Dify, LangChain·LlamaIndex(PoC), RAG, Milvus, OpenSearch, Hybrid Search, OpenAI/Azure OpenAI/Gemini/Sarashina 연계, Langfuse · FastAPI, PostgREST, PostgreSQL, Apache NiFi, DSDL, DataHub · Kubernetes(RKE2·Rancher), Docker, Helm, ArgoCD, Jenkins, Ansible, AWS(Lambda·S3), Grafana, Zabbix
- **개인 프로젝트 (회사 경력과 별도):** LangGraph(HITL), MCP 2.x(Read/Write 분리 · Stdio), Ontology GraphRAG, Eval Harness, ModelRouter, HMAC-SHA256, SQLite 3.55 WASM(FTS5·Recursive CTE), pypdf(PII 마스킹), TypeScript, React, Node.js, Next.js 16, Supabase(pgvector·RLS), Cohere Transcribe 2, Sortformer, Whisper Turbo, Swift(ScreenCaptureKit), GitHub Actions, Vercel

---

## Certifications & Language

- **Microsoft Certified: Azure AI Fundamentals (AI-900)** — 2025.03
- **AWS Certified Developer – Associate** — 2024.04
- **JLPT N1 (일본어)** — 2021.08 (일본어 개발·운영 및 유관 조직 협의 실무 수행)
