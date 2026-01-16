# API Specification

> **관리 에이전트**: Wrapup (엔드포인트 추가 시 업데이트)
>
> **참조 에이전트**: Backend Architect (설계 시), Integrator (연동 시)

## Overview

- **Base URL**: `/api/v1`
- **Protocol**: HTTPS
- **Format**: JSON
- **Encoding**: UTF-8

## Authentication

### 방식: Bearer Token (JWT)

```
Authorization: Bearer <access_token>
```

### Token 구조

| Field   | Description                |
| ------- | -------------------------- |
| `sub`   | User ID                    |
| `exp`   | 만료 시간 (Unix timestamp) |
| `iat`   | 발급 시간                  |
| `scope` | 권한 범위                  |

### Token 갱신

- Access Token: 1시간 유효
- Refresh Token: 7일 유효
- 만료 전 `/auth/refresh` 호출로 갱신

## Common Response Format

### Success Response

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

### Error Response

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": { ... }
  }
}
```

## Error Codes

### HTTP Status Codes

| Code | Meaning               | Usage                |
| ---- | --------------------- | -------------------- |
| 200  | OK                    | 성공                 |
| 201  | Created               | 리소스 생성 성공     |
| 204  | No Content            | 삭제 성공            |
| 400  | Bad Request           | 잘못된 요청 파라미터 |
| 401  | Unauthorized          | 인증 필요            |
| 403  | Forbidden             | 권한 없음            |
| 404  | Not Found             | 리소스 없음          |
| 409  | Conflict              | 리소스 충돌          |
| 422  | Unprocessable Entity  | 유효성 검증 실패     |
| 429  | Too Many Requests     | Rate limit 초과      |
| 500  | Internal Server Error | 서버 오류            |

### Application Error Codes

| Code                    | HTTP Status | Description             |
| ----------------------- | ----------- | ----------------------- |
| `AUTH_TOKEN_EXPIRED`    | 401         | 토큰 만료               |
| `AUTH_TOKEN_INVALID`    | 401         | 유효하지 않은 토큰      |
| `AUTH_REFRESH_REQUIRED` | 401         | 토큰 갱신 필요          |
| `RESOURCE_NOT_FOUND`    | 404         | 리소스를 찾을 수 없음   |
| `VALIDATION_ERROR`      | 422         | 입력값 유효성 검증 실패 |
| `INTEGRATION_ERROR`     | 502         | 외부 서비스 연동 오류   |
| `RATE_LIMIT_EXCEEDED`   | 429         | 요청 한도 초과          |

## Rate Limiting

| Tier    | Limit        | Window   |
| ------- | ------------ | -------- |
| Default | 100 requests | 1 minute |
| Search  | 30 requests  | 1 minute |
| Sync    | 10 requests  | 1 minute |

### Rate Limit Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704931200
```

## Pagination

### Request Parameters

| Parameter  | Type    | Default | Description                 |
| ---------- | ------- | ------- | --------------------------- |
| `page`     | integer | 1       | 페이지 번호                 |
| `per_page` | integer | 20      | 페이지당 항목 수 (max: 100) |

### Response Meta

```json
{
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

## Common Headers

### Request Headers

| Header          | Required | Description                           |
| --------------- | -------- | ------------------------------------- |
| `Authorization` | Yes\*    | Bearer token (\*인증 필요 엔드포인트) |
| `Content-Type`  | Yes      | `application/json`                    |
| `Accept`        | No       | `application/json`                    |
| `X-Request-ID`  | No       | 요청 추적용 UUID                      |

### Response Headers

| Header          | Description     |
| --------------- | --------------- |
| `X-Request-ID`  | 요청 추적 ID    |
| `X-RateLimit-*` | Rate limit 정보 |

---

## Endpoints

> 아래 엔드포인트 목록은 개발 진행에 따라 Wrapup 에이전트가 업데이트합니다.

### Auth

| Method | Endpoint | Description | Status |
| ------ | -------- | ----------- | ------ |
|        |          |             |        |

### Users

| Method | Endpoint | Description | Status |
| ------ | -------- | ----------- | ------ |
|        |          |             |        |

### Search

| Method | Endpoint | Description | Status |
| ------ | -------- | ----------- | ------ |
|        |          |             |        |

### Integrations

| Method | Endpoint | Description | Status |
| ------ | -------- | ----------- | ------ |
|        |          |             |        |

### Webhooks

| Method | Endpoint | Description | Status |
| ------ | -------- | ----------- | ------ |
|        |          |             |        |

---

## Endpoint Detail Template

> 새 엔드포인트 추가 시 아래 형식을 따릅니다.

```markdown
### `METHOD /api/v1/path`

**Description**: 엔드포인트 설명

**Authentication**: Required / Optional / None

**Request**

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
|           |      |          |             |

**Request Body**
\`\`\`json
{
"field": "value"
}
\`\`\`

**Response**
\`\`\`json
{
"success": true,
"data": { ... }
}
\`\`\`

**Errors**
| Code | Description |
|------|-------------|
| | |
```
