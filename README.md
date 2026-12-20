# java-spring-edu-2019-2

멀티캠퍼스 빅데이터 과정 후반(2019.08~09)에 쓰던 Eclipse 워크스페이스입니다.
[java-spring-edu-2019](https://github.com/hsyun89/java-spring-edu-2019)의 프로젝트를 그대로 이어받고, Hadoop·Hive, R 연동, 결제 실습과 2차 프로젝트 시작본이 더해졌습니다.

그날그날 정리한 내용은 [TIL-2019](https://github.com/hsyun89/TIL-2019)에 있습니다.

## 새로 더해진 프로젝트

| 프로젝트 | 내용 |
|---|---|
| `HadoopPJ` | Java로 HDFS 파일 읽기·쓰기·추가, Tomcat 로그를 HDFS에 저장, JDBC로 Hive 질의 |
| `redu` | Spring에서 Rserve로 R 실행: R 그래프, 워드 클라우드, Plotly·Leaflet 시각화, R에서 Oracle 조회 |
| `payment` | 아임포트(iamport) 결제 연동 테스트 |
| `mine` | 2차 팀 프로젝트 [lost-found](https://github.com/hsyun89/lost-found)의 시작본 |
| `codingtest` | DFS/BFS(타겟 넘버, 네트워크, 단어 변환), 힙(디스크 컨트롤러), 카카오 기출 문제가 추가됨 |

## 앞 리포에서 이어받은 프로젝트

`javaexam`(Java 기초), `edu`(HTML·CSS·JavaScript·jQuery·Ajax), `sedu`(Servlet·JSP), `mvc`(Servlet MVC·MyBatis),
`springioc`·`springioclab`(Spring IoC), `springedu`·`springnews`(Spring MVC), `d3edu`(D3.js), `trainproj`([train-together](https://github.com/hsyun89/train-together) 작업 사본).
각 프로젝트 설명은 [java-spring-edu-2019](https://github.com/hsyun89/java-spring-edu-2019#프로젝트)에 있습니다.

## 참고

- Eclipse 워크스페이스를 통째로 올려서 `.metadata/`, `Servers/`, `bin/`, `target/` 같은 설정·빌드 파일도 함께 들어 있습니다.
- API 키는 `YOUR_…` 자리 표시로 바꿔 두었습니다. DB 접속 정보는 수업용 로컬 계정 그대로입니다.
