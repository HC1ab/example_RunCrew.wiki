# Troubleshooting

이 프로젝트를 진행하면서 **실제로 겪은 문제**와 해결 방법입니다. 새 문제를 해결했다면 여기에 추가해 주세요.

> 관련: [[Getting Started]] · [[Development Guide]] · [[Home]]

## 목차

- Git / SSH
  - [SSH Permission denied (publickey)](#ssh-permission-denied-publickey)
  - [src refspec main does not match any](#src-refspec-main-does-not-match-any)
  - [LF will be replaced by CRLF 경고](#lf-will-be-replaced-by-crlf-경고)
  - [main에 push가 거절됨](#main에-push가-거절됨)
- Node / 테스트
  - [Node 버전 오류](#node-버전-오류)
  - [커버리지 기준 미달로 CI 실패](#커버리지-기준-미달로-ci-실패)
- CI / GitHub API
  - [GraphQL API rate limit exceeded](#graphql-api-rate-limit-exceeded)
  - [GITHUB_TOKEN으로 검색하면 PR이 안 보임](#github_token으로-검색하면-pr이-안-보임)
  - [문서만 바꿨는데 CI가 아무것도 안 돌았음](#문서만-바꿨는데-ci가-아무것도-안-돌았음)
- DORA 지표
  - [DORA Metrics 실행이 push 충돌로 실패](#dora-metrics-실행이-push-충돌로-실패)
  - [Lead Time이 너무 짧게 나옴](#lead-time이-너무-짧게-나옴)

---

## Git / SSH

### SSH Permission denied (publickey)

```
git@github.com: Permission denied (publickey).
```

**원인**: SSH 키가 없거나 GitHub에 등록되지 않음.

**확인**

```bash
ls ~/.ssh          # id_ed25519, id_ed25519.pub 가 있는지
```

**해결**: 키가 없으면 [[Getting Started]]의 SSH 키 등록 절차를 따라 생성·등록합니다. 처음 연결할 때 나오는 `authenticity of host` 질문에는 fingerprint가 GitHub 공식 값(`SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`)과 같은지 확인하고 `yes`를 입력합니다.

### src refspec main does not match any

```
error: src refspec main does not match any
```

**원인**: 로컬 기본 브랜치 이름이 `master`인데 `main`으로 push함.

**해결**

```bash
git branch -M main
git push -u origin main
```

### LF will be replaced by CRLF 경고

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
```

**원인**: Windows의 `core.autocrlf=true` 설정으로 줄바꿈이 변환된다는 안내입니다.

**해결**: 무시해도 됩니다. 저장소에는 LF로 저장됩니다.

### main에 push가 거절됨

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
```

**원인**: main은 브랜치 보호 규칙(Ruleset)으로 **PR을 통해서만** 바뀔 수 있습니다.

**해결**: 기능 브랜치로 push하고 PR을 만드세요. → [[Development Guide]]

```bash
git switch -c fix/my-change
git push -u origin fix/my-change
```

---

## Node / 테스트

### Node 버전 오류

```
npm warn EBADENGINE Unsupported engine { package: 'eslint@10.x', required: { node: '^20.19.0 || ^22.13.0 || >=24' } }
```

**원인**: ESLint 10은 Node 20.19 이상이 필요합니다.

**해결**: Node 22 또는 24 LTS로 업데이트합니다.

### 커버리지 기준 미달로 CI 실패

```
ℹ Error: 78.50% line coverage does not meet threshold of 80%.
```

**원인**: `npm run test:coverage`는 line / branch / function 커버리지가 80% 미만이면 실패합니다.

**해결**: 새로 추가한 로직에 테스트를 작성합니다. 로컬에서 같은 명령으로 확인할 수 있습니다. (Node 22 이상)

---

## CI / GitHub API

### GraphQL API rate limit exceeded

```
GraphQL: API rate limit exceeded for user ID ...
```

**원인**: 짧은 시간에 `gh project item-edit` 같은 GraphQL 요청을 많이 보내면 2차 요청 제한(secondary rate limit)에 걸립니다. 남은 한도가 충분해도 발생합니다.

**해결**

- 몇 분 기다렸다가 다시 시도
- 반복 작업은 요청 사이에 `sleep`을 넣기
- 이름 기반 `item-edit`(내부적으로 여러 번 조회) 대신 ID 기반 `updateProjectV2ItemFieldValue` mutation을 직접 호출

### GITHUB_TOKEN으로 검색하면 PR이 안 보임

**증상**: 주간 요약에서 머지된 PR이 0개로 나옴 (실제로는 7개) — 이슈 #40

**원인**: 워크플로우 `permissions`에 `pull-requests: read`가 없으면 검색 API 결과에서 PR이 빠집니다.

**해결**

```yaml
permissions:
  issues: write
  pull-requests: read
```

### 문서만 바꿨는데 CI가 아무것도 안 돌았음

**정상입니다.** 변경 감지(`Detect changes`)가 코드와 대시보드 변경이 없다고 판단하면 Lint·Test·Build·Deploy를 생략하고 `CI Result`만 통과시킵니다 ([ADR-0004](https://github.com/HC1ab/example_RunCrew/blob/main/docs/adr/0004-deploy-only-on-code-or-site-changes.md)).

새 최상위 폴더를 만들었는데 테스트가 안 돈다면 `ci.yml`의 `paths-filter` 목록에 추가해야 합니다.

---

## DORA 지표

### DORA Metrics 실행이 push 충돌로 실패

```
CONFLICT (content): Merge conflict in metrics/dora.json
```

**원인**: incident 이슈에 라벨 여러 개가 동시에 붙으면 DORA Metrics가 여러 번 동시에 실행되고, 먼저 끝난 실행의 커밋과 충돌합니다.

**해결 (적용됨)**: push가 거절되면 최신 데이터 브랜치에서 **다시 계산해 재시도**합니다 (최대 3회). 지금은 지표를 `dora-metrics` 브랜치에 저장합니다 ([ADR-0006](https://github.com/HC1ab/example_RunCrew/blob/main/docs/adr/0006-store-metrics-on-data-branch.md)).

### Lead Time이 너무 짧게 나옴

**원인 후보**

1. **Squash merge**를 사용함 → 커밋 시각이 머지 시각으로 바뀌어 리드 타임이 거의 0이 됩니다. **Create a merge commit**을 사용하세요 ([ADR-0003](https://github.com/HC1ab/example_RunCrew/blob/main/docs/adr/0003-use-merge-commits.md)).
2. 작은 PR을 바로 머지하는 경우 실제로 리드 타임이 짧습니다. 정상입니다.

지표 갱신용 봇 커밋(`chore(metrics):`)은 계산에서 제외되고, Dependabot 커밋은 포함됩니다 (incident #21, PR #27).

---

## 그래도 해결되지 않으면

[Discussions의 Q&A](https://github.com/HC1ab/example_RunCrew/discussions)에 다음 정보와 함께 질문해 주세요.

- 실행한 명령과 전체 오류 메시지
- OS, Node 버전 (`node --version`)
- 관련 Actions 실행 링크 (CI 문제인 경우)
