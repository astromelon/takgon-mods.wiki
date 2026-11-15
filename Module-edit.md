# edit (선택 영역 수정)

## `/edit`: 수정 대상 지정

```
/edit <경로>:<시작>-<끝>        # 파일 행 범위
/edit sel                       # fullscreen 터미널에서 마우스로 선택한 문단
/edit dom <selector> [url]      # 페이지의 DOM 요소 (url 생략 시 /browse의 URL)
/edit clear                     # 해제
/edit                           # 현재 대상과 계획서 범위 가드 상태
```

- 지정하면 다음 프롬프트에 대상 내용(최대 2,000자)과 "이 범위만 수정" 지시가 붙습니다.
- **행 범위**를 지정하면 그 파일의 범위 밖 Edit와 파일 전체 Write를 거부합니다.
- **DOM**은 playwright로 computed style과 요소 스크린샷을 수집합니다(playwright 필요).

## 계획서 범위 가드 (ai-global-pipeline 사용 시)

[ai-global-pipeline](https://github.com/astromelon/ai-global-pipeline)을 쓰지 않으면 아무것도 하지 않습니다.

- 파이프라인 계획서(`git rev-parse --git-path ai-task.md`, 보통 `.git/ai-task.md`)의 `# 브랜치`가 현재 브랜치와 같으면
  `# 변경 대상 파일`에 없는 저장소 파일의 Edit·Write를 거부합니다.
- git이 무시하는 파일(`git check-ignore`)은 막지 않습니다. 추적 중인 파일은 무시 패턴에 맞아도 막습니다.
- 목록은 한 줄에 경로 하나(백틱 가능), 디렉터리는 `/`로 끝냅니다. 저장소 밖 경로와 `.git/` 안(계획서 자체)은 막지 않습니다.
- 거부 사유에 허용 목록이 나오고, 계획과 무관한 요청이면 계획서를 고치지 말고 사용자에게 범위를 넓힐지 먼저 확인하라고 안내합니다.
- 계획서 없음, `# 브랜치` 없음, 브랜치 불일치, git 실행 실패면 꺼집니다. 상태는 `/edit`의 마지막 줄에 나옵니다.
- 행 범위와 함께 켜져 있으면 계획서 범위를 먼저, 이어서 행 범위를 봅니다. `/mods edit off`로 둘 다 끕니다.

> 한계: 실수 방지 장치이며 보안 경계가 아닙니다. Bash 경유 수정, NotebookEdit, 심볼릭 링크로 다른 곳을 가리키는 경로는 막지 못합니다.
