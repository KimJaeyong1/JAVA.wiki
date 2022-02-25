	주홍글씨	중분류	꿀팁	데이터	소스	확정적내용	경고	내comment	아이디어	예시	기본색상	추가할만한색상	추가할만한색상	추가할만한색상
참고:	p. : 	"오라클로 배우는 데이터베이스 입문" 책 기준으로 내용이 나와있는 페이지를 표시 함.						자료형(p.39)			자료형 - 기타			
	임시 메모		sqlplus /nolog	SQL 프롬프트 상태가됨		conn sys as sysdba 하고 암호 oracle		connected. 라고 나오고						
														
				lsnrctl services	해서 xe는 확인되지만		status 가 blocked 임을 확인함							
			설정파일을 바꾸는 법 관련인데.. 실패											
		한글계정일때 우회방법 참고(오라클 설치에 대해서는 댓글에 누가 해서 잘된거 같긴한데 확실하진 않음)						https://keizwer.tistory.com/295						
			>> 환경변수 temp tmp 의 한글 경로를 임시로 영어로 바꿔놓는 방법임											
	학습 순서 - Table, 데이터 부의 crud 후에 후반부 진행													
[선 공지]	자리의 윈계정 한글이면 영어계정 추가 후 하세요. 집에서 세팅할때도 마찬가지.													
[선 확인]	자리에 오라클이 이미 깔려있는지 확인													
[준비]	선 공지	오라클 알려드리기 전에 집이나 노트북, 학원 pc에 설치하지 마세요. 삭제가 어려움. 다른버전 설치도 마찬가지로 안됨. 하시려면 g11-xe나 se 버전으로 설치												
	오라클 다운	오라클 홈피 다운도 있으나 출판사 홈피의 한개짜리 파일 645비트로 진행 예정				다운:	http://www.easyspub.co.kr/20_Menu/BookView/282/PUB							
							주의: 파일 한개짜리말고 두개짜리로 하자. 아직 테스트는 안해봄. 한개짜리는 시도해봄. but 내 노트북이 한글계정이라 설치 실패함.							
	오라클 설치	설치 자체는 계정 설정 제외하고는 주의할건 없음. 교과서 참고하여 진행.												
	sqldeveloper 다운	오라클 홈-서포트-sw다운-developer tool-sql developer-Windows 64-bit with JDK 8 included												
	sqldeveloper 설치	간단함			sqldeveloper 단축키				SQL DEVELOPER 에서 기존 테이블의 데이터를 INSERT 문으로 뽑아내는 방법					
	sqldeveloper 실행, system 계정으로 접속 정보 추가			좌상단 + 눌러서 정보 추가하고(sid를 orcl 로 바꿔야하는거 주의) 비번은 저장할려면 하고 테스트 성공확인 후 저장 후 완료.										
"사용자, 권한, 
롤 관리(p.398)"	학습용 계정 만들기	1.system / oracle 계정으로 접속		2.쿼리 실행	create user nyang4(id할꺼) identified by xxxx(암호할꺼);			3.권한 주기	grant resource, create session, create table to nyang4;			ALTER USER [유저명] DEFAULT TABLESPACE USERS QUOTA UNLIMITED ON USERS;		
								(p.403~6)						
	sqldeveloper 에 접속 정보 추가하기		좌상단 + 눌러서 정보 추가하고(sid를 orcl 로 바꿔야하는거 주의) 비번은 저장할려면 하고 테스트 성공확인 후 저장 후 완료.											
	sqldeveloper 에 위 접속 정보로 접속하고 학습시작													
TABLE	C (p.310)	생성		CREATE TABLE TEST(		ID VARCHAR2(4000),		VARCHAR2	4000 바이트까지. 가변길이.		BLOB	4기가까지 2진데이터 저장.		
						PW CHAR(10),		CHAR	4000 바이트까지. 고정길이.		BFILE	4기가까지 2진데이터파일 저장.		
						NUM NUMBER(38),        		NUMBER	최대 +-38자릿수의 숫자 저장. 					
						NUM2 NUMBER(4,2),			왼쪽 예시 경우 전체 숫자자리 4자리이고 그 중 두자리가 소숫점 자리라는 뜻.					
						FLOATING_POINT NUMBER,			왼쪽 예시 경우 부동 소수점 자료형			부동소수점(참고)		
						CONTENTS CLOB,		CLOB	4기가까지 텍스트 저장.					
						WRITE_DATE DATE      );		DATE	날짜 데이터. 세기,연,월,일,시,분,초 저장 가능.					
		복사 생성	데이터까지 다	CREATE TABLE DEPT_T AS SELECT * FROM DEPT;										
			데이터는 빼고	CREATE TABLE DEPT_T AS SELECT * FROM DEPT WHERE 1!=1;										
	R	테이블 칼럼 확인		DESC 확인 할 테이블명 ;			ex.	DESC TEST;						
	U	칼럼	칼럼 추가	ALTER TABLE TEST ADD XXX NUMBER(3);										
			칼럼 이름변경	ALTER TABLE TEST RENAME COLUMN XXX TO YYY;										
			칼럼 수정	ALTER TABLE TEST MODIFY YYY NUMBER(5);										
			칼럼 삭제	ALTER TABLE TEST DROP COLUMN YYY;										
		테이블명 변경		RENAME TEST TO TEST2;										
	D	테이블 삭제		DROP TABLE TEST;										
