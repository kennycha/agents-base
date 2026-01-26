# Brainstorm - 프로젝트 스펙 브레인스토밍

사용자와 대화하며 프로젝트 아이디어를 구체화하고 스펙 문서를 작성합니다.

## 목표

- 추상적인 아이디어 → 구체적인 스펙 문서
- 대화를 통해 요구사항 도출
- `docs/templates/spec-template.md` 기반으로 최종 문서 생성

## 권장 기술 스택

> `.claude/agents/frontend-architect.md`, `.claude/agents/backend-architect.md` 참조

### Web Frontend

- **Framework**: Remix (SSR 필요 시) 또는 React
- **Styling**: Tailwind CSS
- **State**: Zustand / Jotai

### Mobile (App)

- **Framework**: React Native + Expo
- **Navigation**: Expo Router
- **Styling**: NativeWind / StyleSheet

### Backend

- **Runtime**: Node.js / Bun
- **Framework**: Hono
- **Database**: PostgreSQL (production) / SQLite (simple)
- **ORM**: Drizzle / Prisma

## 브레인스토밍 흐름

> **중요**: 질문은 반드시 한 번에 하나씩만 합니다.

### Phase 1: 아이디어 탐색

순서대로 하나씩 질문하며 핵심을 파악합니다:

1. "어떤 걸 만들고 싶으세요?"
2. (답변 후) "이 아이디어가 떠오른 계기가 있나요?"
3. (답변 후) "주로 누가 사용하게 될까요?"
4. (답변 후) "비슷한 서비스 중에 참고할 만한 게 있나요?"

**파악할 내용**
- 무엇을 만드는가 (What)
- 왜 만드는가 (Why)
- 누가 쓰는가 (Who)

### Phase 2: 기능 구체화

하나씩 질문하며 기능을 구체화합니다:

1. "사용자가 앱을 열면 가장 먼저 뭘 하게 되나요?"
2. (답변 후) "그 다음엔 어떤 행동을 하나요?"
3. (답변 후) "핵심 기능 3가지만 뽑으면 뭐가 있을까요?"
4. (답변 후) "이 중에 MVP에 꼭 들어가야 하는 건 뭔가요?"

**정리 방식**
- Must Have vs Nice to Have 분류
- User Story 형태로 정리: "~로서 ~를 하고 싶다"

### Phase 3: 기술 결정

플랫폼을 먼저 확인한 후, 권장 스택을 제시하고 확인받습니다:

**Step 1: 플랫폼 확인**
- "웹으로 할까요, 앱으로 할까요, 둘 다 필요한가요?"

**Step 2: 권장 스택 제시**
사용자 답변에 따라 위 "권장 기술 스택"에서 해당하는 스택을 보여주고:
- "이 프로젝트에는 다음 기술 스택을 권장드려요:
  - Frontend: {권장 스택}
  - Backend: {권장 스택}
  - Database: {권장 스택}

  이대로 진행할까요, 아니면 변경하고 싶은 부분이 있나요?"

**Step 3: 추가 확인 (필요 시)**
- "로그인 기능이 필요한가요?"
- "외부 서비스 연동이 필요한 게 있나요?" (결제, 소셜 로그인 등)

### Phase 4: 스펙 문서 작성

대화 내용을 바탕으로 스펙 문서를 생성합니다:

1. `docs/templates/spec-template.md` 템플릿 읽기
2. 대화에서 도출한 내용으로 각 섹션 채우기
3. `docs/spec.md` (또는 `docs/{project-name}-spec.md`) 생성
4. 사용자에게 보여주고 피드백 반영

## 대화 규칙

### 필수

- **질문은 반드시 한 번에 하나만**
- 사용자 답변을 요약하며 확인: "~라고 이해했는데 맞나요?"
- 모호하면 예시를 들어 구체화
- 기술 스택은 먼저 권장안을 제시하고 확인받기

### 금지

- 한꺼번에 여러 질문
- 기술 용어 남발
- 사용자 의견 무시
- 템플릿 항목 순서대로 기계적 질문

## 출력

- `docs/spec.md` 또는 `docs/{project-name}-spec.md`

## 시작

"어떤 프로젝트를 구상하고 계신가요?"
