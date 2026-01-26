# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

멀티에이전트 워크플로우 템플릿 프로젝트입니다. 9개의 전문 에이전트(Planner, Frontend/Backend Architect, DevOps, Integrator, Problem Solver, Tester, Reviewer, Wrapup)가 자동 핸드오프를 통해 소프트웨어 개발 프로세스를 자동화합니다.

## Architecture

### Workflow Tracks

변경 범위에 따라 3가지 track 지원:
- **major**: 대규모 기능/아키텍처 변경 → Planner → [Frontend + Backend + DevOps] → Integrator → Tester → Reviewer → Wrapup
- **minor**: 새 기능/개선 → Planner → [Frontend + Backend] → Integrator → Tester → Reviewer → Wrapup
- **patch**: 버그 수정 → Problem Solver → Tester → Reviewer → Wrapup

### Tech Stack

**Frontend (Web)**
- Framework: Remix (SSR) 또는 React
- Styling: Tailwind CSS
- State: Zustand/Jotai
- Testing: Vitest + React Testing Library
- E2E: Playwright

**Frontend (Mobile)**
- Framework: React Native + Expo
- Routing: Expo Router
- Styling: NativeWind

**Backend**
- Framework: FastAPI (Python 3.11+)
- Database: PostgreSQL + SQLAlchemy/SQLModel
- Cache: Redis
- Task Queue: Celery 또는 ARQ
- Testing: pytest + pytest-asyncio

### Project Structure

```
.claude/
├── agents/           # 에이전트 정의
├── commands/         # 슬래시 커맨드
├── hooks/            # 핸드오프 전/후 훅
├── skills/           # 공유 스킬
└── shared-context.md # 공통 컨텍스트

docs/
├── templates/        # 문서 템플릿 (Pitch, ADR, Learning, Report)
├── guides/           # 가이드 문서
├── workflow-state.md # 현재 워크플로우 상태
├── api-spec.md       # API 스펙
└── design-system.md  # 디자인 시스템

frontend/app/         # Web frontend (Remix/React)
mobile/               # Mobile app (Expo)
backend/app/          # FastAPI backend
```

## Commands

### Workflow Commands

```bash
/start major 새로운 GitHub 연동 추가   # major 워크플로우 시작
/start minor 검색 필터 기능            # minor 워크플로우 시작
/start patch 버그 수정                 # patch 워크플로우 시작
/status                                # 현재 워크플로우 상태 확인
/continue <workflow-id>                # 중단된 워크플로우 재개
/ship                                  # commit → push → PR 생성
```

### Frontend Commands

```bash
npm run test                           # 단위 테스트
npm run test -- SearchBar.test.tsx     # 특정 파일 테스트
npm run test:watch                     # Watch 모드
npm run test:coverage                  # 커버리지 리포트
npm run test:e2e                       # E2E 테스트
npm run type-check                     # TypeScript 검사
npm run lint                           # Lint
```

### Backend Commands

```bash
pytest                                 # 전체 테스트
pytest tests/unit/                     # 단위 테스트만
pytest tests/integration/              # 통합 테스트만
pytest tests/unit/test_file.py::test_function  # 특정 테스트
pytest --cov=app --cov-report=html     # 커버리지
pytest -n auto                         # 병렬 실행
mypy app/                              # 타입 체크
ruff check .                           # Lint
alembic check                          # 마이그레이션 상태 확인
```

## Key References

- **디자인 시스템**: `docs/design-system.md` - shadcn/ui 기반 컬러, 타이포그래피, 스페이싱
- **API 스펙**: `docs/api-spec.md` - 공통 응답 형식, 에러 코드, 인증 방식
- **테스트 가이드**: `docs/guides/test-guide.md` - 테스트 전략, 커버리지 요구사항
- **워크플로우 가이드**: `docs/guides/workflow-guide.md` - 에이전트 완료 조건, 핸드오프 프로토콜

## Workflow State

워크플로우 상태는 `docs/workflow-state.md`에서 추적됩니다. 에이전트는 작업 시작/완료 시 이 파일을 업데이트해야 합니다.

## Code Conventions

### Frontend
- TypeScript strict mode (no `any`)
- 컴포넌트와 테스트 파일은 동일 위치 (`Component.tsx`, `Component.test.tsx`)
- WCAG 2.1 AA 접근성 준수
- Mobile-first 반응형 디자인

### Backend
- RESTful API 컨벤션
- async/await for I/O
- Repository pattern + Service layer
- 응답 형식: `{ success, data, error, meta }`

### Testing
- 테스트 커버리지: 단위 70% 이상, 통합 50% 이상, E2E 크리티컬 패스 100%
- 네이밍: `test_<function>_<scenario>_<expected>` (Python), describe/it 구조 (TypeScript)
- AAA 패턴 (Arrange, Act, Assert)

## Handoff Protocol

에이전트 간 인수인계 시 포함할 정보:
- Completed: 완료한 작업 목록
- Artifacts: 생성/수정한 파일 경로
- Context for Next Agent: 다음 에이전트가 알아야 할 정보
- Blockers: 발견된 이슈나 의존성

## Git 버전 관리

템플릿(kenny-startup)과 실제 프로젝트는 **독립적인 Git 저장소**로 관리합니다:

```
kenny-startup/           # 템플릿 repo
├── .gitignore           # 하위 프로젝트 폴더 제외
├── babo-diary/          # 프로젝트 repo (독립 git)
│   └── .git/
└── other-project/       # 다른 프로젝트 repo (독립 git)
    └── .git/
```

**커밋 규칙:**
- 템플릿 변경 → kenny-startup repo에 커밋
- 프로젝트 코드 변경 → 해당 프로젝트 폴더 내에서 커밋
- 프로젝트 폴더로 이동 후 `git` 명령 실행 (`cd babo-diary && git commit ...`)
