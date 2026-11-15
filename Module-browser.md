# browser (브라우저 미리보기)

Node.js와 playwright가 필요합니다([[Installation]]의 선택 의존성). 없으면 HTTP 상태만 표시합니다.

## 동작

- Bash 출력에서 `http(s)://localhost|127.0.0.1|0.0.0.0:<포트>` URL을 감지해 브라우저 pane에 표시합니다.
- 확인하면 HTTP 상태, 페이지 제목, 콘솔 에러(최대 20건), 스크린샷을 수집합니다.
- 스크린샷은 `{프로젝트}/.claude/takgon/browse/`에 저장됩니다. 이미지를 그리지 못하는 터미널에서는 파일 경로를 보여 줍니다.
- pane 버튼: 외부 브라우저로 열기 · 다음 프롬프트에 콘솔 에러 첨부(켜기/끄기) · 새로고침

## `/browse`

```
/browse          # 감지된 URL 확인
/browse <url>    # 지정한 URL 확인 (http:// 또는 https://만)
```
