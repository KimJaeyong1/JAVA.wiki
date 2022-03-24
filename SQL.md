**Oracle 계정 만들기**
1. system 계정으로 접속
2. 계정 만들기 : create user xxxx(id 입력) identified by xxxx(암호 입력);
3. 권한 부여 : grant resource, create session, create table to xxxx(id 입력);

***

### 계정생성 

`CREATE USER 아이디 IDENTIFIED BY 암호`

### 권한 부여

`GRANT 권한 TO 아이디;`
<br>
`GRANT 권한 ON 테이블명 TO 아이디;`

> **권한**<br>
CREATE SESSION - 데이터베이스 접속 권한 부여<br>
CREATE TABLE - 테이블 생성 시스템 권한 부여<br>
CREATE VIEW - 뷰 생성 시스템 권한 부여<br>
CREATE SEQUENCE - 시퀀스 생성 시스템 권한 부여<br>

### 권한 제거

`REVOKE 권한 ON 테이블명 FROM 아이디;`

### 테이블 생성

`CREATE TABLE 테이블명 (칼럼이름 데이터타입);`

> **데이터 타입**<br>
VARCHAR2 - 4000 바이트까지 (가변길이)<br>
CHAR - 4000 바이트까지 (고정길이)<br>
CLOB - 4기가까지 텍스트 저장<br>
NUMBER	- 최대 +-38자릿수의 숫자 저장<br>
DATE - 날짜 데이터 (세기, 연, 월, 일, 시, 분, 초 저장 가능)<br>

### 테이블 삭제

`DROP TABLE 테이블명;`

### 테이블명 변경

`RENAME 테이블명 TO 테이블명;`


### 칼럼 추가

`ALTER TABLE 테이블명 ADD 칼럼명 NUMBER(1);`

### 칼럼 이름변경

`ALTER TABLE 테이블명 RENAME COLUMN 칼럼명 TO 칼럼명;`

### 칼럼 수정

`ALTER TABLE 테이블명 MODIFY 칼럼명 데이터타입;`

### 칼럼 삭제

`ALTER TABLE 테이블명 DROP COLUMN 칼럼명;`


### 데이터 삽입

`INSERT INTO 테이블명 VALUES (데이터);`
<br>
`INSERT INTO 테이블명 (칼럼명) VALUES (데이터);`

### 데이터 전체 삭제 (WHERE절 사용해서 원하는 행만 삭제 가능)

`DELETE 테이블명;`
<br>
`TRUNCATE TABLE 테이블명;`

### 시퀀스 생성

`CREATE SEQUENCE 시퀀스명 옵션;`

> **시퀀스 옵션** <br>
INCREMENT BY n - 증가값 (n씩 증가)<br>
START WITH n - 시퀀스가 시작되는 시작값<br>
MAXVALUE n - 시퀀스가 끝나는 최대값<br>
MINVALUE n - 시퀀스가 시작되는 최소값<br>
CYCLE - 시퀀스의 최대값에 도달 시 최소값 1부터 다시시작<br>
NOCYCLE	 - 시퀀스 반복 안함<br>
CACHE - 캐시를 사용하여 미리 값을 할당, 속도가 빠르며, 동시 사용자가 많을 경우 유리<br>
NOCACHE - 사용안함<br>
ORDER - 요청 순서로 값을 생성하여 발생 순서를 보장하지만 조금의 시스템 부하가 있음<br>
NOORDER - 사용안함<br>

### 시퀀스 사용

`시퀀스명.NEXTVAL`

### 시퀀스 조회?

`시퀀스명.CURRVAL`

### 시퀀스 변경

`ALTER SEQUENCE 시퀀스명 옵션;`

### 시퀀스 삭제

`DROP SEQUENCE 시퀀스명;`