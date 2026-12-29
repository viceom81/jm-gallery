# jm-gallery — 서울정문학교 「선생님 프로그램 갤러리」 보관함

> 상황판 안에서는 이 갤러리의 이름이 「에이랩」이에요(문 위 글씨·하단 바 단추·갤러리 창 제목).

선생님들이 만든 수업용 프로그램(HTML 파일 1개)을 모아 두는 저장소예요. 「정문학교 상황판」의 갤러리 창이 이 저장소의 `index.json` 을 읽어 카드를 보여 주고, 눌렀을 때 파일을 받아 **격리된 칸(sandbox)** 안에서만 실행해요.

> **이 저장소는 공개(public)예요.** GitHub Pages 는 공개 저장소의 파일을 인터넷 주소로 누구나 열 수 있게 해요. 그래서 학생 이름·사진·목소리·연락처, 저작권이 있는 자료는 **처음부터 올리지 않는** 규칙이에요(규칙: `rules.json` — 6번 「수정·삭제 요청」은 엄지현 선생님께 직접 말씀드리는 거예요).

## 폴더·파일

| 이름 | 설명 | 누가 고치나요 |
|---|---|---|
| `index.html` | 이 저장소 주소(https://viceom81.github.io/jm-gallery/)로 온 사람을 에이랩 전시 화면(https://viceom81.github.io/meal-tray/weather/gallery/)으로 보내는 안내 쪽. 없으면 `index.json` 이 글자로 그대로 보여요 | 손대지 마세요 |
| `index.json` | 갤러리 목록(카드 정보). 서버가 승인·비공개·삭제 때 자동으로 고쳐요 | 갤러리 서버(Apps Script) |
| `links.json` · `link-thumbs/` | 「바깥 프로그램」 카드 목록과 그림. 바깥 GitHub Pages 주소(viceom81.github.io)로 열리는 카드예요. 서버(Apps Script)는 관리자가 상황판 「프로그램 고치기」에서 카드를 고치거나 숨기거나 지울 때만 써요 — 손으로 고쳐도 돼요(숨김은 `status: "hidden"`) | 엄지현 선생님·관리자(손으로) |
| `rules.json` | 「올리기 전 주의사항」과 자동 점검 규칙(공개용 사본). 정본은 서버 시트 「주의사항판」 | 갤러리 서버(관리자가 상황판에서 고치면 저장) |
| `apps/<id>/app.html.txt` | 승인된 프로그램 파일(글자 파일처럼 저장) | 갤러리 서버 |
| `apps/<id>/history/날짜-시간-v버전.html.txt` | 관리자가 코드를 고치거나 되돌릴 때 남기는 이전 버전 백업(최근 30개) | 갤러리 서버(Apps Script) |
| `apps/<id>/thumb.jpg`(또는 .png·.webp) | 직접 올린 대표 그림(기본 그림을 골랐으면 파일 없이 index.json 에 `preset:키` 만 적혀요) | 갤러리 서버 |
| `.nojekyll` | Pages 가 파일을 가공하지 않게 하는 빈 파일 | 손대지 마세요 |
| `.gitignore` | 실수로 올라가면 안 되는 파일 막기 | 손대지 마세요 |

`<id>` 는 `g-20261204-001` 처럼 날짜+번호예요. 한 번 쓴 번호는 다시 쓰지 않아요.

## 올라온 파일이 직접 실행되지 않게 하는 설계 (중요)

1. **`.html` 이 아니라 `.html.txt` 로 저장해요.** GitHub Pages 는 `.txt` 를 글자 파일(`text/plain`)로 내려 줘서, 누가 주소를 직접 열어도 프로그램이 **실행되지 않고 글자로만 보여요.** (같은 주소 `viceom81.github.io` 에서 실행되면 상황판의 저장 자료를 읽을 수 있어서 위험해요.)
2. **갤러리 창이 파일을 글자로 받아** `<iframe sandbox="allow-scripts allow-modals" srcdoc="…">` 에 넣어 실행해요. `allow-same-origin` 을 주지 않아서 프로그램은 상황판의 저장 자료·쿠키·부모 화면에 접근할 수 없어요.
3. 실행할 때 맨 앞에 **CSP** 를 붙여요: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; media-src data: blob:; font-src data:; connect-src 'none'; form-action 'none'; frame-src 'none'` → 바깥으로 보내기·바깥 불러오기가 브라우저에서 막혀요.
4. 올리기 때 서버가 같은 규칙으로 **자동 점검**을 다시 하고(바깥 스크립트·바깥 전송·eval·iframe 등은 접수 불가), 관리자가 **미리보기를 보고 승인**해야만 이 저장소에 들어와요.
5. 문제가 생기면 관리자가 **비공개**(`index.json` 의 `status: "hidden"`)나 **삭제**를 해요. 삭제해도 git 기록에는 남아요. 개인정보가 올라간 경우에는 저장소를 새로 만드는 방법을 써요(선생님과 의논).
6. 이 저장소에는 **`.html` / `.js` 파일을 직접 두지 않아요.** (첫 화면 안내 쪽 `index.html` 하나만 예외예요. 코드 없이 주소만 넘겨요.) `.gitignore` 가 `apps/**/*.html`, `apps/**/*.js`, `apps/**/*.svg` 를 막아 두었어요(손으로 올릴 때 실수 방지).

> 확인할 것(처음 한 번): 승인된 파일 주소를 브라우저에서 직접 열어 **글자로만** 보이는지 확인해요(`SETUP_STEPS.md` 5단계).

## 대표 그림 규칙

- 직접 올리는 그림은 JPEG·PNG·WEBP, **150KB 이하**(`rules.json` 의 `limits.maxThumbBytes`)예요. 갤러리 창이 올리기 전에 알맞게 줄여 줘요.
- 그림을 안 올리면 갤러리 창의 **기본 그림**(`num meal bell clock coin plant shape song`) 중 하나를 골라요. 이때 `index.json` 의 `thumb` 는 `preset:meal` 처럼 적혀요.
- 아무것도 안 골랐으면 `thumb` 가 빈 글자이고 갤러리가 교과 그림으로 대신 보여 줘요.
- 학생 얼굴·이름이 보이는 캡처는 올리지 않아요.

## index.json 모양 (요약)

```json
{
  "v": 1, "updated": "2026-12-04T10:20:00+09:00", "rulesVersion": 1,
  "apps": [{
    "id": "g-20261204-001", "title": "숫자 세기", "desc": "1부터 세어요.", "how": "1. 열기를 눌러요",
    "author": "엄지현", "authorShown": true,
    "subjects": ["math"], "grades": ["초5~6"], "level": ["기본교육과정"], "tags": ["수"],
    "file": "apps/g-20261204-001/app.html.txt", "thumb": "apps/g-20261204-001/thumb.jpg",
    "bytes": 1234, "sha256": "…", "version": 1, "created": "2026-12-04", "updated": "2026-12-04",
    "status": "published", "sources": "직접 만듦", "checks": { "warn": [], "block": [] },
    "approvedBy": "관리자", "rules": { "version": 1, "hash": "…" }
  }]
}
```

- `status`: `published`(보임) · `hidden`(비공개). 삭제된 것은 목록에서 빠져요.
- `author`: 이름 표시를 끈 프로그램은 빈 글자예요(이름이 저장소에 아예 들어가지 않아요).
- 파일을 받은 뒤 `sha256` 이 다르면 실행하지 않는 것을 권장해요(깨졌거나 바뀐 파일).

## 분류 칸 (`subjects` · `grades`)

2022 개정 특수교육 기본 교육과정의 학교급·교과로 나눠요. 이름표와 근거는 meal-tray 저장소 `docs/alab-levels.md`.

- `grades`: `초` · `중` · `고·전공` · `전학년`. 초등은 학년군을 알면 `초1~2` · `초3~4` · `초5~6` 으로 적어도 돼요.
- `subjects`(3개까지, 맨 앞이 대표): `korean` 국어 · `math` 수학 · `right_life` 바른 생활 · `wise_life` 슬기로운 생활 · `joyful_life` 즐거운 생활 · `social` 사회 · `science` 과학 · `practical_arts` 실과 · `career` 진로와 직업 · `pe` 체육 · `music` 음악 · `art` 미술 · `informatics` 정보통신활용 · `english` 생활영어 · `health` 보건 · `creative_activities` 창의적 체험활동 · `daily_living` 일상생활 활동 · `study` 기타
- 업무 자료는 교과 대신 `biz_training` 연수·복무 · `biz_class` 수업 준비 · `biz_school` 학교생활 · `biz_data` 자료·통계 · `biz_docs` 문서·자동화 · `biz_etc` 그 밖의 업무. 정문 에이랩에는 안 보이고 정문 업무 홈의 「업무용」에 나와요.
- `links.json` 카드는 업무 홈이 읽는 `subject`(대표 교과) · `grade`(글자) 칸도 같이 적어요.

## 사용법 영상 (선택 칸 `videoUrl` · `videoTitle` · `videoThumb`)

`index.json` 의 작품 칸과 `links.json` 의 바깥 카드 칸 **둘 다** 아래 선택 칸을 가질 수 있어요. 값이 없으면 상황판 에이랩 상세 카드에 영상 박스가 안 보여요.

| 칸 | 뜻 | 규칙 |
|---|---|---|
| `videoUrl` | 사용법 영상 주소 | `https://` 만. 호스트는 `drive.google.com` · `youtube.com` · `www.youtube.com` · `youtu.be` · `viceom81.github.io` 만(그 밖은 상황판이 무시해요). 300자 이하, 공백·따옴표·꺾쇠 없음. 구글 드라이브는 `https://drive.google.com/file/d/<id>/view?usp=sharing` 모양 |
| `videoTitle` | 박스 아래 한 줄 제목 | 40자 이하. 없으면 「사용법 영상」 |
| `videoThumb` | 박스 그림(선택) | 위 호스트 + `i.ytimg.com` · `img.youtube.com` 의 `https://` 그림 주소. 없으면 드라이브 썸네일(`…/thumbnail?id=<id>&sz=w800`) → 카드 대표 그림 순서로 보여요 |

- **드라이브 파일의 공유를 「링크가 있는 모든 사용자」로 바꿔야** 박스에서 재생돼요(박스는 `/file/d/<id>/preview` 를 박스 자리에서 재생하고, 안 열리면 새 창으로 열어요).
- 값이 없으면 칸 자체를 두지 마세요(`""` 로 두지 않아요). 지울 때는 세 칸을 모두 지워요.
- 넣는 방법 ① 상황판 에이랩 → 관리자 모드 → 카드 [✏️ 수정] → 「사용법 영상 링크」 칸(서버가 저장·수정기록 시트에 남겨요). ② 한 줄로: `weather` 폴더(meal-tray 저장소)에서 `node tools/set-video-link.mjs <앱id 또는 링크id> <영상 주소> [제목] [--thumb 그림주소]` — 이 폴더의 `index.json`/`links.json` 만 고치고 **커밋하지 않아요**(`git diff` 로 보고 직접 커밋·push). 지우기 `--clear`, 점검 `--check`.
- `index.json` 은 서버가 자동으로 고쳐 쓰는 파일이에요. 손(②)으로 고칠 때는 `git pull` 한 직후에 하고 바로 push 하세요.

## 설명서 PDF (선택 칸 `manualUrl` · `manualTitle`)

사용법 영상과 같은 방식으로 `index.json` 작품 칸·`links.json` 바깥 카드 칸 둘 다 가질 수 있어요. 값이 있으면 상세 카드의 영상 박스 옆(좁으면 아래)에 큰 「📄 설명서 PDF」 단추와 작은 「미리 보기」 링크가 생기고, 목록 카드에는 📄 표시가 붙어요.

| 칸 | 뜻 | 규칙 |
|---|---|---|
| `manualUrl` | 설명서(PDF) 주소 | `https://` 만. 호스트는 `drive.google.com` · `docs.google.com` · `viceom81.github.io` · `raw.githubusercontent.com`(이 호스트는 `/viceom81/` 로 시작하는 경로만, `..` 없음). 그 밖은 상황판이 무시해요. 300자 이하, 공백·따옴표·꺾쇠 없음. 드라이브는 `https://drive.google.com/file/d/<id>/view?usp=sharing` 모양 → 단추는 `https://drive.google.com/uc?export=download&id=<id>` 를 새 창(noopener)으로 열어 내려받게 해요 |
| `manualTitle` | 단추 아래 한 줄 이름 | 40자 이하(선택). 없으면 「내려받아 볼 수 있어요」 |

- 드라이브 PDF 는 공유를 「링크가 있는 모든 사용자」로 바꿔야 내려받아져요. 값이 없으면 칸 자체를 두지 마세요(지울 때는 두 칸 모두 지워요).
- 넣는 방법 ① 에이랩 관리자 모드 → [✏️ 수정] → 「설명서(PDF) 링크」·「설명서 이름」 칸(올리기의 「더 적기」에도 있어요). ② 한 줄로: `node tools/set-video-link.mjs <id> --manual <PDF 주소> [--manual-title 제목]`(지우기 `--clear-manual`, 영상 칸은 그대로) — 로컬 파일만 고치고 커밋하지 않아요.

## 하지 말아야 할 것

- 손으로 `index.json` 이나 `apps/` 를 고치지 마세요(서버와 겹쳐요). 급하면 먼저 선생님이 서버(Apps Script) 관리 화면에서 비공개·삭제를 쓰세요.
- 이 저장소에 토큰·비밀번호·시트 주소를 적지 마세요.
- 이 저장소의 쓰기 토큰은 **이 저장소 하나**에만 권한(Contents: Read and write)이 있어야 해요.
