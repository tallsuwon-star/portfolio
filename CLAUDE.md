# 이성규 포트폴리오 사이트

교육 서비스 운영기획자 이성규(행궁)의 이직용 포트폴리오 사이트. GitHub Pages로 배포한다.

## 먼저 읽을 것
- 지금까지의 대화 맥락, 결정, 피드백, 성과 데이터는 비공개 저장소 `career-private`에 있다.
- 두 저장소는 같은 상위 폴더에 나란히 둔다: `C:\work\portfolio`, `C:\work\career-private`
- 작업 전에 반드시 읽는다. 파일이 없으면 사용자에게 career-private를 내려받았는지 확인한다.
@../career-private/context.md

## 파일 구조
```
index.html            사이트 전체 (HTML + CSS + JS 한 파일)
                      내용 데이터는 <script id="site-data" type="application/json"> 한 곳에 모여 있다.
                      문구·숫자·과제 목록은 이 데이터만 고치면 화면이 바뀐다.
assets/profile.jpg    프로필 사진
data/worklog.json     "요즘 하는 일" 섹션 데이터. 업무보고 앱(TS_SummerVacation)이 공개용 한 줄을 여기에 추가하고 push한다.
                      형식: {"updated":"YYYY-MM-DD","entries":[{"date":"YYYY-MM-DD","items":[{"cat":"AX","text":"..."}]}]}
                      같은 날짜는 덮어쓴다(upsert). 실명·금액·사내 시스템 이름 금지.
assets/intro.mp4      (예정) 입장 화면 영상, 1:1, 5초
assets/profile.mp4    (예정) 소개 섹션 영상, 1:1, 반복 재생
(비공개 자료는 이 저장소에 두지 않는다. ../career-private 저장소에 있다.)
```

## 작업 시작·종료
- 시작할 때: 두 저장소 모두 `git pull` (회사 PC와 집 PC를 오가며 작업한다)
- 끝날 때: 바뀐 저장소를 commit·push. career-private도 잊지 않는다

## 작업 규칙
1. **구성안 먼저.** 구성이나 디자인을 바꿀 때는 코드를 고치기 전에 섹션 구성안을 짧게 보여 주고, 확인을 받은 뒤 고친다.
2. **방향이 틀렸다고 보이면 만들기 전에 먼저 말한다.** 다 만든 뒤 "수정할게요"로 번복하지 않는다.
3. **PC 화면이 메인, 모바일은 반응형.** PC 폭(1280px 안팎)을 기준으로 디자인하고, 모바일은 그에 맞춰 줄어들게 만든다. 수정 후 로컬 서버로 띄워 PC 폭과 390px 폭 모두 확인한다. 휴대폰에는 호버가 없으니 호버에만 의존하는 정보는 두지 않는다.
4. **같은 내용 반복 금지.** 한 성과는 사이트에서 최대 두 번(요약 한 줄 + 자세히 한 번)만 나온다.
5. **숫자를 지어내지 않는다.** 없는 수치는 `<span class="ph">[입력]</span>`으로 비워 두고, 무엇을 측정하면 되는지 알려 준다.
6. **실데이터·개인정보 금지.** 회원·학부모·동료의 실명, 연락처, 주소, 회원 ID, 대외비 수치, 사내 시스템 주소를 사이트·코드·주석·커밋 어디에도 넣지 않는다. 예시는 가명(김룰루 등)과 010-0000-0000만 쓴다.
7. **push 전 점검.** 6번 항목과 토큰·비밀번호·API 키가 없는지 확인하고 결과를 보고한 뒤 push한다.
8. 답변은 한국어로, 짧고 실무적으로. 일상적인 조회·확인은 묻지 말고 바로 한다.

## 디자인 기준
- 톤: 남색(#0B1630) 첫 화면 + 밝은 본문, 강조색 #2F6FED, 글꼴 Pretendard
- 움직임은 "의미 있는 것만": 효과 하나마다 증명하는 문장이 있어야 한다.
- `prefers-reduced-motion`이면 움직임을 끈다. 데이터 절약 모드면 영상을 재생하지 않는다.

## 배포
- 저장소: `tallsuwon-star/portfolio` (Public)
- GitHub Pages: Settings → Pages → Branch `main` / `/(root)`
- 주소: https://tallsuwon-star.github.io/portfolio/
- 검색 노출 차단: `<meta name="robots" content="noindex, nofollow">` 유지
