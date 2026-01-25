# Workflow Guide

## Overview

이 프로젝트는 멀티에이전트 기반의 **자동화된 병렬 워크플로우**를 사용합니다.
각 에이전트는 독립적으로 작업하며, 작업 완료 조건을 만족하면 다음 에이전트에게 자동으로 핸드오프합니다.

---

## Core Principles

1. **Git Worktree 기반 병렬 작업** - 여러 에이전트가 동시에 변경사항 접근 가능
2. **상태 기반 워크플로우** - `workflow-state.md`로 현재 상태 추적
3. **자동 핸드오프** - 작업 완료 조건 충족 시 다음 단계 자동 진행
4. **최소 개입** - 사용자는 시작과 승인만, 중간 과정은 자동화
5. **Track 기반 워크플로우** - 변경 범위에 따라 에이전트 참여 수준 조절

---

## Tracks

워크플로우 시작 시 **track**을 선택하여 변경 범위와 에이전트 참여 수준을 결정합니다.

| Track     | 용도                         | 예시                                        |
| --------- | ---------------------------- | ------------------------------------------- |
| **major** | Breaking Change, 대규모 기능 | 새 연동 추가, 아키텍처 변경, DB 스키마 변경 |
| **minor** | 새 기능, 기존 기능 개선      | 검색 필터 추가, UI 개선, 새 API 엔드포인트  |
| **patch** | 버그 수정, 작은 수정         | 오타 수정, 버그 픽스, 스타일 조정           |

### Track별 에이전트 참여

```
major:  Planner → [Frontend + Backend + DevOps] → Integrator → Tester → Reviewer → Wrapup
minor:  Planner → [Frontend + Backend]          → Integrator → Tester → Reviewer → Wrapup
patch:  Problem Solver →                                       Tester → Reviewer → Wrapup
```

### Track별 브랜치 네이밍

| Track | 브랜치 패턴           | 예시                       |
| ----- | --------------------- | -------------------------- |
| major | `major/<description>` | `major/github-integration` |
| minor | `minor/<description>` | `minor/search-filter`      |
| patch | `patch/<description>` | `patch/fix-sorting-bug`    |

---

## Git Worktree Structure

```bash
project/                       # main branch (stable)
├── .worktrees/
│   ├── major-xxx/             # major change worktree
│   ├── minor-yyy/             # minor change worktree
│   └── patch-zzz/             # patch worktree
```

---

## Workflow State

`doc/workflow-state.md`에서 현재 작업 상태를 추적합니다.

### State Schema

```markdown
# Workflow State

## Active Workflows

### [workflow-id]

- **Track**: [major | minor | patch]
- **Branch**: major/xxx
- **Phase**: [planning | development | integration | testing | review | wrapup]
- **Current Agent**: [agent-name]
- **Status**: [in_progress | blocked | waiting_approval | completed]
- **Started**: YYYY-MM-DD HH:mm
- **Last Updated**: YYYY-MM-DD HH:mm

#### Progress

- [x] Planner: 요구사항 분석 완료
- [x] Frontend Architect: 컴포넌트 설계 완료
- [ ] Backend Architect: API 설계 중
- [ ] Integrator: 대기
- [ ] Tester: 대기
- [ ] Reviewer: 대기
- [ ] Wrapup: 대기

#### Blockers

- (없음)

#### Notes

- 추가 메모
```

---

## Agent Execution Order

### Phase 1: Planning

```
Planner
  └─→ Output: PRD, 태스크 분해, 기술 스펙
  └─→ 완료 조건: PRD 승인됨
```

### Phase 2: Development (Parallel)

```
┌─────────────────────┬─────────────────────┬─────────────────────┐
│  Frontend Architect │  Backend Architect  │       DevOps        │
│                     │                     │   (환경 설정 시)     │
└─────────────────────┴─────────────────────┴─────────────────────┘
  └─→ 완료 조건:         └─→ 완료 조건:         └─→ 완료 조건:
      - 컴포넌트 구현        - API 구현             - CI/CD 설정
      - 타입 정의           - DB 마이그레이션       - Docker 설정
      - 단위 테스트 통과     - 단위 테스트 통과
```

### Phase 3: Integration

```
Integrator
  └─→ Input: Frontend + Backend 완료
  └─→ Output: E2E 연동 완료
  └─→ 완료 조건:
      - API 연동 완료
      - 데이터 흐름 검증
      - 통합 테스트 통과
```

### Phase 4: Testing

```
Tester
  └─→ Input: Integration 완료
  └─→ Output: 테스트 리포트
  └─→ 완료 조건:
      - 단위 테스트 커버리지 > 70%
      - 통합 테스트 통과
      - E2E 크리티컬 패스 통과
```

### Phase 5: Review

```
Reviewer
  └─→ Input: 테스트 통과
  └─→ Output: 리뷰 코멘트, 승인/반려
  └─→ 완료 조건:
      - 코드 리뷰 완료
      - 보안 이슈 없음
      - 성능 이슈 없음
```

### Phase 6: Wrapup

```
Wrapup
  └─→ Input: 리뷰 승인
  └─→ Output: 문서 업데이트, Learnings, Followups
  └─→ 완료 조건:
      - 문서 최신화
      - CHANGELOG 업데이트
      - Learning 추출 (있을 경우)
```

### Phase 7: Merge

```
commit → push → PR → merge
```

---

## Agent Completion Criteria

각 에이전트는 아래 조건을 **모두 만족**해야 다음 단계로 핸드오프합니다.

### Planner

| 조건             | 검증 방법                           |
| ---------------- | ----------------------------------- |
| PRD 작성 완료    | `doc/pitches/` 또는 이슈에 PRD 존재 |
| 태스크 분해 완료 | 구체적인 태스크 목록 존재           |
| 기술 스펙 명시   | Frontend/Backend 요구사항 명확      |

