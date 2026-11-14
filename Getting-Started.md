# Getting Started

저장소를 받아서 **테스트를 통과시키고 DORA 지표를 직접 수집해 보는 것**까지가 목표입니다. 약 15분 걸립니다.

> 다음 단계: [[Development Guide]] · 문제가 생기면: [[Troubleshooting]]

## 1. 준비물

| 도구 | 버전 | 확인 명령 |
|------|------|-----------|
| Git | 2.40 이상 | `git --version` |
| Node.js | **20.19 이상** (22, 24 권장) | `node --version` |
| GitHub CLI (선택) | 최신 | `gh --version` |

> Node 20.19 미만이면 ESLint 10이 설치되지 않습니다. → [Troubleshooting: Node 버전 오류](Troubleshooting#node-버전-오류)

## 2. Git과 GitHub 연결

### 사용자 정보 설정

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### SSH 키 등록

```bash
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub        # Windows: type %USERPROFILE%\.ssh\id_ed25519.pub
```

출력된 **공개키(`.pub`)** 를 GitHub → Settings → SSH and GPG keys → New SSH key에 붙여 넣습니다.

> ⚠️ `.pub`가 없는 `id_ed25519`는 개인키입니다. 절대 공유하지 마세요.

연결 확인:

```bash
ssh -T git@github.com
# Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

`Permission denied (publickey)`가 나오면 → [Troubleshooting: SSH Permission denied](Troubleshooting#ssh-permission-denied-publickey)

## 3. 저장소 받기와 설치

```bash
git clone git@github.com:HC1ab/example_RunCrew.git
cd example_RunCrew
npm ci
```

## 4. 검사 실행

```bash
npm run lint            # ESLint
npm test                # 단위 테스트
npm run test:coverage   # 커버리지 (80% 미만이면 실패)
```

모두 통과하면 준비 완료입니다. CI도 같은 명령을 실행합니다.

## 5. DORA 지표 직접 수집해 보기

[개인 액세스 토큰](https://github.com/settings/tokens)(읽기 권한)이 필요합니다. GitHub CLI를 쓴다면 `gh auth token`으로 대신할 수 있습니다.

```bash
REPO=HC1ab/example_RunCrew GITHUB_TOKEN=$(gh auth token) OUT_DIR=/tmp/dora npm run collect
```

`/tmp/dora/dora.json`에 4대 지표가 저장됩니다. 로컬 결과는 커밋하지 않습니다. 실제 지표는 CI가 [`dora-metrics` 브랜치](https://github.com/HC1ab/example_RunCrew/tree/dora-metrics)에 저장합니다.

## 6. 대시보드 보기

`dashboard/index.html`을 브라우저로 열면 `dora-metrics` 브랜치의 최신 지표를 불러옵니다. 배포된 버전은 <https://hc1ab.github.io/example_RunCrew/>에 있습니다.

## 다음 단계

- 첫 기여를 해 보려면 → [[Development Guide]]
- 프로젝트 전체 소개 → [[Home]]
