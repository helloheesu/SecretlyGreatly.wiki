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