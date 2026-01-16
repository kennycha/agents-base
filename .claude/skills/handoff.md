# Handoff Skill

에이전트 간 작업 인계를 처리하는 스킬입니다.

## Purpose

- 현재 에이전트의 완료 조건 검증
- 다음 에이전트 결정 및 호출
- `workflow-state.md` 상태 업데이트

## Trigger

에이전트가 작업 완료를 선언할 때 자동 호출

## Logic

```python
def handoff(current_agent: str, workflow_id: str):
    # 1. 완료 조건 검증
    if not verify_completion_criteria(current_agent):
        return block(reason="완료 조건 미충족")

    # 2. workflow-state.md 업데이트
    update_workflow_state(workflow_id, current_agent, status="completed")

    # 3. 다음 에이전트 결정
    next_agents = get_next_agents(current_agent, track)

    # 4. 다음 에이전트 호출
    if len(next_agents) == 1:
        invoke_agent(next_agents[0])
    elif len(next_agents) > 1:
        invoke_agents_parallel(next_agents)
    else:
        suggest_ship()
```

## Agent Flow Map

```yaml
major:
  planner:
    next: [frontend-architect, backend-architect, devops]
    parallel: true
  frontend-architect:
    next: integrator
    wait_for: [backend-architect, devops]
  backend-architect:
    next: integrator
    wait_for: [frontend-architect, devops]
  devops:
    next: integrator
    wait_for: [frontend-architect, backend-architect]
  integrator:
    next: tester
  tester:
    next: reviewer
  reviewer:
    next: wrapup
  wrapup:
    next: null # suggest /ship

minor:
  planner:
    next: [frontend-architect, backend-architect]
    parallel: true
  frontend-architect:
    next: integrator
    wait_for: [backend-architect]
  backend-architect:
    next: integrator
    wait_for: [frontend-architect]
  integrator:
    next: tester
  tester:
    next: reviewer
  reviewer:
    next: wrapup
  wrapup:
    next: null

patch:
  problem-solver:
    next: tester
  tester:
    next: reviewer
  reviewer:
    next: wrapup
  wrapup:
    next: null
```

## Completion Criteria Check

각 에이전트별 완료 조건은 `workflow-guide.md`의 "Agent Completion Criteria" 섹션 참조

## State Update Format

```markdown
#### Progress

- [x] Planner: 요구사항 분석 완료 ✅ 2025-01-11 10:30
- [x] Frontend Architect: 컴포넌트 구현 완료 ✅ 2025-01-11 14:20
- [ ] Backend Architect: API 구현 중...
```
