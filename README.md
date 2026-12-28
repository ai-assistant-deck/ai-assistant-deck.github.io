# 돈과 내 꿈을 지키는 나만의 AI 비서 — 웹 슬라이드 교안

외부 CDN·서버 없이(온라인일 때 Pretendard 폰트만 불러옴) **HTML 파일 하나로** 열리는 90분 특강용 웹 슬라이드 교안입니다.
브라우저에서 `index.html`을 두 번 클릭하면 바로 열리고, 인터넷이 없어도 시스템 폰트로 깔끔하게 보입니다.

- 위/아래 이동: `←` `→`, `Space` (Shift+Space 이전), `Home`/`End`
- `N` 메모 · `G` 전체 보기 · `F` 전체 화면 · `T` 목차 접기/펼치기 · `Esc` 닫기
- 주소에 `#슬라이드id`가 붙어 새로고침해도 같은 장이 열립니다. (예: `index.html#practice-1`)
- 오른쪽 **워크시트 패널**(`내 작업표` · `프롬프트 모음` · `체크리스트`)은 적는 대로 이 브라우저에 저장됩니다. `접기` / `워크시트 열기`로 접고 펼칩니다.

---

## 1) 내용 고치는 법 — `SLIDES` 배열만 수정

`index.html`을 메모장/VS Code로 열고 `<script>` 맨 위의 **`SLIDES = [ ... ]`**를 고치면 됩니다. 자세한 항목 설명은 코드 안의 한글 주석을 그대로 보면 됩니다.

- 슬라이드 하나 = `{ ... }` 한 덩어리. `id`(주소용 영문), `toc`(왼쪽 목차 이름), `title`, `subtitle`, `notes`(발표자 노트)만 바꿔도 바로 반영됩니다.
- `nav`가 바뀌는 곳에서 왼쪽 목차의 새 묶음(섹션)이 시작됩니다. (예: `"1 시작"`, `"2 1부 · 돈(생계·행정)"`)
- 제목의 핵심 단어에 손그림 밑줄: `underline: "실제 활용"` — 제목 안에 있는 단어만 적으면 그 자리에 밑줄이 그려집니다. 두 개는 `underline: ["단어1", "단어2"]`
- 쓰는 부품: `cards`(그림 카드·글 카드), `prompts`(요청 문장 카드), `chips`(형광펜 키워드), `steps`(번호 단계), `template`(첫 요청 틀, `{ }`는 형광펜), `miniTable`(작은 표), `linkCards`(링크 카드), `about`(강사 소개), `quote`(한 줄 강조)
- `layout: "table"`은 가로선 비교표(`table.head/rows/summary/source`), `layout: "videoGrid"`는 영상 모음, `layout: "practice"`는 빈칸 채우기 실습 슬라이드입니다.
- 새 슬라이드를 추가하려면 배열에 `{ id: "my-slide", nav: "…", toc: "…", title: "…", subtitle: "…", notes: […], cards: […] },`를 끼워 넣으면 목차·페이지 번호·전체 보기가 자동으로 따라갑니다.

## 2) 영상 넣는 법 (유튜브 · 쇼츠 · mp4 · 릴스)

`part2-demo` 슬라이드의 `videoGrid.cols` 안에 있는 카드의 주소만 바꾸면 썸네일·재생·원본 링크가 자동으로 붙습니다. (지금은 자리표시 상태이고, 누르면 안내만 뜹니다)

- **유튜브(가로 16:9)**: `{ kind: "youtube", yt: "https://youtu.be/영상ID", title: "캡션" }` — 영상 ID(`dQw4w9WgXcQ` 같은 11자)만 넣어도 됩니다. 누르면 `youtube-nocookie.com/embed/ID?autoplay=1`로 이 자리에서 바로 재생. (`parseYouTubeId()`가 `watch?v=`, `youtu.be/`, `shorts/`, `embed/` 주소를 모두 알아서 처리)
- **쇼츠(세로 9:16)**: `{ kind: "short", yt: "https://www.youtube.com/shorts/영상ID", title: "캡션" }` — 9:16 세로 카드에 썸네일·재생 버튼이 붙고, 누르면 그 자리에서 재생. 아래 `쇼츠 열기` 링크가 함께 생깁니다.
- **직접 mp4**: `{ kind: "mp4", src: "videos/sample.mp4", poster: "videos/sample.jpg", title: "캡션" }` — `index.html` 옆에 `videos/` 폴더를 만들고 파일을 넣으면 `controls playsinline` 영상으로 바로 재생됩니다.
- **인스타그램 릴스 등 외부 카드**: `{ kind: "reel", img: "images/reel.jpg", url: "https://www.instagram.com/reel/…", title: "제목", desc: "설명", placeholder: false }` — 썸네일 + 제목 + `인스타그램 릴스에서 열기` 링크 카드가 되고, `placeholder: true`(또는 `url` 비움)면 자리표시로 남습니다.
- 릴스·패들렛·Slido·포트폴리오 같은 **링크 카드**는 `linkCards: [{ badge, title, desc, display, href, placeholder: true }]` — 실제 주소가 생기면 `href`만 채우고 `placeholder`를 지우세요. (자리표시 칩이 사라지고 새 탭으로 열립니다)

