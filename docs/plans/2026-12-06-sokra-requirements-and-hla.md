# SOKRA — 요구사항 분석 및 시스템 하이레벨 아키텍처 설계 (Requirements & HLA)

- **문서 목적:** `plan.md` 기반 개발 착수 전 기능 요구사항 정밀 분해, 아키텍트 관점 비기능 요구사항(NFR) 보완, 시스템 하이레벨 아키텍처(HLA) 및 아키텍처 의사결정(ADR) 정의
- **기준 문서:** `c:\Workspace\Edu_Ai_Agent_for_Kids\plan.md`
- **작성일:** 2026-12-06
- **현재 단계:** 요구사항 분석 및 하이레벨 설계 v1.3 (전 과목 Open Domain 수용 및 4과목 우선 최적화 구분 명시 — 구현 착수 승인 대기)

---

## 1. 프로젝트 개요 (목적 · 목표 · Overall System 블록도)

### 1.1. 프로젝트 목적 (Why)
- **핵심 미션:** 초등학교 2~6학년 학생(`ELEMENTARY_LOW` 초2~3, `ELEMENTARY_HIGH` 초4~6)이 모르는 개념이나 막힌 문제를 질문했을 때 정답을 바로 알려주지 않고, **「직접 교수(팩트) → 생산적 실패 & 소크라테스 역질문(원리) → 은밀한 파인만(정착)」** 3단 루프를 통해 스스로 해답에 도달하고 장기 기억으로 정착하도록 돕는 소크라테스형 AI 탐구 튜터 Android 앱(SOKRA) 구축.
- **1차 검증 및 확장 전략:** 전 과목 및 일상 호기심 질문을 제한 없이 수용(Open Domain)하되, 우리 아이들(가족 파일럿) 대상으로 **수학·과학·언어·역사** 4과목에 전용 교구·프롬프트·Golden Eval 품질 검증을 1차 우선 집중한다. Android 10+ 스마트폰/태블릿에서 실전 검증한 뒤 중·고등 및 iOS/Web으로 확장 가능한 아키텍처 기반을 확보한다.

### 1.2. 핵심 목표 및 성공 지표 (Goals & Target KPIs)

| 목표 영역 | 핵심 목표 | 정량 기준 (KPI) |
| :--- | :--- | :--- |
| **교육 본질 & 정착** | 스스로 추론해 해결하고 1문장으로 내재화 | HPR(스스로 해결률) $\ge 70\%$, 은밀한 파인만 완료율 $\ge 60\%$, 적정 턴 수(초등 3~5턴) |
| **가드레일 신뢰성** | 정답 유출 차단, 수식 오판 제로, 팩트 스무고개 금지 | 정답 유출률 $< 1\%$, SymPy 수학 오류 $\le 0.1\%$, Golden Eval 통과율 $\ge 95\%$ (`CRITICAL` 0건) |
| **체감 성능 & 원가** | 자연스러운 음성·시각 대화와 중복 생성 억제 | 텍스트 TTFT $\le 1.5\text{s}$, Voice-to-Voice $\le 2.2\text{s}$, 시각 캐시 히트 $\le 0.5\text{s}$ (히트율 $\ge 50\%$) |
| **1차 파일럿 범위** | 가족 실사용 중심 경량 운영 및 빠른 피드백 루프 | 초2~6 / 전 과목 자유 수용(수학·과학·언어·역사 우선 최적화) / Google AI 단일 스택 / Android 10+ 모바일·태블릿 / 30일 미디어 보관 |

### 1.3. Overall System 블록도 (High-Level Block Diagram)

세부 모듈 설계(4.1절)에 앞서 시스템 전체 구성요소와 데이터 흐름을 5개 매크로 계층으로 요약한다.

```mermaid
flowchart LR
    Client["1. Android 앱 (Mobile & Tablet 10+) - 음성/카메라/교구/보호자 PIN"]
    Edge["2. 보안 및 전처리 Edge - JWT 인증, PII 마스킹, EXIF 제거"]
    Core["3. SOKRA 백엔드 (FastAPI) - FSM 튜터, No-Copy 가드레일, SymPy 샌드박스, 시각 파이프라인, Offline Auditor"]
    Data["4. 데이터 및 스토리지 (Supabase) - PG + pgvector (RLS), 30일 미디어 Storage"]
    AI["5. Google AI 스택 & LLMOps - Gemini Pro/Flash, Cloud STT, Gemini TTS, Langfuse"]

    Client -->|"음성 / 크롭 이미지 / 텍스트 (SSE)"| Edge
    Edge -->|"마스킹된 입력"| Core
    Core <-->|"상태 / 지식그래프 / 시각 캐시"| Data
    Core <-->|"추론 / Vision / 음성 / 트레이싱"| AI
```

---

## 2. 요구사항 분석 (Functional Requirements Decomposition)

`plan.md`의 제품 비전·교육학적 모델·시스템 명세를 7개 핵심 기능 도메인으로 분해하고, 각 도메인의 입출력·제약조건·확정 사항을 정리한다.

