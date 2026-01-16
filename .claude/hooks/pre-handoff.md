# Pre Handoff Hook

다음 에이전트로 핸드오프하기 전 실행되는 훅입니다.

## Trigger

핸드오프 직전 (verify-completion 통과 후)

## Actions

```yaml
pre-handoff:
  - prepare-context # 다음 에이전트를 위한 컨텍스트 준비
  - update-shared-context # shared-context.md 업데이트
  - notify-next-agent # 다음 에이전트에게 필요한 정보 전달
```

## Context Preparation

### From Planner → Development

```markdown
## Handoff Context: Planner → Development

### PRD Summary

- Feature: <feature-name>
- User Stories: <link>

### Technical Requirements

- Frontend: <requirements>
- Backend: <requirements>
- DevOps: <requirements> (major only)

### Task Breakdown

- [ ] Frontend tasks
- [ ] Backend tasks
- [ ] DevOps tasks (major only)

### Acceptance Criteria

- <criteria list>
```

### From Development → Integrator

```markdown
## Handoff Context: Development → Integrator

### Completed Components

- Frontend: <component-list>
- Backend: <endpoint-list>

### API Contracts

- <endpoint>: <request/response schema>

### Integration Points

- <list of integration points>

### Known Issues

- <any known issues>
```

### From Integrator → Tester

```markdown
## Handoff Context: Integrator → Tester

### Integration Status

- All APIs connected: ✅
- Data flow verified: ✅

### Test Scenarios

- <list of scenarios to test>

### Edge Cases

- <edge cases to consider>
```

### From Reviewer → Wrapup

```markdown
## Handoff Context: Reviewer → Wrapup

### Review Summary

- Approved: ✅
- Comments addressed: <count>

### Documentation Needs

- <what needs to be documented>

### Changelog Entry

- <suggested changelog entry>
```

## Shared Context Update

`shared-context.md`에 현재 워크플로우 상태 요약 추가:

```markdown
# Shared Context

## Current Workflow: wf-20250111-001

### Summary

GitHub 연동 추가 - major track

### Recent Progress

- Planner: PRD 완료
- Frontend: OAuth UI 구현 완료
- Backend: GitHub API 클라이언트 구현 완료

### Key Decisions

- OAuth 방식: GitHub App 사용
- 데이터 저장: PostgreSQL + Redis 캐싱

### Blockers

- (없음)
```
