# 숙취남 해장지도 (@hangover_lab)

숙취남(@hangover_lab)이 다녀온 맛집 78곳(해장집 39 · 한잔 맛집 39)을 진짜 지도 위에서 보는 웹앱입니다.

- 지도: Kakao Maps JavaScript SDK (앱 `숙취남 해장지도`, JS 키 사용 · 등록 도메인 `https://hangover-lab.github.io`)
- 위치 확인 47곳(좌표 40 · 권역 7), 해장력 별점 28곳, 음주측정 수치 32곳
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
