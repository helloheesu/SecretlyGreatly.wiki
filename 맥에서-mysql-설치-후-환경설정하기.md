맥에서 개발환경을 맞추기 위해 모두 MySQL을 설치했는데요, 혹시 후에 참조할 일이 또 있을까봐 문서로 정리해봤습니다.

잘 정리된 블로그 글이 있어 링크를 첨부합니다.

* [1번 링크](http://mirwebma.tistory.com/5)
* [2번 링크](http://nsnotification.blogspot.kr/2013/05/mac-osmountain-lion-mysql.html)   
   
1. MySQL 설치하기 : **2번링크 2.mysql 다운로드 ~ 4.점검** 참조. (새로 설치하는 경우 굳이 **1. 기존 인스톨된 mysql 삭제**는 따라할 필요 없음.)
2. 환경변수 설정하기 : **1번링크 1. MySQL 패치 설정하기!** 참조.
3. root 사용자의 비밀번호 설정 : **2번링크 5. 터미널로 mysql 붙은 김에 할일** 참조.
4. 기본 charset을 UTF-8로 바꾸기 : **2번링크 [mysql 을 UTF-8 환경으로 설정]** 참조.
5. 이미 생성한 테이블과 데이터베이스의 charset 바꾸기 : [stackoverflow 답변](http://stackoverflow.com/questions/6115612/how-to-convert-an-entire-mysql-database-characterset-and-collation-to-utf-8#answer-6115705) 참조하여 ALTER DATABASE / ALTER TABLE.

***

이 외에 [HomeBrew](http://brew.sh/)를 이용해 설치한 경우,   
**2. 환경변수 설정하기**는 필요 없으나 **4. charset UTF-8로 바꾸기**에서 my.cnf가 기본적으로 존재하지 않으므로 `vi /etc/my.cnf` 등을 통해 새로 생성해주어야 했습니다.


***

# 이미 생성한 데이터베이스/테이블 charset utf8로 바꾸기
```sql
ALTER DATABASE 데이터베이스이름 DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
ALTER TABLE 테이블이름 CONVERT TO CHARSET SET utf8;
```
### 참고링크
- [데이터베이스 기본 charset 바꾸기](http://appletree.or.kr/blog/notes/mysql%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9D%B8%EC%BD%94%EB%94%A9default-encoding%EC%9D%84-utf8%EC%9C%BC%EB%A1%9C-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0/)
- [모든 테이블과 컬럼 설정 바꾸기](http://devday.tistory.com/entry/MySQL%EC%97%90%EC%84%9C-%EC%9D%B4%EB%AF%B8-%EC%83%9D%EC%84%B1%EB%90%9C-DB-Database-%ED%85%8C%EC%9D%B4%EB%B8%94-Table-%EC%BB%AC%EB%9F%BC-Column%EC%9D%98-Character-Set-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0)