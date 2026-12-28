# 돈과 내 꿈을 지키는 나만의 AI 비서 — 웹 슬라이드 교안

외부 CDN·서버 없이(온라인일 때 Pretendard 폰트만 불러옴) **HTML 파일 하나로** 열리는 90분 특강용 웹 슬라이드 교안입니다.
브라우저에서 `index.html`을 두 번 클릭하면 바로 열리고, 인터넷이 없어도 시스템 폰트로 깔끔하게 보입니다.

- 위/아래 이동: `←` `→`, `Space` (Shift+Space 이전), `Home`/`End`
- `N` 메모 · `G` 전체 보기 · `F` 전체 화면 · `T` 목차 접기/펼치기 · `Esc` 닫기
- 주소에 `#슬라이드id`가 붙어 새로고침해도 같은 장이 열립니다. (예: `index.html#part1-admin`)

---

## 1) 내용 고치는 법 — `SLIDES` 배열만 수정

`index.html`을 메모장/VS Code로 열고 `<script>` 맨 위의 **`SLIDES = [ ... ]`**를 고치면 됩니다. 자세한 항목 설명은 코드 안의 한글 주석을 그대로 보면 됩니다.

- 슬라이드 하나 = `{ ... }` 한 덩어리. `id`(주소용 영문), `toc`(왼쪽 목차 이름), `title`, `subtitle`, `notes`(발표자 노트)만 바꿔도 바로 반영됩니다.
- `nav`가 바뀌는 곳에서 왼쪽 목차의 새 묶음(섹션)이 시작됩니다. (예: `"1 시작"`, `"2 1부 · 돈(생계·행정)"`)
- 제목의 핵심 단어에 손그림 밑줄: `underline: "실제 활용"` — 제목 안에 있는 단어만 적으면 그 자리에 밑줄이 그려집니다. 두 개는 `underline: ["단어1", "단어2"]`
- 쓰는 부품: `cards`(그림 카드·글 카드), `prompts`(요청 문장 카드), `chips`(형광펜 키워드), `steps`(번호 단계), `template`(첫 요청 틀, `{ }`는 형광펜), `miniTable`(작은 표), `linkCards`(링크 카드), `about`(강사 소개), `quote`(한 줄 강조)
- `layout: "table"`은 가로선 비교표(`table.head/rows/summary/source`), `layout: "videoGrid"`는 영상 모음입니다.
- 새 슬라이드를 추가하려면 배열에 `{ id: "my-slide", nav: "…", toc: "…", title: "…", subtitle: "…", notes: […], cards: […] },`를 끼워 넣으면 목차·페이지 번호·전체 보기가 자동으로 따라갑니다.

## 2) 영상 넣는 법 (유튜브 · 쇼츠 · mp4 · 릴스)

`part2-demo` 슬라이드의 `videoGrid.cols` 안에 있는 카드의 주소만 바꾸면 썸네일·재생·원본 링크가 자동으로 붙습니다. (지금은 자리표시 상태이고, 누르면 안내만 뜹니다)

