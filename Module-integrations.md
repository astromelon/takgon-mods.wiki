# integrations (GitHub PR·GitLab MR·Linear)

## PR/MR 배지

- 현재 브랜치의 PR(`gh`) 또는 MR(`glab`, origin이 GitLab일 때) 상태를 **60초마다** 폴링합니다.
- 결과(리뷰 상태·체크 결과)는 [[composer|Module-composer]] band의 배지와 [[handoff|Module-handoff]] 문서에 쓰입니다.
- `gh`·`glab`이 없거나 인증이 안 됐으면 배지를 숨기고 원인별로 한 번 toast로 알립니다.

## `/issue`: Linear 이슈

`LINEAR_API_KEY` 환경변수가 필요합니다(없으면 안내만 하고 동작하지 않음).

```
/issue                         # 이 프로젝트에 연결된 이슈 목록
/issue <검색어>                # 검색(최대 10건)
/issue link <id>               # 이 프로젝트에 연결(최대 20건)
/issue unlink <id>             # 연결 해제
/issue status <id> <상태>      # 상태 변경(확인 창에서 "변경"을 골라야 바뀜)
```

- 없는 상태 이름이면 가능한 상태 목록을 보여 줍니다.
- 연결된 이슈는 프로젝트별로 저장되고 인수인계 문서의 참고 자료에 들어갑니다.
- API 키는 저장하지 않고 toast·오류 메시지에도 남기지 않습니다.
