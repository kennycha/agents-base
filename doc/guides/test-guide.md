# Test Guide

## Overview

프로젝트의 테스트 전략과 실행 방법을 설명합니다.
**테스트 피라미드** 원칙에 따라 단위 테스트를 기반으로 하고, 통합/E2E 테스트로 보완합니다.

---

## Testing Stack

| Layer    | Frontend                       | Backend                 |
| -------- | ------------------------------ | ----------------------- |
| Unit     | Vitest + React Testing Library | pytest + pytest-asyncio |
| API      | -                              | httpx + pytest          |
| E2E      | Playwright                     | -                       |
| Coverage | Istanbul (c8)                  | coverage.py             |
| Mocking  | msw (Mock Service Worker)      | pytest-mock, respx      |

---

## Directory Structure

```
project/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── SearchBar/
│   │   │       ├── SearchBar.tsx
│   │   │       └── SearchBar.test.tsx    # 컴포넌트와 동일 위치
│   │   └── hooks/
│   │       └── useSearch.test.ts
│   └── tests/
│       └── e2e/                          # E2E 테스트
│           └── search.spec.ts
│
├── backend/
│   ├── app/
│   │   └── ...
│   └── tests/
│       ├── unit/                         # 단위 테스트
│       │   └── test_search_parser.py
│       ├── integration/                  # 통합 테스트
│       │   └── test_search_api.py
│       └── conftest.py                   # pytest fixtures
```

---

## Test Pyramid

```
        /\
       /  \     E2E Tests (few, ~10%)
      /----\    - Critical user journeys
     /      \   - Cross-service flows
    /--------\  Integration Tests (some, ~20%)
   /          \ - API endpoints
  /            \- Database operations
 /--------------\ Unit Tests (many, ~70%)
                  - Functions, hooks, components
                  - Business logic, utilities
```

---

## Running Tests

### Frontend

```bash
# 단위 테스트 실행
npm run test

# 특정 파일만 실행
npm run test -- SearchBar.test.tsx

# Watch 모드
npm run test:watch

# 커버리지 리포트
npm run test:coverage

# E2E 테스트
npm run test:e2e

# E2E 테스트 (UI 모드)
npm run test:e2e:ui
```

### Backend

```bash
# 전체 테스트 실행
pytest

# 단위 테스트만
pytest tests/unit/

# 통합 테스트만
pytest tests/integration/

# 특정 테스트 파일
pytest tests/unit/test_search_parser.py

# 특정 테스트 함수
pytest tests/unit/test_search_parser.py::test_parse_query

# 커버리지 리포트
pytest --cov=app --cov-report=html

# 병렬 실행
pytest -n auto
```

---

## Coverage Requirements

| Category          | Minimum | Target | Blocker |
| ----------------- | ------- | ------ | ------- |
| Unit Tests        | 70%     | 85%    | < 60%   |
| Integration Tests | 50%     | 70%    | < 40%   |
| E2E Critical Path | 100%    | 100%   | < 100%  |

> **Blocker**: 해당 수치 미만 시 PR merge 불가

---

## Writing Tests

### Naming Convention

```python
# Backend: test_<function>_<scenario>_<expected>
def test_parse_query_with_source_filter_returns_filtered_query():
    ...

def test_search_empty_query_returns_validation_error():
    ...
```

```typescript
// Frontend: describe → it/test 구조
describe("SearchBar", () => {
  it("calls onSearch with trimmed query when submitted", () => {
    ...
  });

  it("shows loading spinner while searching", () => {
    ...
  });
});
```

### Test Structure (AAA Pattern)

```python
def test_search_returns_matching_results():
    # Arrange
    index = create_test_index(["meeting notes", "project plan"])

    # Act
    results = search(index, "meeting")

    # Assert
    assert len(results) == 1
    assert results[0].title == "meeting notes"
```

```typescript
test("SearchBar submits query on enter key", async () => {
  // Arrange
  const onSearch = vi.fn();
  render(<SearchBar onSearch={onSearch} />);

  // Act
  await userEvent.type(screen.getByRole("textbox"), "test{enter}");

  // Assert
  expect(onSearch).toHaveBeenCalledWith("test");
});
```

---

## Unit Test Examples

### Frontend - Component Test

```typescript
// SearchBar.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { SearchBar } from "./SearchBar";

describe("SearchBar", () => {
  it("renders input and button", () => {
    render(<SearchBar onSearch={vi.fn()} />);

    expect(screen.getByRole("textbox")).toBeInTheDocument();
    expect(screen.getByRole("button", { name: /search/i })).toBeInTheDocument();
  });

  it("calls onSearch with query when form is submitted", async () => {
    const onSearch = vi.fn();
    render(<SearchBar onSearch={onSearch} />);

    await userEvent.type(screen.getByRole("textbox"), "quarterly report");
    await userEvent.click(screen.getByRole("button", { name: /search/i }));

    expect(onSearch).toHaveBeenCalledWith("quarterly report");
  });

  it("disables button when input is empty", () => {
    render(<SearchBar onSearch={vi.fn()} />);

    expect(screen.getByRole("button", { name: /search/i })).toBeDisabled();
  });
});
```

