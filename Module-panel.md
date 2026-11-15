# panel (작업 패널)

## `/panel`

```
/panel                                            # 패널 열기
/panel pinboard|tasks|agents|usage|handoff|gate   # 해당 탭으로 열기
/panel close                                      # 닫기
/panel threshold                                  # 사용량 경고 임계치 보기 (기본 80%)
/panel threshold <1-99>                           # 임계치 변경 (모든 프로젝트 공통)
```

| 탭 | 내용 |
|---|---|
| 핀 | `/pin`으로 고정한 내용(프로젝트별 최대 100개, 개당 2,000자), 항목별 삭제 버튼 |
| 할 일 | [[composer|Module-composer]]의 작업 목록 |
| 에이전트 | 이 세션에서 실행된 서브에이전트(실행 중·완료·실패, 최대 50개) |
| 사용량 | 컨텍스트 %·토큰, 사용 한도(5시간·7일)와 재설정 시각, 비용, 경고 임계치 |
| 인수인계 | 최신 [[handoff|Module-handoff]] 문서 경로 |
| 게이트 | ai-global-pipeline 게이트 기록(아래) |

## `/pin`

```
/pin <내용>    # 내용을 고정
/pin           # 직전 응답을 고정
/pin list      # 핀 목록
```

핀은 프로젝트별로 저장되고 인수인계 문서의 "결정사항" 참고 자료로 들어갑니다.

## 사용량 경고

컨텍스트 또는 사용 한도(5시간·7일)가 임계치에 이르면 **세션당 한 번** toast로 경고합니다. 폴링하지 않고 엔진의 사용량 측정 이벤트로 판정합니다.

## 게이트 탭 (ai-global-pipeline 사용 시)

[ai-global-pipeline](https://github.com/astromelon/ai-global-pipeline)을 쓰지 않으면 비어 있습니다.

- `/panel gate`에서 Claude·agy·Codex 게이트 훅 로그(`~/.claude/hooks/node4-approval-gate.log` 등, 회전 파일 `.1` 포함)의
  최근 50건과 최근 동기화 결과(`~/.ai-gate/.sync-events.json`)를 보여 줍니다. 탭을 열 때만 읽습니다.
- 답변이 끝날 때마다 동기화 파일의 수정 시각만 확인하고, 새 동기화 실패가 있으면 이벤트마다 한 번 toast로 알립니다.
  이미 알린 실패는 `/clear` 뒤에도 다시 알리지 않습니다.
- 읽지 못한 파일은 "읽기 실패: <출처>"로 표시합니다. 명령 원문은 화면에만 표시하고 저장하지 않습니다.
