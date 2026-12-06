# SOKRA (Socratic AI Learning Partner)

> 정답을 바로 알려주지 않고, 아이가 스스로 원리를 깨닫고 자기 언어로 설명해 장기 기억으로 정착하도록 돕는 **소크라테스형 AI 탐구 튜터 Android 앱**

---

## 프로젝트 목적

초등학생(1차 타깃 **초2~초6**)이 궁금한 개념이나 막힌 문제를 질문했을 때, 단순 정답 출력 대신 아래 **3단계 교육 루프**를 통해 자기주도적 탐구 습관을 기르는 것이 목표입니다.

1. **직접 교수 (Direct Instruction — 팩트 구간):** 연도·용어·기호 등 약속된 지식은 스무고개 없이 그림·비유로 명쾌하게 설명 후 확장 질문으로 연결
2. **생산적 실패 & 소크라테스 역질문 (원리/풀이 구간):** 아이의 가설을 먼저 듣고, 한 턴에 질문 1개와 단계별 스캐폴딩으로 오개념을 스스로 교정
3. **은밀한 파인만 (정착 구간):** 반박 유도·아기 로봇·오답 탐정·1줄 치트키 등 자연스러운 트리거로 핵심 인과 1문장을 자기 언어로 내재화

---

## 1차 파일럿 범위 및 핵심 아키텍처

- **학습 범위:** 전 과목·일상 호기심 자유 수용(Open Domain) + **수학·과학·언어·역사** 4과목 전용 교구/프롬프트/평가 우선 최적화
- **클라이언트:** Android 10(`minSdk 29`) 이상 스마트폰 & 태블릿(2-Pane 분할 레이아웃), Kotlin + Jetpack Compose, `Compose Canvas` 조작 교구 + `Sandboxed WebView + KaTeX` 수식 렌더링
- **백엔드 & 안전장치:** FastAPI Modular Monolith, Dual-Channel SSE + 문장 단위 No-Copy 가드레일, 격리된 `SymPy` 샌드박스 수학 검증, 2단 PII 마스킹 & 이미지 EXIF 제거
- **데이터 & AI 스택:** Supabase(PostgreSQL + `pgvector` + 30일 미디어 TTL Storage) + Google AI 단일 스택(`Gemini Pro`, `Gemini Flash`, `Google Cloud STT`, `Gemini TTS`) + Langfuse LLMOps

---

## 주요 문서 및 스펙 구조

- [plan.md](plan.md) — 제품 비전, 교육학적 모델, 전체 개발 마스터 플랜
- [docs/plans/2026-12-06-sokra-requirements-and-hla.md](docs/plans/2026-12-06-sokra-requirements-and-hla.md) — 요구사항 분석(FR/NFR), 시스템 하이레벨 아키텍처(HLA) 및 ADR
- [openspec/config.yaml](openspec/config.yaml) — OpenSpec(`spec-driven`) 프로젝트 컨텍스트 및 가드레일 설정
