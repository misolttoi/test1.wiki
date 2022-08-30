ALTER USER 'root'@'localhost' IDENTIFIED BY'password';
<br>
DATABASE > TABLE > VALUES

## DB 생성하기
CREATE DATABASE 디비이름;
### 사용 가능한 DB나열 : show databases;
### DB 제거하기 : DROP DATABASE 디비이름;

## TABLE생성
CREATE TABLE 테이블이름 <br>
(column_name data_type NOT_NULL/NULL DEFAULT "디폴트값",<br>
column_name data_type NOT_NULL/NULL DEFAULT "디폴트값",<br>
column_name data_type NOT_NULL/NULL DEFAULT "디폴트값",<br>
PRIMARY KEY(기본키 할당 할column_name) );

<br>만약 column에서 값을 자동증가할것이면 column_name data_type **AUTO_INCREMENT** NOT_NULL/NULL DEFAULT "디폴트값", 꼭할것<br>

### TABLE 확인 : show tables;
### TABLE 상세 확인 : desc 테이블명;

### TABLE 제거
DROP TABLE 테이블이름;

## 데이터입력
INSERT INTO 테이블이름 (column_name A, column_name B, column_name C)<br>
VALUES ('data1', 4, 'data11'),<br>
('data2', 4, 'data22'),<br>
('data3', 4, 'data33');

### 데이터선택
SELECT 컬럼이름 from 테이블이름;
<br> 컬럼 전체 == *
<br> 여러개도 선택가능 : select 컬럼이름1, 컬럼이름2, 컬럼이름3 from 테이블이름;

# CRUD
Create Read Update Delete<br>
Create => insert into<br>
delete => drop table   **OR**   delete from table_name **where column_name=value**<br>
read => select column_name from table_name<br>
update => update table_name SET column_name="변경할값" WHERE column_name="변경전기존값";
<br> UPDATE 테이블이름 SET 변경할내용 WHERE 변경할부분에대한기준;

### AS
SELECT column_name **AS** 나에게보여지는변경된컬럼이름, column_name, column_name from 테이블이름;

## WHERE : 특정값이 포함되었는지 확인하기 =>update에 활용가능
select * from 테이블이름 WHERE column_name=value;

### UPDATE 방법
UPDATE 테이블이름 SET column_name="변경값" WHERE column_name='변경할 기존의 값';


# DB 외부 접속
mysql실행 (권한부여필수)
## source 파일명.sql 하면 해당 sql파일실행됨
## CONCAT(데이터 병합)
SELECT CONCAT(컬럼1, 컬럼2, '텍스트', 컬럼3) AS '병합컬럼이름' from 테이블명;
<br> SELECT 컬럼1 AS 변경이름, 컬럼2 AS 변경이름 CONCAT(컬럼1, 컬럼2, 컬럼3, '텍스트') AS '병합컬럼이름' from 테이블명;
## SUBSTRING(slice)
SELECT SUBSTRING('스트링내용', 1, 4)  => 스트링 내용에서 1번째~4번째 반환
<br>
SELECT SUBSTRING('스트링내용', 4)  => 스트링 내용에서 4번째~끝까지 반환
<br>
SELECT SUBSTRING('스트링내용', -4) => 스트링 내용에서 끝에서부터 3번째~끝까지 반환
<br>
ex) SELECT SUBSTRING(title, 1, 10) AS 'short title' FROM books;
### CONCAT과 SUBSTRING 함께활용
ex)SELECT CONCAT ( SUBSTRING(title, 1, 10), '...') AS 'short title' FROM books;

## REPLACE
SELECT REPLACE('기본스트링', '변경할부분', '변경내용');
<br>
변경할 내용은 대소문자 구분함!!
<br> ex) select replace(title, 'e', '3') from books;
<br> 다른 함수와 함께하는 예제)) select concat(substring(replace(title, 'e', '3'), 1, 10), '...') as 'new title' from books;

## REVERSE
SELECT REVERSE('해당스트링');
<br> 예제) select concat(author_name, reverse(author_name)) from books;

## CHAR_LENGTH (글자수)
SELECT author_lname, CHAR_LENGTH(author_lname) AS 'length' FROM books;

## UPPER, LOWER (대/소문자)
select upper(column_name) from table_name;

## DISTINCT (중복제거)
distinct 는 select 바로 뒤에 옴
<br>
ex) SELECT DISTINCT column_name FROM table_name;
<br>
select distinct concat(author_fname, ' ', author_lname)as 'full name' from books;

## order by : 정렬기준 (그냥은 순차적, 끝에 DESC붙이면 역순)
select column_name from table_name order by column_name;
<br>
ex) select title, author_lname from books order by author_lname desc;
<br><br>
만약 order by 뒤에 숫자를 붙이면(order by 2), select한 column_name 의 순서에 맞는 column이 기준이되어 정렬하는 것이다.
<br>
ex) select title, author_fname, page, release_year from books order by 3 desc;
<br><br>
만약 order by 뒤에 두개이상의 column이 온다면, 첫번째 column이 첫번째 기준이고, 두번째 column이 그 다음 기준점으로 정렬하는 것이다.
<br>
ex) select title, author_fname, author_lname, release_year from books order by author_lname, author_fname;

## LIMIT - 결과값 제한하여 보여주기
select column_name from table_name limit 숫자;
<br>
ex) select title, released_year from books order by released_year desc limit 5;
<br><br>
limit 첫째숫자, 둘째숫자 (=>3,2이면 4번째부터 4+2번째까지)
<br>
ex) select title, released_year from books order by released_year desc limit 0, 5;
ex) select title from books limit 10, 12838492340;

