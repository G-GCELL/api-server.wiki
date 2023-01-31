### 개요

초기 도커 볼륨을 이용하여 호스트 파일위에 엑셀을 생성 하려했지만, 도커 이미지 중 외부 스토리지를 사용하여 컨테이너를 띄우는 방법도 있다는 조언을 받았습니다. 스토리지는 종류가 다양한데 어떻게 MinIO를 선택하게 되었는지 알아보겠습니다.

---

### 스토리지 종류

![img](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/da83db89-f7e5-4102-a7b3-de188a35d65c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20230130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20230130T235336Z&X-Amz-Expires=86400&X-Amz-Signature=00eec3554546df3d533bb8fd3ab8d09fb18e344cd7fa3ef164dc53056fdbdbb2&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject)

- 블록 스토리지
  - 데이터를 블록단위로 나누어 저장하는 방식
- 파일 스토리지
  - NAS방식
  - 파일과 폴더의 계층구조
  - 제한된 메타데이터로 파일이 늘어날 수록 찾기가 어렵다.
- 오브젝트 스토리지
  - 평면구조이지만, 메타데이터가 오브젝트 자체로 저장되어 접근, 검색이 쉽다.
  - 오브젝트 수정이 불가능하여 덮어쓰는 방식을 이용한다.

→ 생성한 엑셀파일을 저장하고 나중에 수정되는 일이 현재 계획에 들어가지 않아 오브젝트 스토리지의 단점이 크게 작용하지 않는다. 또한 파일이 쌓여도 접근, 검색이 용이하여 오브젝트 스토리지가 적절하다고 판단

---

### 설치형 스토리지 서비스

#### Minio

:bulb: s3와 호환가능한 가능한 오픈소스기반 객체 스토리지

- 특징
  - 버킷을 생성하여 다양한 종류의 객체를 CRUD할 수 있는 SDK제공 (s3와 호환가능)
  - 도커를 이용하여 비교적 쉽게 스토리지 서버를 구축가능하다.
  - 단일 모드, 이레이저 코드 모드, 분산 모드가 있어 사용자가 원하는 바에 따라 설치하여 운영할 수 있다.
    - 단일 모드
    - 이레이저 코드 모드
      - 단일 서버에서 다수의 디스크로 나누어 운영하는 방식
    - 분산 모드
      - 다수의 서버를 띄워 운영하는 방식
  - 단일 모드 사용 시 200\~300mb 메모리

→ 서버를 띄워야 한다는 비용이 있지만, 자바에서 minio 라이브러리를 제공하여 버킷과 객체를 좀 더 효율 적으로 관리할 수 있을 것으로 기대된다. 또한 기존 도커 볼륨을 이용하여 직접 파일을 관리하는 것보다 이식성이나 확장성이 뛰어나다고 판단된다.

**하드웨어 사양**

![img](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c212dd58-d2df-442d-9ae0-fbbfc8c23c76/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2023-01-30\_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.49.41.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20230130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20230130T235515Z&X-Amz-Expires=86400&X-Amz-Signature=b03051c441436fe18c4c2188e404bcb17a83d3cafa38ec96acbf36e82765b9f2&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202023-01-30%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25209.49.41.png%22&x-id=GetObject)

#### Ceph

:bulb: 오브젝트, 블록, 파일 스토리지의 인터페이스를 제공하는 분산 오브젝트 스토리지이다.

- 특징
  - 버킷을 생성하여 다양한 종류의 객체를 CRUD할 수 있는 SDK제공 (s3와 호환가능)
  - Ceph OSD, Ceph Monitor, Ceph Manager 등의 데몬을 통하여 데이터 복제, 리커버리, 모니터링 등의 역할을 수행할 수 있다.
  - 기본적으로 분산 시스템이기 때문에 하드웨어적 요구사항이 크다.

\-> 파일에 대하여 고도화된 시스템을 제공하지만, 현재 개발에 있어서 중요한 부분이 아닐것으로 보이고 하드웨어적 최소사양을 만족시키기 어려워보인다.

**하드웨어 사양**

![img](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7d2f7789-24c0-4c5f-a214-5c78cb4c922e/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20230130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20230130T235551Z&X-Amz-Expires=86400&X-Amz-Signature=511f8d4943c23a19cf0e86ab511e15a2b87c53d678c55b766547bb29e8ad264a&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject)

### MinIO vs Ceph

**인지도에 대한 비교**
![img](https://pbs.twimg.com/media/EO1lZ3FU0AAu9HK.jpg:large)
https://stackshare.io/stackups/ceph-vs-minio


MinIO 승

### 출처

https://docs.ceph.com/en/quincy/start/hardware-recommendations/