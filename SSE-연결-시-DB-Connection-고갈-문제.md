## 문제

> 사용자가 많아질 경우 DB Connection이 모두 사용되어 DB 요청에 전부 Timeout이 나타나는 문제가 발생
>
![image](/uploads/cbbf24a7564cc0400e3e9578e3aa437b/image.png)  

## 원인

> SSE가 연결될 때 마다 DB Connection을 계속 가지고 있는 상태로 유지되어 DB Connection Pool  갯수 만큼 SSE가 연결되면 DB Connection이 고갈되는 것이 문제의 원인
> 

![image](/uploads/ee14c54e7bc7af6132948def058450d4/image.png)  

SSE는 Http Protocol을 통해 연결을 진행하며, 연결을 유지하는 동안 Http Connection이 계속 열려있게 된다. 

Spring JPA에는 OSIV(Open Session In View)라는 설정이 존재한다. OSIV 설정을 켜놓으면 Http Connection이 유지되는 동안 JPA의 영속성 컨텍스트도 종료되지 않으므로 DB Connection도 계속 유지된다.

- **OSIV ON**
![image](/uploads/9af9b07b78c2cab54ad16225932bd78c/image.png)  

- **OSIV OFF**
![image](/uploads/6370eeae642706c14e54869c63d8c369/image.png)

## 해결

> `application.yml` 에서 Jpa에서 제공하는 **`spring.jpa.open-in-view`** 옵션을 `false`로 설정하여 Open Session In View 를 사용하지 않도록 설정
>

```
spring:
    jpa:
        open-in-view: false
```

### 참고자료
[Spring에서 Server-Sent-Events 구현하기](https://tecoble.techcourse.co.kr/post/2022-10-11-server-sent-events/)  
[A Guide to Spring's Open Session In View](https://www.baeldung.com/spring-open-session-in-view)