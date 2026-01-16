# /status Command

현재 워크플로우 상태를 확인합니다.

## Usage

```
/status [workflow-id]
```

## Arguments

| Argument      | Required | Description                            |
| ------------- | -------- | -------------------------------------- |
| `workflow-id` | No       | 특정 워크플로우 ID (생략 시 전체 상태) |

## Examples

```bash
/status                    # 전체 활성 워크플로우 상태
/status wf-20250111-001    # 특정 워크플로우 상세 상태
```

## Behavior

1. `doc/workflow-state.md` 파일 읽기
2. 활성 워크플로우 파싱
3. 상태 요약 출력

## Output Format

### 전체 상태 (`/status`)

```
📊 Active Workflows

┌─────────────────┬─────────┬─────────────┬──────────────┬─────────────┐
│ ID              │ Track   │ Phase       │ Agent        │ Status      │
├─────────────────┼─────────┼─────────────┼──────────────┼─────────────┤
│ wf-20250111-001 │ major   │ development │ Backend      │ in_progress │
│ wf-20250111-002 │ patch   │ testing     │ Tester       │ in_progress │
└─────────────────┴─────────┴─────────────┴──────────────┴─────────────┘
```

### 특정 워크플로우 상태 (`/status <id>`)

```
📋 Workflow: wf-20250111-001

Track:       major
Branch:      major/github-integration
Description: GitHub 연동 추가
Phase:       development
Status:      in_progress
Started:     2025-01-11 10:30
Updated:     2025-01-11 14:20

Progress:
  ✅ Planner: 요구사항 분석 완료
  🔄 Frontend Architect: 컴포넌트 개발 중
  🔄 Backend Architect: API 개발 중
  ⏳ DevOps: 대기
  ⏳ Integrator: 대기
  ⏳ Tester: 대기
  ⏳ Reviewer: 대기
  ⏳ Wrapup: 대기

Blockers: (없음)

Notes:
  - OAuth 스코프 확인 필요
```

## Status Icons

| Icon | Meaning   |
| ---- | --------- |
| ✅   | 완료      |
| 🔄   | 진행 중   |
| ⏳   | 대기      |
| 🚫   | 차단됨    |
| ⚠️   | 승인 대기 |
