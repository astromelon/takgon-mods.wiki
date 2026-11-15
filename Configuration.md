# 설정과 저장 위치

## 설정값

| 설정 | 명령 | 기본값 | 범위 |
|---|---|---|---|
| 모듈 켜기·끄기 | `/mods <모듈> on\|off` | 모두 켜짐 | 전역 |
| UI 언어 | `/mods lang ko\|en` | `ko` | 전역 |
| 사용량 경고 임계치 | `/panel threshold <1-99>` | 80% | 전역 |
| 자동 인수인계 임계치 | `/tk-handoff threshold <1-99>` | 75% | 전역 |
| 프롬프트 코치 | `/coach on\|off` | 켜짐 | 전역 |

## 환경변수

| 변수 | 용도 |
|---|---|
| `LINEAR_API_KEY` | `/issue`(Linear). 저장하지 않고 실행할 때 환경변수에서만 읽습니다. |

GitHub·GitLab 배지는 토큰 환경변수를 쓰지 않고 `gh`·`glab` CLI의 로그인 정보를 씁니다.

## 저장 데이터 (store)

- 핀·연결 이슈·작업 목록·인수인계 기록 같은 데이터는 `~/.claude/plugins/store/takgon-mods_<마켓플레이스 이름>-<해시>.json`
  한 파일(4 MiB 상한)에 있습니다. 키는 `g/<모듈>/<키>`(전역)와 `p/<프로젝트 id>/<모듈>/<키>`(프로젝트)입니다.
- **마켓플레이스 이름이 바뀌면 새 파일이 만들어져 기존 데이터를 읽지 못합니다.** 이름을 바꾸거나 store 파일을 직접 만지기 전에는
  `tools\store-backup.ps1`(`List`·`Backup`·`Restore`)로 백업합니다. 절차는 README의
  [store 백업·복원](https://github.com/astromelon/takgon-mods#마켓플레이스-전환-전-store-백업복원)을 봅니다.

## 파일 산출물

`{프로젝트}/.claude/takgon/` 아래에 만들고, 처음 만들 때 `*` 한 줄 `.gitignore`를 같이 씁니다.

| 폴더 | 내용 |
|---|---|
| `handoff/` | 인수인계 문서 ([handoff](Module-handoff)) |
| `browse/` | 스크린샷 ([browser](Module-browser)) |
| `diagram/` | 렌더한 다이어그램 ([diagram](Module-diagram)) |
