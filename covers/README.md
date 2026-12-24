# covers — 대표 이미지와 소개

업무 홈의 「업무·수업 모음」 창에서 쓰는 자료예요. **상황판 에이랩 화면은 이 폴더를 읽지 않아요.**

- `*.webp` — 수업용 자료 대표 이미지(960×600)
- `emoji/*.webp` — 표지가 없는 자료의 자동 표지에 쓰는 입체 이모지(파일 이름은 이모지 코드)
- `catalog.json` — 자료 번호마다 주제(`theme`), 표지(`cover`), 소개(`desc`), 할 수 있는 것 3가지(`points`), 쓰기 좋은 때(`use`). `today: false`면 「오늘의 추천」에 나오지 않아요.

주제(`theme`): `talk` 말과 글 · `think` 수와 생각 · `heart` 마음과 관계 · `life` 생활과 안전 · `body` 소리와 몸

새 자료를 올렸는데 여기 없으면, 올린 그림이나 교과에 맞춘 자동 표지가 나와요. 표지를 넣고 싶으면 `catalog.json`에 한 칸을 더하면 돼요.

입체 이모지: Microsoft Fluent Emoji(3D), MIT License. https://github.com/microsoft/fluentui-emoji
