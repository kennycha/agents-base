# /ship Command

현재 워크플로우를 commit, push하고 PR을 생성합니다.

## Usage

```
/ship [options]
```

## Options

| Option    | Description         |
| --------- | ------------------- |
| `--draft` | Draft PR로 생성     |
| `--no-pr` | PR 생성 없이 push만 |

## Examples

```bash
/ship                # commit + push + PR 생성
/ship --draft        # commit + push + Draft PR 생성
/ship --no-pr        # commit + push만 (PR 생성 안함)
```

## Behavior

### 1. Pre-flight Check

```
✅ All tests passing
✅ No lint errors
✅ workflow-state.md is up to date
✅ CHANGELOG.md updated
```

### 2. Git Operations

```bash
# Staged changes 확인
git status

# Commit
git commit -m "<track>(<scope>): <description>

<detailed changes>

Workflow: <workflow-id>
Co-Authored-By: Claude <noreply@anthropic.com>"

# Push
git push -u origin <branch>
```

### 3. PR Creation

```bash
gh pr create \
  --title "<track>(<scope>): <description>" \
  --body "<PR template>" \
  --base main
```

## Commit Message Format

```
<track>(<scope>): <short description>

<body - detailed changes>

Workflow: <workflow-id>
Co-Authored-By: Claude <noreply@anthropic.com>
```

### Examples

```
major(integration): GitHub 연동 추가

- GitHub OAuth 연동 구현
- Repository, Issue, PR 데이터 수집
- 실시간 웹훅 처리

Workflow: wf-20250111-001
Co-Authored-By: Claude <noreply@anthropic.com>
```

```
patch(search): 검색 결과 정렬 버그 수정

- 날짜 정렬 로직 수정
- null 값 처리 추가

Workflow: wf-20250111-002
Co-Authored-By: Claude <noreply@anthropic.com>
```

## PR Template

```markdown
## Summary

<워크플로우 설명>

## Changes

- <변경사항 1>
- <변경사항 2>

## Track

- [x] major / minor / patch

## Checklist

- [x] Tests passing
- [x] Lint passing
- [x] CHANGELOG updated
- [x] Documentation updated (if applicable)

## Workflow

ID: <workflow-id>
Branch: <branch>

---

🤖 Generated with Claude Code
```

## Post-ship

1. `workflow-state.md` 업데이트

   - Status: `completed`
   - PR URL 기록

2. Worktree 정리 (선택)
   - PR merge 후 worktree 삭제 제안

## Output

```
🚀 Shipping workflow: wf-20250111-001

Pre-flight checks:
  ✅ Tests passing
  ✅ Lint passing
  ✅ CHANGELOG updated

Git operations:
  ✅ Changes committed
  ✅ Pushed to origin/major/github-integration

PR created:
  🔗 https://github.com/org/repo/pull/42

Workflow status updated to: completed
```
