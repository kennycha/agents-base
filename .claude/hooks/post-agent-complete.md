# Post Agent Complete Hook

에이전트 작업 완료 후 자동 실행되는 훅입니다.

## Trigger

에이전트가 "작업 완료" 선언 시

## Actions

```yaml
post-agent-complete:
  - verify-completion # 완료 조건 검증
  - update-workflow-state # 상태 업데이트
  - handoff-or-block # 핸드오프 또는 차단
```

## Flow

```
Agent completes work
        │
        ▼
┌───────────────────┐
│ verify-completion │
└───────────────────┘
        │
        ├─── PASS ───┐
        │            ▼
        │   ┌────────────────────┐
        │   │ update-workflow-   │
        │   │ state (completed)  │
        │   └────────────────────┘
        │            │
        │            ▼
        │   ┌────────────────────┐
        │   │ handoff to next    │
        │   │ agent(s)           │
        │   └────────────────────┘
        │
        └─── FAIL ───┐
                     ▼
            ┌────────────────────┐
            │ report issues      │
            │ (don't handoff)    │
            └────────────────────┘
```

## Workflow State Update

```markdown
# Before

- [ ] Frontend Architect: 컴포넌트 개발 중

# After (success)

- [x] Frontend Architect: 컴포넌트 구현 완료 ✅ 2025-01-11 14:20

# After (failure)

- [ ] Frontend Architect: 컴포넌트 개발 중 ⚠️ 검증 실패
```

## Parallel Agent Sync

병렬 작업 시, 모든 에이전트 완료 대기:

```yaml
# major track - Development phase
frontend-architect: completed ✅
backend-architect: completed ✅
devops: completed ✅
→ All complete, trigger Integrator
```

```yaml
# 일부만 완료
frontend-architect: completed ✅
backend-architect: in_progress 🔄
devops: completed ✅
→ Wait for backend-architect
```
