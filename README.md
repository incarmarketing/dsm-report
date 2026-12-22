# dsm-report

DSM 고객용 보장분석 리포트 보기 화면 (GitHub Pages: https://incarmarketing.github.io/dsm-report/?k=…)

- 이 저장소에는 보기 화면 코드와 썸네일 그림만 있음. 고객 리포트는 DSM 서버(비공개 저장공간)에 있고, 생년월일 6자리가 맞을 때만 1시간짜리 그림 주소를 받아 보여줌
- 링크는 30일 뒤 만료, 생년월일 5번 틀리면 잠김, 설계사가 앱에서 끊을 수 있음
- 서버 함수: incarmarketing/DSM `supabase/functions/rpt`
- 글꼴: SUIT (SIL Open Font License, SUIT-LICENSE.txt)

## card/
설계사 디지털 명함 화면 (`/card/?k=…`). 원본은 incarmarketing/DSM `web/card/index.html`이고 `web/build.py`가 만든 `web/dist/card.html`을 올림. 명함 내용은 DSM 서버(`dsm_vc_open`)에서 받아 옴
