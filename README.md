# nba-scouting

NBA 선수 1페이지 스카우팅 리포트와 팀 분석 리포트를 모아 두는 저장소예요.

## 구조
- `index.html`: 선수·팀 목록과 링크
- `<선수>.html`: 선수당 파일 하나 (예: `lebron-james.html`)
- `<팀약어>.html`: 팀 분석 (예: `por.html`)
- `README.md`: 이 문서

선수와 팀이 늘면 `players/`, `teams/` 폴더로 나눠요.

## 규칙
1. 파일명은 영문 소문자와 하이픈만 써요.
2. 한 선수는 HTML 하나로, 데이터는 `PLAYER` 객체에 모아요.
3. 출처는 Basketball-Reference예요. 하단에 기준일을 적고, 추정값은 표시하고, 값이 없으면 '–'로 써요.
4. 갱신은 같은 파일을 덮어쓰고 기준일만 바꿔요.
5. `?embed=1`과 A4 인쇄 규격은 모든 파일에 똑같이 써요.
6. 커밋 메시지는 `add lebron-james`, `update lebron-james` 형식으로 써요.
7. 노션에는 URL만 걸어요.
