# 이성규 포트폴리오 사이트

교육 서비스 운영기획자 이성규(행궁)의 이직용 포트폴리오 사이트. GitHub Pages로 배포한다.

## 먼저 읽을 것
- 지금까지의 대화 맥락, 결정, 피드백, 성과 데이터는 비공개 저장소 `career-private`에 있다.
- 두 저장소는 같은 상위 폴더에 나란히 둔다: `C:\work\portfolio`, `C:\work\career-private`
- 작업 전에 반드시 읽는다. 파일이 없으면 사용자에게 career-private를 내려받았는지 확인한다.
@../career-private/context.md

## 파일 구조
```
index.html            사이트 전체 (HTML + CSS + JS 한 파일). 영상·사진은 base64로 안에 내장돼 있다.
                      프로젝트 6개는 data 배열, FAQ 17개는 answers 배열, 역할별 체험은 access/labels/users에 있다.
                      방문 통계(Umami) 코드는 <head>의 /*ANALYTICS-START*/ ~ /*ANALYTICS-END*/ 사이에 있다.
                      OJT 공개용 4장은 <template id="ojtTpl">에 있다.
ops/index.html        운영·서비스 기획 포트폴리오 (별도 페이지, 주소 /portfolio/ops/). 같은 Umami 사이트 ID를 쓰고 이벤트명은 ops- 로 시작한다.
data/worklog.json     (현재 사이트에서 쓰지 않음) 예전 "요즘 하는 일" 섹션 데이터. 새 사이트에는 해당 섹션이 없다.
assets/               현재 비어 있음. 영상·사진은 index.html에 내장돼 있다. (assets/README.md 참고)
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
5. **숫자를 지어내지 않는다.** 확인되지 않은 수치는 공개 화면에 쓰지 않고 빼 둔다. `[입력]` 같은 빈칸은 사이트에 남기지 않는다. 무엇을 측정하면 되는지는 사용자에게 알려 주고, 빈칸 목록은 career-private에 둔다.
6. **실데이터·개인정보 금지.** 회원·학부모·동료의 실명, 연락처, 주소, 회원 ID, 대외비 수치, 사내 시스템 주소를 사이트·코드·주석·커밋 어디에도 넣지 않는다. 예시는 가명(김룰루 등)과 010-0000-0000만 쓴다.
7. **push 전 점검.** 6번 항목과 토큰·비밀번호·API 키가 없는지 확인하고 결과를 보고한 뒤 push한다.
8. 답변은 한국어로, 짧고 실무적으로. 일상적인 조회·확인은 묻지 말고 바로 한다.

## 디자인 기준
- 톤: 짙은 네이비 첫 화면 + 밝은 본문, 저채도 녹색 강조(v10 기준). 색·글꼴은 index.html의 CSS가 정본이다.
- 움직임은 "의미 있는 것만": 효과 하나마다 증명하는 문장이 있어야 한다.
- `prefers-reduced-motion`이면 움직임을 끈다. 데이터 절약 모드면 영상을 재생하지 않는다.

## 배포
- 저장소: `tallsuwon-star/portfolio` (Public)
- GitHub Pages: Settings → Pages → Branch `main` / `/(root)`
- 주소: https://tallsuwon-star.github.io/portfolio/
- 검색 노출 차단: `<meta name="robots" content="noindex, nofollow">` 유지

## 방문 통계 (Umami)
- 공개 주소(tallsuwon-star.github.io)에서만 전송한다. 본인 접속 제외: 주소 끝에 `?notrack`을 붙여 기기마다 한 번 열기.
- 이벤트: project_open, demo_open, faq_answer(질문은 이메일·긴 숫자를 가리고 150자까지), contact_click. 출처는 `utm_source`가 saramin / jobkorea / other 중 무엇인지만 `src`로 붙인다.
- 통계 화면으로 가는 숨은 입구가 있다. 방법은 공개 저장소에 적지 않는다(career-private/context.md 참고).
- Share URL은 켜지 않는다.
