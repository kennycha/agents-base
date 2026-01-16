# /start Command

새 워크플로우를 시작합니다.

## Usage

```
/start <track> <description>
```

## Arguments

| Argument      | Required | Description                      |
| ------------- | -------- | -------------------------------- |
| `track`       | Yes      | `major`, `minor`, or `patch`     |
| `description` | Yes      | 워크플로우 설명 (공백 포함 가능) |

## Examples

```bash
/start major GitHub 연동 추가
/start minor 검색 필터 기능
/start patch 검색 결과 정렬 버그 수정
```

## Behavior

1. **Git Worktree 생성**

   - 브랜치명: `<track>/<slugified-description>`
   - 위치: `.worktrees/<track>-<slug>/`

2. **workflow-state.md 초기화**

   - 새 워크플로우 엔트리 추가
   - Track, Branch, Phase, Status 기록

3. **첫 에이전트 호출**
   - `major`/`minor`: Planner 에이전트 호출
   - `patch`: Problem Solver 에이전트 호출

## Track별 에이전트 플로우

```
major:  Planner → [Frontend + Backend + DevOps] → Integrator → Tester → Reviewer → Wrapup
minor:  Planner → [Frontend + Backend]          → Integrator → Tester → Reviewer → Wrapup
patch:  Problem Solver →                                       Tester → Reviewer → Wrapup
```

## Workflow State Entry

생성되는 상태 엔트리:

```markdown
### wf-<timestamp>

- **Track**: <track>
- **Branch**: <track>/<slug>
- **Description**: <description>
- **Phase**: planning (major/minor) | development (patch)
- **Current Agent**: Planner (major/minor) | Problem Solver (patch)
- **Status**: in_progress
- **Started**: <current-datetime>
- **Last Updated**: <current-datetime>

#### Progress

- [ ] ... (track에 맞는 에이전트 목록)

#### Blockers

- (없음)

#### Notes

-
```
