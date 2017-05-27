-----------
# GiveDBFile

## 사용목적
* 웹으로 부터 받은 고객정보를 다른 회사와 공유해야 할 때 회사 프로그램을 사용하여 DB에서 정보를 추출하기 위해 제작

## 사용방법
* IP와 포트번호, SID, ID, Password를 입력합니다.

* 연결을 눌렀을때 우측의 MSG창에 "DB connecting complete."가 뜨는걸 확인합니다.

* 만약 오류메세지가 뜰경우 아래와 같이 확인을 합니다.
   1. Driver가 연결되지 않는경우 JDBC 드라이버가 jre의 ext폴더에 저장되어있는지 확인합니다. (ex. ojdbc6.jar)
   2. JAVA 환경변수가 등록되었는지 확인합니다.
   3. IP, PORT, SID, ID, PWD가 맞는지 확인합니다.

* 연결이 되었으면 이제 사용을 합니다. 연결 성공시 기본적으로 검색조건에 Table명이 조회 됩니다.(실제로는 View가 조회되야 하나 교육목적상 Table이 조회되도록 하였습니다.)

* Table을 선택시 Column이 조회됩니다. 모든 Column을 조회하려면 default값인 *을 둔 상태에서 우측 조회버튼을 클릭합니다.

* Column을 선택하고 싶으면 Column의 ▼를 눌러 하나씩 추가합니다. 삭제하고싶으면 아래 추가된 Column을 클릭해 삭제 버튼을 클릭합니다.

* 조회된 결과를 출력하고 싶으면 경로가 맞는지 확인하고 출력버튼을 누릅니다. 기본경로는 D:\\ 이며 기본경로 버튼을 클릭시 D:로 변경됩니다.

* 이어 출력버튼을 누르면 .xlsx 파일이 생성됩니다.

### 사전준비
* oracle/java를 설치

* java환경변수 설정 

* oracle 설정 및 DB 입력

* 오라클 jdbc드라이버를 'java\jre\lib\ext'에 저장


# 개발 환경

### 사용언어 
* JAVA

* PHP
### 오픈소스 툴
* eclipse(IDE)

* oracle DB

* Launch4j : 자바를 exe파일로 만들어주는 프로그램

* WindowBuilder : JAVA GUI 환경 개발을 목적의 제작 편의를 위해 만들어진 Google의 오픈소스 툴

* Xampp : 크로스 플랫폼 웹 서버 자유 소프트웨어 꾸러미이다. 주로 웹 개발에 사용

* Maven Project : 소프트웨어 프로젝트 관리 및 이해 도구 (라이브러리 추가에 도움)

###  오픈소스 API
* POI : 자바에서 엑셀 문서를 조작하기 위해서 만들어진 아파치 라이브러리

# 문서 링크
[Wiki] (https://github.com/vksxk12/GiveDBFile/wiki/_new) 

[eclipse] https://www.eclipse.org/

[oracle] https://www.oracle.com/index.html

[Launch4j] http://launch4j.sourceforge.net/

-----------------------------------------------------------

[POI] http://poi.apache.org/download.html 

[WindowBuilder] https://eclipse.org/windowbuilder/ 

[Xampp] https://www.apachefriends.org/index.html

[Maven Project] https://maven.apache.org/

-----------------------------------------------------------
[GiveDBFile] GiveDBFile % 28Final_Icon % 29.zip

[DB madang source] https://github.com/vksxk12/GiveDBFile/wiki/DB-madang-source