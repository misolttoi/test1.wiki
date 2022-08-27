DATABASE > TABLE > VALUES

## DB 생성하기
CREATE DATABASE 디비이름;
### 사용 가능한 DB나열 : show databases;
### DB 제거하기
DROP DATABASE 디비이름;

## TABLE생성
CREATE TABLE 테이블이름 (column_name data_type NOT_NULL/NULL DEFAULT "디폴트값" , column_name data_type NOT_NULL/NULL DEFAULT "디폴트값" , column_name data_type NOT_NULL/NULL DEFAULT "디폴트값", PRIMARY KEY(기본키 할당 할column_name) );

### TABLE 확인 : show tables;

## TABLE 제거
DROP TABLE 테이블이름;

## 데이터입력
INSERT INTO 테이블이름 (column_name A, column_name B, column_name C) VALUES ('data1', 4, 'data11'), ('data2', 4, 'data22'), ('data3', 4, 'data33');

## 데이터선택
SELECT * from 테이블이름;