| ID | 도메인 | 핵심 기능 및 범위 | 주요 입력 / 출력 | 절대 제약조건 (Hard Guardrails) | 확정 사항 및 설계 포인트 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-01** | **사용자·학령·보호자 관리** | • 가입 시 학령(`grade_band`: 1차 타깃 `ELEMENTARY_LOW` 초2~3, `ELEMENTARY_HIGH` 초4~6) 및 튜터 페르소나 선택<br>• 가족 파일럿 단계: 보호자 PIN 기반 가족 공용/개별 프로필 운영(만 14세 미만 외부 본인확인 PASS/PG 및 법정 국외 이전 프로세스는 상용 전환 시 활성화)<br>• 일일 사용 시간 제한(30분/60분 등), 만료 시 작별 메시지 후 자동 잠금 | **In:** 학령(초2~6), 캐릭터/목소리, 보호자 PIN, 타이머<br>**Out:** `profiles` 레코드, 학령별 UI/프롬프트 프로필 | • 초저(`ELEMENTARY_LOW`)는 보호자 PIN 연동 및 일일 타이머 기본 적용<br>• 보호자 영역은 PIN 인증으로 엄격 분리 | • **확정:** 파일럿 단계에서는 외부 본인확인 절차 생략, DB 스키마(`consent_verified_at`)와 RLS 격리 골격만 선반영 |
| **FR-02** | **멀티모달 입력 파이프라인** | • **음성:** 기본 OS `Android SpeechRecognizer` + 오인식/저연령 시 `Google Cloud STT` 승격 + `Gemini TTS` 스트리밍 출력<br>• **카메라/Vision:** CameraX 촬영 + 수동 크롭 UI + **텍스트·수식·기하 도형·그래프 이미지 직접 멀티모달 Vision 분석**<br>• **텍스트:** 키보드 입력 + Quick Replies 칩<br>• **1탭 구조 버튼:** `[😵‍💫 무슨 말인지 몰라요]`, `[🎙️ 잘못 알아들었어]` | **In:** PCM/음성 스트림, 크롭 이미지(수식·도형·그래프 포함), 텍스트, 구조 버튼<br>**Out:** 정규화 텍스트/LaTeX 수식, Vision 구조 요약, `input_type`, TTS 오디오 | • 카메라 감정 인식 기능 완전 배제(학습 자료 촬영 한정)<br>• 구조 버튼 클릭 시 `turn_telemetry` 즉시 적재<br>• 원본 음성·크롭 이미지는 30일 단기 보관 후 자동 삭제 | • **확정:** 도형·그래프까지 직접 Vision 이해 대상으로 포함하고, 수식 영역은 병렬 LaTeX 추출 후 SymPy 검증 연계 |
| **FR-03** | **소크라테스 튜터링 엔진 & 상태 머신** | • **전 과목·일상 호기심 Open Domain 기본 대응** + **1차 우선 최적화 4과목(초2~6):** **수학**(SymPy+조작 교구), **과학**(원리 비유+스토리보드), **언어**(어휘·문해 직접교수→응용), **역사**(연도·인물·사건 즉시 직접교수 → 인과관계 소크라테스 확장)<br>• 명시적 FSM 전이: `CLASSIFY_SAFETY` → `DIRECT_INSTRUCTION` (팩트) / `HYPOTHESIS_FIRST` (원리) → `SOCRATIC_LOOP` ↔ `STRUGGLE_RESCUE` → `STEALTH_FEYNMAN` → `WRAP_UP`<br>• 3단계 동적 스캐폴딩(숙련 시 Fade-out) & Dual-Channel JSON 계약 | **In:** 세션 컨텍스트, 학생 발화, 학령(초2~6), 과목(자동 분류), `scaffold_fade_level`<br>**Out:** Dual-Channel 스트리밍 응답 + FSM 상태 전이 | • **No-Copy:** 정답/완성 풀이식 직접 출력 금지(PIN 인증 보호자 열람 예외)<br>• **1턴 1질문:** `?` 최대 1개, 초등 1~2문장(고학년 확장 2~3문장)<br>• **Zero Empty Socratic:** 팩트 질문(역사 연도·용어 등)에 스무고개 금지<br>• **SymPy:** 수학 연산·정오답 판별 필수 검증 | • **해결 설계:** 전체 JSON 완료 대기 대신 Dual-Channel SSE + 문장 단위 가드레일로 TTFT $\le 1.5\text{s}$ 확보<br>• **확정:** 타 과목/일상 질문도 차단 없이 LLM이 대응하며, 전용 교구·프롬프트 튜닝·Golden Eval 시드 우선순위를 4과목에 집중 |
| **FR-04** | **인터랙티브 교구 & 3계층 공유 시각 DB** | • **Tier 1:** NCIC 초등 성취기준, 사전 제작 파라메트릭 교구(`Compose Canvas`: 묶음/배열판, 분수 피자 등) + 수식/그래프 뷰(`Sandboxed WebView + KaTeX`)<br>• **Tier 2:** 온디맨드 모듈화 생성(`CONCEPT_CARD`, `STORYBOARD`, `PARAMETRIC`) 및 `shared_visual_assets` 적재<br>• **Tier 3:** `pgvector` 유사도 $\ge 0.88$ 즉시 캐시 반환($\le 0.5\text{s}$), HPR 높으면 `VERIFIED` 승격, 혼란률/이탈률 $\ge 30\%$ 시 자동 강등 및 `v2` 재생성 | **In:** `concept_tag`, `grade_band`, 질문 임베딩(1536d), HPR/혼란률<br>**Out:** 교구 JSON 파라미터, KaTeX 수식 블록, 스토리보드 이미지 URL, `cache_hit` | • 동일 개념 중복 생성 원가 차단(벡터 캐시 우선 조회)<br>• 이미지 생성 후 3계층 공유 DB 캐싱 필수 | • **확정:** 조작 교구는 `Compose Canvas`, 수식·복합 그래프 렌더링은 `Sandboxed WebView + KaTeX`로 역할 분리 확정 |
| **FR-05** | **동기부여·은밀한 파인만 & 호기심 트리** | • `아하! 스파크` 게이지 및 해결 시 `아하! 지식 카드` 생성<br>• **은밀한 파인만 5종:** 초2~6 맞춤 우선 가동(`BABY_ROBOT`, `BAIT_ERROR`, `FILL_BLANK_WHY`, `BUG_HUNTER`, `ONE_LINE_CHEATKEY`)<br>• `student_knowledge_graph` 기반 `나의 호기심 트리` & 치트키 도감 (Room 오프라인 캐시) | **In:** 오개념 극복 세션 또는 일 1~2회 트리거, 학생 1줄 입력<br>**Out:** 지식 카드, 트리 노드 갱신(`mastery_score`, `feynman_passed`) | • 매 문제 발동 금지(일 1~2회 또는 핵심 세션 한정)<br>• 30초 내 완료, 우측 상단 `[다음에 할래요]` 스킵 버튼 필수<br>• 오답 감점 없는 심리적 안전감 UX | • 초2~3은 `BABY_ROBOT`/`BAIT_ERROR`, 초4~6은 `BAIT_ERROR`/`FILL_BLANK_WHY`/`BUG_HUNTER` 중심으로 가중치 매핑 |
| **FR-06** | **보호자 대시보드** | • PIN 보호 진입<br>• 학습 지표: **HPR(스스로 해결률)**, 평균 힌트 단계 추이, 오개념 극복 기록, 오늘 저녁 1분 칭찬 대화 팁<br>• 투명 대화 로그 + **말풍선 롱클릭 1클릭 이슈 태깅**(`[정답 미리 말함]` `[수준 안 맞음]` `[틀린 정보]` `[말투 어색]` `[음성 오인식]` + 1줄 메모)<br>• 보호자 PIN 인증 시 정답·지도 가이드 및 30일 이내 촬영 이미지 복습 열람 허용 | **In:** 보호자 PIN, 롱클릭 이슈 태그, 일일 타이머 변경<br>**Out:** 집계 리포트, `audit_flags(source=PARENT)`, 정답 가이드 | • 학생 세션에서는 정답 열람 불가, PIN 검증된 보호자 토큰/세션에서만 정답 열람 허용 | • **확정:** 30일 보관 미디어와 연계해 보호자가 아이의 최근 오답 사진/대화 맥락을 함께 복기 가능 |
| **FR-07** | **LLMOps & 지속 평가 파이프라인** | • **1단계(무의식 텔레메트리):** `RAGE_QUIT`, `STUCK_LOOP`, `FRUSTRATION_TEXT`, `IO_DEFECT` + `turn_telemetry` 수집<br>• **2단계(비동기 Offline Auditor):** 세션 종료 후 `FastAPI BackgroundTasks` 기반 룰 검수(물음표 $\ge 2$, 글자 수, SymPy 불일치) + LLM-as-a-Judge 5종(`ANSWER_LEAK`, `EMPTY_SOCRATIC`, `SYCOPHANCY`, `AGE_MISMATCH`, `MISSING_VISUAL`)<br>• **3~4단계:** Langfuse 전 구간 `trace_id` 추적, `prompts/` 버전 분리, `audit_flags` → `eval_golden_cases` 편입 및 `scripts/run_eval.py` CI 배포 차단 | **In:** `learning_sessions`, `session_turns`, `turn_telemetry`, 보호자 태그<br>**Out:** `audit_flags(CRITICAL\|WARN)`, `eval_golden_cases`, CI Pass Rate | • 실시간 응답 지연 없이 백그라운드 비동기 검수<br>• 프롬프트 코드 하드코딩 금지<br>• Golden Set Pass Rate 하락 시 배포 차단 | • 가족 파일럿 실사용에서 수집된 롱클릭 태그를 1차 `eval_golden_cases` 시드로 즉시 편입해 초2~6 프롬프트 정교화 |