### Frontend - Hook Test

```typescript
// useSearch.test.ts
import { renderHook, waitFor } from "@testing-library/react";
import { useSearch } from "./useSearch";

describe("useSearch", () => {
  it("returns initial empty state", () => {
    const { result } = renderHook(() => useSearch());

    expect(result.current.results).toEqual([]);
    expect(result.current.isLoading).toBe(false);
  });

  it("fetches results when search is called", async () => {
    const { result } = renderHook(() => useSearch());

    result.current.search("test query");

    await waitFor(() => {
      expect(result.current.results).toHaveLength(2);
    });
  });
});
```

### Backend - Unit Test

```python
# test_search_parser.py
import pytest
from app.search.parser import parse_query, QuerySyntaxError

class TestParseQuery:
    def test_simple_text_query(self):
        query = parse_query("meeting notes")

        assert query.text == "meeting notes"
        assert query.filters == {}

    def test_query_with_source_filter(self):
        query = parse_query("source:slack project update")

        assert query.text == "project update"
        assert query.filters["source"] == "slack"

    def test_query_with_multiple_filters(self):
        query = parse_query("source:notion type:doc quarterly")

        assert query.text == "quarterly"
        assert query.filters["source"] == "notion"
        assert query.filters["type"] == "doc"

    def test_invalid_filter_raises_error(self):
        with pytest.raises(QuerySyntaxError):
            parse_query("invalid::filter")
```

---

## Integration Test Examples

### Backend - API Test

```python
# test_search_api.py
import pytest
from httpx import AsyncClient

@pytest.mark.asyncio
async def test_search_returns_results(client: AsyncClient, seed_documents):
    response = await client.get(
        "/api/v1/search",
        params={"q": "meeting notes"}
    )

    assert response.status_code == 200
    data = response.json()
    assert "results" in data
    assert len(data["results"]) > 0

@pytest.mark.asyncio
async def test_search_empty_query_returns_400(client: AsyncClient):
    response = await client.get("/api/v1/search", params={"q": ""})

    assert response.status_code == 400
    assert "query" in response.json()["detail"].lower()

@pytest.mark.asyncio
async def test_search_with_source_filter(client: AsyncClient, seed_documents):
    response = await client.get(
        "/api/v1/search",
        params={"q": "update", "source": "slack"}
    )

    assert response.status_code == 200
    results = response.json()["results"]
    assert all(r["source"] == "slack" for r in results)
```

### Fixtures (conftest.py)

```python
# tests/conftest.py
import pytest
from httpx import AsyncClient
from app.main import app
from app.database import get_db, Base, engine

@pytest.fixture
async def client():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac

@pytest.fixture(autouse=True)
async def setup_database():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)

@pytest.fixture
async def seed_documents(session):
    documents = [
        Document(title="Meeting Notes", source="notion", content="..."),
        Document(title="Project Update", source="slack", content="..."),
    ]
    session.add_all(documents)
    await session.commit()
    return documents
```

---

## E2E Test Examples

### Playwright

```typescript
// tests/e2e/search.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Search Feature", () => {
  test("user can search and view results", async ({ page }) => {
    await page.goto("/");

    // 검색 실행
    await page.fill('[data-testid="search-input"]', "quarterly review");
    await page.click('[data-testid="search-button"]');

    // 결과 확인
    await expect(page.locator('[data-testid="result-card"]')).toHaveCount(3);
  });

  test("search shows empty state when no results", async ({ page }) => {
    await page.goto("/");

    await page.fill('[data-testid="search-input"]', "xyznonexistent123");
    await page.click('[data-testid="search-button"]');

    await expect(page.locator('[data-testid="empty-state"]')).toBeVisible();
    await expect(page.locator('[data-testid="empty-state"]')).toContainText(
      "No results found"
    );
  });

  test("user can filter results by source", async ({ page }) => {
    await page.goto("/");

    await page.fill('[data-testid="search-input"]', "project");
    await page.click('[data-testid="search-button"]');

    // 필터 적용
    await page.click('[data-testid="filter-source-slack"]');

    // 필터된 결과 확인
    const results = page.locator('[data-testid="result-card"]');
    for (const result of await results.all()) {
      await expect(result.locator('[data-testid="source-badge"]')).toHaveText(
        "Slack"
      );
    }
  });
});
```

---

## Mocking

