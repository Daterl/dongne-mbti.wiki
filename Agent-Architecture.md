# 에이전트 아키텍처

> 동네 MBTI 프로젝트의 멀티에이전트 시스템 설계 문서

## 개요

프로젝트는 **11개 에이전트** (Claude Code 4개 + Cortex Code 7개)로 구성된 이슈 기반 멀티에이전트 시스템을 사용한다. 각 에이전트는 GitHub 이슈 #5~#20에 1:1 매핑되어 파이프라인 단계별로 책임을 분담한다.

## 에이전트 구성

### CoCo 에이전트 (`.cortex/agents/` — 7개)

| 에이전트 | 담당 이슈 | 역할 | 스킬 |
|---------|----------|------|------|
| `dongne-orchestrator` | 전체 | 이슈 번호 라우팅 + 서브에이전트 디스패치 | — |
| `cortex-ai-builder` | #7, #8, #9 | AI_CLASSIFY, AI_SENTIMENT, AI_COMPLETE 파이프라인 | `$cortex-ai-functions` |
| `semantic-agent-builder` | #10, #11, #12 | Cortex Search + Semantic Model + Cortex Agent | `$semantic-view`, `$cortex-agent` |
| `streamlit-builder` | #13, #14, #15, #16, #17 | SiS 3탭 앱 개발 + 배포 | `$developing-with-streamlit` |
| `data-guardian` | #5(검증), #18 | 데이터 품질 + 크레딧 모니터링 + E2E 테스트 | `$data-quality`, `$cost-intelligence`, `$lineage` |
| `ml-forecaster` | #16(협업) | ML 예측 (FORECAST, ANOMALY_DETECTION) | `$machine-learning` |
| `submission-preparer` | #19, #20 | PPT, 데모 시나리오, ZIP 패키징 | `$pptx` |

### Claude Code 에이전트 (`.claude/agents/` — 4개)

| 에이전트 | 역할 |
|---------|------|
| `developer` | SQL/Streamlit/YAML/Cortex AI 코드 작성 |
| `data-analyst` | EDA, 4축 피처 매핑, 통계 검증 |
| `reviewer` | SQL 검증, 크레딧 추정 ($40 예산) |
| `wiki-writer` | GitHub Wiki 문서화 |

## 이슈 → 에이전트 라우팅

```
이슈 #5  → 직접 처리 + data-guardian (검증)
이슈 #6  → 직접 처리 (data-analyst 참조)
이슈 #7  → cortex-ai-builder
이슈 #8  → cortex-ai-builder
이슈 #9  → cortex-ai-builder
이슈 #10 → semantic-agent-builder
이슈 #11 → semantic-agent-builder
이슈 #12 → semantic-agent-builder
이슈 #13 → streamlit-builder
이슈 #14 → streamlit-builder
이슈 #15 → streamlit-builder
이슈 #16 → streamlit-builder + ml-forecaster
이슈 #17 → streamlit-builder
이슈 #18 → data-guardian
이슈 #19 → submission-preparer
이슈 #20 → submission-preparer
```

## 파이프라인 의존성 DAG

```
#5 ─┬─ #6 ─┬─ #7 ─────────────┬─ #13 ── #14 ──┐
    │       │                   │                │
    │       └─ #9 ─┬─ #8       │                │
    │              │            │                │
    │              ├─ #10 ──┐   │                ├─ #17 ── #18 ─┬─ #19 ── #20
    │              │        │   │                │              │
    └─ #11 ────────┘   #12 ◀┘  └─ #16 ──────────┘              │
                        │                                       │
                        └── #15 ────────────────────────────────┘
```

**크리티컬 패스**: `#5 → #6 → #9 → #10 → #12 → #15 → #17 → #18 → #19 → #20`

## 디스패치 방식

### 1. 이슈 번호 라우팅 (우선)

사용자가 `#7 작업해줘`처럼 이슈 번호로 요청하면 라우팅 테이블에서 즉시 매칭:

1. 담당 에이전트 확인
2. 선행 이슈 완료 여부 체크
3. 미완료 시 경고 + 선행 이슈 작업 제안
4. 완료 시 Task tool로 서브에이전트 디스패치

### 2. 키워드 라우팅 (폴백)

이슈 번호 없이 자연어로 요청하면 키워드 매칭:

| 키워드 | 에이전트 |
|---|---|
| AI_CLASSIFY, AI_SENTIMENT, AI_COMPLETE, MBTI 분류 | `cortex-ai-builder` |
| Cortex Search, Semantic Model, YAML, Cortex Agent | `semantic-agent-builder` |
| Streamlit, UI, 탭, 카드, 대시보드 | `streamlit-builder` |
| NULL, 품질, 크레딧, 비용, 리니지 | `data-guardian` |
| 예측, ML, forecast, 클러스터링 | `ml-forecaster` |
| PPT, 발표, 제출, 데모, 심사 | `submission-preparer` |

## 책임 경계

에이전트 간 책임 중복을 방지하기 위한 경계 규칙:

| 경계 | 규칙 |
|---|---|
| **Cortex AI 함수 vs Search** | `cortex-ai-builder`는 AI_CLASSIFY/SENTIMENT/COMPLETE만 담당. Cortex Search/Analyst/Agent는 `semantic-agent-builder`가 단독 소유 |
| **데이터 생성 vs 검증** | 테이블 생성은 직접 처리(또는 developer). 검증은 `data-guardian` |
| **UI vs 배포** | 탭 개발 + SiS 배포 모두 `streamlit-builder`. ML 모델만 `ml-forecaster`가 협업 |
| **제출물** | #18 E2E까지 `data-guardian`, #19~#20 제출 자료는 `submission-preparer` |

## 기술 제약

- **백그라운드 에이전트 깊이 제한**: 1레벨만 가능 (서브에이전트가 또 서브에이전트를 스폰할 수 없음)
- **크레딧 제약**: $40 트라이얼. AI 호출 전 `LIMIT 10` 테스트 필수
- **에이전트 파일 위치**: `.cortex/agents/`가 우선 로드 (CoCo), `.claude/agents/`는 호환용
- **에이전트 파일 형식**: YAML 프론트매터(name, description, tools) + Markdown 본문

## 변경 이력

| 날짜 | 변경 |
|---|---|
| 2026-04-08 | Claude Code 에이전트 4개 초기 구성 |
| 2026-04-09 | CoCo 에이전트 7개 추가, 이슈 기반 설계로 전환 |
| 2026-04-09 | Cortex Search 중복 해소 (cortex-ai-builder → semantic-agent-builder 이관) |
| 2026-04-09 | submission-preparer 신규 생성 (#19/#20 전담) |
