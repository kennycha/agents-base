# Break Spec - SPEC 문서를 Feature 목록으로 분해

SPEC.md 문서를 분석하여 실행 가능한 feature 목록으로 분해합니다.

## 목표

- SPEC 문서 → 구체적인 feature 백로그
- 각 feature에 track(major/minor/patch) 할당
- 우선순위와 의존성 정리
- `/start` 명령으로 바로 시작할 수 있는 단위로 분해

## 입력

다음 위치에서 SPEC 문서를 찾습니다 (우선순위 순):
1. `{project}/docs/SPEC.md`
2. `{project}/SPEC.md`
3. `docs/SPEC.md`
4. `SPEC.md`

## 분석 프로세스

### Step 1: SPEC 문서 읽기

SPEC 문서에서 다음을 파악합니다:
- 프로젝트 개요 및 목표
- 핵심 기능 (Must Have)
- 부가 기능 (Nice to Have)
- 기술 스택
- 제약 사항

### Step 2: Feature 도출

기능을 독립적으로 개발/배포 가능한 단위로 분해합니다:

**분해 기준**
- 하나의 사용자 스토리 또는 유즈케이스
- 독립적으로 테스트 가능
- 1-3일 내 완료 가능한 범위
- Frontend + Backend가 함께 필요한 경우 하나의 feature로

**Feature 유형**
- `infra`: 프로젝트 초기 설정, CI/CD, 환경 구성
- `auth`: 인증/인가 관련
- `core`: 핵심 비즈니스 로직
- `ui`: UI 컴포넌트, 화면
- `integration`: 외부 서비스 연동
- `enhancement`: 기존 기능 개선

### Step 3: Track 할당

각 feature의 변경 범위에 따라 track을 할당합니다:

| Track | 기준 | 예시 |
|-------|------|------|
| `major` | 새로운 도메인, 아키텍처 변경, DB 스키마 추가 | 인증 시스템, 새 엔티티 추가 |
| `minor` | 기존 구조 내 새 기능, API 추가 | 새 화면, 새 엔드포인트 |
| `patch` | 버그 수정, 작은 개선, 스타일 수정 | 버그 픽스, UI 조정 |

### Step 4: 우선순위 결정

**우선순위 레벨**
- `P0`: MVP 필수, 다른 기능의 선행 조건
- `P1`: MVP 포함, 핵심 사용자 경험
- `P2`: MVP 이후, Nice to Have
- `P3`: 백로그, 나중에 검토

**우선순위 결정 기준**
1. 의존성: 다른 feature의 선행 조건인가?
2. 사용자 가치: 핵심 기능인가?
3. 리스크: 기술적 불확실성이 높은가? (높으면 먼저)

### Step 5: 의존성 파악

Feature 간 의존 관계를 파악합니다:
- 기술적 의존성: A가 완료되어야 B 시작 가능
- 논리적 의존성: A 없이 B가 의미 없음

## 출력

### 1. Feature 백로그 테이블

```markdown
## Feature Backlog

| ID | Feature | Type | Track | Priority | Dependencies | Description |
|----|---------|------|-------|----------|--------------|-------------|
| F-001 | 프로젝트 초기 설정 | infra | major | P0 | - | 프로젝트 구조, 환경 설정 |
| F-002 | 사용자 인증 | auth | major | P0 | F-001 | 회원가입, 로그인, 로그아웃 |
| F-003 | 메인 화면 | ui | minor | P1 | F-001 | 홈 화면 레이아웃 |
| ... | ... | ... | ... | ... | ... | ... |
```

### 2. 의존성 다이어그램 (텍스트)

```
F-001 (프로젝트 설정)
  ├─→ F-002 (인증)
  │     └─→ F-004 (프로필)
  └─→ F-003 (메인 화면)
        └─→ F-005 (목록 조회)
```

### 3. 추천 실행 순서

```markdown
## Recommended Order

### Phase 1: Foundation
1. F-001: 프로젝트 초기 설정

### Phase 2: Core
2. F-002: 사용자 인증
3. F-003: 메인 화면

### Phase 3: Features
4. F-004: ...
5. F-005: ...
```

## 저장 위치

분석 결과를 다음 위치에 저장합니다:
- `{project}/docs/BACKLOG.md` (신규 생성)
- `docs/workflow-state.md`의 Backlog Pitches 섹션 업데이트

## 후속 작업

백로그 생성 후 사용자에게 안내:

```
Feature 백로그가 생성되었습니다.

다음 명령으로 개발을 시작할 수 있습니다:
- /start major F-001 프로젝트 초기 설정
- /status 로 현재 상태 확인

추천 시작점: F-001 (프로젝트 초기 설정)
```

## 시작

SPEC 문서 위치를 찾고 분석을 시작합니다.
