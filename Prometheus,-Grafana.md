### 리소스 모니터링


### 알람

리소스가 임계치를 넘어가는 경우 팀원들의 메일로 알림이 가도록 추가로 구현하였습니다. 우선 메일발송용으로 구글메일을 사용하기 위해 앱 비밀번호를 발급받았습니다. [참조](https://support.bespinglobal.com/ko/support/solutions/articles/73000545275--gmail-%EC%95%B1-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%83%9D%EC%84%B1%EB%B0%A9%EB%B2%95)

또한 그라파나의 설정파일에 smtp정보를 등록하여 그라파나에서 메일발송을 할 수 있도록 연동하였습니다.

```ini
[smtp]
enabled = true
host = smtp.gmail.com:587
user = ooo
# If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;"""
password = ooo
;cert_file =
;key_file =
;skip_verify = false
from_address = ooo
from_name = Gabia Gcell
```

**Contact Point 설정**

![image](/uploads/c2a02ba0292026c2aea55dd46b82a98f/image.png)

위에서 smtp 정보를 설정하여 발송에 대한 정보를 저장하였다면, 해당 설정에서는 알람 발생 시 받을 엔드포인트를 지정할 수 있습니다. 팀원들의 사내 메일로 설정하였습니다.

---

**테스트 메일 발송화면**

![캡처](/uploads/3409e6fca20e79a5866be174ae4ca37d/캡처.PNG)

테스트로 발송한 메일을 수신한 화면입니다.

---

**임계치 설정**

기존의 호스트 리소스 대시보드에서 호스트의 cpu 사용률 80% 이상 혹은 메모리 사용률 80% 이상을 30초 넘게 유지하고 있는다면, 

