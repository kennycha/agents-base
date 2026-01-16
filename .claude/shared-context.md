# Shared Context

> 모든 에이전트가 공통으로 참조하는 런타임 정보입니다.
> 프로젝트 개요는 `CLAUDE.md`를 참조하세요.

## Templates

| 템플릿   | 경로                                 | 대상 에이전트 | 용도               |
| -------- | ------------------------------------ | ------------- | ------------------ |
| Pitch    | `doc/templates/pitch-template.md`    | Planner       | 기능 제안서 작성   |
| ADR      | `doc/templates/adr-template.md`      | Architects    | 기술 의사결정 기록 |
| Learning | `doc/templates/learning-template.md` | Wrapup        | 교훈 기록          |
| Report   | `doc/templates/report-template.md`   | Wrapup        | 워크플로우 보고서  |

## Key Paths

| 용도            | 경로                                  |
| --------------- | ------------------------------------- |
| 워크플로우 상태 | `.claude/workflow-state.md`           |
| Pitch 문서      | `doc/pitches/<workflow-id>-<slug>.md` |
| Learning 문서   | `doc/learnings/<date>-<topic>.md`     |
| ADR 문서        | `doc/adr/ADR-<number>-<slug>.md`      |

## Handoff Protocol

에이전트 간 인수인계 시 다음 정보를 포함:

```markdown
## Handoff: [From Agent] → [To Agent]

### Completed

- 완료한 작업 목록

### Artifacts

- 생성/수정한 파일 경로

### Context for Next Agent

- 다음 에이전트가 알아야 할 정보

### Blockers (if any)

- 발견된 이슈나 의존성
```

## Conventions

### 파일 네이밍

- Pitch: `<workflow-id>-<slug>.md` (예: `WF-001-github-integration.md`)
- Learning: `<YYYY-MM-DD>-<topic>.md` (예: `2025-01-11-oauth-refresh.md`)
- ADR: `ADR-<NNN>-<slug>.md` (예: `ADR-001-database-choice.md`)

### Workflow ID 형식

- `WF-<NNN>` (예: `WF-001`, `WF-042`)