---

## 3. 비기능 요구사항 보완 (Non-Functional Requirements — Architect's Additions)

`plan.md`에서 암묵적이거나 보완이 필요한 아키텍처 품질 속성(NFR)을 우선순위(`P0`~`P2`)와 정량 목표, 구체적 구현 전략으로 정의한다.

### NFR-01. 아동 보호 · 개인정보보호법(PIPA) 준수 · 보안 (`P0`)
1. **만 14세 미만 법정대리인 동의 및 국외 이전 고지 (단계적 적용):**
   - **가족 파일럿 단계:** 실사용 가족 구성원 대상 테스트에 집중하기 위해 외부 본인확인(PASS/PG) 및 법정 동의 절차는 생략한다. 단, 상용 전환(Post-Pilot) 시 즉시 활성화할 수 있도록 DB 동의 메타 컬럼(`consent_verified_at`, `consent_method`, `policy_version`)과 국외 이전 고지/동의 UI 슬롯은 설계에 유지한다.
2. **2단 PII 마스킹 & 원본 미디어 라이프사이클 (30일 단기 보관):**
   - 외부 LLM/Vision API 전송 전 백엔드 Edge 계층에서 **1차 정규식(전화번호, 주민번호 패턴, 이메일, 계좌) + 2차 한국어 경량 NER(실명, 학교명, 주소)** 로 PII를 치환(`[STUDENT_NAME]`, `[SCHOOL]`)한다.
   - 문제 촬영 이미지는 업로드 시 **EXIF 메타데이터(GPS 위치, 기기 정보)를 즉시 제거**한다.
   - 원본 음성 오디오 및 크롭 문제 이미지는 오답 복습·STT/Vision 오인식 디버깅을 위해 **최대 30일 단기 보관 후 TTL 배치로 자동 영구 삭제**한다.
