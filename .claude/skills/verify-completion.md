# Verify Completion Skill

에이전트의 작업 완료 조건을 검증하는 스킬입니다.

## Purpose

- 에이전트별 완료 조건 체크
- 테스트/린트 실행 및 결과 확인
- 누락된 항목 리포트

## Usage

핸드오프 전 자동 호출되거나, 수동으로 검증 요청 시 사용

## Verification Matrix

### Frontend Architect

| Check      | Command              | Pass Criteria  |
| ---------- | -------------------- | -------------- |
| TypeScript | `npm run type-check` | Exit code 0    |
| Lint       | `npm run lint`       | Exit code 0    |
| Unit Tests | `npm test`           | All tests pass |
| Build      | `npm run build`      | Exit code 0    |

### Backend Architect

| Check      | Command         | Pass Criteria         |
| ---------- | --------------- | --------------------- |
| Type Check | `mypy app/`     | Exit code 0           |
| Lint       | `ruff check .`  | Exit code 0           |
| Unit Tests | `pytest`        | All tests pass        |
| Migrations | `alembic check` | No pending migrations |

### Integrator

| Check             | Command                     | Pass Criteria  |
| ----------------- | --------------------------- | -------------- |
| Integration Tests | `pytest tests/integration/` | All tests pass |
| API Contract      | Schema validation           | Types match    |

### Tester

| Check     | Command           | Pass Criteria       |
| --------- | ----------------- | ------------------- |
| Coverage  | `pytest --cov`    | >= 70%              |
| E2E Tests | `playwright test` | Critical paths pass |

### DevOps

| Check        | Command                | Pass Criteria    |
| ------------ | ---------------------- | ---------------- |
| Docker Build | `docker-compose build` | Exit code 0      |
| Docker Up    | `docker-compose up -d` | Services healthy |

## Output Format

### All Passed

```
✅ Verification Complete: Frontend Architect

All checks passed:
  ✅ TypeScript: No errors
  ✅ Lint: No issues
  ✅ Unit Tests: 42 passed
  ✅ Build: Success

Ready for handoff → Integrator
```

### Some Failed

```
❌ Verification Failed: Frontend Architect

Results:
  ✅ TypeScript: No errors
  ❌ Lint: 3 issues found
  ✅ Unit Tests: 42 passed
  ⚠️ Build: Warnings (non-blocking)

Issues:
  1. src/components/Search.tsx:15 - unused variable
  2. src/components/Search.tsx:23 - missing return type
  3. src/hooks/useSearch.ts:8 - prefer const

Please fix issues before handoff.
```

## Auto-fix Option

일부 이슈는 자동 수정 가능:

```bash
# Lint auto-fix
npm run lint -- --fix
ruff check . --fix

# Format
npm run format
ruff format .
```