데이터(레코드,행)	C	한번에 모조리 한행(레코드) 데이터 입력		INSERT INTO TEST VALUES( '4', 'a', '가', 10 );										
		특정 항목(칼럼)(열)만 입력		INSERT INTO TEST (ID) VALUES('1');		INSERT INTO TEST (ID,NAME) VALUES('3','개');			입력하지 않은 칼럼들의 값은 NULL이 입력된다. ( DEFAULT 제약 조건을 건 칼럼의 경우 해당 디폴트 값이 자동 입력 됨)					
		시간 입력	특정 시간 입력	INSERT INTO EMP_T (HIREDATE) VALUES ( '2021/09/06' ); -- 연월일은 넣고 시분초는 0으로 들어감						INSERT INTO EMP_T (HIREDATE) VALUES ('2021-09-06');				<< 이렇게도 들어감. 단, 저장은 /로 됨.
			현재 시간 입력	INSERT INTO EMP_T (HIREDATE) VALUES (SYSDATE); -- 현재 시간 입력					SYSDATE 함수 사용 : 현재 시간(연월일~시분초) 다 들어감					
	R	전체 칼럼과 행(데이터) 보기		SELECT * FROM TEST;										
		정렬해서 보기	오름차순(1>2>3...)	디폴트	SELECT * FROM TEST ORDER BY ID;			ASC 안써줘도 기본으로 오름차순으로 정렬함						
				명시	SELECT * FROM TEST ORDER BY ID ASC;									
			내림차순(3>2>1 )	SELECT * FROM TEST ORDER BY ID DESC;										
			* 주의 * 정렬된 데이터를 몇개만 출력할려고 할 때:											
				* ROWNUM 관련 이슈 1 : ORDER BY 정렬 시 문제 *										
					-- * ROWNUM을 이용해서 출력 내용을 몇개만 출력할려고 할 때 (특히 ORDER BY를 써서 정렬을 할 때).									
					SELECT ROWNUM, NO,이름,경기,득점,도움 FROM 선수기록 WHERE ROWNUM <= 3 ORDER BY 득점 DESC; --이상하게 나옴									
					--이렇게 서브쿼리까지 쓰는 방식으로 해야 정상 출력됨.									
					SELECT * FROM (SELECT * FROM 선수기록 ORDER BY 득점 DESC) WHERE ROWNUM <= 3;					<<< 이건 일단 외우거나 그냥 이거 그대로 참고해서 쓰기				
														
				* ROWNUM 관련 이슈 2 : 몇개만 출력해야할 경우 문제 *										
					SELECT NO,이름,ROWNUM,경기,득점,도움 FROM 선수기록;									
					SELECT NO,이름,ROWNUM,경기,득점,도움 FROM 선수기록 WHERE ROWNUM <= 3;   -- 1이 무조건 포함되는 식으로 조건식을 구성해야 데이터가 나옴.									
					SELECT NO,이름,ROWNUM,경기,득점,도움 FROM 선수기록 WHERE ROWNUM >= 3 AND ROWNUM <= 5; -- 이렇게 1이 포함 안되는식으로 하면 데이터가 하나도 안나옴									
														
		정렬을 2개 이상 조건으로		SELECT NO,TITLE,WID,TO_CHAR(DATE_W,'YYYY/MM/DD HH24:MI:SS') FROM BF ORDER BY TITLE ASC, DATE_W DESC;										
				1차로 TITLE 을 기준으로 정렬하고, 그렇게 정렬된 상태에서 2차로 DATE_W 로 정렬함.										
		볼 때 시간 값을 일정 형식으로 변환해서 보기			SELECT TO_CHAR(DATE_W,'YYYY/MM/DD HH24:MI:SS') FROM BF;									
		조건	비교	SELECT * FROM TEST WHERE ID >= 1;										
			널 아닌거	SELECT * FROM TEST WHERE NUM IS NOT NULL;										
			널 인거	SELECT * FROM TEST WHERE NUM IS NULL;										
			조건 여러개 응용	ex.	번호가 6이상이면서 이름에 '손' 이 들어간 선수들만 출력			select * from tottenham_squad where no >= 6 and name like '%손%';						
	U	하나 업데이트		UPDATE TEST SET NUM = 5 WHERE ID = 3;										
		전 행 업데이트		UPDATE TEST SET NUM = 5;		* 주의 * 테이블 내 모든 행 데이터가 한방에 다 업데이트 되므로 의도한게 아니면 업데이트 시 주의할 것.								
	D	1행 삭제		DELETE TEST WHERE ID = 6;		DELETE TEST WHERE ID = 5;								
		전행 한번에 삭제 1		DELETE FROM MEMBER;		* 주의 * 테이블 내 모든 행 데이터가 한방에 다 지워지므로 의도한게 아니면 삭제 시 주의할 것.								
		전행 한번에 삭제 2		TRUNCATE TABLE TEST; 		테이블 내 모든 행 데이터 싹 지움. 테이블 구조는 남음. 다시 데이터 입력 가능.								
