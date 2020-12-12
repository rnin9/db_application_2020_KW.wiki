### **담당자 : 강민주**
***
  ## 목차

 [1. 개요](#1-개요)

 [2. 속성 & DDL](#2-속성--ddl)

 [3. 기능](#3-기능)

 [4. 테이블 관계](#4-테이블-관계)

***  
  

## 1. 개요
FRIEND table은 social기능의 핵심으로, User사이 성적, 시간표를 공유하는 기능을 제공한다.   

&nbsp;

## 2. 속성 & DDL
FRIEND 테이블은 5개의 속성으로 이루어져 있고, 2개의 FOREIGNKEY와 composite PRIMARYKEY를 가진다.
```
CREATE TABLE FRIEND(
    userID varchar(30) not null,
    friendID varchar(30) not null,
    scheduleShare bool default FALSE,                            
    gradeShare bool default FALSE,                               
    friendGrant  bool default FALSE,                                    
    CONSTRAINT FK_FR_USERID
    FOREIGN KEY(userID) REFERENCES USER(userID),               
    CONSTRAINT FK_FR_FRIENDID
    FOREIGN KEY(friendID) REFERENCES USER(userID),             
    CONSTRAINT PRIMARY KEY(userID,friendID)
 );
```

&nbsp;
## 3. 기능
FRIEND 테이블에서 구현되어 있는 기능은 다음과 같다.
- 친구 신청기능
- 친구신청 삭제기능
- 친구요청 수락, 거절기능
- 시간표 공유기능
- 성적 공유기능

&nbsp;
## 4. 테이블 관계
FRIEND는 학생 정보와 수업 정보를 위해 USER 테이블을 참조한다.
