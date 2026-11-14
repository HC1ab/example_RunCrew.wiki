# Development Guide

이슈에서 시작해 PR이 머지되고 배포되기까지의 흐름입니다. 세부 규칙의 원문은 [CONTRIBUTING.md](https://github.com/HC1ab/example_RunCrew/blob/main/CONTRIBUTING.md)이고, 이 문서는 **실제로 따라 하는 순서**에 집중합니다.

> 이전 단계: [[Getting Started]] · 문제가 생기면: [[Troubleshooting]]

## 전체 흐름

```
이슈 → 브랜치 → 작은 커밋 → PR → CI 통과 + 셀프 리뷰/리뷰 → merge commit → 자동 배포 → DORA 지표 갱신
```

## 1. 이슈 만들기

- 버그는 🐛 **Bug Report**, 기능은 ✨ **Feature Request** 템플릿을 씁니다.
- 라벨: `type:` 하나, `priority:` 하나, 해당하면 `area:`
- 운영 장애는 `incident` 라벨 → 열린 시간부터 닫힌 시간까지가 **MTTR**로 집계됩니다.
- 이슈를 만들면 자동 응답 봇이 안내 댓글을 남깁니다.

## 2. 브랜치 만들기

```bash
git switch main && git pull
git switch -c feat/group-run-session
```

| 접두사 | 용도 |
|--------|------|
| `feat/` `fix/` `docs/` `refactor/` `test/` `ci/` `chore/` | 작업 종류 |

`main`에는 직접 push할 수 없습니다 (브랜치 보호). → [Troubleshooting: main에 push가 거절됨](Troubleshooting#main에-push가-거절됨)

## 3. 커밋하기 (Conventional Commits)

```bash
git commit -m "feat(dora): add weekly deployment series

Refs #12"
```

- `type(scope): subject`, subject는 영어 명령형 50자 이내
- 본문에는 **왜** 바꿨는지
- 커밋 하나 = 논리적 변경 하나

## 4. 코드 구조

| 경로 | 역할 | 테스트 |
|------|------|--------|
| `scripts/dora/metrics.mjs` | 지표 계산 (순수 함수) | `test/metrics.test.mjs` |
| `scripts/dora/github.mjs` | GitHub API 수집 (`fetchImpl` 주입) | `test/github.test.mjs` (가짜 fetch) |
| `scripts/dora-metrics.mjs` | 진입점 (수집 → 계산 → 저장) | — |
| `dashboard/index.html` | Chart.js 대시보드 | — |
| `.github/workflows/` | CI/CD와 자동화 | PR에서 실제 실행 |
| `.github/actions/setup-node-project/` | Node 설치 + 캐시 + 설치 Composite Action | — |

새 계산 로직은 `metrics.mjs`에 **순수 함수**로 넣고 테스트를 함께 작성합니다. 커버리지가 80%보다 낮아지면 CI가 실패합니다.

## 5. PR 올리기

```bash
git push -u origin feat/group-run-session
gh pr create --fill     # 또는 웹에서 생성
```

- PR 제목도 Conventional Commits 형식 (`feat: 그룹 러닝 세션 추가`)
- 템플릿의 관련 이슈에 `Closes #번호`
- 변경은 가능하면 200줄 이내

### CI가 하는 일

| 바뀐 파일 | 실행되는 job |
|-----------|--------------|
| `scripts/`, `test/`, `package*.json`, 워크플로우 | Lint → Test(9개 조합) → Build |
| `dashboard/` | Build |
| 문서만 | 없음 (`CI Result`만 통과) |

PR 머지 조건은 **`CI Result` 통과** 하나입니다.

## 6. 리뷰

[리뷰 가이드](https://github.com/HC1ab/example_RunCrew/blob/main/docs/REVIEW_GUIDE.md)의 태그를 씁니다.

| 태그 | 처리 |
|------|------|
| `[MUST]` | 머지 전 반드시 수정 |
| `[SHOULD]` | 수정하거나 이유를 답글로 (별도 이슈로 분리 가능) |
| `[NITS]` | 선택 |
| `[QUESTION]` / `[PRAISE]` | 답변 / 칭찬 |

반영한 코멘트에는 커밋 해시로 답하고 **Resolve conversation** 합니다.

## 7. 머지와 배포

- 머지 방식은 **Create a merge commit**만 허용됩니다 ([ADR-0003](https://github.com/HC1ab/example_RunCrew/blob/main/docs/adr/0003-use-merge-commits.md)).
- main에 머지되면 코드·대시보드가 바뀐 경우에만 GitHub Pages로 배포되고, 이어서 DORA 지표가 갱신됩니다.
- 머지한 브랜치는 삭제합니다.

## 8. 기술 결정 남기기

되돌리기 어렵거나 지표·구조에 영향을 주는 결정은 [ADR](https://github.com/HC1ab/example_RunCrew/blob/main/docs/adr/README.md)로 남깁니다. 큰 변경은 먼저 Discussions의 **RFC**로 의견을 모읍니다.

## 다음 단계

- 막혔을 때 → [[Troubleshooting]]
- 처음으로 → [[Home]]
