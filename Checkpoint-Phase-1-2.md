# Checkpoint: Phase 1+2 — 데이터 준비 + Cortex AI 파이프라인

> 기간: 4/8~4/9 | 크레딧 사용: Phase 1 ~$0.2 + Phase 2 ~$2-3 (누적 ~$3/$40)

## 목표 vs 실제

| 목표 | 달성 | 비고 |
|------|------|------|
| DONGNE_MASTER 구축 (3구 동 마스터) | ✅ 완료 | 118동 확정 (서초10, 영등포34, 중74) |
| MBTI 4축 피처 테이블 생성 | ✅ 완료 | DONG_FEAT_EI/SN/TF/JP 전부 PASS |
| EDA + 4축 매핑 로직 문서화 | ✅ 완료 | docs/mbti-mapping-logic.md |
| 하네스 구축 (CoCo 에이전트 7개) | ✅ 완료 | 이슈 기반 라우팅 체계 |
| AI_COMPLETE → DONG_PROFILES | ✅ 완료 | 118행, 16종 MBTI 전수 |
| Cortex Search 서비스 구축 | ✅ 완료 | dongne_search, 3개 샘플 정상 응답 |
| AI_CLASSIFY 검증 (#7) | ⏳ 진행 예정 | Phase 2 잔여 |
| AI_SENTIMENT (#8) | ⏳ 진행 예정 | PROFILE_TEXT 기반 |
| Semantic Model YAML (#11) | ⏳ 진행 예정 | Phase 2 잔여 |
| Cortex Agent 설정 (#12) | ⏳ 진행 예정 | Phase 2 잔여 |

## 핵심 산출물

### Phase 1 (4/8)
1. **DONGNE_MASTER**: 서초·영등포·중 3구 118동 마스터 테이블
2. **DONG_FEAT_EI**: E/I 축 피처 (SPH 활동성 기반, 118행)
3. **DONG_FEAT_SN**: S/N 축 피처 (SPH 라이프스타일 기반, 118행)
4. **DONG_FEAT_TF**: T/F 축 피처 (SPH+RICHGO 경제 기반, 118행)
5. **DONG_FEAT_JP**: J/P 축 피처 (RICHGO 변동성 기반, 118행)
6. **docs/mbti-mapping-logic.md**: 4축 매핑 로직 설계 문서 (이슈 #6)
7. **CoCo 에이전트 7개**: `.cortex/agents/` — 이슈 기반 라우팅 체계

### Phase 2 (4/9, 완료 부분)
8. **DONG_MBTI_RESULT**: 118동 MBTI 분류 결과 (16종 전수 달성)
9. **DONG_PROFILES**: AI_COMPLETE 생성 프로필 — PROFILE_TEXT + CHARACTER_SUMMARY (118행)
10. **Cortex Search Service (dongne_search)**: 자연어 동네 탐색 서비스 (이슈 #10)

## 데이터 분석 결과

### 3구 118동 스코프 확정
- SPH + RICHGO JOIN 결과: 서초구 10동, 영등포구 34동, 중구 74동 = **118동**
- 초기 계획 55동에서 118동으로 피봇 — 실제 데이터 커버리지 기반 확정
- 16종 MBTI 유형 전수 달성 확인

### MBTI 4축 피처 검증 결과
- DONG_FEAT_EI: 검증 PASS (E/I 비율 정상 분포)
- DONG_FEAT_SN: 검증 PASS (업종 다양성 지표 정상)
- DONG_FEAT_TF: 검증 PASS (경제 지표 정상 범위)
- DONG_FEAT_JP: 검증 PASS (거래 변동성 정상 분포)

### DONG_PROFILES 생성 결과
- AI_COMPLETE 1회 호출로 PROFILE_TEXT + CHARACTER_SUMMARY 동시 생성
- 총 118동 프로필 완성, 16종 MBTI 유형 전부 커버

## 기술 의사결정

### 1. 3구 118동으로 피봇 (55동 → 118동)
- **배경**: SPH+RICHGO 실제 JOIN 결과를 확인하니 118동이 실데이터 커버리지
- **결정**: 초기 계획 55동 대신 실데이터 기준 118동으로 확정
- **결과**: 16종 MBTI 전수 달성에 유리, 데이터 대표성 향상

### 2. WEEKDAY_WEEKEND='H' 버그 수정
- **배경**: SQL에서 'WEEKEND'/'주말'로 필터했으나 실제 컬럼값은 'H'
- **발견**: CoCo 실행 중 결과 이상 감지 → 즉시 수정
- **결정**: `WHERE WEEKDAY_WEEKEND = 'H'`로 정정
- **결과**: 주말 데이터 정상 필터링 확인

### 3. CHARACTER_SUMMARY 컬럼 추가
- **배경**: 인스타/앱 카드용 위트있는 한 줄 요약 필요
- **결정**: AI_COMPLETE 1회 호출로 PROFILE_TEXT + CHARACTER_SUMMARY 동시 생성 (크레딧 절약)
- **결과**: 118동 × 2컬럼 완성, Streamlit 카드 UI에 바로 활용 가능

### 4. GitHub Git Repository 연동
- **배경**: SQL 파일 버전 관리 + Snowflake 실행 연동 필요
- **결정**: Snowflake에서 `@dongne_repo` 스테이지로 GitHub SQL 파일 직접 실행
- **결과**: SQL 파일 변경 → CoCo에서 즉시 재실행 가능한 워크플로 확립

## 리스크 업데이트

| 리스크 | 이전 상태 | 현재 상태 | 대응 |
|--------|----------|----------|------|
| 데이터 커버리지 부족 | ⚠️ 25구 시도 시 22개 구 NULL | ✅ 해소 | 3구 118동으로 피봇 확정 |
| AI 호출 크레딧 초과 | ⚠️ 잠재 리스크 | 🟡 관리 중 | LIMIT 10 테스트 후 전체 실행 준수 |
| 16종 MBTI 전수 달성 | ⚠️ 동 수 부족 우려 | ✅ 해소 | 118동으로 16종 전수 확인 |
| SQL 데이터 버그 | ⚠️ 잠재 | ✅ 수정 완료 | WEEKDAY_WEEKEND='H' 수정 |
| Phase 2 일정 (4/9) | 🟡 진행 중 | 🟡 50% 완료 | #7, #8, #11, #12 잔여 |

## 크레딧 현황

| Phase | 항목 | 사용 |
|-------|------|------|
| Phase 1 | EDA + 피처 테이블 (4/8) | ~$0.2 |
| Phase 2 | AI_COMPLETE 118동 프로필 생성 | ~$2-3 |
| **누적** | | **~$3 / $40** |

## git 커밋 이력 (4/8~4/9)

| 커밋 | 내용 |
|------|------|
| `3a593fe` | docs: Issue #6 MBTI 4축 매핑 로직 문서화 |
| `278c48f` | fix: WEEKDAY_WEEKEND 실제값 'H'로 수정 |
| `efd6a7e` | fix: data-guardian 컬럼명 수정 + data-sources MBTI 4축 v3 반영 |
| `b7ff63c` | feat: CoCo 에이전트 7개 + 이슈 기반 라우팅 체계 구축 |
| `209d089` | feat: 3구 55동 동 단위 스키마 재작성 |
| `f738383` | feat: 3구 55동 피봇 반영 — 하네스 현행화 + EDA SQL 추가 |
| `69d8f53` | fix: 하네스 감사 기반 개선 |

## Phase 2 남은 작업

- [ ] **#7**: AI_CLASSIFY 검증 — MBTI 분류 정확도 확인
- [ ] **#8**: AI_SENTIMENT — PROFILE_TEXT 기반 감성 분석
- [ ] **#11**: Semantic Model YAML — Cortex Analyst 연동
- [ ] **#12**: Cortex Agent 설정 — 자연어 질의 파이프라인 완성

## 다음 Phase 계획 (Phase 3: Streamlit UI, 4/10)

- **#13**: Streamlit 메인 앱 진입점 (3탭 구조)
- **#14**: Tab 1 — MBTI 카드 (CHARACTER_SUMMARY 활용)
- **#15**: Tab 2 — 동네 대화 (Cortex Agent 연동)
- **#16**: Tab 3 — 이사 타이밍 차트 (ML_FORECAST)
- **#17**: SiS 배포 + 권한 설정