제약조건	C	제약조건을 부여할 때 이름을 지어주면서 제약조건을 거는법			대상열 자료형 constraint 제약조건이름 제약조건내용 			ex. create table cc1 (  no number(2) constraint cc1_ck check(no > 3) , ....... ); 						
( [14장]. p.359)		NOT NULL	널 안됨	CREATE TABLE TEST( ID VARCHAR2(4000) NOT NULL );										
		UNIQUE	유일, 널허용	CREATE TABLE TEST( ID VARCHAR2(4000) UNIQUE );										
		PRIMARY KEY(PK)	유일, 널도 안됨	CREATE TABLE TEST( ID VARCHAR2(4000) PRIMARY KEY );										
		CHECK	조건절로 제약하기	이건 제약조건 이름 주세요(혹시 모를 제약 조건 삭제를 위해)			CREATE TABLE TEST( NO NUMBER(36) CONSTRAINT TEST_CR_CK CHECK(NO>0) );							
		DEFAULT(P.392)	기본값 지정	CREATE TABLE MEMBER( NO NUMBER(1), ID VARCHAR2(4000) DEFAULT '고양이' );										
				이렇게 부분 칼럼만 값을 넣고..		INSERT INTO MEMBER (NO) VALUES (1);			<< 고양이 입력한 적 없는데					
				셀렉트 해보면..		SELECT * FROM MEMBER;								
				로 나옴	1	고양이	<< 고양이가 디폴트로 들어감.							
		FOREIGN KEY	지정한 테이블-열에 있는 값만 허용하겠다는 제약 걸기											
		(P.382)		CREATE TABLE MEMBER( ID VARCHAR2(4000) UNIQUE );				참조 할 테이블을 하나 만듬. 단, 참조할 열(칼럼)은 UNIQUE 나 PRIMARY KEY 여야 함.						
		FK		INSERT INTO MEMBER VALUES('NYANG4');			INSERT INTO MEMBER VALUES('NYANG5');			데어터 두어개 넣어주고				
				CREATE TABLE TEST( ID VARCHAR2(4000) REFERENCES MEMBER(ID) );				제약조건을 걸 테이블을 생성. 		FOREIGN KEY	제약을 검.			
				INSERT INTO TEST VALUES('NYANG4');			이건 잘 들어감. 이유? 참조할 테이블인 MEMBER 의 ID 칼럼에 있는 값이니까. 'NYANG4' , 'NYANG5' 가능.							
				INSERT INTO TEST VALUES('NYANG6'); --에러: ORA-02291: 무결성 제약조건(SCOTT.SYS_C0011358)이 위배되었습니다- 부모 키가 없습니다								에러. 이유? 'NYANG4' , 'NYANG5' 가 아닌 값 넣어서.		
	R	특정 테이블에 어떤 제약이 걸려있는지 확인하기			SELECT * FROM USER_CONSTRAINTS WHERE TABLE_NAME='테이블명';				뒤에 테이블명 표시하기. 		주의. 대문자로 테이블명 써야함.			
	U	NOT NULL	새로 조건 걸기		ALTER TABLE TEST MODIFY NO NUMBER(36) NOT NULL;									
		UNIQUE	새로 조건 걸기		ALTER TABLE TEST MODIFY NO NUMBER(36) UNIQUE;									
		PRIMARY KEY	새로 조건 걸기		ALTER TABLE TEST MODIFY NO NUMBER(36) PRIMARY KEY;									
		CHECK	새로 조건 걸기		ALTER TABLE TEST MODIFY NO CONSTRAINT TEST_CR_CK CHECK(NO>0);					단, 기존에 데이터(행)이 있고 그 중에 해당 칼럼에 제약 조건에 위반된 값이 있는경우 에러남.				
					ALTER TABLE TEST MODIFY( NO CONSTRAINT TEST_CR_CK CHECK(NO>0) );					MODIFY 뒤에 괄호로 묶어도 됨.				
			새로 조건 걸기 + 자료형도 변경		ALTER TABLE TEST MODIFY NO NUMBER(36) CONSTRAINT TEST_CR_CK CHECK(NO>0);									
					ALTER TABLE TEST MODIFY NO( NUMBER(36) CONSTRAINT TEST_CR_CK CHECK(NO>0) );					MODIFY 뒤에 괄호로 묶어도 됨.				
		DEFAULT	새로 조건 걸기		ALTER TABLE TEST MODIFY NO NUMBER(36) DEFAULT 0;									
		FOREIGN KEY	새로 조건 걸기		ALTER TABLE 선수단 MODIFY POSITION REFERENCES POSITION_TYPE(POSITION);									
	D	NOT NULL	널 허용으로 바꾸기		ALTER TABLE TEST MODIFY ID VARCHAR2(4000) NULL;									
		UNIQUE	유니크 조건 없애기		ALTER TABLE TEST DROP UNIQUE(ID);			해당 칼럼을 ( ) 안에 표시.						
		PRIMARY KEY	PK(Primary Key) 조건 없애기		ALTER TABLE TEST DROP PRIMARY KEY;			칼럼 언급 안해도 됨.						
		CHECK	체크 제약조건 없애기		ALTER TABLE TEST DROP CONSTRAINT TEST_CR_CK;			이건 제약조건 이름 주고 삭제						
		DEFAULT	다시 디폴트를 NULL로 바꾸기		ALTER TABLE TEST MODIFY NO NUMBER(36) DEFAULT NULL;									
		FOREIGN KEY	포린키 제약조건 없애기		SELECT * FROM USER_CONSTRAINTS WHERE TABLE_NAME='해당테이블명';					검색후	CONSTRAINT_NAME		값을 확인하고	
					ALTER TABLE CT DROP CONSTRAINT SYS_C0011379;				값 확인 할걸로(제약 이름) DROP CONSTRAINT 하기					
