# diagram (다이어그램 렌더링)

명령 없음. `mmdc`가 필요합니다(`npm i -g @mermaid-js/mermaid-cli`).

- 응답이 끝나면 그 안의 `mermaid` 코드 블록을 `mmdc`로 렌더해 `{프로젝트}/.claude/takgon/diagram/{해시}.svg|png`에 저장하고
  응답 안에 표시합니다.
- desktop은 SVG(131,072자 상한)로, terminal은 이미지를 그릴 수 있는 터미널(kitty 계열)에서만 PNG로 보여 주고 그 밖에는 파일 경로를 보여 줍니다.
- 블록마다 버튼: 원본 보기/다이어그램 보기 전환 · 경로 복사
- `mmdc`가 없거나 렌더에 실패하면 원본 코드로 표시하고 한 번 알립니다.