## 3) 실습 슬라이드 (`layout: "practice"`) — 빈칸 채우기 + 바로 복사 + `✓ 끝냈습니다`

지금 교안에는 실습이 2장 있습니다 — `practice-1` (`실습 1-1 · 공고 거르는 내 조건표`, 1부 끝), `practice-2` (`실습 2-1 · 내 비서 첫 세팅하기`, 5 실습 첫 장).

```js
{
  id: "practice-1", layout: "practice", nav: "2 1부 · 돈(생계·행정)",
  toc: "실습 1-1 · 공고 거르는 내 조건표", badge: "실습 1-1",
  title: "공고 거르는 내 조건표", underline: "내 조건표", subtitle: "…",
  steps: [ { title: "…", desc: "…" } ],                 // ①②③④ 번호 단계
  sooner: "먼저 끝나면 안내 한 줄", later: "늦어지면 안내 한 줄",   // 가로선 아래 두 줄
  prompt: {
    title: "내 조건표 만들기",
    template: "나는 {{what}}이야. … {{count}}을 …",
    fields: {
      what:  { label: "① 내가 하는 일", type: "text", placeholder: "예: …" },   // 인라인 빈칸(input)
      count: { label: "④ 결과 개수", type: "select", options: ["5건","3건","10건"], default: "5건" }  // 드롭다운
    }
  },
  notes: [ … ]
}
```

- 이 모양의 객체를 `SLIDES`에 끼워 넣기만 하면 목차·완료 집계·관리자 현황판에 **자동으로** 붙습니다.
- 오른쪽 카드의 **`복사`**를 누르면 채운 값 그대로 치환된 완성 문장이 클립보드에 복사되고 `복사됐어요 ✓` 피드백이 뜹니다. 비워 둔 빈칸은 `______` 밑줄로 남습니다.
- 빈칸·드롭다운 값은 입력 즉시 `localStorage`(`deck:practice:<슬라이드id>`)에 저장돼 새로고침해도 유지됩니다.
- **`끝냈습니다`** 버튼은 누를 때마다 완료 ↔ 취소가 토글되고(완료는 초록 채움 + `✓ 끝냈습니다`), 완료 상태는 `{ slideId, clientId, done, updatedAt }`로 `localStorage`·`BroadcastChannel`에 즉시 동기화됩니다.

## 4) 워크시트 패널 · 관리자 모드 · 따라가기 · 실습 완료 집계

- **워크시트 패널**: 오른쪽 고정 패널. 탭 3개(`내 작업표` · `프롬프트 모음` · `체크리스트`)에 자유롭게 적으면 `localStorage`(`deck:worksheet`)에 자동 저장됩니다. 아래 버튼은 **`복사`**(현재 탭 내용) · **`파일로 받기`**(`.md` 다운로드) · **`파일 불러오기`**(`.md`/`.txt`를 현재 탭에 불러와 저장). 좁은 화면(≤900px)에서는 오른쪽에서 열리는 드로어로 동작합니다. 기본 템플릿에는 개인정보가 없습니다.
- **강사 모드(관리자)**: 같은 브라우저에서 이 파일을 **탭 2개**로 열고, 한 탭에서 **`관리자`**를 누르면 그 창이 강사 창이 됩니다(빨간 `설명 중` + 빨간 테두리, 오른쪽 위 `설명 표시` 토글 + `실습 완료 현황` + `관리자 나가기`). 다른 탭에서 **`따라가기`**를 켜면 강사가 넘기는 장을 그대로 따라옵니다. (`BroadcastChannel` + `localStorage`, 서버·비용 0원)
- **섹션 공개/비공개**: 관리자 모드의 왼쪽 목차 섹션 토글(OFF)로 수강생 화면에서 그 섹션을 숨기고 다시 공개합니다.
- **실습 완료 집계 (관리자 모드 전용)**
  - 실습 슬라이드 상단 배지 옆에 **`완료 N명`** 배지가 실시간으로 표시됩니다.
  - 왼쪽 목차의 실습 항목 옆에도 작은 **`완료 N`** 배지가 뜹니다.
  - 왼쪽 사이드바 아래 **`실습 완료 현황`** 패널: 실습별 완료 인원 + 테스트용 **`시뮬레이션 +1`**(가짜 수강생 1명이 모든 실습을 끝낸 것으로 더함) · **`초기화`** 버튼. 상단 `실습 완료 현황` 버튼으로 패널을 켜고 끌 수 있습니다.
  - 각 브라우저는 고유 `clientId`(UUID, `localStorage` `deck:clientId`)를 갖고, 완료 상태는 `deck:completions`에 `{ clientId: { slideId: { done, updatedAt } } }` 모양으로 모입니다.
