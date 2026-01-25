# {프로젝트명}

> **대상 에이전트**: 모든 에이전트
>
> 이 문서는 프로젝트의 전체 스펙을 정의합니다. 모든 에이전트는 이 문서를 기준으로 작업합니다.

## 메타데이터

- **작성일**: YYYY-MM-DD
- **상태**: Draft | In Progress | Completed
- **플랫폼**: Web | Mobile | Both

---

## 1. Overview

### 한 줄 요약

{프로젝트가 무엇인지 한 문장으로}

### 문제 정의

{어떤 문제를 해결하는가?}

### 솔루션

{어떻게 해결하는가?}

### 타겟 사용자

{누가 사용하는가?}

---

## 2. User Stories

> `AS A [역할] I WANT [기능] SO THAT [목적]`

### 핵심 스토리

1.
2.
3.

---

## 3. Features

### Must Have (MVP)

| ID | Feature | Description |
|----|---------|-------------|
| F1 |         |             |
| F2 |         |             |

### Nice to Have

| ID | Feature | Description |
|----|---------|-------------|
| F3 |         |             |

---

## 4. Tech Stack

### Frontend

| 항목 | 선택 | 비고 |
|------|------|------|
| Framework |  |  |
| Styling |  |  |
| State |  |  |
| Navigation |  |  |

### Backend

| 항목 | 선택 | 비고 |
|------|------|------|
| Runtime |  |  |
| Framework |  |  |
| Database |  |  |
| ORM |  |  |

### Infrastructure

| 항목 | 선택 | 비고 |
|------|------|------|
| Hosting |  |  |
| CI/CD |  |  |

---

## 5. Data Models

> 핵심 엔티티와 관계 정의

### Entities

```
User
├── id: string (PK)
├── email: string (unique)
├── name: string
└── createdAt: datetime

{Entity2}
├── id: string (PK)
├── userId: string (FK -> User)
└── ...
```

### Relationships

- User 1:N {Entity2}

---

## 6. API Contracts

> 주요 엔드포인트 정의

### Authentication

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | /auth/signup | 회원가입 | - |
| POST | /auth/login | 로그인 | - |

### {Resource}

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | /{resource} | 목록 조회 | Required |
| POST | /{resource} | 생성 | Required |

---

## 7. Screens

> 화면 목록과 주요 기능

### Screen Map

```
App
├── Auth
│   ├── Login
│   └── Signup
├── Main
│   ├── Home
│   └── ...
└── Settings
```

### Screen Details

| Screen | Route | Features |
|--------|-------|----------|
| Login | /login | 이메일/비번 입력, 소셜 로그인 |
| Home | / | ... |

---

## 8. External Integrations

| Service | Purpose | Auth Method |
|---------|---------|-------------|
|         |         |             |

---

## 9. Constraints

### 기술적 제약

-

### 비즈니스 제약

-

---

## 10. Milestones

### MVP

- [ ] F1:
- [ ] F2:

### v1.0

- [ ] F3:

---

## Open Questions

- [ ]
