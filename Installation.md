# 설치와 업데이트

마켓플레이스는 파일 1개짜리 별도 저장소 [astromelon/takgon-marketplace](https://github.com/astromelon/takgon-marketplace)이고,
플러그인 본체는 [astromelon/takgon-mods](https://github.com/astromelon/takgon-mods)입니다. 둘 다 public이라 인증이 필요 없습니다.

## 설치

세션 안에서:

```
/plugin install takgon-mods --marketplace astromelon/takgon-marketplace
```

`Add marketplace?`에 `y`, 설치 범위는 user(모든 프로젝트)를 고릅니다. CLI로는:

```bash
claude plugin marketplace add astromelon/takgon-marketplace
claude plugin install takgon-mods@takgon
```

특정 저장소에서만 끄기: `claude plugin disable takgon-mods@takgon --scope local`

## 업데이트

마켓플레이스 사본을 **먼저** 갱신한 뒤 플러그인을 업데이트합니다. 순서를 바꾸면 이전 버전이 그대로 남습니다.

```bash
claude plugin marketplace update takgon
claude plugin update takgon-mods@takgon
```

세션 안에서는 `/plugin marketplace update takgon` → `/plugin update takgon-mods@takgon`. 끝나면 열린 세션에서
`/reload-plugins`(또는 재시작). 설치된 버전은 `claude plugin list`로 확인합니다.

## 선택 의존성

없으면 해당 기능만 숨기고 원인별로 한 번 toast로 알립니다.

| 기능 | 필요 | 준비 |
|---|---|---|
| PR 배지(GitHub) | `gh` | 설치 후 `gh auth login` |
| MR 배지(GitLab) | `glab` | 설치 후 `glab auth login --hostname <호스트>` |
| Linear | 환경변수 `LINEAR_API_KEY` | Linear 개인 API 키 |
| `/browse`, `/edit dom` | Node.js, playwright | 플러그인 폴더에서 `npm install && npx playwright install chromium` (전역 설치는 인식되지 않음) |
| 다이어그램 | `mmdc` | `npm i -g @mermaid-js/mermaid-cli` |

설치·업데이트 중 오류(EPERM, `Host key verification failed`)는 [[Troubleshooting]]을 봅니다.