3. **위기 발화 및 정서 안전 가드레일 (Child Crisis Safety):**
   - 자해, 학대, 학교폭력, 심각한 우울 발화 감지 시 튜터링 루프를 즉시 중단하고, 아동 눈높이의 따뜻하고 중립적인 도움 안내(청소년 전화 1388 / 112 등)를 출력한 뒤 보호자 대시보드/알림으로 즉시 통지한다.
4. **인증·권한·데이터 격리:**
   - Supabase **Row Level Security (RLS)** 로 `student_id = auth.uid()` 또는 `parent_id = auth.uid()` 격리 강제.
   - 보호자 PIN은 클라이언트 평문 저장을 금지하고 Android Keystore 암호화 + 서버 PBKDF2/Argon2 해시 검증(5회 실패 시 쿨다운 잠금)으로 보호한다.
   - 모든 외부 AI API는 **Zero Data Retention (ZDR, 학습 미사용)** 엔터프라이즈/유료 엔드포인트만 사용한다.

### NFR-02. 지연시간 및 체감 응답성 (`P0`)
- **목표 SLA:**
  - DB 시각 캐시 히트: $\le 0.5\text{s}$
  - 텍스트 응답 TTFT (Time To First Token): $\le 1.5\text{s}$ (Router + Guardrail 포함)
  - 음성-대-음성 (Voice-to-Voice) 체감 응답 시작: $\le 2.2\text{s}$ (STT 완료 기준 $\le 1.5\text{s}$ 내 첫 음절 `Gemini TTS` 재생)
- **구조적 병목 해결 (JSON 계약 vs SSE 스트리밍 충돌 해소):**
  - `plan.md` 4.1절의 단일 JSON 블록을 LLM이 끝까지 생성한 뒤 `No-Copy Validator`를 실행하면 3~5초 이상 지연이 발생한다.
  - **해결책:** **Dual-Channel SSE + 문장 단위 버퍼링 가드레일(Sentence-Level Guardrail)** 을 채택한다.
    1. LLM은 `tutor_message` 발화를 먼저 스트리밍하고 메타데이터/위젯 지시자는 후속 태그/툴콜로 분리한다.
    2. 백엔드는 문장 종결 부호(`. ? !`) 단위로 1문장씩 버퍼링(약 150~250ms 추가)하여 물음표 개수·금칙어·정답 패턴(SymPy 정답값 대조)을 즉시 검열한 뒤 `event: text_delta`로 방출한다.
    3. 클라이언트는 `text_delta` 수신 즉시 `Gemini TTS` Sentence-level Streaming 재생을 시작하고, 대기 시간이 600ms를 넘기면 로컬 경량 필러(`"음, 같이 살펴볼까?"` 등)를 선택적으로 표시한다.

| 구간 | 목표 예산 (Budget) | 병목 완화 기법 |
| :--- | :--- | :--- |
| STT (음성 → 텍스트) | $\le 400\text{ms}$ | 기본 단말 `SpeechRecognizer` 스트리밍 (저신뢰/재요청 시 `Google Cloud STT` 승격) |
| Safety / PII + Router 분류 | $\le 300\text{ms}$ | 정규식/로컬 분류 병렬화 + `Gemini Flash` 경량 분류 |
| SymPy + `pgvector` 조회 (또는 Vision 요약) | $\le 250\text{ms}$ | Router 결과 대기 없이 수식/개념 태그 병렬 프리페치 |
| Tutor LLM (`Gemini Pro`) TTFT + 1문장 가드레일 | $\le 650\text{ms}$ | Context Caching + Sentence-level 검열 |
| `Gemini TTS` 첫 오디오 청크 | $\le 300\text{ms}$ | 문장 단위 TTS 선행 요청 및 오디오 청크 파이프라인 |
| **총 체감 지연 (Voice-to-Voice)** | **$\approx 1.9\text{s}$** | 텍스트 입력 기준 TTFT **$\le 1.2\text{s}$** |

### NFR-03. 신뢰성 · 결정성 · 보안 실행 (`P0`)
1. **SymPy 샌드박스 격리 (RCE/DoS 차단):**
   - Python `sympy.sympify()`는 내부적으로 `eval()`을 사용하므로 OCR/학생 입력이나 LLM이 생성한 문자열을 직접 넘기면 원격 코드 실행(RCE) 또는 지수적 식 전개 DoS 취약점이 발생한다.
   - **대응:** `parse_expr` + 엄격한 **AST 화이트리스트**(허용된 수학 함수·연산자만 파싱, `__` 및 속성 접근 차단) + **격리 워커 프로세스**(실행 타임아웃 $1.0\text{s}$, 메모리 상한 256MB, 네트워크 차단)에서 실행한다.
2. **모델 Circuit Breaker & Failover (Google AI 단일 스택 내 이중화):**
   - 가족 파일럿 기준 Primary Tutor인 `Gemini Pro`가 5xx/Timeout($> 4\text{s}$)/429 발생 시 **Circuit Breaker** 가 즉시 Fallback 모델(`Gemini Flash` 안전 소크라테스 모드)로 자동 전환한다(상용 확장 시 타사 모델 크로스 프로바이더 추가 가능).
3. **턴 멱등성 및 동시성 제어:**
   - 모바일 네트워크 재시도·더블 탭으로 인한 중복 턴 생성을 막기 위해 모든 요청에 `client_turn_id (UUID)` 멱등키와 `session_version` 낙관적 락을 적용한다.
4. **오프라인 복원력:**
   - 네트워크 단절 시 진행 중이던 `learning_sessions` 상태를 Room DB에 보존하고 재연결 시 자동 복구하며, `나의 호기심 트리`와 치트키 도감은 완전 오프라인 열람을 지원한다.

