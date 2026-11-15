# 문제 해결

## 명령이 다른 것으로 실행된다 (`/mods`에 ✗)

같은 이름의 사용자·프로젝트 명령이나 스킬이 있으면 그쪽이 우선합니다. 그 명령·스킬 이름을 바꾸거나 지운 뒤 세션을 다시 시작합니다.

## 기능이 숨겨지고 toast가 한 번 뜬다

선택 의존성이 없거나 인증이 안 된 경우입니다.

| toast 내용 | 조치 |
|---|---|
| gh/glab CLI를 실행할 수 없음 | 설치 |
| gh/glab 인증 필요 | `gh auth login` / `glab auth login --hostname <호스트>` |
| Linear 인증 실패 | `LINEAR_API_KEY` 확인 |
| playwright가 없음 | 플러그인 폴더에서 `npm install && npx playwright install chromium` |
| mmdc를 실행할 수 없음 | `npm i -g @mermaid-js/mermaid-cli` |

## `marketplace add`가 EPERM으로 실패

```
Failed to finalize marketplace cache ... EPERM: operation not permitted, rename ...
```

1. 같은 명령을 한 번 더 실행합니다. 타이밍에 따라 성공하기도 합니다.
2. 저장소를 clone해 로컬 디렉터리 소스로 등록합니다.
   ```bash
   git clone https://github.com/astromelon/takgon-mods.git
   claude plugin marketplace add ./takgon-mods
   claude plugin install takgon-mods@takgon
   ```

조사 현황과 증거 수집 스크립트(`tools\capture-add-failure.ps1`)는 [README](https://github.com/astromelon/takgon-mods#marketplace-add가-eperm으로-실패할-때)와
[이슈 #1](https://github.com/astromelon/takgon-mods/issues/1)을 봅니다.

## `plugin update`가 `Host key verification failed`로 실패

`~/.ssh/known_hosts`에 github.com 호스트 키가 없어서 납니다. 이 명령에만 HTTPS를 쓰게 합니다(git 설정과 `known_hosts`는 바뀌지 않음).

```bash
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0="url.https://github.com/.insteadOf" GIT_CONFIG_VALUE_0="git@github.com:" \
  claude plugin update takgon-mods@takgon
```

## 엔진 제약

실제 세션에서 확인한 엔진 제약과 우회는 [docs/engine-constraints.md](https://github.com/astromelon/takgon-mods/blob/main/docs/engine-constraints.md)를 봅니다.