JOIN	등가조인(p.221)	설명을 위한 예시 SQL ( 순서대로 수행 )			CREATE TABLE T1( NO NUMBER(1) );			테이블 T1 생성						
( [8장] p.214 )	(내부 조인)				INSERT INTO T1 VALUES(1);			값 1 넣기						
	(단순 조인)				INSERT INTO T1 VALUES(2);			값 2 넣기						
	: 조인을 쓴다하면 보통 이거 쓴거를 뜻함				CREATE TABLE T2( NO NUMBER(1), ID CHAR(1) );			테이블 T2 생성						
					INSERT INTO T2 VALUES(1,'A');			값 1 넣기	값 A 넣기					
					INSERT INTO T2 VALUES(2,'B');			값 2 넣기	값 B 넣기					
					INSERT INTO T2 VALUES(3,'C');									
					SELECT * FROM T1,T2;			그냥 조인	2 X 3 = 6 됨					
					SELECT * FROM T1,T2 WHERE T1.NO = T2.NO;			정상(?) 조인		2개만 나옴	T1의 NO와 T2의 NO가 서로 같은것만 골라내서 2개만 나옴.			
					SELECT no,id FROM T1,T2 WHERE T1.NO = T2.NO; -- 에러. 이유: no 열이 어떤 테이블의 열인지 모르기때문(t1에도 no열이 있고, t2에도 no열이 있어서)									
					SELECT t1.no,t2.id FROM T1,T2 WHERE T1.NO = T2.NO; -- 열 이름이 겹치는 경우 테이블명.열이름 으로 표시해야함.									
														
