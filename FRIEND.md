### **담당자 : 강민주**
***
  ## 목차

 [1. 개요](#1-개요)

 [2. 속성 & DDL](#2-속성--ddl)

 [3. 기능](#3-기능)

 [4. 테이블 관계](#4-테이블-관계)

 [5. 코드](#5-코드)
***  
  

## 1. 개요
FRIEND table은 social기능의 핵심으로, User사이 성적, 시간표를 공유하는 기능을 제공한다.   

## 2. 속성 & DDL
GRADE 테이블은 6개의 속성으로 이루어져 있다. GRADE 테이블의 DDL은 다음과 같다.
```
CREATE TABLE `GRADE` (
  `user_id` varchar(15) NOT NULL DEFAULT '',
  `course_code` char(11) NOT NULL DEFAULT '',
  `year` year(4) NOT NULL,
  `semester` decimal(2,1) NOT NULL DEFAULT '0.0',
  `grade` decimal(2,1) DEFAULT NULL,
  `Retake` tinyint(1) DEFAULT '0',
  PRIMARY KEY (`user_id`,`course_code`,`year`,`semester`),
  KEY `GRADE_FK2` (`course_code`),
  CONSTRAINT `GRADE_FK1` FOREIGN KEY (`user_id`) REFERENCES `USER` (`userID`),
  CONSTRAINT `GRADE_FK2` FOREIGN KEY (`course_code`) REFERENCES `COURSE` (`Course_num`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```
PK로는 user_id, course_code, year, semester 4개를 엮어서 사용한다.
FK로는 USER 테이블에서 userID를 참조하는 GRADE_FK1과 COURSE 테이블에서 Course_num을 참조하는 GRADE_FK2가 존재한다.
&nbsp;

## 3. 기능
GRADE 테이블에서 구현되어 있는 기능은 다음과 같다.
- 학점계산 기능
  - 전체 이수학점 계산 기능
  - 전공/교양 이수학점 계산 기능
- 기간별 평균평점 출력 기능
  - 전체 평균평점 출력 기능
  - 학기별 평균평점 출력 기능
- 전공 평균평점 출력 기능
- 학기별 평균평점 등락률 계산 기능
- 백분율 환산 기능
- 친구와의 학기별 평균평점 비교 기능

GRADE 테이블에 구현할 예정인 기능은 다음과 같다.
- 필수과목 수강 여부 확인 기능
- 공학인증 수강 여부 확인 기능

## 4. 테이블 관계
GRADE에 의존하는 child table은 존재하지 않는다.
GRADE는 학생 정보와 수업 정보를 위해 USER와, COURSE 테이블을 참조한다.


## 5. 코드
