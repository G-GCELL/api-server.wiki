# 깃랩 ci

### 소개

---

도커 컴포즈로 깃랩 러너 컨테이너를 띄우고 gitlab executor를 도커로 사용하여 스테이지별로 이미지를 사용하여 진행할 예정입니다.

협업 시 깃랩에 올린 코드를 빌드하고 테스트하는 과정을 자동화하고 MR을 통하여 dev브랜치로 통합되고 최종적으로 main에 머지된 코드들은 gitlab container repository에 이미지를 배포하는 패키징 과정과 배포한 이미지의 컨테이너를 띄우는 배포과정까지 진행할 예정입니다.

![image](/uploads/08cbf80f69d2ab8945ed2c2d7f867d68/image.png)

### 버전

---

각각의 설치 과정과 깃랩 러너 등록 과정은 생략하겠습니다.

- gitlab-runner: 15.8.0
- Docker: 20.10.23
- Docker Compose 1.29.2

![image](/uploads/b3e0d64652386cd400f2729b9c945395/image.png)

### 빌드

---

![image](/uploads/0fd32322e4e4e079bf728c750fdb0c63/image.png) gitlab-ci 파일 작성은 깃랩 에디터를 이용하여 작성하였습니다. 민감정보 관리는 환경변수를 이용하여 관리할 예정입니다.

![image](/uploads/667dee46a535e3e08cd85e1a9aceb5d7/image.png) 상단의 스크립트대로 빌드한 결과입니다.

![image](/uploads/97a93dbc55d7460e80922fa9fe4dcf54/image.png)

```
$ git update-index --add --chmod=+x gradlew
```

윈도우 환경에서 파일 생성 시 기본 권한이 644로 되어있어, 실행 권한이 없어 다음과 같은 에러가 발생하는데, 다음 명령어로 실행 권한을 부여합니다

![image](/uploads/700b0bf9390011f25bb5e655baf20f08/image.png) 또한 해당 문제를 해결하기 위해 openjdk 오라클 버전 이미지를 사용해줍니다.

![image](/uploads/1a534eb02b51305f0e3e2b45a60181e7/image.png) ![image](/uploads/9bbc35465459aeaec19a0325363183f7/image.png) 빌드에 성공한 결과입니다. 각자 작업한 코드를 새로 만들어진 브랜치에 올라가면 빌드 과정이 수행되고 ./gradlew build 명령어에는 테스트 과정도 포함되어 빌드와 테스트가 통과된 코드만 MR을 올릴 예정입니다. 테스트 단계에서는 코드 스타일, 코드 커버리지 등을 검증할 예정입니다.

![image](/uploads/24c1b2919dd5189ca13582136664af79/image.png) gitlab-ci.yml 의 각 단계를 통과하지 못한 코드는 MR을 올려도 Merge가 불가능한 것을 알 수 있습니다.

### 테스트 (예정)

---