- **가능한 범위를 솔직하게**: 지금 기본 설정(`provider: "local"`)에서는 **같은 브라우저의 탭·창끼리만** 즉시 합산됩니다. **서로 다른 기기(수강생 스마트폰 ↔ 강사 노트북)의 실시간 집계는 아래 5)처럼 `SYNC_CONFIG`에 무료 DB를 연결해야 켜집니다.**
- 실수로 관리자 모드에 들어가는 게 걱정되면 `index.html`의 `const ADMIN_PIN = "";`에 숫자(예: `"2471"`)를 넣으세요. (기본은 빈 문자열이라 바로 켜지고 바로 꺼집니다)

## 5) 다른 기기 실시간 집계 — `SYNC_CONFIG` 무료 DB 연결 (선택)

완료 상태 어댑터 훅은 `CompletionSync` 객체의 **`reportCompletion(rec)`** · **`subscribeCompletions(cb)`** 두 함수로 분리되어 있습니다. `SYNC_CONFIG`를 바꾸면 화면 코드는 그대로 두고 연결만 바뀝니다.

- `provider: "local"` *(기본)* — 같은 브라우저 탭·창끼리만 즉시 동기화. 비용·설정 0.
- `provider: "firebase"` — Firebase Realtime Database(무료 Spark 요금제) REST 스트리밍으로 다른 기기의 완료까지 실시간 합산.
  1. Firebase 콘솔에서 프로젝트 → **Realtime Database** 만들기 → 데이터베이스 URL 확인(예: `https://내프로젝트-default-rtdb.firebaseio.com`).
  2. `SYNC_CONFIG`에서 `provider: "firebase"`, `firebase: { databaseURL: "https://…firebaseio.com", path: "decks/ai-biseo" }` 로 채웁니다.
  3. 수업 중에만 여는 DB라면 Rules를 테스트용으로 열어 둡니다(끝나면 닫으세요): `{ "rules": { "decks": { ".read": true, ".write": true } } }`
  4. 동작: 완료를 누르면 `…/<path>/completions/<clientId>/<slideId>.json`에 `{ done, updatedAt }`을 PUT 하고, 모든 기기는 `…/<path>/completions.json`을 `EventSource`로 구독해 합산합니다. (`초기화`는 그 경로를 `null`로 비웁니다)
- `provider: "supabase"` — Supabase 무료 프로젝트의 REST를 3초마다 폴링해 합산합니다.
  1. 테이블 `deck_completions` 만들기: `client_id text`, `slide_id text`, `done boolean`, `updated_at bigint`, 기본키 `(client_id, slide_id)`.
  2. `provider: "supabase"`, `supabase: { url: "https://…supabase.co", anonKey: "…", table: "deck_live", id: "ai-biseo" }` 채우기. (RLS는 수업용 익명 읽기/쓰기 허용 필요)
- ⚠️ 어느 쪽이든 공개 DB에는 **민감한 내용을 올리지 마세요.** 완료 집계에는 무작위 `clientId`와 `slideId`·`done`·시각만 들어가고 이름·연락처는 전혀 전송되지 않습니다.
- 다른 기기까지 켜지면 `실습 완료 현황` 패널 아래 안내 문구가 자동으로 “다른 기기의 완료도 실시간으로 합산됩니다”로 바뀝니다.

## 6) GitHub Pages 무료 배포 (3줄)

1. GitHub에 새 저장소(Public)를 만들고 이 폴더의 `index.html`·`README.md`(필요하면 `videos/`, `images/`)를 올립니다.
2. 저장소 **Settings → Pages → Build and deployment**에서 Source `Deploy from a branch`, Branch `main` / `/ (root)`를 고르고 저장합니다.
3. 1~2분 뒤 `https://<계정>.github.io/<저장소이름>/` 주소로 폰·노트북 어디서나 열립니다. (서버비 0원, 주소 뒤에 `#practice-1`처럼 장 이름을 붙여 공유)

> ⚠️ 이 저장소에 올리는 일(외부 공개·배포)은 본인 확인 후에만 진행하세요. 교안에는 실명(강사 오수진)과 한 줄 소개 외에 전화번호·이메일·주소·계좌·병원명·민감한 금액 같은 개인정보를 넣지 않았습니다. 슬라이드·실습 프롬프트·워크시트 기본 템플릿을 고칠 때도 같은 원칙을 지켜 주세요.
