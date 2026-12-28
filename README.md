# Study

소설, 바둑, 음악, 건축 앱을 한 아이콘으로 여는 앱입니다. 누르면 마지막에 보던 과목이 바로 열립니다. [Daily](https://github.com/cocik123/daily)와 같은 틀이고 과목만 다릅니다.

- 열기: https://cocik123.github.io/study/ (폰에서 열고 "홈 화면에 추가")
- 과목 탭을 꾹 누르면 떠오릅니다. 그대로 좌우로 끌어 놓으면 순서가 바뀌고, 그 기기에 저장됩니다.
- 각 앱은 따로 있습니다: [daily-novel](https://github.com/cocik123/daily-novel), [daily-baduk](https://github.com/cocik123/daily-baduk), [daily-music](https://github.com/cocik123/daily-music), [daily-architecture](https://github.com/cocik123/daily-architecture). 새 과목은 `index.html`의 `APPS`에 한 줄을 더하고 `sw.js`의 `V` 번호를 올립니다.
- 같은 주소(origin)를 쓰므로 Daily에서 쌓은 바둑, 음악, 소설 기록이 그대로 이어집니다.