### NFR-04. 원가 통제 및 남용 방지 (`P1`)
- **계층적 Rate Limiting & 쿼터 (간소화 구조):** 분산 Redis 없이 **FastAPI 인메모리/Supabase DB 카운터** 기반으로 사용자·일일 기준 Vision 요청 수, Image Gen 생성 수(Tier 2), 세션 턴 수 상한을 적용하고 Google AI / GCP 예산 상한(Budget Cap)을 설정한다.
- **프롬프트 캐싱(Context Caching):** 학령별(초2~6) 장문 시스템 프롬프트 및 NCIC 성취기준 컨텍스트는 `Gemini Context Caching`을 적용해 입력 토큰 단가를 절감한다.
- **Escalating STT 전략:** 전 턴을 유료 `Google Cloud STT`로 보내지 않고, 기본은 OS 내장 `Android SpeechRecognizer`를 사용하되 `ELEMENTARY_LOW` 저신뢰 인식 또는 `[🎙️ 잘못 알아들었어]` 클릭 시에만 `Google Cloud STT`로 승격한다.

### NFR-05. 관측성 · 감사 가능성 · 운영성 (`P1`)
- **전 구간 Correlation ID (`X-Trace-Id`):** Android 클라이언트 요청 시 생성한 `trace_id`를 FastAPI → Langfuse → Supabase(`session_turns`, `audit_flags`)까지 동일하게 기록하여 장애/오류 5초 내 추적.
- **무중단 프롬프트·모델 롤백:** 프롬프트 버전(`prompt_version`)과 모델 라우팅 설정을 서버 재배포 없이 Feature Flag / Langfuse Config로 즉시 롤백 가능하게 구성.
- **CI 회귀 게이트:** PR 머지 및 프로덕션 배포 전 `scripts/run_eval.py`로 `eval_golden_cases` 실행 → `CRITICAL(정답 유출, 수학 오류, 안전 필터 미작동)` **0건**, 전체 Pass Rate $\ge 95\%$ 미달 시 배포 자동 차단.

### NFR-06. 접근성 · 단말 호환성 · UX 인체공학 (`P1`)
- **디바이스 매트릭스 (확정):** **`minSdk = 29` (Android 10 이상)** 기준으로 **Android 스마트폰(세로 중심) 및 태블릿(가로/세로 2-Pane 분할 레이아웃)** 을 모두 MVP 필수 지원 대상으로 포함한다(`WindowSizeClass` 기반 적응형 레이아웃).
- **학령별 인체공학 (초2~초6):** `ELEMENTARY_LOW`(초2~3)는 최소 터치 타깃 $\ge 56\text{dp}$, 큰 타이포그래피, `Gemini TTS` 자동 재생 기본 ON; `ELEMENTARY_HIGH`(초4~6)는 `Sandboxed WebView + KaTeX` 수식 가독성 및 음성·카메라·텍스트 빠른 전환을 지원한다.
- **하드웨어 리소스 안전성:** `CameraX` 및 `AudioRecord`/`SpeechRecognizer`는 `LifecycleObserver`로 화면 이탈·일시정지 시 즉시 해제하여 배터리 소모 및 마이크 점유 충돌을 방지한다.

### NFR-07. 확장성 및 아키텍처 진화 (`P2`)
- **가족 파일럿 간소화 인프라:** 초기 운영 복잡도와 비용을 최소화하기 위해 **Redis/Celery 없이 FastAPI 단일 인스턴스(Cloud Run scale-to-zero 또는 경량 컨테이너) + `FastAPI BackgroundTasks` + Supabase 단일 프로젝트**로 구성한다.
- **추후 확장 대비:** 모든 상태 머신·가드레일을 Stateless FastAPI에 집중(추후 iOS/Web 공용)하고, 비동기 작업 호출부는 `TaskDispatcher` 인터페이스로 추상화하여 상용 확장 시 `Redis + Celery/ARQ` 독립 워커로 무중단 분리한다.

---

## 4. 시스템 하이레벨 아키텍처 설계 (High-Level Architecture)

### 4.1. 전체 시스템 컴포넌트 아키텍처

백엔드는 MVP 개발 속도와 운영 단순성을 위해 **FastAPI Modular Monolith** 로 구성하되, 도메인 경계(Orchestrator / Guardrail / SymPy Sandbox / Visual Pipeline / Auditor)를 명확히 분리하여 추후 마이크로서비스 또는 워커 풀 분리가 용이하도록 설계한다.