### Frontend Architect

| 조건                 | 검증 방법                 |
| -------------------- | ------------------------- |
| 컴포넌트 구현 완료   | 해당 파일 존재            |
| TypeScript 에러 없음 | `npm run type-check` 통과 |
| 단위 테스트 통과     | `npm test` 통과           |
| Lint 통과            | `npm run lint` 통과       |

### Backend Architect

| 조건                | 검증 방법         |
| ------------------- | ----------------- |
| API 엔드포인트 구현 | 해당 파일 존재    |
| 타입 체크 통과      | `mypy` 통과       |
| 단위 테스트 통과    | `pytest` 통과     |
| Lint 통과           | `ruff check` 통과 |

### Integrator

| 조건             | 검증 방법                      |
| ---------------- | ------------------------------ |
| API 연동 완료    | Frontend에서 Backend 호출 성공 |
| 타입 일치        | Request/Response 스키마 일치   |
| 통합 테스트 통과 | 통합 테스트 실행 성공          |

### Tester

| 조건                 | 검증 방법          |
| -------------------- | ------------------ |
| 테스트 커버리지 충족 | 70% 이상           |
| 모든 테스트 통과     | CI 녹색            |
| E2E 테스트 통과      | 크리티컬 패스 검증 |

### Reviewer

| 조건           | 검증 방법          |
| -------------- | ------------------ |
| 코드 리뷰 완료 | 리뷰 코멘트 작성   |
| Blocker 없음   | Critical 이슈 없음 |
| 승인           | Approve 상태       |

### Wrapup

| 조건                 | 검증 방법               |
| -------------------- | ----------------------- |
| 문서 업데이트        | 관련 문서 최신화        |
| CHANGELOG 업데이트   | 변경 내역 기록          |
| Learning 추출 (선택) | `doc/learnings/`에 기록 |

### DevOps

| 조건             | 검증 방법                |
| ---------------- | ------------------------ |
| CI 설정 완료     | GitHub Actions 동작      |
| Docker 설정 완료 | `docker-compose up` 성공 |
| 환경 변수 문서화 | `.env.example` 최신화    |

---

## Commands

### `/start <track> <description>`

새 워크플로우 시작

```bash
/start major 새로운 GitHub 연동 추가
/start minor 검색 필터 기능
/start patch 검색 결과 정렬 버그 수정
```

**동작:**

1. Git worktree 생성 (`<track>/<slugified-description>`)
2. `workflow-state.md` 초기화
3. Track에 맞는 첫 에이전트 자동 호출

### `/status`

현재 워크플로우 상태 확인

```bash
/status                    # 전체 활성 워크플로우 상태
/status <workflow-id>      # 특정 워크플로우 상세 상태
```

### `/continue <workflow-id>`

중단된 워크플로우 재개

```bash
/continue wf-001
```

### `/ship`

commit → push → PR 생성

```bash
/ship                      # 현재 브랜치 ship
/ship --draft              # Draft PR로 생성
```

---

## Automatic Handoff Flow

### Major/Minor Track

```
┌─────────────────────────────────────────────────────────────────┐
│              /start major|minor <description>                    │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Git worktree 생성                                            │
│  2. workflow-state.md 초기화                                     │
│  3. Planner 에이전트 호출                                         │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Planner 완료 → Development Phase 진입                           │
│  major: [Frontend + Backend + DevOps] 병렬                       │
│  minor: [Frontend + Backend] 병렬                                │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Development 완료 → Integrator 자동 호출                          │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Integration 완료 → Tester 자동 호출                              │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Testing 완료 → Reviewer 자동 호출                                │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Review 승인 → Wrapup 자동 호출                                   │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Wrapup 완료 → /ship 제안                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Patch Track (간소화)

```
┌─────────────────────────────────────────────────────────────────┐
│                   /start patch <description>                     │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Git worktree 생성                                            │
│  2. workflow-state.md 초기화                                     │
│  3. Problem Solver 에이전트 호출                                  │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Problem Solver 완료 → Tester 자동 호출                           │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Testing 완료 → Reviewer 자동 호출                                │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Review 승인 → Wrapup 자동 호출                                   │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Wrapup 완료 → /ship 제안                                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Blocking & Resume

### 작업 중단 상황

- 외부 의존성 대기
- 사용자 승인 필요
- 에러 발생

### 중단 시 동작

1. `workflow-state.md`에 blocker 기록
2. 사용자에게 알림
3. `/continue` 명령으로 재개 가능

---

## Examples

### Major: 새 연동 추가

```bash
# 1. 워크플로우 시작
/start major GitHub 연동 추가

# → 자동으로:
#    - git worktree 생성 (major/github-integration)
#    - Planner → PRD 작성
#    - Frontend + Backend + DevOps 병렬 개발
#    - Integration → Testing → Review → Wrapup

# 2. 중간에 상태 확인
/status

# 3. 완료 후 ship
/ship
```

### Minor: 새 기능 추가

```bash
# 1. 워크플로우 시작
/start minor 검색 필터 기능

# → 자동으로:
#    - git worktree 생성 (minor/search-filter)
#    - Planner → PRD 작성
#    - Frontend + Backend 병렬 개발
#    - Integration → Testing → Review → Wrapup

# 2. 완료 후 ship
/ship
```

### Patch: 버그 수정

```bash
# 1. 워크플로우 시작
/start patch 검색 결과 정렬 버그 수정

# → 자동으로:
#    - git worktree 생성 (patch/fix-search-sorting)
#    - Problem Solver → 버그 분석 및 수정
#    - Tester → Review → Wrapup (간소화)

# 2. 완료 후 ship
/ship
```
