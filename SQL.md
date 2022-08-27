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
SELECT * from 테이블이름;
