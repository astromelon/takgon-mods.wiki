# takgon-mods 위키

Claude Code용 개인 생산성 mods 플러그인입니다. 모듈 8개를 한 플러그인으로 묶었고 `/mods`로 모듈별로 켜고 끕니다.
이 위키는 **사용법** 안내이며 기준은 `main` 브랜치 코드(v0.4.13)입니다. 설계 결정은 저장소의
[SPEC.md](https://github.com/astromelon/takgon-mods/blob/main/SPEC.md), 변경 이력은
[CHANGELOG.md](https://github.com/astromelon/takgon-mods/blob/main/CHANGELOG.md)를 봅니다.

## 모듈

| 모듈 | 명령 | 하는 일 |
|---|---|---|
| [i18n](Module-i18n) | – | Spinner·턴 소요 시간 등 내장 UI 일부를 한국어로 표시 |
| [integrations](Module-integrations) | `/issue` | 현재 브랜치 PR(GitHub)·MR(GitLab) 상태 폴링, Linear 이슈 검색·연결·상태 변경 |
| [composer](Module-composer) | `/coach` | 프롬프트 위 band: PR/MR 배지, 다음 작업 후보, 모호한 요청 다듬기 |
| [panel](Module-panel) | `/panel`, `/pin` | 작업 패널(핀·할 일·에이전트·사용량·인수인계·게이트), 사용량 경고 |
| [handoff](Module-handoff) | `/tk-handoff` | 컨텍스트 사용률 임계치(기본 75%)에서 인수인계 문서 자동 작성 |
| [browser](Module-browser) | `/browse` | Bash 출력의 localhost URL 감지, 상태·콘솔 에러·스크린샷 |
| [edit](Module-edit) | `/edit` | 수정 대상 지정, 범위 밖 Edit·Write 차단, 파이프라인 계획서 범위 가드 |
| [diagram](Module-diagram) | – | 응답의 mermaid 블록을 SVG/PNG로 렌더 |

## 빠른 시작

```
/plugin install takgon-mods --marketplace astromelon/takgon-marketplace
```

- 설치·업데이트: [[Installation]]
- 모듈 켜기·끄기, 언어: [[Mods-command]]
- 설정값·저장 위치: [[Configuration]]
- 오류가 날 때: [[Troubleshooting]]
