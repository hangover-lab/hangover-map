# 숙취남 해장지도 (@hangover_lab)

숙취남(@hangover_lab)이 다녀온 맛집 77곳(해장집 38 · 한잔 맛집 39)을 진짜 지도 위에서 보는 웹앱입니다.

- 지도: Kakao Maps JavaScript SDK (앱 `숙취남 해장지도`, JS 키 사용 · 등록 도메인 `https://hangover-lab.github.io`)
- 위치 확인 62곳(좌표 55 · 권역 7), 해장력 별점 33곳, 음주측정 수치 31곳
- 검색 등록용 `robots.txt` · `sitemap.xml` · `<link rel="canonical">` 포함 (`https://hangover-lab.github.io/hangover-map/`)
- 상호·메뉴·지역 검색, 권역/별점 필터, 카카오맵·구글맵 길찾기, 유튜브 쇼츠·인스타 릴스 링크

`index.html` 한 파일로 동작하며, 지도 타일·클러스터·커스텀 핀은 Kakao Maps SDK로 그립니다. 데이터는 `hangover_map_places.json`에서 빌드했습니다.

지도 © Kakao Maps

## 📊 가게정보 — 구글 시트에서 바로 수정

가게 이름·대표메뉴·한 줄 코멘트·별점·주소·좌표·수치·영상 링크를 구글 시트에서 고치면 사이트에 바로 반영됩니다. 첫 화면은 내장 데이터로 즉시 그리고, 백그라운드에서 시트를 받아 바뀐 것만 다시 그립니다.

- 시트: **「숙취남 해장지도 가게정보」** (탭 `가게정보` · `안내`) — https://docs.google.com/spreadsheets/d/1E1w6Ixi8Aq1pn_0l0fwme6yjt4zcLJzwG70pB6yrv24/edit
- 열: `id` · `tab`(나가서/방구석) · `place` · `category`(오늘의해장/오늘의음주/집밥·라면 등) · `region` · `menu` · `stars` · `comment` · `hangover` · `address` · `lat` · `lng` · `bac_before` · `bac_after` · `bac_1h` · `youtube_url` · `insta_url` · `status`(visible/hidden)
- 행을 지우지 않고 `status`를 `hidden`으로 두면 숨김, `visible`로 되돌리면 다시 보입니다. 맨 아래에 행을 추가하면 새 가게·편이 목록에 나옵니다.
- 서버: 같은 Apps Script 웹 앱의 `?mode=places` (JSONP `callback` 지원). 한줄평 API(`place_id`, POST 등록)는 그대로입니다.

## 💬 한줄평(댓글) — 구글 시트 연동

가게·방구석 해장 상세 시트 맨 아래에서 **로그인 없이** 닉네임(최대 20자)·한줄평(최대 300자)을 남길 수 있습니다.

- 저장 위치: 구글 시트 **「숙취남 해장지도 댓글」** (탭 `댓글`) — https://docs.google.com/spreadsheets/d/1dCiRkap94dU6JIamO0fYO4mZyJmrzE2tG5u2hr78EoM/edit
- 열: `id` · `place_id` · `place_name` · `nickname` · `comment` · `created_at` · `status`
- **관리 방법**: `status`가 `visible`(또는 빈칸)인 행만 지도에 보입니다. `hidden`으로 바꾸거나 행을 지우면 즉시 사라집니다.
- 서버: Apps Script 웹 앱 **「숙취남 해장지도 댓글 API」** (실행: 나 · 액세스: 모든 사용자). 조회는 JSONP(`/exec?place_id=p75&callback=cb`), 등록은 `text/plain` POST.

## 🙋 유저 제보 — 방문자가 로그인 없이 핀 찍기

방문자가 가게를 추천하면 지도에 **🙋 유저 제보** 핀(청록색)이 바로 뜹니다. 숙취남이 직접 다녀온 🔥 오늘의해장·🍺 오늘의음주 핀과 색·모양·아이콘으로 구분됩니다.