```mermaid
flowchart TB
    subgraph Client["Android Native Client (Android 10+ Mobile & Tablet)"]
        UI["Adaptive UI (Phone / Tablet 2-Pane WindowSizeClass)"]
        AudioIO["STT (SpeechRecognizer) & Gemini TTS Player"]
        CamIO["CameraX + Manual Cropper (Text/Math/Geometry/Graph)"]
        WidgetRender["Hybrid Renderer (Compose Canvas + Sandboxed WebView KaTeX)"]
        LocalStore["Room DB (Curiosity Tree Cache) + DataStore / Keystore"]
        TelemetrySDK["Telemetry Collector (think_time, retries, trace_id)"]
    end

    subgraph Edge["API Gateway & Security Edge"]
        AuthMW["Supabase JWT Verifier + Parent PIN Scope Check"]
        RateLimit["In-App Rate Limiter & Idempotency Guard"]
        PIIFilter["EXIF Stripper + 2-Stage PII Masker (Regex + Ko-NER)"]
    end

    subgraph Backend["FastAPI Modular Monolith (Simplified Single-Service Orchestration)"]
        FSM["Tutoring FSM Orchestrator (Open Domain / 4-Subject Priority)"]
        SafetyRouter["Safety Crisis Detector & Flash Intent Router"]
        SocraticEngine["Tutor Engine + Sentence-Level No-Copy Guardrail"]
        SymPySandbox["Isolated SymPy Worker (AST Whitelist, 1s Timeout)"]
        VisualPipe["3-Tier Visual Pipeline (pgvector Lookup / Gen / Demote)"]
        ParentAPI["Parent Dashboard & Report / Audit Tag API"]
        AuditorWorker["Async Offline Auditor (Rule Engine + LLM-as-a-Judge)"]
    end

    subgraph Data["Supabase Data & Storage Layer (Single Project)"]
        PG["PostgreSQL + pgvector (RLS Enabled)"]
        Storage["Supabase Storage (30-Day TTL Media + Cached Visuals CDN)"]
        Queue["BackgroundTasks (Family Pilot / Scale: Redis + ARQ)"]
    end

    subgraph ExternalAI["Google AI Stack & LLMOps (ZDR Endpoints)"]
        LLM_Fast["Gemini Flash (Router / Fact / Offline Auditor)"]
        LLM_Tutor["Gemini Pro (Socratic Tutor & Geometry/Graph Vision)"]
        SpeechAI["Google Cloud STT (Fallback) & Gemini TTS"]
        VisionImg["Imagen / Gemini Image Gen"]
        Moderation["Safety Filter & Moderation API"]
        Langfuse["Langfuse (E2E Tracing, Prompt Mgmt, Evals)"]
    end

    UI --> AuthMW
    AudioIO --> AuthMW
    CamIO --> AuthMW
    TelemetrySDK --> AuthMW

    AuthMW --> RateLimit --> PIIFilter --> FSM
    AuthMW --> ParentAPI

    FSM --> SafetyRouter
    FSM --> SocraticEngine
    FSM --> SymPySandbox
    FSM --> VisualPipe

    SafetyRouter --> Moderation
    SafetyRouter --> LLM_Fast
    SocraticEngine --> LLM_Tutor
    VisualPipe --> VisionImg
    VisualPipe --> PG
    VisualPipe --> Storage
    AudioIO -.->|"Escalated STT / TTS"| SpeechAI

    FSM --> PG
    FSM --> Queue
    Queue --> AuditorWorker
    AuditorWorker --> LLM_Fast
    AuditorWorker --> PG
    ParentAPI --> PG

    FSM -.->|"trace_id"| Langfuse
    SocraticEngine -.->|"trace_id"| Langfuse
    AuditorWorker -.->|"Eval Scores"| Langfuse
```

### 4.2. 핵심 턴 처리 시퀀스 & Dual-Channel SSE 스트리밍 설계

Structured JSON 응답과 TTFT $\le 1.5\text{s}$ 목표를 동시에 달성하기 위해 **Dual-Channel SSE 프로토콜**을 사용한다.

- **SSE 이벤트 규약:**
  1. `event: status` — 처리 단계 표시 (`"thinking"`, `"checking_math"`, `"preparing_widget"`)
  2. `event: text_delta` — **문장 단위 가드레일(물음표 수, 문장 길이, No-Copy 정규식/SymPy 정답 대조)을 통과한 1문장** 즉시 스트리밍 → 클라이언트는 수신 즉시 Streaming TTS 재생
  3. `event: ui_directive` — `visual_widget`, `stealth_feynman_payload`, `aha_progress`, `quick_replies`, `state` 전달
  4. `event: turn_complete` — `trace_id`, `turn_id`, `prompt_version` 확정 및 클라이언트 로컬 상태 커밋

```mermaid
sequenceDiagram
    autonumber
    actor Student as 학생 (Android App)
    participant Edge as Edge (JWT / PII / EXIF)
    participant FSM as FastAPI FSM Orchestrator
    participant Fast as Router / Safety / pgvector / SymPy
    participant Tutor as Gemini Pro (Tutor / Vision)
    participant Guard as Sentence Guardrail
    participant TTS as Gemini TTS / Client
    participant Auditor as Async Offline Auditor

    Student->>Edge: POST /v1/sessions/{id}/turns (client_turn_id, input, trace_id)
    Edge->>Edge: JWT 검증, 멱등성 확인, EXIF 제거, PII 마스킹
    Edge->>FSM: 마스킹된 턴 입력 전달

    par 병렬 사전 분석 (<= 300ms)
        FSM->>Fast: Safety/위기 발화 검사 & Flash 의도 분류(Fact vs Reasoning)
        FSM->>Fast: 수식 포함 시 SymPy 샌드박스 검증 (1s Timeout)
        FSM->>Fast: pgvector(>=0.88) 시각 교구/카드 캐시 조회
    end

    FSM-->>Student: SSE event: status ("thinking" / "checking_math")

    alt 위기 발화(자해/학대 등) 또는 유해성 차단
        FSM-->>Student: SSE event: text_delta (아동 도움 안내 1388) + 보호자 즉시 알림
    else 정상 튜터링 턴
        FSM->>Tutor: 학령 프롬프트(Cached) + FSM 상태 + SymPy 결과 + 마스킹 대화
        loop 문장 단위 스트리밍 (Sentence Buffering)
            Tutor-->>Guard: 토큰 스트림
            Guard->>Guard: 1문장 완성 시 물음표(<=1), 문장수, No-Copy 정답 유출 검열
            alt 가드레일 위반(정답 직접 노출 등)
                Guard->>Tutor: 차단 및 안전 재작성/폴백 힌트 치환
            end
            Guard-->>Student: SSE event: text_delta (검증된 1문장)
            Student->>TTS: 즉시 Streaming TTS 음성 재생 시작
        end
        FSM-->>Student: SSE event: ui_directive (state, visual_widget, feynman, aha_progress)
        FSM-->>Student: SSE event: turn_complete (trace_id, turn_id)
    end

    FSM->>Auditor: 비동기 작업 큐 등록 (turn_telemetry + session_turns 저장)
    Note over Auditor: 세션 종료 시 룰 검수 + LLM-as-a-Judge 5종 -> audit_flags 적재
```