### Frontend - MSW (Mock Service Worker)

```typescript
// mocks/handlers.ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/v1/search", ({ request }) => {
    const url = new URL(request.url);
    const query = url.searchParams.get("q");

    if (!query) {
      return HttpResponse.json(
        { detail: "Query is required" },
        { status: 400 }
      );
    }

    return HttpResponse.json({
      results: [
        { id: "1", title: "Mock Result 1", source: "slack" },
        { id: "2", title: "Mock Result 2", source: "notion" },
      ],
    });
  }),
];
```

### Backend - pytest-mock

```python
# test_slack_service.py
async def test_fetch_messages_handles_rate_limit(mocker):
    mock_client = mocker.patch("app.integrations.slack.client")
    mock_client.conversations_history.side_effect = SlackApiError(
        message="rate_limited",
        response={"headers": {"Retry-After": "30"}}
    )

    service = SlackService()

    with pytest.raises(RateLimitError) as exc_info:
        await service.fetch_messages("C123")

    assert exc_info.value.retry_after == 30
```

---

## Test Data Factory

### Frontend

```typescript
// tests/factories/document.ts
import { faker } from "@faker-js/faker";
import type { Document } from "@/types";

export function createDocument(overrides: Partial<Document> = {}): Document {
  return {
    id: faker.string.uuid(),
    title: faker.lorem.sentence(),
    content: faker.lorem.paragraphs(2),
    source: faker.helpers.arrayElement(["slack", "notion", "github"]),
    createdAt: faker.date.recent().toISOString(),
    ...overrides,
  };
}

export function createDocuments(count: number): Document[] {
  return Array.from({ length: count }, () => createDocument());
}
```

### Backend

```python
# tests/factories.py
from factory import Factory, Faker, LazyAttribute
from app.models import Document

class DocumentFactory(Factory):
    class Meta:
        model = Document

    id = Faker("uuid4")
    title = Faker("sentence")
    content = Faker("paragraphs", nb=2)
    source = Faker("random_element", elements=["slack", "notion", "github"])
    created_at = Faker("date_time_this_month")
```

---

## Best Practices

### Do's

- **Test behavior, not implementation** - 내부 구현이 아닌 외부 동작 검증
- **Use meaningful test names** - 시나리오와 기대 결과를 명확히
- **Keep tests independent** - 테스트 간 의존성 제거
- **Mock external dependencies** - 외부 API, DB는 mock 처리
- **Use factories for test data** - 일관된 테스트 데이터 생성

### Don'ts

- **Don't test framework code** - React, FastAPI 자체 동작 테스트 불필요
- **Don't test private methods** - public API를 통해 간접 테스트
- **Don't ignore flaky tests** - 불안정한 테스트는 즉시 수정
- **Don't write too specific assertions** - 과도하게 구체적인 검증 지양

---

## CI Integration

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: npm ci
      - run: npm run test:coverage
      - uses: codecov/codecov-action@v4

  backend-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: pytest --cov=app --cov-report=xml
      - uses: codecov/codecov-action@v4

  e2e-test:
    runs-on: ubuntu-latest
    needs: [frontend-test, backend-test]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
```

---

## Debugging Tests

### Frontend

```bash
# 단일 테스트 디버깅
npm run test -- --reporter=verbose SearchBar.test.tsx

# Browser에서 테스트 실행
npm run test:ui
```

### Backend

```bash
# 실패한 테스트만 재실행
pytest --lf

# 자세한 출력
pytest -vvv

# pdb로 디버깅
pytest --pdb

# 특정 테스트에서 중단점
pytest -k "test_search" --pdb-trace
```

### Playwright

```bash
# UI 모드로 실행
npx playwright test --ui

# 특정 테스트 디버깅
npx playwright test search.spec.ts --debug

# Trace viewer
npx playwright show-trace trace.zip
```

---

## Troubleshooting

### 자주 발생하는 문제

| 문제                 | 원인                 | 해결                        |
| -------------------- | -------------------- | --------------------------- |
| `act()` 경고         | 비동기 상태 업데이트 | `waitFor()` 사용            |
| 테스트 간 상태 오염  | 전역 상태 미정리     | `beforeEach`에서 초기화     |
| Flaky E2E 테스트     | Race condition       | 적절한 wait 추가            |
| Mock이 작동하지 않음 | 잘못된 import 경로   | 모듈 경로 확인              |
| 느린 테스트          | 불필요한 렌더링/쿼리 | 테스트 범위 축소, 병렬 실행 |

---

## Related Documents

- [Workflow Guide](./workflow-guide.md) - 전체 워크플로우에서 테스트 위치
- [Tester Agent](../../.claude/agents/tester.md) - Tester 에이전트 역할
- [API Spec](../api-spec.md) - API 스펙 기반 테스트 작성