GROUP BY		설명을 위한 예시 SQL ( 순서대로 수행 )			CREATE TABLE T( TYPE CHAR(9), VAL CHAR(9) );			테이블 T 생성						
( [7장] p.176 )					INSERT INTO T VALUES('포유류','개');			값 넣기						
					INSERT INTO T VALUES('포유류','고양이');			값 넣기						
					INSERT INTO T VALUES('포유류','너굴맨');			값 넣기						
					INSERT INTO T VALUES('어류','광어');			값 넣기						
					INSERT INTO T VALUES('어류','상어');			값 넣기						
					SELECT * FROM T;			셀렉						
					SELECT COUNT(*) FROM T;			셀렉 개수 세기						
					SELECT COUNT(*) FROM T WHERE TYPE = '어류';			셀렉 개수 세기	어류만					
					SELECT COUNT(*) FROM T WHERE TYPE = '포유류';			셀렉 개수 세기	포유류만					
					SELECT COUNT(*) FROM T GROUP BY TYPE;			셀렉 개수 세기	둘다 표시	GROUP BY	써서			
					SELECT TYPE, COUNT(*) FROM T GROUP BY TYPE;			셀렉 개수 세기	둘다 표시	GROUP BY	써서	셀렉 칼럼에 타입도 같이 표시하기		
												* 주의 * 셀렉 칼럼 나열 시 다른 일반 칼럼을 쓰면 에러남		
					SELECT TYPE, COUNT(*) FROM T GROUP BY TYPE HAVING TYPE='포유류';					GROUP BY + HAVING		그룹바이로 본거에서 조건줘서 한번 더 걸러 보기		
서브쿼리		설명을 위한 예시 SQL ( 순서대로 수행 )			"CREATE TABLE T1( NO NUMBER(1), animal varchar2(20) );		"									
( [9장] p.241 )					"INSERT INTO T1 VALUES(1,'개');		"									
					INSERT INTO T1 VALUES(2,'고양이');                									
					CREATE TABLE T2( NO NUMBER(1) );									
					INSERT INTO T2 VALUES(1);									
					INSERT INTO T2 VALUES(2);									
					SELECT * FROM T1;									
					SELECT COUNT(*) FROM T2;									
					SELECT * FROM T1 WHERE NO = (SELECT COUNT(*) FROM T2);				서브쿼리	써서				
					SELECT * FROM T1 WHERE NO = 2;									
														
						SELECT * FROM T1 WHERE NO = 2;				와				
						SELECT * FROM T1 WHERE NO = (SELECT COUNT(*) FROM T2);				이게 결과가 같다.				
														
					SELECT * FROM T1 WHERE NO <= (SELECT COUNT(*) FROM T2);				서브쿼리	써서				
					SELECT * FROM T1 WHERE NO <= 2;									
					DROP TABLE T1;									
					DROP TABLE T2;									
	select 대상에도 들어감. 스칼라 서브쿼리라고도 함.			ex.	"select empno, ename,job,sal,
    (select grade from salgrade where e.sal between losal and hisal) as salgrade, deptno 
    from emp e;"									
	from 절에 서브쿼리쓰기(인라인 뷰)				"select e10.empno,e10.ename,e10.deptno,d.dname,d.loc 
    from (select * from emp where deptno=10) e10,
    (select * from dept) d 
    where e10.deptno=d.deptno;
"									
			p.259, 260	"위 쿼리를 with 절 
써서 처리 >>
"	"with
e10 as (select * from emp where deptno=10),
d as (select * from dept)
select e10.empno,e10.ename,e10.deptno,d.dname,d.loc from e10,d where e10.deptno=d.deptno;
"									
														
시퀀스	번호 1,2,3,4... 만들어주는 애													
( [13장] p.348 )	C	기본 생성	CREATE SEQUENCE 시퀀스이름;		ex.	CREATE SEQUENCE SEQ_BD;								
		옵션	INCREMENT BY n	n 씩 증가										
			MAXVALUE n	n 최대값 설정										
			MINVALUE n	n 최소값 설정										
			CYCLE	최대값 후 다시	NOCYCLE	최대값 후 다시 x								
		사용	INSERT INTO BD VALUES( SEQ_BD.NEXTVAL , '글제목');				SEQ_BD . NEXTVAL							
	R	가장 마지막으로 생성된 시퀀스번호 확인			SELECT SEQ_BD.CURRVAL FROM DUAL;									
	U	변경	ALTER SEQUENCE SEQ_BD;		p.325									
	D	삭제	DROP SEQUENCE SEQ_BD;											
														
														
														