### 4.3. 데이터 및 보안 경계 (Trust Boundaries & Data Lifecycle)

시스템은 3개의 명확한 신뢰 경계(Trust Boundary)로 나뉜다.
1. **Untrusted Zone (Android Client):** APK 역공학·루팅 가능성 전제. 외부 AI API 키, 프롬프트 원문, 문제 정답, 보호자 PIN 평문을 절대 보유하지 않는다.
2. **Trusted Control Zone (FastAPI + Supabase):** 모든 비즈니스 규칙, No-Copy 가드레일, SymPy 샌드박스, PII 마스킹, Supabase RLS 권한 검증을 수행한다.
3. **External AI Processing Zone (ZDR APIs & Langfuse):** PII가 제거된 텍스트·수식·크롭 이미지만 전달하며, 데이터 학습 미사용(ZDR) 계약을 적용한다.

| 데이터 유형 | 저장 위치 | 암호화 / 보호 | 보존 기간 (TTL) | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| **사용자 프로필·동의 증빙** | Supabase `profiles` | RLS + 전송/저장 암호화(AES-256) | 탈퇴 시까지 (법정 증빙은 관련 법령 기준 분리 보관) | 가족 파일럿은 외부 본인확인 유예(상용화 시 활성화) |
| **보호자 PIN** | Android Keystore + Supabase Hash | Argon2/PBKDF2 해시 | 변경/탈퇴 시까지 | 5회 오입력 시 잠금 |
| **원본 음성 오디오** | Supabase Storage (비공개 버킷) | TLS + Signed URL | **30일 단기 보관 후 자동 삭제 (TTL)** | STT 오인식 디버깅·발음 개선 분석 후 만료 파기 |
| **크롭 문제 이미지** | Supabase Storage (비공개 버킷) | EXIF 제거 + Signed URL | **30일 단기 보관 후 자동 삭제 (TTL)** | 도형/그래프 오답 복습 지원, 인물 촬영 차단 |
| **대화 턴 & 텔레메트리** | `session_turns`, `turn_telemetry` | PII 마스킹 후 저장 + RLS | 보호자 설정 또는 1년 후 익명화 | Langfuse에는 마스킹 본문만 전송 |
| **공유 시각 자산 / Golden Set** | `shared_visual_assets`, `eval_golden_cases` | 개인 식별자 완전 제거(익명 자산) | 영구 (품질 강등 시 `DEPRECATED`) | 테넌트 간 공유 가능 자산 |

### 4.4. 주요 아키텍처 의사결정 기록 (ADR Summary)

| ID | 결정 주제 | 채택안 | 기각된 대안 | 선택 이유 및 트레이드오프 |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-01** | **백엔드 구조** | **FastAPI 단일 인스턴스 Modular Monolith** + `BackgroundTasks` (`TaskDispatcher` 추상화) | 초기 MSA 분리 / 별도 Redis + Celery 워커 클러스터 | 가족 파일럿 규모에 맞춰 운영 복잡도·고정비를 최소화하고, 추후 워커/서비스 분리를 인터페이스 수준에서 보장 |
| **ADR-02** | **스트리밍 vs 가드레일** | **Dual-Channel SSE + 문장 단위 가드레일** | 전체 JSON 완성 후 전송 / 무검열 토큰 스트리밍 | 무검열 스트리밍은 정답 유출 위험, 전체 JSON 대기는 TTFT $> 3\text{s}$ 유발. 문장 단위(150~250ms 버퍼) 검열로 안전성과 TTFT $\le 1.5\text{s}$ 양립 |
| **ADR-03** | **SymPy 실행 보안** | **`parse_expr` + AST 화이트리스트 + 격리 프로세스(1s/256MB)** | 메인 FastAPI 프로세스 내 `sympify()` 직접 호출 | `sympify`의 `eval()` 기반 RCE 및 무한 전개 DoS로부터 백엔드 가용성 보호 (약 30~50ms IPC 오버헤드 감수) |
| **ADR-04** | **교구 렌더링 방식 (확정)** | **하이브리드 (조작 교구: `Compose Canvas` / 수식·복합뷰: `Sandboxed WebView + KaTeX`)** | 100% WebView 또는 100% Canvas 직접 구현 | 분수 피자/배열판의 60fps 터치 조작은 Compose Canvas가 우수하고, LaTeX 수식·그래프 렌더링은 Sandboxed WebView + KaTeX가 정확도·생산성 우수 |
| **ADR-05** | **음성 입출력 전략 (확정)** | **Escalating STT**(`Android SpeechRecognizer` → `Google Cloud STT`) + **`Gemini TTS`** | 전 턴 상시 Realtime Voice 또는 타사 혼합 스택 | Google AI 단일 스택으로 통합 관리·비용 통제(초기 무료 OS STT 활용)와 아동 발음 보정·자연스러운 음성 톤 확보 |
| **ADR-06** | **데이터 접근 제어** | **Supabase Auth JWT 검증 + FastAPI 경유 + DB RLS 이중 방어** | Android 앱에서 Supabase DB 직접 쿼리 | 클라이언트에 LLM 라우팅·PIN 우회·정답 열람 제어 로직이 노출되지 않도록 모든 학습 API는 FastAPI를 단일 게이트웨이로 통제 |
| **ADR-07** | **도형·그래프 Vision 처리 (확정)** | **Direct Multimodal Vision (`Gemini Pro`)** + 수식 병렬 `SymPy` 추출 | 텍스트 전용 OCR 파이프라인 | 기하 도형·함수 그래프는 텍스트 OCR 시 공간/시각 관계가 소실되므로 크롭 이미지를 `Gemini Pro`에 직접 입력해 정확도 확보 |

