# /continue Command

중단된 워크플로우를 재개합니다.

## Usage

```
/continue <workflow-id>
```

## Arguments

| Argument      | Required | Description          |
| ------------- | -------- | -------------------- |
| `workflow-id` | Yes      | 재개할 워크플로우 ID |

## Examples

```bash
/continue wf-20250111-001
```

## Behavior

1. `doc/workflow-state.md`에서 워크플로우 상태 확인
2. 해당 worktree로 컨텍스트 전환
3. 마지막 에이전트/단계부터 작업 재개
4. `workflow-state.md` 상태를 `in_progress`로 업데이트

## Resumable States

다음 상태의 워크플로우만 재개 가능:

| Status             | Resumable | Action                   |
| ------------------ | --------- | ------------------------ |
| `blocked`          | ✅        | Blocker 해결 후 재개     |
| `waiting_approval` | ✅        | 승인 후 다음 단계 진행   |
| `in_progress`      | ⚠️        | 이미 진행 중 (경고 표시) |
| `completed`        | ❌        | 이미 완료됨 (에러)       |

## Output

### 성공 시

```
🔄 Resuming workflow: wf-20250111-001

Track:    major
Branch:   major/github-integration
Phase:    development
Agent:    Backend Architect

Switched to worktree: .worktrees/major-github-integration/

Continuing from: Backend Architect
Previous blocker: OAuth scope 확인 필요 (resolved)

→ Backend Architect 에이전트 호출 중...
```

### 실패 시

```
❌ Cannot resume workflow: wf-20250111-002

Reason: Workflow is already completed.
Use `/start` to create a new workflow.
```

## Notes

- Blocker가 있던 워크플로우는 blocker 해결 여부 확인 후 재개
- `waiting_approval` 상태는 사용자 승인 입력 요청
- 병렬 작업 중이던 경우, 미완료 에이전트부터 재개