- **유튜브(가로 16:9)**: `{ kind: "youtube", yt: "https://youtu.be/영상ID", title: "캡션" }` — 영상 ID(`dQw4w9WgXcQ` 같은 11자)만 넣어도 됩니다. 누르면 `youtube-nocookie.com/embed/ID?autoplay=1`로 이 자리에서 바로 재생. (`parseYouTubeId()`가 `watch?v=`, `youtu.be/`, `shorts/`, `embed/` 주소를 모두 알아서 처리)
- **쇼츠(세로 9:16)**: `{ kind: "short", yt: "https://www.youtube.com/shorts/영상ID", title: "캡션" }` — 9:16 세로 카드에 썸네일·재생 버튼이 붙고, 누르면 그 자리에서 재생. 아래 `쇼츠 열기` 링크가 함께 생깁니다.
- **직접 mp4**: `{ kind: "mp4", src: "videos/sample.mp4", poster: "videos/sample.jpg", title: "캡션" }` — `index.html` 옆에 `videos/` 폴더를 만들고 파일을 넣으면 `controls playsinline` 영상으로 바로 재생됩니다.
- **인스타그램 릴스 등 외부 카드**: `{ kind: "reel", img: "images/reel.jpg", url: "https://www.instagram.com/reel/…", title: "제목", desc: "설명", placeholder: false }` — 썸네일 + 제목 + `인스타그램 릴스에서 열기` 링크 카드가 되고, `placeholder: true`(또는 `url` 비움)면 자리표시로 남습니다.
- 릴스·패들렛·Slido·포트폴리오 같은 **링크 카드**는 `linkCards: [{ badge, title, desc, display, href, placeholder: true }]` — 실제 주소가 생기면 `href`만 채우고 `placeholder`를 지우세요. (자리표시 칩이 사라지고 새 탭으로 열립니다)

## 3) 강사 모드(관리자) · 따라가기 — 탭 2개로 실시간 수업 데모

같은 브라우저에서 이 파일을 **탭 2개**로 엽니다. 한 탭에서 **`관리자`**를 누르면 그 창이 강사 창이 되고(상단 왼쪽에 빨간 `설명 중` + 슬라이드에 손그림 빨간 테두리, 오른쪽 위는 `설명 표시` 빨간 토글 + `관리자 나가기`로 바뀜), 다른 탭에서 **`따라가기`** 스위치를 켜면 강사가 넘기는 장을 그대로 따라옵니다. (`BroadcastChannel` + `localStorage`라 서버·비용 없이 동작)

- **섹션 공개/비공개**: 관리자 모드에서 왼쪽 목차의 각 섹션 옆 검정/회색 토글을 끄면(OFF) 수강생 화면에서 그 섹션이 목차·전체 보기·다음/이전에서 숨겨지고, 켜면 다시 공개됩니다. 같은 브라우저의 수강생 탭에도 즉시 반영됩니다.
- **설명 표시** 빨간 토글로 `설명 중` 표시(빨간 글씨·목차 배지·빨간 테두리)를 켜고 끌 수 있고, **`관리자 나가기`**로 수강생 모드로 돌아갑니다.
- 실수로 관리자 모드에 들어가는 게 걱정되면 `index.html`의 `const ADMIN_PIN = "";`에 숫자(예: `"2471"`)를 넣으세요. 들어가기 전에 확인 창이 뜹니다. (기본은 빈 문자열이라 바로 켜지고 바로 꺼집니다)
- **다른 기기·다른 브라우저**까지 맞추려면 `SYNC_CONFIG.provider`를 `"firebase"` 또는 `"supabase"`로 바꾸고 같은 이름의 설정 칸과 `Sync.init()` 안의 TODO 자리를 채우면 됩니다. (지금은 `"local"`만 연결되어 있음)

## 4) GitHub Pages 무료 배포 (3줄)

1. GitHub에 새 저장소(Public)를 만들고 이 폴더의 `index.html`·`README.md`(필요하면 `videos/`, `images/`)를 올립니다.
2. 저장소 **Settings → Pages → Build and deployment**에서 Source `Deploy from a branch`, Branch `main` / `/ (root)`를 고르고 저장합니다.
3. 1~2분 뒤 `https://<계정>.github.io/<저장소이름>/` 주소로 폰·노트북 어디서나 열립니다. (서버비 0원, 주소 뒤에 `#part1-admin`처럼 장 이름을 붙여 공유)

> ⚠️ 이 저장소에 올리는 일(외부 공개·배포)은 본인 확인 후에만 진행하세요. 교안에는 실명(강사 오수진) 외에 전화번호·이메일·주소·계좌·민감한 개인 이력은 넣지 않았습니다. 슬라이드를 고칠 때도 같은 원칙을 지켜 주세요.