### 4.5. 개발 진행 전략 및 단계별 아키텍처 검증 로드맵

`plan.md` 11절의 Phase 0~4 구조를 유지하되, 아키텍처 핵심 리스크를 초기에 제거하기 위해 **Phase 0.5 (Vertical Slice Spike)** 를 명시적으로 삽입하여 진행할 것을 권장한다.

1. **Phase 0 (인프라 & 보안 골격 — 1주차):** Android(`minSdk 29`, Phone/Tablet `WindowSizeClass`) + FastAPI 단일 서비스 스캐폴딩, Supabase 스키마 + RLS + 30일 미디어 TTL 정책, `X-Trace-Id` 미들웨어, 초2~초6 과목별 `prompts/` 버전 관리 구축.
2. **Phase 0.5 (아키텍처 리스크 검증 Spike — 2~3일):**
   - *검증 목표:* ① Dual-Channel SSE + 문장 단위 No-Copy 가드레일의 `Gemini Pro` TTFT $\le 1.5\text{s}$ 달성 여부, ② AST 화이트리스트 기반 격리 SymPy 워커 동작, ③ `Gemini Pro` 도형·그래프 Vision 인식률 및 `KaTeX` WebView 렌더링 지연 실측.
3. **Phase 1 (코어 소크라테스 엔진 & 음성/관측 MVP — 2~3주차):** 전 과목 Open Domain 기본 대응 + 초2~초6 4과목(수학·과학·언어·역사) 우선 최적화 프롬프트 v1.0, FSM 상태 머신, `SpeechRecognizer`/`Google Cloud STT` + `Gemini TTS`, Langfuse 연동, 보호자 롱클릭 이슈 태깅 선제 탑재.
4. **Phase 2 (멀티모달 Vision, 교구 & 은밀한 파인만 — 4~5주차):** CameraX 수동 크롭 + EXIF 제거 + 도형·그래프 Vision 연동, `Compose Canvas` 교구 3종 + `Sandboxed WebView + KaTeX`, `아하! 스파크` & 은밀한 파인만 5종.
5. **Phase 3 (3계층 공유 DB, 호기심 트리, 보호자 대시보드 & Offline Auditor — 6~7주차):** `pgvector` 캐시/자동 강등 파이프라인, Room 오프라인 캐시, 보호자 리포트(30일 미디어 복습 연계)/타이머, `BackgroundTasks` Offline Auditor + `scripts/run_eval.py` CI 게이트.
6. **Phase 4 (안전 레드티밍 & 가족 파일럿 실전 튜닝 — 8주차):** 프롬프트 인젝션/위기 발화/PII 마스킹 레드티밍, 초2~초6 자녀 대상 실사용 파일럿 → `audit_flags` & 보호자 롱클릭 태그 기반 프롬프트 v1.1 튜닝, 내부 배포(APK/Play Console 내부 트랙).

---

## 5. 확정된 요구사항 의사결정 요약 (Resolved Decisions)

초기 설계 질의 7건에 대한 사용자 확정 결과와 본 아키텍처 문서 반영 내역은 다음과 같다.

| # | 항목 | 확정 결정 | 아키텍처 반영 결과 |
| :-: | :--- | :--- | :--- |
| **1** | **과목·학령 범위** | **초2~초6 / 전 과목 수용(Open Domain) + 수학·과학·언어·역사 우선 최적화** | `ELEMENTARY_LOW`(초2~3)·`ELEMENTARY_HIGH`(초4~6) 기준 타 과목·일상 질문은 자유 수용하되, 4대 핵심 과목에 전용 교구·프롬프트 튜닝·Golden Eval 우선 집중 |
| **2** | **법정대리인 확인 & 기기 운영** | **가족 파일럿 단계 생략**(단순화) | 외부 PASS/본인인증 연동은 상용 전환 시로 유예하고, 보호자 PIN + Supabase RLS + 동의 스키마 슬롯만 유지 |
| **3** | **원본 음성·이미지 보존** | **30일 단기 보관 후 삭제** | Supabase Storage 비공개 버킷 + EXIF 즉시 제거 + 30일 TTL 자동 삭제 정책 및 보호자 오답 복습 연계 |
| **4** | **OCR 및 수식 렌더링** | **기하 도형·그래프 포함**, **`Sandboxed WebView + KaTeX`** | 텍스트 OCR 한계를 넘기 위해 `Gemini Pro` Direct Multimodal Vision 채택, 조작 교구(`Canvas`)와 수식 뷰(`KaTeX`) 이원화 |
| **5** | **AI 공급자 스택** | **`Gemini Pro` + `Google Cloud STT` + `Gemini TTS`** | Google AI 단일 스택(Router/Auditor는 `Gemini Flash`) 통합 및 Context Caching/예산 상한 적용 |
| **6** | **인프라 및 초기 규모** | **우리 아이들(가족 파일럿) 기준 간소화** | Redis/Celery 배제 → FastAPI 단일 서비스 + `BackgroundTasks` + Supabase 단일 프로젝트(`TaskDispatcher` 추상화 유지) |
| **7** | **Android 지원 범위** | **Android 10(`minSdk 29`) 이상, 모바일 + 태블릿 모두** | Jetpack Compose `WindowSizeClass` 기반 스마트폰(세로) & 태블릿(가로 2-Pane) 동시 MVP 지원 |
