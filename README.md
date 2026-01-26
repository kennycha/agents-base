# Kenny Startup

Claude Code 멀티에이전트 워크플로우 템플릿입니다.

## Getting Started

1. root의 `SPEC.md` 파일에 프로젝트 요구사항을 작성합니다.
2. `/init` 명령어를 실행하여 `CLAUDE.md` 파일을 생성합니다.

## 개요

이 프로젝트는 소프트웨어 개발 프로세스를 자동화하는 멀티에이전트 시스템을 제공합니다. 각 에이전트는 특정 역할을 담당하며, 작업 완료 시 자동으로 다음 에이전트에게 핸드오프합니다.

## 에이전트 구성

| 에이전트           | 역할                                 |
| ------------------ | ------------------------------------ |
| Planner            | 요구사항 분석, PRD 작성, 태스크 분해 |
| Frontend Architect | UI 컴포넌트 설계 및 구현             |
| Backend Architect  | API 설계 및 구현                     |
| DevOps             | CI/CD, 인프라 설정                   |
| Integrator         | Frontend-Backend 연동                |
| Problem Solver     | 버그 분석 및 수정 (patch track)      |
| Tester             | 테스트 작성 및 실행                  |
| Reviewer           | 코드 리뷰                            |
| Wrapup             | 문서화, CHANGELOG 업데이트           |

## 워크플로우 Track

변경 범위에 따라 3가지 track을 지원합니다:

```
major:  Planner → [Frontend + Backend + DevOps] → Integrator → Tester → Reviewer → Wrapup
minor:  Planner → [Frontend + Backend]          → Integrator → Tester → Reviewer → Wrapup
patch:  Problem Solver →                                       Tester → Reviewer → Wrapup
```

## 사용법

### 워크플로우 시작

```bash
/start major 새로운 GitHub 연동 추가
/start minor 검색 필터 기능
/start patch 검색 결과 정렬 버그 수정
```

### 상태 확인

```bash
/status
```

### 중단된 워크플로우 재개

```bash
/continue <workflow-id>
```

### PR 생성

```bash
/ship
```

## 프로젝트 구조

```
.claude/
├── agents/           # 에이전트 정의
├── commands/         # 슬래시 커맨드 (/start, /status, /continue, /ship)
├── hooks/            # 핸드오프 전/후 훅
├── skills/           # 공유 스킬
└── shared-context.md # 공통 컨텍스트

doc/
├── templates/        # 문서 템플릿 (Pitch, ADR, Learning, Report)
├── guides/           # 가이드 문서
├── workflow-state.md # 현재 워크플로우 상태
└── ...
```

## 핵심 원칙

1. **Git Worktree 기반 병렬 작업** - 여러 에이전트가 동시에 작업 가능
2. **상태 기반 워크플로우** - `workflow-state.md`로 현재 상태 추적
3. **자동 핸드오프** - 작업 완료 조건 충족 시 다음 단계 자동 진행
4. **최소 개입** - 사용자는 시작과 승인만, 중간 과정은 자동화

## 커스터마이징

이 템플릿을 기반으로 자신의 프로젝트에 맞게 수정할 수 있습니다:

1. `.claude/agents/` - 에이전트 역할 및 기술 스택 수정
2. `doc/templates/` - 문서 템플릿 커스터마이징
3. `.claude/commands/` - 커맨드 동작 수정

## 버전 관리

각 프로젝트는 독립적인 Git 저장소로 관리합니다:

```
kenny-startup/           # 템플릿 repo (워크플로우, 에이전트 정의)
├── .gitignore           # 하위 프로젝트 폴더 제외
├── babo-diary/          # 프로젝트 repo (독립 git)
│   └── .git/
└── other-project/       # 다른 프로젝트 repo (독립 git)
    └── .git/
```

- 템플릿(kenny-startup)과 실제 프로젝트는 분리하여 관리
- 하위 프로젝트 폴더는 `.gitignore`에 추가
- 각 프로젝트 내에서 `git init`으로 별도 저장소 생성
