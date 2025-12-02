### 잘 돌아가던 서버에서 갑작스러운 오류 페이지 발생

운영 중이던 서비스는 평소처럼 정상적으로 돌아가고 있었습니다. 그런데 갑자기 
Whitelabel Error PAge

이 화면은 스프링 부트가 예외를 처리하지 못했을 때 나타나는 기본 에러 페이지입니다. 즉 서버 내부에서 치명적인 오류가 발생했다는 뜻입니다.

<br/>

### 문제 찾기

이에 로그를 찍어보았습니다.

```
cd apache-tomcat-10.1.31/logs/
```

```
cat catalina.out
```

로그 하단에서 다음과 같은 에러를 발견했습니다.

```
HikariPool-JBM - Connection is not available, request timed out after 30000ms
```

커넥션 풀이 반환되지 않아서

그래서 db 들어가서 확인해봄

v$session 그랬더니 10개 나옴


<br/>

### 커넥션 풀이 뭔데?

- 요청 한 번당 하나 돌려줌
- db와 연결하는 데 시간이 오래걸림 그래서 커넥션 풀을 만들어둠
그럼 그걸 쓰고 돌려줘야 되는데 안돌려줌
더 이상 연결할 수 없음

그리고 그건 요청 하나당 한개 빌려씀 그래서 동시 접속자가 10000명이어도 10개의 요청을 보내면 괜찮고 20명이어도 20개의 요청을 동시에 보내면 안됨

계정의 현재 살아있는 모든 세션 수 확인
```
SELECT COUNT(*) AS session_count
FROM v$session
WHERE username = 'DOCTORVIEW';
```

특정 세션 하나만 종료
```
ALTER SYSTEM KILL SESSION 'SID,SERIAL#';
```


계정의 열려 있는 모든 세션을 한 번에 종료하고 싶을 때
SELECT 'ALTER SYSTEM KILL SESSION ''' || sid || ',' || serial# || ''';' AS kill_sql
FROM v$session
WHERE username = 'DOCTORVIEW';



<br/>

session 연결 다 끊어줌

이후 정상작동




그리고 추가적으로 어디에서 돌려주지 않았는지 알고 싶었음 그래서 그거 application.properties에 남겨두면
다음번에 같은 문제가 발생했을 때 어디서 발생했는지 찾고 에러 처리를 해 줄 수 있음















