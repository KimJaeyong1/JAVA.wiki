
### `Date now = new Date;`<br>
### `String strNow1 = now.toString();`

* 영문으로 된 날짜 리턴
* 특정 문자열 포맷은 `SimpleDateFormat` 클래스 이용
<br>
<br>

### `Calendar now1 = Calendar.getInstance();`
| 1 | 사용법 | 내용 | 
| :-----: | :-----: | :-----: |
| int year | now1.get(Claendar.YEAR); | 년도를 리턴 |
| int month | now1.get(Claendar.MONTH); | 월을 리턴 |
| int day | now1.get(Claendar.DAY_OF_MONTH); | 일을 리턴 |
| int week | now1.get(Claendar.DAY_OF_WEEK); | 요일을 리턴 |
| int amPm | now1.get(Claendar.AM_PM); | 오전/오후 리턴 |
| int hour | now1.get(Claendar.HOUR); | 시를 리턴 |
| int minute | now1.get(Claendar.MINUTE); | 분을 리턴 |
| int second | now1.get(Claendar.SECOND); | 초를 리턴 |