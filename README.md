# 김예진 포트폴리오

김예진의 포트폴리오 사이트입니다. 커리어와 작업물을 정리했고, 작업은 마케팅과 디자인으로 나눠 두었습니다.
사이트 성과는 GA4로 측정하고, 매일 정리한 리포트를 노션에 저장합니다.

- 사이트: https://cocomidoda-cpu.github.io/
- 성과 리포트: [Notion](https://orchid-shad-da1.notion.site/4268cf1ec11b81a79781d89fd7f86ca5?v=4268cf1ec11b81718536000cf6236954)
- 사용 기술: HTML·CSS·JS, three.js(3D 램프), Lenis(부드러운 스크롤), GTM·GA4, Claude Code

### 구성

한 페이지 안에 아래 순서로 이어집니다.

- **Home:** 어떤 일을 하는 사람인지 한 줄로 소개
- **About:** 경력(공간조명 → 애드), 교육, 스킬, 자격증
- **Work:** 작업물을 마케팅과 디자인으로 나누고, 카드마다 회사(COMPANY)·개인(PERSONAL) 작업을 표시
  - 마케팅: 광고트럭 콘텐츠 마케팅, 네이버 블로그, 이메일 마케팅, SNS 채널, 홈페이지 SEO 포스팅, 개인 블로그 등
  - 디자인: 회사소개서, 솔루션 플라이어, 인포그래픽, 데이터 리포트, 상세페이지, 웹 리디자인 등
  - 카드를 누르면 문제·한 일·결과를 담은 상세보기가 열립니다
- **Contact:** 전화·메일·Behance

더 보기: [공고별 버전](#공고별-버전) · [측정](#측정-gtm--ga4) · [성과 리포트 자동화](#성과-리포트-자동화-ga4-data-api--claude-code)

## 공고별 버전

같은 페이지에 `?for=`를 붙이면 그 공고에 맞춘 버전이 열립니다. 붙이지 않으면 공통 페이지입니다.

| 링크 | 탭 제목 | 첫 화면 문구 | Main 작업 | 목록 순서 | 그 밖에 |
|---|---|---|---|---|---|
| `/` (공통) | 콘텐츠 기획·디자인 올라운더 | OOH에 대한 흥미와 데이터를 바탕으로 비즈니스 기회를 만드는 콘텐츠 마케터 | 네이버 블로그 · 메일 · 잘룸 | Marketing 먼저 | |
| `/?for=marketing` | B2B 콘텐츠 마케터 | 데이터를 바탕으로 문의와 판매를 만들어 가는 B2B 콘텐츠 마케터 | 광고트럭 콘텐츠 마케팅 | Marketing 먼저 | About에 Core Competencies 추가 |
| `/?for=design` | 콘텐츠 디자이너 | 공통과 같음 | B2B 문서 디자인 · 광고트럭 · 잘룸 | Design 먼저 | |
| `/?for=commerce` | 커머스 디자이너 | 공통과 같음 | 잘룸 · B2B 문서 디자인 · 광고트럭 | Design 먼저 | |

Main 작업은 각 분류 맨 위로 올라가고 `Main` 표시가 붙습니다. 나머지 내용과 디자인은 모든 버전이 같습니다.

### 지원서에 넣는 주소

지원서에는 `/marketing/`, `/design/`, `/commerce/` 같은 짧은 주소를 넣습니다. 열면 해당 버전으로 넘어갑니다.
링크 뒤에 꼬리표(UTM)를 붙이면 GA4에서 어느 채널·회사로 들어왔는지 나눠 볼 수 있습니다.

```
https://cocomidoda-cpu.github.io/marketing/?utm_source=saramin&utm_medium=resume&utm_campaign=acme
```

사람인(`utm_source`)에 낸 이력서(`utm_medium`)의 링크로, acme(`utm_campaign`) 지원 건이라는 뜻입니다.

## 측정 (GTM · GA4)

GTM 컨테이너 `GTM-N8SN6TNB`가 GA4(`G-YKLTHGBV9Z`)로 데이터를 보냅니다.
페이지 조회와 모든 이벤트에는 `portfolio_version`(버전 이름, 없으면 `common`)이 붙어서,
어느 버전 링크에서 일어난 행동인지 나눠 볼 수 있습니다.

### 지금 GA4에 들어오는 이벤트

| 알고 싶은 것 | 이벤트 | 매개변수 (GA4 맞춤 측정기준) | 들어오는 값 |
|---|---|---|---|
| 어느 버전 링크로 들어왔나 | 모든 이벤트 | `portfolio_version` | `common`, `marketing`, `design`, `commerce` … |
| 얼마나 내려 읽었나 | `scroll_depth` | `scroll_percent` | `25`, `50`, `75`, `90` |
| About의 어느 섹션까지 봤나 | `about_section_view` | `about_section` | `profile`, `career`, `core`, `education` |
| 어떤 작업을 눌렀나 | `work_click` | `work_name`, `work_id` | 작업 제목, 카드 id |
| 작업 상세를 끝까지 읽었나 | `work_detail_complete` | `work_id` | 카드 id (상세를 열 때마다 한 번) |
| 연락하려 했나 | `contact_click` | `contact_method` | `phone`, `email`, `behance` |
| 외부 링크로 나갔나 | `click` (GA4 기본) | 링크 주소 | |

`page_view`, `scroll`(90%), `first_visit`, `user_engagement`는 GA4가 자동으로 수집합니다.
`scroll_depth`와 `work_click`은 GTM의 스크롤·클릭 트리거로 만들고, 나머지는 `site.js`가 `dataLayer`에 넣은 이벤트를 GTM이 GA4로 넘깁니다.

GA4에서 보는 법: 탐색 → 자유 형식으로 가서 행에 `portfolio_version`과 `work_name`, 값에 이벤트 수를 두고, 필터를 `이벤트 이름 = work_click`으로 겁니다.
그러면 공고별로 어떤 작업이 눌렸는지 나옵니다.

## 성과 리포트 자동화 (GA4 Data API × Claude Code)

포트폴리오도 하나의 마케팅 채널로 보고 운영합니다.
지원한 회사가 실제로 링크를 열었는지, 어떤 작업이 끝까지 읽히는지를 매일 확인하고, 작업 순서와 첫 화면 문구를 고치는 근거로 씁니다.

1. **수집:** 위 이벤트가 GTM을 거쳐 GA4에 쌓입니다.
2. **추출:** Python 스크립트가 GA4 Data API(서비스 계정, 읽기 전용)로 전날 데이터를 가져옵니다.
   GA4에 맞춤 측정기준을 새로 등록하면 코드를 고치지 않아도 리포트에 자동으로 들어갑니다.
3. **해석·정리:** 매일 오전 9시 Claude Code 예약 작업이 스크립트를 실행하고, 결과를 해석해 노션 데이터베이스에 하루 한 장씩 리포트를 만듭니다.

리포트 모음: [포트폴리오 GA 일일 리포트 (Notion)](https://orchid-shad-da1.notion.site/4268cf1ec11b81a79781d89fd7f86ca5?v=4268cf1ec11b81718536000cf6236954)

리포트에 담기는 것:

- 회사 링크가 열렸는지, 몇 시에 얼마나 머물렀는지, 30일 동안 한 번도 열리지 않은 링크 (회사 이름은 '회사 A'처럼 가려서 씁니다)
- 전날·지난주 같은 요일·최근 7일 평균과 비교한 방문 변화
- 유입 경로, 많이 본 페이지, 기기·지역
- 스크롤 깊이, About 섹션 도달, 작업 클릭부터 끝까지 읽기까지의 흐름
- 그날 눈여겨볼 점과 개선 제안