- 저장 위치: 구글 시트 **「숙취남 해장지도 댓글」** (탭 `유저제보`) — https://docs.google.com/spreadsheets/d/1dCiRkap94dU6JIamO0fYO4mZyJmrzE2tG5u2hr78EoM/edit
- 열: `id` · `place` · `region` · `menu` · `comment` · `address` · `lat` · `lng` · `nickname` · `created_at` · `status`
- **관리 방법**: `status`가 `visible`(또는 빈칸)인 행만 지도에 보입니다. `hidden`으로 바꾸거나 행을 지우면 즉시 사라집니다.
- 입력: 지도 위 **`📍 제보하기`** → 가게 이름(필수)·동네/지역·추천 메뉴·한줄 추천 이유·주소·닉네임(비우면 익명) → **`📍 지도에서 위치 찍기`**로 지도를 한 번 눌러 좌표를 지정(안 찍어도 목록에는 등록).
- 서버: 같은 Apps Script 웹 앱의 `?mode=reports`(JSONP) 조회, `{"action":"report", ...}` `text/plain` POST 등록. 길이 제한: 가게명 50 · 지역 40 · 메뉴 60 · 추천이유 200 · 주소 100 · 닉네임 20자.

## 📍 내 주변 — 거리순 · 내 주변 인정 TOP 5

지도 위 **`📍 내 주변`**(목록 헤더에도 있음)을 누르면 브라우저 위치 권한을 받아 내 위치에 파란 점을 찍고, `🏃 나가서 해장` 목록(🙋 유저 제보 포함)을 가까운 순으로 정렬합니다. 카드·상세 시트에 `📍 420m` / `📍 1.8km` 배지가 붙고, 좌표가 없는 권역·영상만 항목은 맨 뒤로 갑니다. 버튼을 다시 누르거나 **`⤢ 전체 보기`**를 누르면 기본 순서로 돌아갑니다.

- 위치는 브라우저 안에서만 쓰고 서버로 보내지 않습니다. 권한을 거부하면 「위치 권한을 허용하면 가까운 해장집부터 볼 수 있어요」 안내만 뜹니다.
- 내 주변이 켜져 있는 동안 목록 맨 위의 **🏆 인기 TOP 5**는 **🏆 내 주변 인정 TOP 5**(반경 5km, 없으면 10km · ❤️ 인정 많은 순)로 바뀌고, 각 줄에 가게명·거리·❤️ 수가 함께 나옵니다. 반경 10km 안에 인정 받은 집이 없으면 이 블록은 나오지 않습니다.

## ❤️ 인정(좋아요) · 목록 기본 정렬 · 인기 TOP 5

`🏃 나가서 해장`과 `🏠 방구석 해장` 목록은 둘 다 **❤️ 인정이 많은 순서**가 기본입니다. 인정 수가 같으면 `🏃 나가서 해장`은 기존 차례(🙋 유저 제보 → 🔥 오늘의해장 → 🍺 오늘의음주, 그 안에서 해장력 별표 → 조회수 → 이름), `🏠 방구석 해장`은 해장력 별표 → 조회수 → 이름 순서입니다. `📍 내 주변`이 켜져 있는 동안은 가까운 거리순이 1순위로 남고, 같은 거리(±1m) 안에서만 인정 수가 순서를 가릅니다. 좋아요를 불러오거나 상세 시트에서 **`🤍 인정 N`** 버튼을 누르면 목록이 그 자리에서 다시 정렬됩니다.

상세 시트 상단의 **`🤍 인정 N`** 버튼을 누르면 **`❤️ 인정 N+1`** 로 바뀌고, 목록 카드에는 `❤️ N` 배지가, 목록 맨 위에는 **🏆 인기 TOP 5**(❤️ 인정 많은 순)가 뜹니다. 좋아요가 하나도 없으면 TOP 5 영역은 나오지 않습니다.

- 저장 위치: 구글 시트 **「숙취남 해장지도 댓글」** (탭 `좋아요`) — https://docs.google.com/spreadsheets/d/1dCiRkap94dU6JIamO0fYO4mZyJmrzE2tG5u2hr78EoM/edit
- 열: `place_id` · `count` · `updated_at` (`place_id`는 `p33`·`h12`·제보 `r…`)
- **관리 방법**: `count`를 직접 고치거나 행을 지우면 사이트 숫자가 그대로 바뀝니다(0이면 표시 안 함).
- 같은 버튼을 다시 누르면 취소(`-1`)되며, 누가 눌렀는지는 사이트가 `localStorage`(`hm.likes`)에만 기억합니다(개인 식별 정보는 서버에 저장하지 않음).
- 서버: 같은 Apps Script 웹 앱(버전 4)의 `?mode=likes`(JSONP, `{"ok":true,"likes":{"p01":3}}`) 조회, `{"action":"like","place_id":"p01","delta":1|-1}` `text/plain` POST. 0 미만으로 내려가지 않고 `LockService`로 동시 증가를 보호합니다.
