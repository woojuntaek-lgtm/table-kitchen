# 판다 표 주방

13만 원이 19만 원으로? — 판다스(pandas)로 표 다루기를 손으로 체험하는 앱입니다. 가격표의 중복 한 줄 때문에 조용히 늘어난 매출(첫 장면), 인덱스·컬럼·밸류·시리즈로 보는 데이터프레임 구조, sep·encoding·index_col을 골라 보는 read_csv, shape·head·dtypes 첫 점검, isna().sum()으로 빈칸 세기, 빈칸 하나에 실수로 바뀌는 정수 열, 퀴즈 ①(평균 20), dropna의 함정과 how='all', fillna(0)·평균·ffill 비교, 쉼표에 막히는 to_numeric, 조건 골라내기와 loc, 단계별 groupby, pivot_table과 melt, inner·left merge와 퀴즈 ②(4줄), concat, 그리고 drop_duplicates와 validate로 막는 늘어난 줄까지 담았습니다. 파이썬 10 부록이며, 파일 하나(`index.html`)로 인터넷 없이 동작합니다.

## 구성
- ① 표·읽기: 첫 장면, 데이터프레임 구조, read_csv 옵션, 첫 점검
- ② 빈칸·타입: 결측치 세기, 정수 → 실수, 퀴즈 ①, dropna, fillna·ffill, to_numeric
- ③ 고르고 묶기: 조건 골라내기·loc, groupby, pivot_table·melt
- ④ 합치기: 퀴즈 ②, merge(inner·left), concat, 첫 장면의 비밀, 코드, 세 줄 정리, 생각해 볼 질문

표의 수치(주문·가격, 센서 기록, 생산·수율, 고객·금액, 월 매출)는 설명을 위한 가상 예시이며, 출력은 원고 기준 pandas 3.0.5에 맞췄습니다.

## 라이선스
- 코드: [MIT](LICENSE)
- 해설·문항·문구: [CC BY-NC 4.0](LICENSE-CONTENT.md)

© 2026 정필 수심명