## LIKE(패턴매치)
where column_name like '%검색할부분%';
<br>
ex) select author_fname from books where author_fname like "%da%";  => 앞뒤로 da가 포함된 author_fname 컬럼의 값들이 나온다
<br> 만약 "da%" 이면 da로 시작하는 값이 추출, "%the%"이면 the가 포함된 값이 추출된다. "the" 라면 the인 값만 추출된다
<br> where stock_quantity like '___'    => 언더바 갯수가 자리숫자임
<br> where phone_number like '(___)___-____';   =>(___)___-____ 형태의 값 추출
<br> select title from books where title like "%\%%";    => % 가 들어간 타이틀 값 추출 

## COUNT
select count(*) from table_name;
<br>
중복제거: 
<br> ex) select count(distinct author_fname) from books;
<br> ex) select count(distinc author_fname, author_lname) from books;
<br><br>
title에 the가 포함된 항목 갯수 찾기 ex) select count(*) from books where title like '%the%';


## GROUP BY (그룹핑)
author_lname 기준으로 그룹핑됩니다.
<br> ex) select author_lname, count(*) from books group by author_lname;
<br>
ex) select released_year, count(*) from books group by released_year order by released_year desc;

## MAX, MIN
select MIN(column_name), title from table_name;
<br>
select MAX(column_name) from table_name;
<br>
select author_fname, author_lname, min(released_year) from books group bt author_lname, author_fname;
<br>
저자별로 가장많은페이지의 책인 것을 나타냄 : ex) select concat(author_fname, ' ' , author_lname) as 'author', max(pages) as 'longest book' from books group by author_lname, author_fname;

## SUM
SELECT SUM(column_name) from table_name;
<br>
group by + sum
<br> select concat(author_fname, ' ', author_lname) as 'author', sum(pages) from books group by author_lname, author_fname order by sum(pages) desc;

## AVG 평균(소숫점4째자리까지)
select avg(column_name) from table_name;
<br>
select released_year, avg(stock_quantity) from books group by released_year;

# 자료형
###  VARCHAR(메모리가변적) VS CHAR(메모리 변화x)
###  DECIMAL(5,2)   => 소숫점포함5자리 & 소숫점 2자리까지 ex) 999.99 
###  DECIAML(가장정밀도가 높다)> DOUBLE(중간 정밀도) > FLOAT(숫자 유실 위험이 있다.=정밀도가 낮다)
###  DATE, TIME, DATETIME
DATE : 'XXXX-XX-XX'
<br> TIME : 'XX:XX:XX'
<br> DATETIME : 'XXXX-XX-XX XX:XX:XX'
<br><br>CURDATE() - gives current date   => select curdate();
<br>
CURTIME() - gives current time.  => select curtime();
<br>
NOW() - gives current date and time.  => select now();
<br> ex) insert into table_name (column_name, birthdate, birthtime, birthdt) values('column_value_string', curdate(), curtime(), now());
<br><br>DAY(column_name) =>몇일인지 출력
<br>
DAYNAME(column_name) => 무슨요일인지 출력
<br>
DAYOFWEEK(column_name) => 일요일1, 월요일2, ... 금요일 6, 토요일 7 로 출력
<br>
DAYOFYEAR(column_name) => 한 해의 첫날부터 그 날까지가 몇일인지 알려줌 (대신 date 정보가 반드시 있어야 함. time정보만 있다면 null로 돌려준다)
<br>ex) select column_name1, dayofyear(column_name2) from table_name;
<br> MONTH(); , MONTHNAME();
### DATE_FORMAT()
select date_format(column_name, '%D-%M-%Y') from table_name;
<br>
select date_format(birthdate, 'was born %W') from people;
<br>
대문자 Y 이면 연도4자리, 소문자 y 이면 연도 2자리, 대문자w면 요일(문자화), 소문자 w 이면 요일(숫자카운팅으로) 제공
###  날짜계산방법
select datediff(now(), birthdate) from people;  => 두 날짜의 날짜차이계산
<br>
select birthdt, date_add(birthdt, interval 1 month) from people;
<br>
select birthdt, date_add(birthdt, interval 30 second) from people;
<br>
select birthdt, date_add(birthdt, interval 3 quarter) from people;
<br>
계산 ) select birthdt, birthdt + interval 3 quarter + interval 5 hour from people;

### TIMESTAMP
타임스탬프 테이블 생성 : create table comments (content VARCHAR(100), created_at TIMESTAMP default now());
<br>select * from comments order by created_at;
<br> 타임스탬프 수정 테이블 생성 : CREATE TABLE comment2 (content VARCHAR(100), changed_at TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP);
<br> 타임스탬프 수정 내용 반영 : UPDATE table_name SET column_name="수정값" WHERE column_name="기존값";

## 논리연산자 (주로 where 뒤에 붙음)
### AND, OR, >, <, BETWEEN x AND y,NOT BETWEEN x AND Y, !=, NOT LIKE
ex) select name, birthdt from people where birthdt BETWEEN CAST('1980-01-01' AS DATETIME) AND CAST('2000-01-01' AS DATETIME);
<br> 위 같은 케이스는 datetime을 캐스트해야함

### IN
select title, author_lname from books where author_lname='carver' OR author_lname='lahiri' OR author_lname='smith';
<br> === select title, author_lname from books where author_lname in ('carver', 'lahiri', 'smith');
<br><br> 2000년 이후에 출간된 책 중 홀수년도 출간된 책의 데이터 추출 ex) select title, released_year from books where released_year >=2000 AND released_year % 2 !=0 order by released_year;